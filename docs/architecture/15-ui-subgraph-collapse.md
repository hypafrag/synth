# UI subgraph collapse

An advanced authoring capability: **collapse a selected subgraph into a prefab** that the canvas
then shows as a **single module**, and expand it again to edit. It is the visual counterpart to
the prefab model (`11-pipeline-model.md`) — the UX for *creating* and *navigating* prefabs.

This feature is intentionally **deferred** — not on the near-term build path. It is documented
now because the model already supports it and several earlier choices should stay compatible
with it (see *What to keep compatible*). Nothing here requires engine changes: the engine keeps
flattening prefab instances at load (`11-pipeline-model.md`), so collapse is purely an
authoring/UI layer over the existing runtime.

## What it is

```mermaid
flowchart LR
  pitch(["external node"]) -->|boundary in| osc
  subgraph sel["selected subgraph → prefab definition"]
    osc["osc"] --> vca["vca"]
  end
  vca -->|boundary out| out(["external node"])
```

Select a cluster of nodes and **collapse** it. The selection is replaced on the canvas by one
**prefab instance** node; the cluster's internals move into a prefab definition. **Boundary
wires** — those crossing the selection edge — become the prefab's **exposed ports**, so the
collapsed node wires into the surrounding patch exactly where the cluster did. Expanding lets
you edit the internals again.

## Collapse operation

Collapsing reuses the same **induced-subgraph** analysis as copy/paste and subgraph autolayout,
plus boundary handling:

1. **Definition from internals.** The selected nodes and the wires *among* them
   (`11-pipeline-model.md`, *Subgraph copy/paste*) become a new prefab's `nodes`/`wires`, with
   ids local to the prefab.
2. **Boundary wires → exposed ports.** A wire from an unselected node into a selected node's
   input makes that internal input an **exposed input**; a wire from a selected node's output to
   an unselected node makes that internal output an **exposed output**. Each boundary-crossing
   internal port yields one `exposed` entry (`11-pipeline-model.md`).
3. **Replace + re-wire.** The selection is swapped for a single prefab-instance node, and the
   boundary wires are reconnected to the matching exposed ports of the instance. Internal-only
   wires now live inside the prefab; the surrounding patch is otherwise untouched.
4. **Capture internal layout.** The selected nodes' relative positions are written as the
   prefab's own internal `layout` (`11-pipeline-model.md`), so expanding shows the arrangement
   the author built — no re-layout needed.
5. **Optionally, expose member UIs.** The author may mark internal members whose UI surfaces on
   the prefab's face (see *Collapsed view*); this can also be done later. With none marked, the
   instance is the generic node.

## Collapsed view: generic by default, a composed face when wanted

By default a prefab instance is a node whose ports are its exposed names
(`11-pipeline-model.md`), so it renders as the ordinary **generic node** (`12-ui-rendering.md`,
`13-ui-module-api.md`): title = prefab name, ports = exposed ports — which falls out of the
existing renderer for free.

But a prefab is **not limited** to the generic node. The author can select internal members
whose **UI is surfaced on the prefab's face**, and the collapsed module then shows a composite
assembled from those members' UIs — their opt-in custom UI and/or their param editors
(`13-ui-module-api.md`) — arranged on the prefab body. This builds a curated *front panel* for
the macro **without hand-writing any UI**: the face is composed from its members.

Exposing UI is parallel to exposing ports — exposed ports define the prefab's wiring interface,
exposed member UIs define its control face. The generic node is the **fallback, not the
ceiling**. The composition mechanics (each member sub-UI binds to that instance's flattened
internal node) live in `13-ui-module-api.md`.

## Expand and edit

- **Navigate into the definition.** Open the prefab's internals as a sub-canvas to edit them.
  Because a prefab is a *shared* definition, edits apply to **every** instance — this is reuse,
  the point of prefabs.
- **Uncollapse one instance.** Flatten a single instance back into loose nodes in the parent
  patch (the inverse of collapse, namespacing ids as needed). This is a per-instance edit, not a
  definition edit, for when a cluster should stop being a reusable unit.
- **Inline expansion** (showing internals nested inside the collapsed frame on the canvas) is a
  possible richer view, but a later refinement, not core to the feature.

Prefabs may nest (a prefab instantiates other prefabs), bounded by the existing acyclic rule —
no prefab contains itself directly or transitively (`11-pipeline-model.md`).

## What to keep compatible

The reason to record this now: a few in-flight choices should not foreclose it.

- **Subgraph extraction is a shared primitive.** Copy/paste (`11-pipeline-model.md`), subgraph
  autolayout (`14-ui-autolayout.md`), and collapse all need "the selected nodes, their internal
  wires, and their boundary-crossing wires." Build that extraction once so collapse can reuse
  it — boundary wires are the only addition collapse needs beyond what copy already computes.
- **Generic node already renders exposed ports.** Keep node rendering driven purely by the
  descriptor/exposed-port set (`13-ui-module-api.md`) so a collapsed prefab needs no special
  case.
- **Member UIs compose into a prefab face.** Keep the per-node egui surface and `ModuleUiCtx`
  (`13-ui-module-api.md`) able to bind to a *specific instance's flattened internal node*, so a
  prefab can assemble a face from member UIs with no bespoke rendering path.
- **Autolayout spans both views.** A prefab instance is one node to the parent's layout
  (`14-ui-autolayout.md`), and the prefab's internals carry their own layout — so autolayout
  applies at either level unchanged.
- **Id namespacing.** Collapse moves nodes under a prefab (ids become prefab-local) and
  uncollapse lifts them back out; both depend on the eventual node-id scheme
  (`11-pipeline-model.md`, *Open sub-points*).

## Open questions

- **One-off group vs. shared prefab.** Collapsing always creates a *shared* definition; users
  sometimes want a purely visual one-off group with no reuse. Whether to offer both, and how they
  differ in the model, is unresolved.
- **Exposed-port naming and merging.** Default names for exposed ports, and whether multiple
  boundary wires to the same internal port (or the same external source feeding several internal
  inputs) merge into one exposed port or stay distinct.
- **Navigation model.** Edit-in-place sub-canvas vs. a separate prefab editor view, and how
  instance vs. definition edits are signposted to avoid surprise.
- **Face composition.** Which members can contribute (custom UI, param editors, or both), and
  how the face is arranged — auto-stacked vs. freeform placement of the chosen member UIs.
