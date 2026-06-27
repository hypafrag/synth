# Module contract

What a module is and how it plugs into the engine. Builds on the signal/port model
(`04-signal-and-ports.md`).

## Behavior, state, and params

A module is split into **behavior** (stateless, shared), **state** (per voice), and **params**
(per module):

- **Module type** — static, introspectable, registered once at build time. Holds the
  descriptor (`ModuleDesc`: ports + params), the **state layout** and **params layout**
  (size/alignment + how to initialize each), the **process function**, and a 32×32 monochrome
  **icon** the UI draws on the node (`13-ui-module-api.md`). The UI enumerates modules and their
  ports/params from the descriptor *without instantiating anything*; the registry maps `type_id`
  → this (build time only).
- **Module state** — a POD struct living in the processing-plan buffer
  (`06-processing-plan.md`), one **per voice**, initialized when a voice spawns. It holds only
  runtime state (oscillator phase, envelope stage, …). There is no boxed per-node object.
- **Module params** — a separate POD struct, the module's **read-only configuration**, living in
  the plan's params section. There is **one block per module**, shared by all its voices (a
  node's `value` is the same for every voice), and `process` receives it by reference. Params are
  never mutated by the module; the host owns and updates them (a value edit publishes a fresh
  params block; no `process`-side setter). Modules with no params use `()`.

```rust
pub enum Tail { Active, Done }   // still producing output that keeps a voice alive?

pub struct PortDesc {
    pub name: &'static str,
    pub default: f32,            // inputs: value read when unconnected
}

// A module's inputs are either an exact named list, or a single port that repeats.
pub enum Inputs {
    Fixed(Vec<PortDesc>),       // matched by name, one wire each
    Variadic(PortDesc),         // one named port; each wire to that name materializes one input
}

// What editor the generic node builds for a param.
pub enum ParamKind {
    Float { min: f32, max: f32 },   // a numeric field / drag value
    Int { min: i64, max: i64 },
    Bool,                           // a toggle
    Choice(Vec<String>),            // a dropdown over a fixed, compile-time set of labels
    Enum(EnumSource),               // a dropdown over a runtime-enumerated set; value = the index
    // Planned: Resource(ResourceKind) for file pickers; List for repeated entries.
}

pub struct ParamDesc {
    pub name:    String,        // key in Node.params
    pub label:   String,        // display label
    pub kind:    ParamKind,
    pub default: ParamValue,    // shown when the node has no stored value
    // Planned: a `structural` flag marking params whose edit re-runs describe() and reshapes ports
    // (e.g. AudioOutput channels). Today the only describe-reshaping input is the variadic port,
    // which is wire-driven, not param-driven (see "Variadic inputs").
}

pub struct ModuleDesc {
    pub type_id: &'static str,   // stable id for serialization, e.g. "sine_generator"
    pub name:    &'static str,   // display name
    pub inputs:  Inputs,         // fixed named list, or one repeating (variadic) port
    pub outputs: Vec<PortDesc>,
    pub params:  Vec<ParamDesc>,
}

// A module type bundles a descriptor, a POD per-voice state, and stateless behavior.
// Implemented once per module type; registered at build time. No trait objects, no Box.
// A 32×32 monochrome icon: 32 rows top-to-bottom, each a u32 whose bit (31 - x) is pixel x
// (1 = foreground). Pure bitmap data, so it adds no rendering dependency to a module crate.
pub type Icon = [u32; 32];

pub trait ModuleType {
    type State;                       // per-voice POD runtime state (06-processing-plan.md)
    type Params: SynthModuleParams;   // per-module read-only config block; () if none
    const ICON: Icon = BLANK_ICON;    // the module's icon (defaults to blank)

    fn describe(params: &ParamValues) -> ModuleDesc;
    fn init_state(params: &ParamValues) -> Self::State;          // at voice spawn (off-RT)
    // init_params has a default that delegates to the params block's own from_values — a module
    // overrides it only for a hand-built block. params is read-only in process; the host updates a
    // value by publishing a fresh block.
    fn init_params(params: &ParamValues) -> Self::Params { Self::Params::from_values(params) }
    fn process(state: &mut Self::State, params: &Self::Params, ctx: &mut ProcessCtx) -> Tail;
}
```

**Params are declared once, on a struct.** A module's params are not hand-parsed from the stored
values, nor is the descriptor list written by hand — both are *synthesized* from a typed struct via
`#[derive(SynthModuleParams)]`. The struct is the single source of truth: a field's name is the
param name, its type selects the `ParamKind`, and its `#[param(default = …)]` attribute feeds
**both** the descriptor default and the missing-value fallback (so a default has exactly one home).

```rust
#[derive(Clone, Copy, Default, SynthModuleParams)]
#[repr(C)]
pub struct ConstParams {
    #[param(label = "Value", default = 0.0)]
    pub value: f32,
}
// the derive generates SynthModuleParams::{ param_descs(), from_values(&ParamValues) }.
// describe() returns ConstParams::param_descs(); init_params is the default (from_values).
```

So the module definition never serves as a parser/serializer — the dict→struct conversion lives in
generic code (a `FromParamValue` per field type) plus the derive, not per module. Paramless modules
use `type Params = ()`, which has a blanket impl (`param_descs() == []`).

The engine monomorphizes each type's `process` / `init_state` / `init_params` into the function
table (`06-processing-plan.md`), erasing `State` and `Params` to bytes in the plan buffer. Both
are `Send` (built off the audio thread, then read/written by it); behavior is a plain function —
no boxed object to move. Reading a param in `process` is a typed struct-field access (`Params` is
the module's own type), so there is no per-access lookup cost on the hot path.

## Ports, inputs, and params

Three distinct things, often confused:

- **Ports** are mono and all carry the one unified channel type, so any output may wire to any
  input (`04-signal-and-ports.md`). Each input port takes one wire.
- **Unconnected inputs** read an author-defined fallback (the `default` in
  `PortDesc`). The patch stores no per-input values; to feed a constant, wire a
  `ConstGenerator` (its `value` param holds the number). A wire always overrides the fallback.
- **Params** are a module's **non-signal configuration**: settings chosen in the UI and saved
  in the patch, never wired and never read as a per-sample signal. They select what the
  module *is* or how it is *shaped*.

Anything continuous you might modulate is a `Sample` input (with a default), **not** a param.
Params cover discrete/structural/resource choices: e.g. AudioOutput channel count, a device or
file selection, a MIDI control map.

### Enumerated params (runtime option lists)

Some params choose from a list that **only exists at runtime** — the audio output devices on this
host, the MIDI input devices, the presets a plugin discovers. A static `ParamKind` attribute
cannot carry such a list (there is no compile-time literal for "the devices plugged into this
machine"), so the option list comes from the engine, not the param descriptor:

- **The stored value is an index, not a label.** A param of `ParamKind::Enum` holds the selected
  item's `index` in the live list. The patch serializes that index; the human-readable label is
  resolved for display only.
- **The engine owns enumeration.** The engine exposes an `enumerate` API that returns the current
  option list for a given enumerable (`audio_output` devices, MIDI input devices, …). The UI calls
  it to populate the dropdown and to render the selected label; the module never embeds the list.
- **This generality is deliberate and bounds the API.** External/plugin modules must be able to
  declare their *own* enumerable params (not just the built-in device kinds), so the enumeration
  mechanism is a first-class, open part of the module API — it cannot be shortcut as a hardcoded
  set of "device"/"format" kinds known only to the core. The same index-based model serves audio
  devices, MIDI devices, and any plugin-defined enumerable uniformly.

> **Scope today: audio device selection is deferred.** The engine always opens the host's
> **default** output device; the device-picker param and its enumeration are not yet implemented.
> The model above is the agreed target so the param shape (index + engine enumeration) is fixed
> before plugins depend on it; the same applies to MIDI device selection.

### Variadic inputs

A combining module (`mix` = sum, `mul` = product) does not fix its input count. It declares a
single **variadic** input port (`Inputs::Variadic`); the patch wires that one port name as many
times as needed, and **each wire materializes one input**. The count is a property of the wiring,
not of a param — there is nothing to configure and nothing to keep in sync.

- **One input per wire.** *N* wires compile to exactly *N* inputs — connected inputs are never
  padded with extra slots (a stray `0` would zero a product). The UI shows one extra empty inlet
  to drag the next wire into, but that spare is a UI affordance only — it reaches the engine the
  moment, and only if, it is wired.
- **Unwired = silence, never a fabricated default.** A variadic port with *no* wires is treated
  exactly like any other unconnected input: the engine gives it **one zero input** (the shared
  zero buffer, `process` sees `num_inputs() == 1`). A combining module with nothing wired thus
  falls to silence through its own arithmetic — `mix` sums `0`, `mul` multiplies by `0` — with no
  module-specific default branch, exactly as a `sine` whose `amplitude` is unwired reads `0` and
  stays silent. The engine never invents an output value; the only baseline is zero-level silence,
  and meaningful signal comes only from explicit wiring. (A module **must not** special-case
  "no inputs" to fabricate an algebraic identity or any other value — that is precisely the silent
  default this rule forbids.)
- **Order-independent by contract.** Because the wires carry no ordering, a variadic module's
  `process` **must** be commutative and associative over its inputs (sum, product, max, …). The
  engine and UI are free to materialize, compact, and reorder inputs; a module that depended on
  order would be ill-defined. This is the design restriction that makes variadic ports safe — the
  type system cannot enforce it, so it is the author's responsibility, stated here.
- **No sparsity.** Disconnecting any wire (not just the last) compacts the remaining inputs; a
  variadic port never has gaps. `process` simply iterates `0..ctx.num_inputs()` — the actual,
  materialized count — and never reasons about port positions.

### Ports are a function of params

```
ports = describe(params)
```

This rule covers param-driven shape: a node's *fixed* ports follow from its params. (The one
shape that is **not** param-driven is the variadic input above — its count follows the wires, not
a param.) Params come in two flavors:

- **Value param** — lives in the module's read-only `Params` block; a value edit publishes a
  fresh block (one per module, shared by its voices). No topology change, no per-voice fan-out.
- **Structural param** (`structural: true`) — `describe` reads it to shape ports, so editing
  it reshapes the node's ports (a rebuild, not a value publish).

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
that the host applies. Examples: AudioOutput channels and a MIDI keyboard's learned control map.
(Variadic inputs are *not* this mechanism — their count is driven by the wires, not a structural
param, so no `describe` re-run or splice is involved; wiring or unwiring a variadic input is an
ordinary edge edit.)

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
