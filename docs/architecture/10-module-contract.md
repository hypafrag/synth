# Module contract

What a module is and how it plugs into the engine. Builds on the signal/port model
(`04-signal-and-ports.md`).

## Behavior and state

A module is split into **behavior** (stateless, shared) and **state** (per voice):

- **Module type** — static, introspectable, registered once at build time. Holds the
  descriptor (`ModuleDesc`: ports + params), the **state layout** (size/alignment + how to
  initialize it), the **process function**, and a 32×32 monochrome **icon** the UI draws on the
  node (`13-ui-module-api.md`). The UI enumerates modules and their ports/params from the
  descriptor *without instantiating anything*; the registry maps `type_id` → this (build time
  only).
- **Module state** — a POD struct living in the processing-plan buffer
  (`06-processing-plan.md`), one per voice, initialized when a voice spawns. There is no boxed
  per-node object.

```rust
pub enum SignalKind { Sample, Event }
pub enum Tail { Active, Done }   // still producing output that keeps a voice alive?

pub struct PortDesc {
    pub name: &'static str,
    pub kind: SignalKind,
    pub default: f32,            // Sample inputs: value read when unconnected
}

pub enum ParamKind {
    Choice(&'static [&'static str]),
    Int { min: i64, max: i64 },
    Bool,
    Resource(ResourceKind),   // a device / file selection
    List(/* element kind */),
}

pub struct ParamDesc {
    pub name: &'static str,
    pub kind: ParamKind,
    pub structural: bool,     // true => editing it re-runs describe() and reshapes ports
}

pub struct ModuleDesc {
    pub type_id: &'static str,   // stable id for serialization, e.g. "sine_generator"
    pub name:    &'static str,   // display name
    pub inputs:  Vec<PortDesc>,
    pub outputs: Vec<PortDesc>,
    pub params:  Vec<ParamDesc>,
}

// A module type bundles a descriptor, a POD per-voice state, and stateless behavior.
// Implemented once per module type; registered at build time. No trait objects, no Box.
// A 32×32 monochrome icon: 32 rows top-to-bottom, each a u32 whose bit (31 - x) is pixel x
// (1 = foreground). Pure bitmap data, so it adds no rendering dependency to a module crate.
pub type Icon = [u32; 32];

pub trait ModuleType {
    type State;  // POD, lives in the plan buffer (06-processing-plan.md)
    const ICON: Icon = BLANK_ICON;  // the module's icon (defaults to blank)

    fn describe(params: &ParamValues) -> ModuleDesc;
    fn init_state(params: &ParamValues) -> Self::State;                  // at voice spawn (off-RT)
    fn set_param(state: &mut Self::State, id: ParamId, v: ParamValue);   // value params
    fn process(state: &mut Self::State, ctx: &mut ProcessCtx) -> Tail;   // hot path
}
```

The engine monomorphizes each type's `process` / `init_state` into the function table
(`06-processing-plan.md`), erasing `State` to bytes in the plan buffer. State is `Send` (built
off the audio thread, then read/written by it); behavior is a plain function — no boxed object
to move.

## Ports, inputs, and params

Three distinct things, often confused:

- **Ports** are typed `Sample`/`Event`, mono; a wire is legal only between matching kinds
  (`04-signal-and-ports.md`). Each input port takes one wire.
- **Unconnected `Sample` inputs** read an author-defined fallback (the `default` in
  `PortDesc`). The patch stores no per-input values; to feed a constant, wire a
  `ConstGenerator` (its `value` param holds the number). A wire always overrides the fallback.
- **Params** are a module's **non-signal configuration**: settings chosen in the UI and saved
  in the patch, never wired and never read as a per-sample signal. They select what the
  module *is* or how it is *shaped*.

Anything continuous you might modulate is a `Sample` input (with a default), **not** a param.
Params cover discrete/structural/resource choices: e.g. Mixer input count, AudioOutput
channel count, a device or file selection, a MIDI control map.

### Ports are a function of params

```
ports = describe(params)
```

This single rule covers every variable-shape module — there is no separate mechanism for
"dynamic ports." Params come in two flavors:

- **Value param** — applied to each voice's state via `set_param` (off the audio thread or at
  a tick boundary); no topology change.
- **Structural param** (`structural: true`) — `describe` reads it to shape ports, so editing
  it reshapes the node's ports.

## Design guidance for module authors

- **One module type per behavior, not mode switches.** Prefer many specific types over a
  single module with a mode/choice param — e.g. separate `SineGenerator`, `SawGenerator`,
  `SquareGenerator` rather than one `Generator` with a `waveform` param; separate
  `LowPassFilter`, `HighPassFilter`, … rather than a filter with a `type` param.
- **Prefer modulatable `Sample` inputs over params.** If a value could plausibly be
  modulated, make it a `Sample` input with a default — e.g. filter slope is a `Sample`
  input, not a choice. This pushes params toward only structural and resource settings.
  It also keeps the node's editor UI trivial: a module that exposes its inputs as ports is
  fully presented by the generic descriptor-driven node (`13-ui-module-api.md`).

## Module packaging: core and external crates

A module type registers statically at build time, but need not live in `synth-core`. A module
may ship in an **external crate** that is added to a build and self-registers into the
`module::Registry` — the Caddy model: external repos selected at build time, compiled in, no
FFI and no runtime loading. The behavior half (this contract) carries **no UI dependency**; a
module crate may *optionally* provide its own editor UI behind a Cargo `ui` feature that only
`synth-ui` enables, so headless builds never compile any rendering code
(`13-ui-module-api.md`).

## Lifecycle & real-time safety

- **Spawn (off the audio thread).** A voice's state is created with `init_state` and written
  into its plan slot (`06-processing-plan.md`); any large/variable buffer (a delay line) is
  allocated here, never in `process`.
- **`process`** is the per-tick work over external state + a `ProcessCtx` (a block of `frames`
  samples plus sample rate and voice-local time, with input/output buffers per port; see
  `05-processing-model.md`). It must not allocate or lock. Modules are polyphony-unaware — the
  engine runs one state per voice (`09-polyphony.md`).
- **Liveness.** Each tick `process` reports `Tail::Active` while the module still has output
  that must keep its voice alive (an envelope from note-on through the end of its release; a
  reverb until its tail decays), or `Tail::Done` otherwise — the default for stateless
  modules. The engine frees a voice once it is released and no module reports `Tail::Active`
  (`09-polyphony.md`).
- The **engine** wraps each `process` call in nanosecond profiling instrumentation — modules
  do not add their own timers.

## Voice sources (polyphonic modules)

A **voice source** is a module that emits voices (e.g. `MidiKeyboard`). It implements
`PolyphonicModule` — which is also **how the engine recognizes a source** (the start of a
per-voice region, `09-polyphony.md`). Unlike a plain POD module, a source is a **single shared
instance** built **off the audio thread**, holding resources (its MIDI connection) and a
`VoiceAllocator` handle. Its outputs are **per-voice**: each voice slot reads the source's
outputs *for that voice* (`06-processing-plan.md`).

```rust
pub struct VoiceId(/* opaque = a plan slot */);

// What the source's process gets each block: timing, voice allocation, and the per-voice
// source-output buffers. The source drives allocation; the engine owns the slots and reflects
// each allocation into the plan (re-init state, clear outputs, enable the slot).
pub struct SourceCtx<'a> { /* frames, sample_rate, time, + engine-owned plan & slot manager */ }
impl SourceCtx<'_> {
    fn allocate(&mut self) -> Option<VoiceId>;          // None => engine grows the plan off-RT; retry next block
    fn release(&mut self, voice: VoiceId);              // note-off; engine frees the slot on Tail::Done
    fn voice_output(&mut self, voice: VoiceId, port: usize) -> &mut [f32]; // write pitch/gate/velocity
}

// A running source instance: one shared, Send object holding its resources (MIDI connection,
// lock-free queue). Constructed off the audio thread via SourceType.
pub trait PolyphonicModule: Send {
    fn process(&mut self, ctx: &mut SourceCtx) -> Tail;        // drain device, alloc/release, write voices
}

// The static description + constructor of a source type (the source analogue of ModuleType).
pub trait SourceType {
    type Module: PolyphonicModule;
    fn describe(params: &ParamValues) -> ModuleDesc;          // output ports, e.g. pitch/gate/velocity
    fn make(params: &ParamValues) -> Self::Module;            // off-RT; opens the device
}
```

In `process` the source: drains its device (via a lock-free queue, `08-execution-and-events.md`);
on note-on calls `ctx.allocate()` and writes that voice's outputs (`pitch` in **Hz**, e.g. 440.0;
`gate`; `velocity`) via `ctx.voice_output`, with **sample-accurate** offsets computed from the
event timestamp and `ctx.time`; on note-off writes `gate = 0` and calls `ctx.release()`.

A live device source (e.g. `midi_keyboard`) produces sound only while it is being played, so an
**offline render** of such a patch is silent — there are no input events. Rendering recorded
performance needs a source that reads events from a file/clip rather than the live device.

- `allocate()` returns `None` only when every slot is in use — then the engine rebuilds the
  plan with more slots off the audio thread and the source retries the pending note on a later
  block. **No voice stealing**; held notes are never cut.
- A `release()`d voice keeps running until its modules report `Tail::Done`; the engine frees the
  slot then. The source writes `gate = 0` once and stops touching the voice — its buffers stay
  correct (held pitch, gate 0) through the release.

## Dynamic ports (structural params)

Modules never mutate their own ports or params. A variable-shape module declares ports from
its structural params via `describe`, and a structural change is an **edit to the model**
that the host applies. Examples: Mixer input count, AudioOutput channels, and a MIDI
keyboard's learned control map.

### Example: MIDI-learn

1. `MidiKeyboard` has a structural param `mapped_controls: List<ControlId>` plus its fixed
   outputs (pitch, gate, velocity). `describe` emits one `Sample` output per mapped control.
2. While running, the instance publishes **discovery hints** ("saw CC#74") on an out-of-band,
   lock-free channel — the same real-time-safe handoff as observation taps
   (`07-signal-observation.md`). A hint is not a port and not a param change.
3. The UI's learn action reads the next hint and **appends it to `mapped_controls`**.
4. That structural edit makes the host re-run `describe`; the engine **prepares the updated
   node off the audio thread and splices it in at a tick boundary** (`08-execution-and-events.md`).
   The new output appears, **inert until wired** — existing nodes and wires are untouched.
5. `mapped_controls` serializes with the node, so the mapping is restored on load.

### Responsibility split

| Actor | Role |
|-------|------|
| **Model / host** | source of truth; applies structural edits, re-runs `describe`, reconciles ports & wires |
| **Module** | declares ports via `describe(params)`; publishes discovery hints; never mutates its own ports/params |
| **UI** | initiates edits (directly or from hints); renders the current model; subscribes to model changes to stay in sync |
| **Engine** | prepares and splices the changed node at a tick boundary; keeps running |

Adding an output never breaks existing wires (it starts unconnected). Removing a port, or
shrinking an input count, additionally requires the model to drop the wires that referenced
it.
