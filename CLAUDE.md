# synth — modular synth platform

> Living design document. Keep this consistent with the codebase and the diagrams in
> `docs/architecture/`. Update it whenever a design decision is made, changed, or reversed.

## Vision

A modular synthesizer platform built around **pipelines**: directed graphs of items
(tone generators, filters, audio I/O devices, HID/MIDI devices, visualizers, …) whose
typed inputs and outputs are wired together. Three deliverables:

1. **Core library** — build, load, save, and run pipelines. Embeddable in UI or headless apps.
2. **CLI app** — exposes library functionality from the terminal.
3. **UI authoring tool** — visual drag-and-drop composition: place items, connect ports.

Plus **LAN features**: instances are discoverable on the local network and connectable by
`ip:port`. First use case is pushing a pipeline from the UI app to a remote headless
instance; later, streaming live user input to a remote instance.

## Decisions (ADR-lite)

Each decision: status, the choice, and the reasoning. Reverse by adding a new entry, not
by editing history.

| # | Decision | Status | Notes |
|---|----------|--------|-------|
| 1 | **Library-first.** Core is a reusable crate; CLI and UI are thin front-ends. | Accepted | Maximizes reuse and testability. |
| 2 | **Pipeline is a general directed graph with feedback.** Multiple input ports per node (fan-in) and cycles (feedback) are both allowed. | Accepted | Needed for mixers, delay/FM feedback. Feedback edges require a unit delay (see Engine, TBD). |
| 3 | **Typed ports.** Signal kinds: `Audio`, `Control`, `Event`, `Video` (reserved). Edges only connect matching kinds; conversions are explicit modules. | Accepted | Type-safe, UI can color-code, no implicit coercion. |
| 4 | **One edge per input port; fan-in via explicit `Mixer`.** A node may have many input ports, but each input port accepts a single edge. | Accepted | Removes "stacked cables sum" ambiguity. |
| 5 | **Processing granularity (block vs sample-by-sample) is deferred.** Isolated behind the `Engine` boundary; only `Module::process` depends on it. | Open | Two candidate trait shapes documented in `docs/architecture/processing-model.md`. |
| 6 | **Serialization format for patches** (serde target: JSON vs RON vs binary). | Open | Same format is reused as the network push payload. |
| 7 | **Audio/MIDI/HID backend crates** (e.g. cpal / midir). | Open | Behind I/O traits so headless + offline render work without hardware. |
| 8 | **LAN discovery + transport mechanism** (mDNS? custom UDP beacon? TCP vs QUIC for push). | Open | Discovery + push first; live-input streaming later. |

## Repository layout (planned)

```
docs/architecture/         Design notes (.md) with Mermaid diagrams embedded inline
  01-system-overview.md    Containers, external actors, hardware, network
  02-library-components.md Internal components of the core library
  03-signal-and-ports.md   Port/signal-kind model (decision #3, #4)
  04-processing-model.md   The deferred block-vs-sample decision (decision #5)
crates/                    Rust workspace (created once architecture stabilizes)
  synth-core/             The library (decision #1)
  synth-cli/              CLI front-end
  synth-ui/               Visual authoring tool
```

(No `crates/` yet — we are still in the architecture phase.)

## Working agreements

- **Architecture before code.** High-level design lives in `docs/architecture/` as Markdown
  with **Mermaid** diagrams embedded inline (GitHub renders them; no build step).
- **Docs and code stay consistent.** A change to one is incomplete without the other.
- **Every feature ships with tests.** No new behavior without coverage.
- Optional local preview of a diagram: `mmdc -i docs/architecture/<file>.md -o /tmp/out.md`
  (requires a headless Chrome; not needed for GitHub rendering).

## Glossary

- **Pipeline / Patch** — the user-authored graph of items and connections (serializable data).
- **Item / Module** — a node in the pipeline (oscillator, filter, device, visualizer, …).
- **Port** — a typed input or output on a module.
- **Edge / Connection** — a wire from one output port to one input port (same signal kind).
- **Engine** — compiles a pipeline into an executable form and runs it (processing strategy TBD).
- **Registry** — maps module type ids to factories so pipelines can be reconstructed by name.
