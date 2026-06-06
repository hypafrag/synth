# synth — modular synth platform

> Persistent working memory for the assistant across sessions — **not** project
> documentation. Records pointers, open questions, and working conventions so they survive
> between sessions. The actual design lives in `docs/`. This file may reference `docs/`; the
> docs must never reference this file.
>
> This file is the **single** store of cross-session memory. Do **not** use the harness's
> machine-local memory directory — everything the assistant must remember goes here, so
> behaviour is identical on every machine that clones the repo.

## Project status & code-vs-docs conflicts

Documentation still runs **ahead of implementation** — treat the docs as the target design.
Built so far: patch YAML model + parsing; block-based engine (registry, topological schedule,
buffers, per-block tick with `time`); modules `const_generator`, `sine_generator`,
`audio_output`; cpal real-time output; CLI `run` and `render`. Not built yet: typed
ports/`Event` handling, dynamic ports, prefab flattening, voice replication, most modules,
MIDI/HID, networking, UI.

When writing or changing code and you find the documentation **conflicts with the existing
implementation**, do not silently pick a side. Stop and discuss with me how to resolve it —
together we decide whether the code or the doc is wrong, then update that one to match.

## Where the design lives

All design lives in `docs/architecture/` (Markdown with inline Mermaid; GitHub renders it):

- `01-system-overview.md` — building blocks composed across networked hosts + devices
- `02-repo-structure.md` — multi-repo layout, submodules, crate wiring, onboarding
- `03-library-components.md` — internal components of synth-core
- `04-signal-and-ports.md` — signal kinds, ports, connection rules
- `05-processing-model.md` — block-based processing; the `ProcessCtx` contract
- `06-signal-observation.md` — UI signal taps (debug), not graph modules
- `07-execution-and-events.md` — one clock (output-driven tick), async input draining
- `08-polyphony.md` — implicit per-voice replication (topological)
- `09-module-contract.md` — Module trait, ports vs params, dynamic ports, lifecycle
- `10-pipeline-model.md` — patch data model, prefabs, YAML serialization

## Engineering requirements

Hard constraints on the sound engine implementation:

- **Cache-friendly engine.** The sound-producing engine must use lightweight data structures
  and a CPU-cache-friendly memory layout — prefer contiguous buffers and data-oriented
  layout; avoid pointer chasing, per-tick heap allocation, and locks on the audio path.
- **Zero-cost profiling timers.** The sound-processing code must be instrumented with
  nanosecond-resolution profiling timers, gated behind a compile-time switch (a Cargo
  feature) so they compile out entirely — zero runtime overhead — in distribution builds.

## Open questions

Not yet decided. When one is resolved, document it in the relevant `docs/` file and remove
it here.

- **MIDI / HID backend crates** — likely `midir` / `hidapi`, behind I/O traits. (Audio output
  uses `cpal`, already implemented; an offline/no-hardware backend is still TBD.)
- **LAN discovery + transport** — mDNS? UDP beacon? TCP vs QUIC for push. Discovery + push
  first; live-input/signal routing across hosts later.

## Working agreements

- **Architecture before code.** Settle the design in `docs/architecture/` first. Diagrams
  are Mermaid embedded inline in the `.md` files (no build step).
- **Docs and code stay consistent.** A change to one is incomplete without the other.
- **Docs are self-contained; never reference this file.** Cross-link other docs by filename
  and state rationale inline; never write "see CLAUDE.md" or cite decision numbers in `docs/`.
- **Docs present the current design, not its history.** Each doc reads as a clean
  description of the system as it is now — no "previously X", "removed", or "old approach".
  Rewrite affected parts on revision; git holds the history. Stating *why* the chosen
  approach beats real alternatives a reader would consider is fine, as current rationale.
- **Every feature ships with tests.** No new behavior without coverage.
- **Shell commands use relative paths**, not absolute — run from the working directory and
  reference files relatively.
- **The user handles commits.** Commit/push only when explicitly asked; don't flag or nag
  about uncommitted state.
- Optional local diagram preview: `mmdc -i docs/architecture/<file>.md -o /tmp/out.md`
  (needs headless Chrome; not needed for GitHub rendering).
