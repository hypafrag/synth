# UI module API

How a module is presented in the patch editor, and how an external module crate can optionally
provide its own UI. Builds on the module contract (`10-module-contract.md`) and the rendering
stack (`12-ui-rendering.md`).

## Modules come from external crates

Modules are registered statically and compiled into the binary (`10-module-contract.md`), but
they need not all live in `synth-core`. A module can ship in an **external crate** that is added
to a build and self-registers into the `module::Registry` — the Caddy model: external repos
selected at build time, compiled in, no FFI and no runtime loading. This keeps the engine's
data-oriented layout and build-time registry intact while letting the module set grow without
touching `synth-core`.

The UI never hard-codes knowledge of a module type. It enumerates whatever is registered and
draws each module from its `ModuleDesc` (`10-module-contract.md`). So a newly added module —
core or external — is fully usable in the editor with **zero UI code**.

## The generic node is the primary UI

From a module's `ModuleDesc` the UI renders a **generic node** with no module-specific code:

- title from `name`,
- the module's 32×32 monochrome **icon** (`10-module-contract.md`) in the corner — rasterized
  from its `[u32; 32]` bitmap into a nearest-sampled atlas, so it stays crisp at any zoom,
- input ports down one side, output ports down the other (all one channel type, so one port
  color; `04-signal-and-ports.md`),
- inline editors for the module's `params`, derived from `ParamKind` (a number field for `Float`,
  an int field, a bool toggle, a dropdown for `Choice`; device/file pickers planned). Each editor
  is laid out on a per-node egui layer carrying the canvas world transform, so it scales and pans
  with its node; edits write straight into the node's params.

This is enough for **almost every module**. Per the ports-over-params guidance in
`10-module-contract.md`, a module exposes anything modulatable as a wired `Sample` **input**,
not an internal knob — so configuration lives in the *graph*, and most nodes have few or no
params to edit. The generic node (a quad + title + typed ports, `12-ui-rendering.md`) is both
the common case and the GPU-instancing-friendly case.

## Opt-in custom UI

A module may **opt in** to a richer in-node UI (an XY pad, a response curve, a scope view). This
is the exception, not the norm, and it is purely additive: a module with no custom UI gets the
generic node; one with custom UI replaces only its node body's content.

Custom UI is provided **within the same single module crate**, gated behind a Cargo feature so
it is compiled only where a UI exists:

```toml
# in an external module crate
[features]
ui = ["dep:synth-ui-api", "dep:egui"]   # off by default
```

- The module implements a UI trait from a small **`synth-ui-api`** crate (so it can provide UI
  without depending on the whole `synth-ui` binary) and registers it into the UI's module-UI
  registry.
- The drawing surface is an **egui `Ui` clipped to the node's body rect** — see *Why egui as the
  surface*. The host positions it in world space and applies LOD (`12-ui-rendering.md`).
- The provider receives a context with: read/write access to the node's param values, an
  observation **tap** handle for live signal views (`07-signal-observation.md`), and the node's
  zoom/hit-test state.

```rust
// synth-ui-api (tiny, UI-toolkit-facing): a module crate implements this behind its `ui` feature.
pub trait ModuleUi {
    fn ui(&mut self, ui: &mut egui::Ui, ctx: &mut ModuleUiCtx);
}
// No provider registered for a type_id  =>  the generic node is used.
```

### Headless safety

The behavior half of a module (its `process`, descriptor, state — `10-module-contract.md`) never
depends on any UI crate. The `ui` feature is what pulls `egui`/`wgpu` in, and it is enabled
**only** by `synth-ui`. A headless build (`synth-cli`, or any push to a display-less host,
`01-system-overview.md`) compiles the module without `ui`, so no rendering dependency is built
and the patch-runs-headless invariant holds.

> **Gotcha — Cargo feature unification.** If a single workspace build compiles `synth-cli` and
> `synth-ui` together, feature unification can enable a module's `ui` feature in the cli's
> dependency graph too. This is dev-build bloat only — a **shipped** headless binary compiles
> `synth-cli` standalone and stays clean. Do not rely on a shared workspace build to keep the
> headless graph UI-free.

### Why egui as the surface

Because modules are compiled statically into one binary with a locked toolchain, handing
plugins an `egui::Ui` is an ordinary Cargo dependency, not an ABI/sandbox boundary — the FFI
hazards of a dynamically loaded plugin do not apply. egui gives module authors a rich, familiar
widget toolkit instead of a bespoke draw vocabulary, and custom widgets render only for the
bounded set of readable, opted-in nodes, so they never touch the high-cardinality path
(`12-ui-rendering.md`).

The accepted trade is lock-in: making `egui` the public custom-UI surface ties module UIs to
egui, so swapping the chrome toolkit later would break them. Static compilation makes that
coupling cheap, so it is the v1 choice.

## Composite UI: prefab faces

A prefab (`15-ui-subgraph-collapse.md`) can present a **composite face** instead of the generic
node: the author selects internal member modules whose UI surfaces on the prefab. Because every
module UI — opt-in custom (above) or the generic param editor — renders into an `egui::Ui`, a
prefab face is simply a **container that lays out the chosen members' UIs** in sub-regions. No
new surface and no new toolkit: it reuses the same per-node egui integration, culling, and LOD
(`12-ui-rendering.md`).

Each member sub-UI binds to that prefab instance's **flattened internal node** — its params,
state, and observation tap (`07-signal-observation.md`) address the specific instance's member,
exactly as params and taps already address flattened nodes (`11-pipeline-model.md`). So two
instances of the same prefab show the same face with independent values. This is why
`ModuleUiCtx` must be able to target a specific `(instance, internal node)`, not just a
top-level node.

Which members are exposed and how the face is arranged is **authoring state** stored with the
prefab definition (like `layout`, `11-pipeline-model.md`) and dropped on a headless push; the
behavior half never depends on it. When nothing is exposed, the prefab falls back to the generic
node — the generic node is the floor, the composite face the option above it.

## Responsibility split

| Actor | Role |
|-------|------|
| **Module crate (behavior)** | registers `ModuleType` + descriptor into `module::Registry`; no UI dependency |
| **Module crate (`ui` feature)** | optionally registers a `ModuleUi` provider into the UI registry |
| **synth-ui** | enables the `ui` feature; draws generic nodes from descriptors; hosts custom providers; owns camera, culling, LOD, layout |
| **synth-core / synth-cli** | never compile the `ui` feature; run the patch headless-identically |

## Open questions

- **Custom-UI scope for v1** — whether to ship the `ModuleUi` hook now or reserve it and ship
  only generic nodes first.
- **`synth-ui-api` surface** — exactly what `ModuleUiCtx` exposes beyond params + tap +
  zoom/hit-test (e.g. drag sources for wiring, theming).
- **Param editor richness** — how far the generic editor goes (units like dB/Hz, log/lin
  scaling) before a module is expected to opt into custom UI.
