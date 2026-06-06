# Module contract

What a module is and how it plugs into the engine. Builds on the signal/port model
(`04-signal-and-ports.md`).

## Two layers

A module is split in two:

- **Module type** — static, introspectable. The registry holds it so the UI can enumerate
  modules and their ports/params *without instantiating anything*. It produces a
  `ModuleDesc` and constructs instances.
- **Module instance** — the stateful object the engine runs (phase, filter memory, open
  device handles).

```rust
pub enum SignalKind { Sample, Event }
pub enum Tail { Active, Done }   // still producing output that keeps a voice alive?

pub struct PortDesc {
    pub name: &'static str,
    pub kind: SignalKind,
    pub default: f32,   // Sample inputs: author-defined value read when unconnected; else ignored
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

pub trait ModuleType {
    fn describe(params: &ParamValues) -> ModuleDesc where Self: Sized;
    fn create(params: &ParamValues) -> Box<dyn Module> where Self: Sized;
}

pub trait Module: Send {
    fn prepare(&mut self, cfg: &PrepareCfg) {}           // sample rate + max block; ALLOCATE here. default no-op
    fn reset(&mut self) {}                                // clear phase / filter memory. default no-op
    fn set_param(&mut self, id: ParamId, v: ParamValue); // value params only
    fn process(&mut self, ctx: &mut ProcessCtx) -> Tail; // per-tick work + liveness; ProcessCtx see 05-processing-model.md
}
```

`Send`, not `Sync`: a module is built anywhere, then owned and run by one audio thread.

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

- **Value param** — applied to the live instance via `set_param`; no topology change.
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

## Lifecycle & real-time safety

- **`prepare`** receives the sample rate and maximum block size; all allocation and buffer
  sizing happens here so that **`process` never allocates or locks** — required for the
  audio thread.
- **`process`** is the per-tick work. It receives a `ProcessCtx` — a block of `frames`
  samples plus the sample rate and (voice-local) time, with input/output buffers per port
  (see `05-processing-model.md`). Modules are polyphony-unaware; the engine replicates them
  per voice where polyphony applies (`08-polyphony.md`).
- **Liveness.** Each tick `process` reports `Tail::Active` while the module still has output
  that must keep its voice alive (an envelope from note-on through the end of its release; a
  reverb until its tail decays), or `Tail::Done` otherwise — the default for stateless
  modules. The engine frees a voice once it is released and no module reports `Tail::Active`
  (`08-polyphony.md`).
- The **engine** wraps each `process` call in nanosecond profiling instrumentation — modules
  do not add their own timers.

## Dynamic ports (structural params)

Modules never mutate their own ports or params. A variable-shape module declares ports from
its structural params via `describe`, and a structural change is an **edit to the model**
that the host applies. Examples: Mixer input count, AudioOutput channels, and a MIDI
keyboard's learned control map.

### Example: MIDI-learn

1. `MidiKeyboard` has a structural param `mapped_controls: List<ControlId>` plus fixed
   outputs (note, gate, pitch-bend). `describe` emits one `Sample` output per mapped control.
2. While running, the instance publishes **discovery hints** ("saw CC#74") on an out-of-band,
   lock-free channel — the same real-time-safe handoff as observation taps
   (`06-signal-observation.md`). A hint is not a port and not a param change.
3. The UI's learn action reads the next hint and **appends it to `mapped_controls`**.
4. That structural edit makes the host re-run `describe`; the engine **prepares the updated
   node off the audio thread and splices it in at a tick boundary** (`07-execution-and-events.md`).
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
