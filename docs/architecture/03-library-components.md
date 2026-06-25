# synth-core — Internal Components

Internal components of the core library and how the front-ends use them.

```mermaid
flowchart TB
  frontends[Front-ends:<br/>synth-cli / synth-ui]

  subgraph core[synth-core]
    model[Pipeline Model]
    signal["Signal & Ports"]
    modules[Module System + Registry]
    engine[Engine]
    io[I/O Backends]
    persist[Persistence]
    net[Networking]
  end

  modules -->|ports declare kinds| signal
  model -->|ports/wires typed by| signal
  model -->|nodes reference type-ids| modules
  engine -->|reads| model
  engine -->|"instantiates & runs"| modules
  engine -->|pulls input / pushes output| io
  persist -->|de/serializes| model
  net -->|sends/receives serialized pipelines| persist
  net -. future: injects live input .-> engine

  frontends -. build / edit .-> model
  frontends -. load / save .-> persist
  frontends -. run / stop .-> engine
  frontends -. observe signals .-> engine
  frontends -. discover / push .-> net
  frontends -. enumerate items .-> modules
```

## Component responsibilities

- **Pipeline Model** — pure, serializable data: nodes (module instances + params), ports,
  wires. "The patch."
- **Signal & Ports** — one unified channel type (a float-sample stream), port descriptors,
  buffers. Any output may wire to any input. See `04-signal-and-ports.md`.
- **Module System + Registry** — a module is a descriptor (ports + params) + a POD per-voice
  state + a stateless `process` fn (`10-module-contract.md`); a registry maps type-id → that,
  **at build time only**. Modules are **registered statically and compiled into the binary**,
  so adding or removing one is a source change and a rebuild (in-process, no FFI boundary).
  Modules may live in `synth-core` or in **external crates** selected at build time that
  self-register into the registry (`10-module-contract.md`). Core built-ins: generators,
  filters, audio I/O, MIDI/HID, mixer.
- **Engine** — compiles the patch into the single-buffer **processing plan**
  (`06-processing-plan.md`) and walks it each tick: dependency order, feedback unit-delay,
  per-voice slots (`09-polyphony.md`), draining timestamped input events
  (`08-execution-and-events.md`). Also exposes **signal taps** (`07-signal-observation.md`).
  Processes audio in blocks (`05-processing-model.md`).
- **I/O Backends** — traits over audio in/out, MIDI, HID. Concrete impls (cpal/midir/…)
  are swappable; offline/headless use no-hardware impls.
- **Persistence** — serde load/save of the Pipeline Model. Same format reused as the
  network payload.
- **Networking** — LAN discovery + transport. v1: receive/push pipeline. Later: live input.
- **Signal observation (tap)** — the Engine can expose any output port's live signal to an
  observer via a non-invasive, lock-free read-only tap. **Not a graph module and not
  serialized** into the patch; it exists only at runtime and is consumed by the UI for
  debug scopes/meters/spectra. See `07-signal-observation.md`.
