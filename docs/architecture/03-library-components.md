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

- **Pipeline Model** — pure, serializable data: nodes (module instances + params), typed
  ports, wires. "The patch."
- **Signal & Ports** — `SignalKind` (`Sample | Event`), port descriptors, buffers. Wire
  legality = matching kinds. See `04-signal-and-ports.md`.
- **Module System + Registry** — every module implements the single `Module` trait and
  declares its ports as type metadata; a registry maps type-id → factory. Modules are
  **registered statically and compiled into the binary**, so adding or removing one is a
  source change and a rebuild. The trait can use idiomatic Rust freely (in-process, no FFI
  boundary). Built-ins: oscillators, filters, audio I/O, MIDI/HID, mixer. See
  `09-module-contract.md`.
- **Engine** — compiles a Pipeline into a runnable form; drives one tick per output buffer,
  evaluates in dependency order, applies feedback unit-delay, and drains timestamped input
  events (see `07-execution-and-events.md`). replicates per-voice regions for polyphony (see
  `08-polyphony.md`) and exposes **signal taps** (see `06-signal-observation.md`).
  Processing strategy is **deferred** (see `05-processing-model.md`).
- **I/O Backends** — traits over audio in/out, MIDI, HID. Concrete impls (cpal/midir/…)
  are swappable; offline/headless use no-hardware impls.
- **Persistence** — serde load/save of the Pipeline Model. Same format reused as the
  network payload.
- **Networking** — LAN discovery + transport. v1: receive/push pipeline. Later: live input.
- **Signal observation (tap)** — the Engine can expose any output port's live signal to an
  observer via a non-invasive, lock-free read-only tap. **Not a graph module and not
  serialized** into the patch; it exists only at runtime and is consumed by the UI for
  debug scopes/meters/spectra. See `06-signal-observation.md`.
