# UI autolayout

A patch may carry editor positions for its nodes, but the `layout` block is optional and may be
incomplete (`11-pipeline-model.md`). When `synth-ui` opens a patch whose nodes lack positions,
it computes a readable arrangement automatically. This is a **UI-only** concern: autolayout
reads the patch graph and writes the `layout` block; it never changes the model (nodes, wires,
params), and headless instances never run it.

## When it runs

Every mode is the **same operation** over a partition of the nodes into **pinned** (fixed
coordinates, never moved) and **free** (placed by the layout). Only free nodes ever receive new
positions; *Partial layout* below describes how pinned nodes constrain the result. The modes
differ only in how the partition is drawn:

- **Full** — no `layout` at all: every node is free.
- **Partial (open)** — a `layout` with positions for *some* nodes: positioned nodes are pinned,
  the rest are free. A hand-arranged patch that gained new nodes keeps its arrangement, and only
  the additions are placed.
- **Manual (whole graph)** — an "auto-arrange" command makes every node free and re-lays out.
- **Manual (selection)** — with a selection active (`12-ui-rendering.md`), the **selected** nodes
  are free and everything else is pinned, re-tidying one cluster without disturbing the rest.

Computed positions populate the in-memory `layout`; saving persists them (`11-pipeline-model.md`),
so the next open is stable.

## Approach: layered (signal-flow) layout

A patch is a directed graph that flows source → sink, so it has a natural left→right axis.
Autolayout assigns nodes to **columns (layers)** along that axis and orders them within each
column for readability — the classic layered graph-drawing pipeline. A naive "one column per
layer" placement is only the skeleton; the phases that make it *readable* are crossing
minimization and coordinate assignment, so the full pipeline is used.

```mermaid
flowchart LR
  a["1 · reverse feedback edges<br/>→ DAG"]
  b["2 · layer assignment<br/>columns + dummy waypoints"]
  c["3 · crossing minimization<br/>order within columns"]
  d["4 · coordinate assignment<br/>align · straighten · space"]
  e["5 · pack components"]
  a --> b --> c --> d --> e
```

1. **Reverse feedback edges → DAG.** Synth graphs allow cycles (feedback; `04-signal-and-ports.md`,
   `05-processing-model.md`). The engine already classifies which wire on a cycle is the
   feedback edge (the one it unit-delays); autolayout reuses that exact set as the edges to
   reverse, so the layout's notion of "backward" matches the engine's rather than an arbitrary
   cycle break. (If that classification is not available to `synth-ui`, a deterministic DFS
   back-edge pass is the fallback.) Reversed edges are drawn as back-edges curving leftward,
   which also visually marks feedback.
2. **Layer assignment.** Rank nodes into columns by longest path, with **sinks (`audio_output`)
   anchored on the right** and generators/sources on the left — output-on-the-right reads
   naturally for a synth patch. Edges that span multiple columns get **dummy waypoint nodes** so
   long wires route *through* the intervening columns instead of cutting across them.
3. **Crossing minimization.** Order nodes within each column to minimize wire crossings — a few
   up/down barycenter/median sweeps. This is most of what separates a readable layout from
   spaghetti.
4. **Coordinate assignment.** Assign vertical positions that align nodes across columns,
   straighten edges, space uniformly, and avoid overlaps; dummy nodes yield smooth wire paths.
5. **Pack components.** A patch can be several disconnected subgraphs; lay each out and stack
   them without overlap.

### Partial layout: pinned and free nodes

Partial and selection layout reuse this exact pipeline. Pinned nodes participate as fixed
constraints — they anchor the free nodes — but never receive new coordinates:

- **Columns.** A pinned node's column is read from its fixed *x*, snapped to the column grid
  (whose spacing is calibrated from the pinned nodes, with a default gap where none calibrate
  it). Free nodes take longest-path columns, nudged so edges to and from pinned neighbors flow
  the right way. If a manual position contradicts the graph's flow, **the pin wins** and the free
  neighbor is placed as close as the constraint allows.
- **Order.** Pinned nodes are fixed-order vertices within their column (their order is locked by
  their *y*); free nodes are ordered around them by the usual barycenter sweeps.
- **Coordinates.** Pinned nodes keep their exact (x, y); free nodes align to the calibrated
  column x's and slot into the vertical gaps of each column without overlapping pinned nodes.
- **Anchoring.** Free nodes are positioned relative to their pinned wired neighbors. A free
  cluster with *no* pinned neighbor (e.g. a fully-selected island) has nothing to anchor to, so
  it is laid out on its own and dropped at its former centroid.

Pinned nodes are preserved bit-for-bit and free placement stays deterministic. Constrained
layered layout is harder than the unconstrained case, so this is best-effort: when a manual
placement fights the natural flow, the placement is honored and the free nodes give way.

### Why layered, not force-directed

Force-directed (spring) layout is the obvious alternative but is the wrong fit here: it is
non-deterministic, tends toward undirected blobs, and ignores the source→sink flow axis that a
signal patch clearly has. Layered layout wins precisely because the graph *has* a direction.
Autolayout must also be **deterministic** — the same patch produces the same arrangement on
every open — which force-directed is not.

## Synth-specific handling

- **Prefab instances and voice sources are single nodes.** A prefab instance is one node until
  the engine flattens it (`11-pipeline-model.md`), and per-voice replication is a runtime
  construct absent from the patch (`09-polyphony.md`). Layout runs on the authored graph as-is.
- **Fan-out is normal.** A `Sample` output may feed many inputs (`04-signal-and-ports.md`); the
  dummy-waypoint step routes the resulting long edges cleanly.
- **Pinned nodes constrain, not break, the layout.** Partial and selection layout never move
  pinned nodes; they only anchor the free ones (see *Partial layout: pinned and free nodes*).

## Open questions

- **Conflict handling.** How hard free nodes should fight to stay near pinned neighbors when a
  manual pin contradicts the graph flow, before it is better to just re-run full layout.
- **Column calibration.** Exactly how to derive column x's from sparse pins (nearest pin,
  interpolation, or a fixed gap anchored at the leftmost pin).
- **Spacing/sizing constants** — column gap, row gap, and how node size (which varies with port
  count) feeds coordinate assignment.
- **Build vs. crate** — the pipeline is implemented directly (no Graphviz/`dot` C dependency)
  for control over the synth-specific steps (feedback-edge reuse, pinning); revisit only if a
  Rust layered-layout crate proves clearly better.
