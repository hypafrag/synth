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
Built so far: patch YAML model + parsing (incl. `dB` levels); the **single-buffer processing
plan** (`plan.rs`: flat `Plan` + voiced `VoicedPlan`, contiguous byte buffer, `u32` offsets,
function-table dispatch, skip/terminator walk, SIMD-aligned buffers; voiced records are **grouped
by module** — all of a module's voices laid contiguously, `lfo_v0…lfo_vN  tone_v0…tone_vN`, so
disabling a voice writes one skip per module; a per-module read-only **params block** lives in a
params section, separate from per-voice `State`, reached via a per-record `params_off`); the
**behavior/state module model** (`module.rs`: `ModuleType` { assoc POD `State`, assoc POD
`Params` (config, `()` if none), `describe`, `init_state`, `init_params`,
`process(&mut State, &Params, &ModuleCtx)` } erased into a `ProcessFn` + init via `ModuleEntry`;
a module's param descriptor **and** its YAML-dict→struct conversion are **synthesized** by
`#[derive(SynthModuleParams)]` (proc-macro in `synth-core/synth-macros`, the workspace's first
proc-macro crate; `synth-core` adds `extern crate self as synth_core;` so the derive's
`::synth_core::…` paths resolve when used in-crate; generic `FromParamValue` per field type; the
struct's `#[param(label/default/min/max)]` field attrs are the single source of truth, so a
default has one home — no hand-written `init_params`/`ParamDesc` in module code; `type Params =
()` has a blanket impl); new `module::Registry`); the **plan-based engine** (`plan_engine.rs`: mono + poly backends, patch→
plan compiler with two-traversal voice isolation, `SlotManager`, active-slot sum, free-on-
`Tail::Done`); **polyphony** via voice sources (`PolyphonicModule`/`SourceType`/`SourceCtx`,
no stealing, fixed `max_voices`=16); modules `const_generator`, `sine_generator`, `range`,
`mul`, `mix`, `adsr_envelope`, `audio_output` (sink, summed by engine, not a record);
**variadic inputs** (`ModuleDesc.inputs` is `Inputs::Fixed | Variadic`; a variadic port — `mul`,
`mix` — is wired by name any number of times, each wire materializes one input in `resolve()`,
order-independent by contract, count read via `ModuleCtx::num_inputs()`); `midi_keyboard`
source (`midir`+`rtrb`, block-granular events); cpal real-time output; offline WAV render; CLI
`run`/`render`/`graph`. The old `Box<dyn Module>` engine + registry + `modules/` are **deleted**
(`processing.rs` now holds only `Tail`).

Not built yet: voice-slot **growth** off-RT when `max_voices` is exceeded (currently extra notes
are dropped); **sample-accurate** MIDI event placement (events apply at block start);
**live** value-param updates without a topology rebuild (the per-module **Params** block is built
— `process` reads it, `init_params` seeds it from the patch — but editing a value still triggers
a full `PlanEngine::build`; the agreed next step is a lock-free **whole-block publish** of a fresh
`Params` from the UI thread, *not* a `set_param` method/per-field setter; see `docs/10`); **audio/MIDI device selection** (deferred —
engine always opens the host **default** output device; the agreed param shape is a stored
*index* + an engine `enumerate` API, open to plugin-defined enumerables, `docs/10`); per-port
`default` for unconnected inputs (they read a shared zero buffer); compile-gated profiling timers;
multiple voice sources / nested voices per patch; prefab flattening; most modules; HID;
networking; UI.

When writing or changing code and you find the documentation **conflicts with the existing
implementation**, do not silently pick a side. Stop and discuss with me how to resolve it —
together we decide whether the code or the doc is wrong, then update that one to match.

## Where the design lives

All design lives in `docs/architecture/` (Markdown with inline Mermaid; GitHub renders it):

- `01-system-overview.md` — building blocks composed across networked hosts + devices
- `02-repo-structure.md` — multi-repo layout, submodules, crate wiring, onboarding
- `03-library-components.md` — internal components of synth-core
- `04-signal-and-ports.md` — the unified channel type, ports, connection rules
- `05-processing-model.md` — block-based processing; the process contract
- `06-processing-plan.md` — single-buffer runtime layout (states + buffers + schedule)
- `07-signal-observation.md` — UI signal taps (debug), not graph modules
- `08-execution-and-events.md` — one clock (output-driven tick), async input draining
- `09-polyphony.md` — implicit per-voice replication (topological)
- `10-module-contract.md` — module behavior/state split, ports vs params, dynamic ports, lifecycle, external module crates
- `11-pipeline-model.md` — patch data model, prefabs, YAML serialization
- `12-ui-rendering.md` — UI rendering stack (wgpu + custom instanced canvas + egui), infinite canvas, culling/LOD, text, egui integration
- `13-ui-module-api.md` — module presentation: generic descriptor-driven node, opt-in egui custom UI, external-crate packaging + headless safety
- `14-ui-autolayout.md` — readable auto-arrangement of patches with no/partial layout: layered (signal-flow) layout, feedback handling, pinned nodes
- `15-ui-subgraph-collapse.md` — **deferred** advanced feature: collapse a selected subgraph into a prefab shown as one module (boundary wires → exposed ports); design constraints to keep compatible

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
- **Rendering recorded keyboard play to WAV.** `midi_keyboard` sources live hardware, so
  `render` of `samples/midi_poly.yml` is **silent** (no input events offline). Decide the
  capture/playback path: a MIDI-file/clip source (e.g. `midly`) that plays events against
  `ctx.time`, and/or a "record live MIDI then render" flow. Ties into sample-accurate placement.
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
- **UI dimensions are authored in millimeters**, never raw pixels — every `synth-ui` element
  size, padding, and position. The canvas world unit is the millimeter and zoom is a unitless
  magnification; mm → px via the display scale (`physical_px = mm × scale_factor × 96/25.4`).
  See `docs/architecture/12-ui-rendering.md` ("Units: millimeters").
- **Shell commands use relative paths**, not absolute — run from the working directory and
  reference files relatively.
- **The user handles commits.** Commit/push only when explicitly asked; don't flag or nag
  about uncommitted state. When asked to **"commit and push"**: just `git add -A` in every
  affected repo (submodules first, then the dev repo to bump pointers), commit with a message
  derived from the conversation, and push. Do not waste tokens reading diffs/changesets,
  selectively staging, or making judgment calls about what to include — if selectivity is
  needed, the user will do it.
- Optional local diagram preview: `mmdc -i docs/architecture/<file>.md -o /tmp/out.md`
  (needs headless Chrome; not needed for GitHub rendering).
