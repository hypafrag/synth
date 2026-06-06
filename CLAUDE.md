# synth — modular synth platform

> Persistent working memory for the assistant across sessions — **not** project
> documentation. It records key decisions, conventions, and pointers so they survive between
> sessions. Project documentation lives in `docs/`. This file may reference `docs/`; the
> docs must never reference this file. Keep this consistent with the code and the docs;
> update it whenever a design decision is made or changed.

## Vision

A modular synthesizer platform built around **pipelines**: directed graphs of items
(tone generators, filters, audio I/O devices, HID/MIDI devices, …) whose typed inputs and
outputs are wired together. Three deliverables:

1. **Core library** — build, load, save, and run pipelines. Embeddable in UI or headless apps.
2. **CLI app** — exposes library functionality from the terminal; runs on any host
   (including headless servers) and provides a server/daemon mode that listens on the LAN
   and runs pushed pipelines (decision #12).
3. **UI authoring tool** — visual drag-and-drop composition: place items, connect ports.
   Also provides debug **signal observation**: inspect the live signal at any port via the
   engine's out-of-band tap (decision #13). Visualization is UI-only — never a graph module.

Plus **LAN features**: instances are discoverable on the local network and connectable by
`ip:port`. First use case is pushing a pipeline from the UI app to a remote headless
instance; later, streaming live user input to a remote instance.

## Decisions (ADR-lite)

Each entry states a current design decision, its status, and the reasoning. Edit entries in
place to reflect the current design; git history records how they changed. Do not keep
superseded choices or "removed X" notes here.

| # | Decision | Status | Notes |
|---|----------|--------|-------|
| 1 | **Library-first.** Core is a reusable crate; CLI and UI are thin front-ends. | Accepted | Maximizes reuse and testability. |
| 2 | **Pipeline is a general directed graph with feedback.** Multiple input ports per node (fan-in) and cycles (feedback) are both allowed. | Accepted | Needed for mixers, delay/FM feedback. Feedback edges require a unit delay (see Engine, TBD). |
| 3 | **Typed ports.** Signal kinds: `Audio`, `Control`, `Event`. Edges only connect matching kinds; conversions are explicit modules. | Accepted | Type-safe, UI can color-code, no implicit coercion. |
| 4 | **One edge per input port; fan-in via explicit `Mixer`.** A node may have many input ports, but each input port accepts a single edge. | Accepted | Removes "stacked cables sum" ambiguity. |
| 5 | **Processing granularity (block vs sample-by-sample) is deferred.** Isolated behind the `Engine` boundary; only `Module::process` depends on it. | Open | Two candidate trait shapes documented in `docs/architecture/processing-model.md`. |
| 6 | **Serialization format for patches** (serde target: JSON vs RON vs binary). | Open | Same format is reused as the network push payload. |
| 7 | **Audio/MIDI/HID backend crates** (e.g. cpal / midir). | Open | Behind I/O traits so headless + offline render work without hardware. |
| 8 | **LAN discovery + transport mechanism** (mDNS? custom UDP beacon? TCP vs QUIC for push). | Open | Discovery + push first; live-input streaming later. |
| 9 | **Multi-repo with a dev superrepo.** The `synth` repo (the *dev repo*) holds docs + a development workspace; `synth-core`, `synth-cli`, `synth-ui` are separate git repositories included here as git submodules. | Accepted | Independent versioning/release per component. All on `master` with GitHub remotes. |
| 10 | **Crate wiring: git dependency + dev-workspace `[patch]`.** Each crate's committed manifest depends on `synth-core` via a *git* dependency (so a standalone clone builds with zero setup); the dev repo's workspace `[patch]`es that git source to the local submodule path. | Accepted | Clone-and-go onboarding. Rejected committed `path` deps (break standalone clones) and `version`+`path` (needs crates.io publish). See "Repositories" below. |
| 11 | **License: `MIT OR Apache-2.0`** (dual) for all repos. | Accepted | Permissive — allows commercial/proprietary use anywhere. Rust-ecosystem standard; downstream picks either (Apache patent grant or MIT GPLv2-compat). Each repo ships `LICENSE-MIT` + `LICENSE-APACHE`; crates set `license = "MIT OR Apache-2.0"`. |
| 12 | **Two front-ends; `synth-cli` serves headless hosts.** `synth-cli` runs on any host and has a server/daemon mode that listens on the LAN and runs pushed pipelines; `synth-ui` runs on hosts with a display + input. | Accepted | A headless host is just a host running `synth-cli`; no dedicated headless binary to build or maintain. |
| 13 | **Signal observation is an out-of-band engine tap, not a graph module.** Visualization (scopes/meters/spectra) lives only in the UI; it observes any output port via a non-invasive, read-only, real-time-safe tap that is never serialized into the patch. | Accepted | Keeps patches portable to headless (decision #12) and observation non-invasive. See `docs/architecture/06-signal-observation.md`. |

## Repositories

The `synth` repo is the **dev repo**: it holds the docs *and* a Cargo workspace that ties
the three code submodules together for development. Each code component is its own git
repository, included here as a git submodule. All four repos are on branch `master`:

| Repo | Remote | Role |
|------|--------|------|
| synth (dev) | `git@github.com:hypafrag/synth.git` | docs + dev workspace (this repo) |
| synth-core | `git@github.com:hypafrag/synth-core.git` | library — depends on nothing internal |
| synth-cli | `git@github.com:hypafrag/synth-cli.git` | CLI front-end — depends on synth-core |
| synth-ui | `git@github.com:hypafrag/synth-ui.git` | visual authoring tool — depends on synth-core |

```
synth/                       <- dev repo (this one)
  Cargo.toml                 workspace: members = the 3 submodules; [patch] -> local synth-core
  Cargo.lock                 committed: locks the dev environment for reproducible onboarding
  CLAUDE.md
  docs/architecture/         Design notes (.md) with Mermaid diagrams embedded inline
    01-system-overview.md     Building blocks composed across networked hosts + devices
    02-repo-structure.md      Multi-repo layout, submodules, crate wiring, onboarding
    03-library-components.md  Internal components of the core library
    04-signal-and-ports.md    Port/signal-kind model (decision #3, #4)
    05-processing-model.md    The deferred block-vs-sample decision (decision #5)
    06-signal-observation.md  UI signal taps, not graph modules (decision #13)
  synth-core/  (submodule)   placeholder lib crate
  synth-cli/   (submodule)   placeholder bin crate (git dep on synth-core)
  synth-ui/    (submodule)   placeholder bin crate (git dep on synth-core)
```

### Crate wiring (decision #10)

- **Committed in each crate:** `synth-core = { git = "ssh://git@github.com/hypafrag/synth-core.git", branch = "master" }`.
  A standalone clone of `synth-cli`/`synth-ui` builds with no setup (Cargo fetches core from git).
- **Dev override:** the dev-repo `Cargo.toml` has
  `[patch."ssh://git@github.com/hypafrag/synth-core.git"] synth-core = { path = "synth-core" }`.
  Building anywhere inside the dev repo redirects the git dep to the local submodule, so
  edits to `synth-core` are picked up immediately — no push, one `target/`, one lockfile.
  (Verify: `synth-core` has no `source` line in the dev `Cargo.lock`.)
- The `[patch]` key string MUST match the dependency's git URL exactly.

### Getting started (onboarding)

```
git clone --recurse-submodules git@github.com:hypafrag/synth.git
cd synth
cargo build        # builds all three crates against local sources
```
(After a plain clone: `git submodule update --init`.) That's the whole setup.

## Working agreements

- **Architecture before code.** High-level design lives in `docs/architecture/` as Markdown
  with **Mermaid** diagrams embedded inline (GitHub renders them; no build step).
- **Docs and code stay consistent.** A change to one is incomplete without the other.
- **Docs are self-contained; never reference CLAUDE.md.** This file is the assistant's
  private memory, not project documentation. Design docs must stand on their own: cross-link
  *other docs* by filename and state rationale inline. Never write "see CLAUDE.md" or cite
  `decision #N` (those numbers only exist here) in `docs/`.
- **Docs present the current design, not its history.** Every doc must read as a clean
  description of the system as it is now — as if it were designed correctly the first time.
  Do not narrate iterations or corrections, and do not reference prior/removed/rejected
  states ("previously X", "X was removed", "the old approach", "now changed to"). When you
  revise a doc, rewrite the affected parts so only the refined design remains. Git history
  is the record of how the design evolved. Genuine design rationale — *why* the chosen
  approach beats real alternatives a reader would consider — is welcome, but state it as
  current rationale, not as a changelog of our process.
- **Every feature ships with tests.** No new behavior without coverage.
- Optional local preview of a diagram: `mmdc -i docs/architecture/<file>.md -o /tmp/out.md`
  (requires a headless Chrome; not needed for GitHub rendering).

## Glossary

- **Pipeline / Patch** — the user-authored graph of items and connections (serializable data).
- **Item / Module** — a node in the pipeline (oscillator, filter, device, mixer, …).
- **Port** — a typed input or output on a module.
- **Edge / Connection** — a wire from one output port to one input port (same signal kind).
- **Engine** — compiles a pipeline into an executable form and runs it (processing strategy TBD).
- **Registry** — maps module type ids to factories so pipelines can be reconstructed by name.
- **Tap / Probe** — runtime-only, read-only access to a port's live signal for UI debug
  observation; not a graph module and never serialized (decision #13).
