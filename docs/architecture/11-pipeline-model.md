# Pipeline model

The **patch**: the user-authored graph of modules and connections. It is pure, serializable
data, independent of the engine, and the same artifact is what gets pushed to another host
over the LAN (`01-system-overview.md`).

## The model

A patch is a graph of **nodes** and **wires**, plus optional reusable **prefabs**:

- **Node** — one module instance: a stable `id`, the module `type`, and its **param values**.
  The `type` names either a built-in module (`10-module-contract.md`) or a **prefab** (see
  *Prefabs*). Constants are never stored on inputs; to feed a constant into a `Sample` input,
  wire a `ConstGenerator`. Editor layout is kept out of the node (see *Visual layout*).
- **Wire** — connects one output port to one input port: `(node, out-port) → (node, in-port)`.
  Ports are referenced by name; the port set of a node is `describe(params)`
  (`10-module-contract.md`). Each input port takes at most one wire (`04-signal-and-ports.md`).
- **Prefab** — a named, reusable subgraph instantiable like a module (see *Prefabs*).

Stored: prefabs, nodes, wires, params, and (optionally) editor layout. Not stored: engine-internal
state (compiled schedules, buffers) and runtime-only UI state such as observation taps
(`07-signal-observation.md`).

## Serialization: YAML

The model derives serde `Serialize`/`Deserialize`; the on-disk format and the network payload
are both **YAML** — human-readable, diffable, and comment-friendly. A monophonic constant
tone to stereo out:

```yaml
version: 1
nodes:
  - id: freq
    type: const_generator
    params: { value: 440.0 }     # constants live as a ConstGenerator's param
  - id: amp
    type: const_generator
    params: { value: 0.5 }
  - id: osc1
    type: sine_generator
  - id: out1
    type: audio_output
    params: { device: default, channels: 2 }
wires:
  - { from: [freq, out], to: [osc1, frequency] }
  - { from: [amp,  out], to: [osc1, amplitude] }
  - { from: [osc1, out], to: [out1, ch0] }
  - { from: [osc1, out], to: [out1, ch1] }   # fan-out: one mono output to both channels
layout:                          # optional; node id -> [x, y] from canvas center; omit for headless
  freq: [-160, -40]
  amp:  [-160, 40]
  osc1: [0, 0]
  out1: [160, 0]
```

### Levels in decibels

A numeric param may be written in **decibels** with a `dB` suffix (case-insensitive), e.g.
`value: -6dB`. It is read as a linear gain via `10^(dB/20)` — `0dB` = 1.0, `-6dB` ≈ 0.501,
`+6dB` ≈ 1.995. The `dB` text is preserved in the file; the conversion happens when a module
reads the value. Use it for levels/gains (amplitudes), not for quantities like frequency.

```yaml
  - id: amp
    type: const_generator
    params: { value: -6dB }   # ≈ 0.501 linear
```

## Visual layout

Editor layout is kept **separate from the model**: an optional top-level `layout` object maps
each node `id` to its position `[x, y]` in **millimeters** relative to the canvas center (the UI
authors all dimensions in mm; see `12-ui-rendering.md`). Keeping it out of the
nodes means a headless push simply **drops the whole `layout` block**, leaving node objects as
pure model data. It is authored state (saved with the editor), not runtime state; a patch with
no `layout` is fully valid.

## Subgraph copy/paste

A selected subgraph in the editor (`12-ui-rendering.md`) serializes to the **same patch YAML**
as a whole patch — so a copy is itself a valid, self-contained patch document, and the clipboard
payload is exactly that text. A copy contains:

- the selected **nodes** (their `type` and param values),
- the **wires among them** — the induced subgraph; wires to unselected nodes are dropped,
- those nodes' **layout** entries, to preserve relative arrangement,
- any **prefab definitions** the selected nodes instantiate, so every `type` reference still
  resolves and the copy stays valid standalone.

It can be pasted two ways:

- **As text** — the YAML drops into any editor or file; it is human-readable and diffable like
  any patch (see *Serialization*).
- **To canvas** — parsed and inserted as a duplicate: nodes receive **fresh ids** (rewriting the
  internal wire references), positions are offset so the copy does not overlap the original, and
  the inserted nodes become the new selection. Fresh ids avoid collisions with existing nodes
  (see *Node id scheme* under *Open sub-points*).

## Prefabs (reusable subgraphs)

A **prefab** is a user-defined composite module: a named subgraph you instantiate like any
built-in. Prefabs are defined at the patch root under `prefabs` and used by `type` in `nodes`.

A prefab has:

- `name` — the type name used to instantiate it.
- `nodes` / `wires` — its internal graph; ids are local to the prefab.
- `exposed` — the ports it presents outward, each `{ name, reference: [node, port] }`. The
  `reference` points at an internal node's port: referencing an internal **input** makes a
  prefab **input**, referencing an internal **output** makes a prefab **output**.
- *(optional)* a **UI face** — which internal members surface their UI on the collapsed module
  and how those are arranged (`13-ui-module-api.md`, `15-ui-subgraph-collapse.md`). Authoring
  state, persisted like `layout` and dropped on a headless push; it never affects wiring or the
  engine.

Instantiating a prefab (`type: <name>`) yields a node whose ports are the exposed names. The
engine **flattens** each instance into its internal nodes/wires at load (namespacing internal
ids per instance), so the executed graph stays flat — prefabs are an authoring/reuse layer,
not a runtime construct, and they compose with topological polyphony (`09-polyphony.md`) for
free. A prefab may instantiate other prefabs, but not itself.

```yaml
version: 1
prefabs:
  - name: voice
    nodes:
      - id: osc
        type: sine_generator
      - id: vca
        type: vca
    wires:
      - { from: [osc, out], to: [vca, in] }
    exposed:
      - { name: pitch, reference: [osc, frequency] }   # internal input  -> prefab input
      - { name: gate,  reference: [vca, gain] }         # internal input  -> prefab input
      - { name: out,   reference: [vca, out] }          # internal output -> prefab output
nodes:
  - id: kbd
    type: midi_keyboard
  - id: v1
    type: voice                    # instance of the prefab above
  - id: out1
    type: audio_output
    params: { device: default, channels: 2 }
wires:
  - { from: [kbd, pitch], to: [v1, pitch] }
  - { from: [kbd, gate],  to: [v1, gate] }
  - { from: [v1, out],    to: [out1, ch0] }
  - { from: [v1, out],    to: [out1, ch1] }
layout:
  kbd:  [-200, 0]
  v1:   [0, 0]
  out1: [200, 0]
```

Wiring the keyboard's polyphonic outputs into `v1` runs the whole `voice` prefab once per held
note (`09-polyphony.md`) — reuse and polyphony compose with no special construct. A prefab may
carry its own `layout` for editing its internals (omitted above).

## Evolution

- A top-level `version` covers format-level changes.
- serde conventions (optional fields, defaults for newly added fields) absorb additive module
  and param changes, so older patches keep loading.

## Validation

A patch is valid when, after resolving `describe(params)` for every node:

- every wire's endpoints reference existing nodes and existing ports,
- a wire connects an output to an input on two different nodes (all ports share the one channel
  type, so there is no kind to match; `04-signal-and-ports.md`),
- no input port has more than one incoming wire,
- each node's `type` resolves to a built-in or a defined prefab, and every prefab's `exposed`
  references resolve to existing internal node ports,
- prefab instantiation is acyclic (no prefab references itself, directly or transitively).

Cycles are allowed (feedback) and are not validation errors (`04-signal-and-ports.md`).

## Open sub-points

- **Node id scheme** — author-stable strings vs generated ids. **Unresolved.**
- **Per-module versioning** — whether modules carry their own version for finer-grained
  migration beyond the top-level format `version`. **Unresolved.**
- **Exposing prefab params** — prefabs expose ports today; exposing internal params is a
  possible extension. **Unresolved.**
- **Shared prefab libraries** — prefabs are defined per-patch now; sharing them across patches
  is a future extension. **Unresolved.**
