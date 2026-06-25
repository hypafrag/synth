# UI rendering

How `synth-ui` draws the patch editor. The central element is an **infinite canvas** of
module nodes and the wires between them; everything else (menus, inspector, dialogs) is chrome
around it. This document fixes the rendering stack and the techniques that keep it fast; the
module-facing presentation API — the generic node and opt-in custom UI — is in
`13-ui-module-api.md`.

## Requirements

| # | Requirement | What it forces |
|---|-------------|----------------|
| R1 | Unbounded 2D plane for placing modules; **bounded** zoom range | World-space coordinates in **mm** + a camera transform; pan is unlimited, zoom is clamped to a min/max |
| R2 | Low-latency updates, ≥30 fps, **uncapped** | Drive at display refresh (60/120 ProMotion); continuous-redraw capable |
| R3 | Adding/moving elements must not degrade perf | Per-frame cost is **O(visible)**, not O(total); incremental edits are cheap |
| R4 | Offscreen nodes ≈ zero cost | Viewport culling is mandatory |
| R5 | Thousands of nodes, excellent perf, baseline **lowest-tier Apple M1** | GPU instancing/batching + zoom level-of-detail; no per-frame CPU re-tessellation of the whole graph |
| R6 | RTS-style node selection | **Shift**+left-drag marquee frame, and Shift+click to add/remove; plain left-drag pans. Canvas-drawn overlay + per-node selection state + rect-intersection hit-test (reuses culling) |
| R7 | Copy/paste of a selected subgraph | Serialize the selection to valid patch YAML (`11-pipeline-model.md`): paste as text anywhere, or paste back to canvas as a duplicate with fresh ids |

The decisive constraints are R3–R5: cost must scale with *visible* content, and the worst case
is "zoomed out, thousands of tiny nodes on screen at once."

## The stack

```mermaid
flowchart TB
  win["winit window + input"]
  subgraph frame["one frame, one wgpu surface + encoder"]
    canvas["Canvas pass — custom instanced renderer<br/>nodes · ports · wires · glyph text"]
    egui["egui pass — egui-wgpu<br/>chrome + opt-in per-node widgets"]
  end
  wgpu["wgpu (Metal on Apple Silicon)"]

  win --> canvas
  win --> egui
  canvas --> wgpu
  egui --> wgpu
  canvas -. drawn first .-> egui
```

- **GPU API — `wgpu`.** Cross-platform (Metal on Apple Silicon, Vulkan/DX12 elsewhere),
  WebGPU-aligned, and gives the instancing/culling control R3–R5 need. Raw Metal is
  Apple-only; OpenGL is deprecated on macOS; raw Vulkan has no native Metal path. `wgpu` is the
  only foundation that is both portable and low-level enough here.
- **Canvas — a custom instanced renderer.** The high-cardinality content (nodes, ports, wires)
  is drawn by our own retained, GPU-instanced pass with a camera transform, viewport culling,
  and zoom level-of-detail. This is what delivers O(visible) cost and thousands-of-nodes
  headroom. The common node is an instanced quad + a label + port markers, which batches into a
  handful of draw calls (see *The generic node*).
- **Chrome — `egui` via `egui-wgpu`.** Menus, inspector, dialogs, and the rare opt-in per-node
  widget. egui is immediate-mode and excellent for low-cardinality panels; it is **not** used
  for the bulk graph, so its weak spot (re-tessellating many widgets each frame) is never hit.
  See *egui integration*.

Two alternatives were weighed and set aside. **Vello** (a GPU-compute vector renderer on
`wgpu`) would cut custom shader work, but it gives less direct control over the LOD/culling
strategy R3–R5 hinge on, and text — the hardest part of a custom 2D renderer — is already a
solved dependency (see *Text rendering*), so "text is hard" is not a reason to prefer it.
**egui-only** (immediate-mode for the canvas too) is simplest but re-tessellates on the CPU
each frame; the zoomed-out-thousands case is exactly its failure mode, so it is unsuitable for
the canvas while remaining the right tool for chrome.

## Units: millimeters

**Every UI dimension is authored in millimeters, never raw pixels** — node sizes, padding, port
markers, wire thickness, and chrome (toolbar, buttons). This keeps the interface a consistent
physical size across displays and DPIs, and means changing one constant resizes an element
predictably everywhere, because layout, rendering, and hit-testing all read the same millimeter
values.

Millimeters convert to physical pixels via the display scale:

```text
physical_px = mm × scale_factor × (96 / 25.4)
```

the conventional 96-px-per-inch reference (the same approximation CSS's `px` uses). It is
best-effort — exact when the OS's logical pixels track real size, which the major platforms aim
for.

The **canvas world unit is the millimeter**: node positions and sizes are in mm, and **zoom is a
unitless magnification** layered on top, so at zoom 1.0 the patch renders at physical size.
Chrome is drawn at the same mm scale but zoom-independent (it does not pan or magnify with the
canvas). A single `node_size()` derives a node's mm box from its descriptor and is the one source
of size shared by rendering, hit-testing, and autolayout (`14-ui-autolayout.md`).

## Infinite canvas and the camera

Nodes live in **world space**, an unbounded 2D plane — modules can be placed anywhere. A
node's world position is its editor layout `[x, y]` (relative to canvas center; see
`11-pipeline-model.md`), which the UI owns and the headless push drops. A single **camera**
(pan offset + zoom) maps world → screen each frame; pan and zoom only change the camera, never
the scene, so they are O(1) and never touch node data.

**Pan is unlimited; zoom is clamped** to a fixed `[min, max]` range. The plane being infinite
is about *placement*, not magnification: there is no reason to zoom out past "the whole patch
is a speck" or in past "one node fills the view," so the camera clamps zoom to sane bounds.
This also bounds the glyph atlas (see *Text rendering*).

> **Gotcha — f32 precision far from the origin.** "Unlimited" 2D space with `f32` world
> coordinates loses precision when the camera is panned far away, causing vertex jitter.
> Render **camera-relative**: subtract the camera origin on the CPU so geometry handed to the
> GPU stays near zero, regardless of absolute world position.

## Culling and level of detail

Two mechanisms keep cost on visible content:

- **Viewport culling (R4).** Each frame, intersect node world-rects against the camera's
  visible rect; skip everything outside. Offscreen nodes cost a rejected bounds test and
  nothing more. With many nodes this is itself accelerated by a spatial index over node rects
  rather than a linear scan.
- **Zoom level-of-detail (R5).** Apparent node size falls with zoom-out. Below a readable
  threshold, a node renders as a **plain instanced quad** — no title text, no per-port markers,
  no custom widget. Text and ports re-appear only when a node is large enough to read. This is
  what makes "thousands on screen" cheap: the expensive per-node detail exists only for the
  bounded set of readable nodes the viewport can fit.

## The generic node, instanced

The overwhelmingly common node — per the ports-over-params guidance in `10-module-contract.md`,
modules expose their inputs as wired **ports**, not internal knobs — is a quad with a title and
typed input/output port markers, derived entirely from the module's `ModuleDesc`
(`10-module-contract.md`). This maps directly onto GPU instancing:

- One instanced draw for all node bodies (rounded-rect quads): per-instance position, size,
  color, selection state.
- One instanced draw for all port markers: per-instance position (all ports share the one
  channel type, so one color; `04-signal-and-ports.md`).
- One instanced draw for all glyphs (see *Text rendering*).

So thousands of generic nodes collapse to a few draw calls, and adding/moving a node updates a
slice of an instance buffer — no re-tessellation, satisfying R3.

## Wires

Wires are quadratic/cubic Bézier curves between an output and an input port. They render as
GPU-generated triangle strips (or instanced segments) with anti-aliasing in the fragment
shader, in a single wire color (one channel type). Like nodes they are camera-relative and culled
by bounding box, and they drop to straight or simplified segments under zoom-out LOD.

## Canvas interaction: selection

Selecting nodes works RTS-style, two complementary mechanisms:

- **Marquee (rubber-band) select.** **Shift**+left-dragging from empty canvas sweeps out a
  selection frame; every node whose world-rect intersects the frame is added to the selection.
  The frame is a canvas-drawn overlay (a translucent quad + outline), and the hit-test reuses
  the same world-rect intersection as viewport culling. A **plain** left-drag pans the canvas,
  so the marquee takes the Shift modifier to stay out of the way of panning.
- **Shift+click additive.** Shift+click toggles a node in or out of the current selection; a
  plain click selects just that node, and a click on empty canvas clears the selection.

Selected nodes render through the per-instance **selection-state** attribute the node-body draw
already carries (see *The generic node*), so highlighting costs nothing extra. A selection is
the unit that on-demand operations act on — subgraph autolayout (`14-ui-autolayout.md`) and
copy/paste, where the selection serializes to a valid patch document (`11-pipeline-model.md`).

## Canvas interaction: hover

The cursor highlights whatever it is over and the status bar describes it. Hit-testing prefers the
most specific target: a **port** first (input or output), then a **wire**, then the **node** body.
Ports and node headers hit-test against their world-rects; a wire hit-tests against a band around
its drawn segment that is **3 mm wide on screen, constant at any zoom** (the world-space tolerance
is the fixed screen width divided by the zoom), so hovering a thin wire never requires a
pixel-perfect aim.

> **Gotcha — half-pixel raster alignment.** The GPU rasterizes geometry by sampling at pixel
> **centers**, so a thin feature (most visibly a 1 px wire line) lands about half a pixel down-right
> of its mathematical position — enough that a wire would hover-activate slightly off where it's
> drawn. The fix lives on the **input side**: `screen_to_world` subtracts half a physical pixel from
> the incoming screen point before converting it, so hit-testing lands where geometry is actually
> drawn. The **renderer is left as a pure projection** (no shader fudge), which is the safer place to
> keep this — only the cursor→world mapping is nudged.

The
highlight is rendered cheaply in the canvas pass — the hovered port draws enlarged, the hovered wire
in a brighter color, the hovered node's header tinted — and the status bar shows the item's details
(`node id (type)`, `input/output node.port (kind)`, or `wire from → to (kind)`).

## Text rendering

Glyphs are **not** rasterized by hand. The baseline is **`glyphon`** (`cosmic-text` shaping +
font fallback + an atlas allocator + a `wgpu` renderer): glyphs are cached in a GPU texture
atlas and drawn as instanced quads in a pass that slots in alongside the node/wire passes under
the same camera.

Zoom is handled by two rules that bound the atlas:

- **LOD culls most text.** Labels render only for readable (zoomed-in) nodes, so the number of
  glyphs on screen is bounded by readable nodes, never by total nodes.
- **Quantized size ladder.** Rendered font size snaps to a discrete ladder rather than caching
  a unique atlas entry for every fractional zoom; the per-quad scale absorbs the sub-step
  difference. Because zoom is clamped to a fixed range (see *Infinite canvas and the camera*),
  the ladder has a **finite, small** number of rungs — the atlas size is bounded outright, not
  merely churn-limited.

> **Gotcha — retina.** Rasterize glyphs at *physical* pixels (logical × DPI scale × zoom), or
> text is blurry on 2× displays. Feed `glyphon` physical sizes.

If continuous-zoom crispness ever proves insufficient (shimmer/blur during pinch-zoom), the
label path can upgrade to **MSDF** text: each glyph is rasterized once into a signed-distance
atlas and the fragment shader reconstructs sharp edges at any scale — constant memory, crisp at
every zoom. The trade is losing `cosmic-text`'s shaping/fallback, acceptable for Latin
identifier labels. With zoom clamped to a small fixed range, the bounded size ladder already
keeps `glyphon` cheap, so MSDF is a low-priority optimization, not the default.

## egui integration

egui records **its own draw calls**, but in the **same frame, surface, and command encoder** as
the canvas — one `queue.submit`, no second window and no render-to-texture. The frame is two
sequential passes into the same surface view:

```text
encoder = device.create_command_encoder()
  pass 1 — canvas:  clear → scissor to the central rect → instanced node quads + port markers + wires + glyph text
  pass 2 — egui:    load (no clear) → chrome panels + opt-in per-node widgets, blended on top
queue.submit([encoder.finish()])
```

The canvas keeps its own pass and pipelines (and any MSAA/depth it wants); egui composites after
it. egui's paint-callback model (canvas drawn *inside* egui's pass) is deliberately **not** used
— our renderer wants full control of its own pass.

## Chrome layout and docking

The chrome is a **menu bar**, a **toolbar**, a **status bar**, and **dockable panels** tiled around a
fixed central canvas with `egui_tiles`. The bars are fixed edge panels (top, top, bottom). State
that used to live in the window title (audio state, hovered item) is shown in the status bar (see
*Canvas interaction: hover*).

The **canvas is a tab-less, non-draggable central tile.** Panels and the canvas live in one
`egui_tiles` tree (a single tree is what makes native drag-to-dock work — dragging a panel shows
drop zones on the canvas's edges and re-docks it there). The canvas avoids being "a dockable window"
through three properties of `egui_tiles` rather than by leaving the tree:

- It is a plain child of a linear split, **not** inside a `Tabs` container, so it has **no tab bar**
  (tab bars exist only for tabbed tiles).
- Its pane renders nothing and returns `UiResponse::None`, so it is **never draggable** by its body;
  `egui_tiles` also forbids dragging the root.
- A per-frame guard restores the default layout if a panel is ever dropped dead-center onto the
  canvas (which would otherwise tab-stack it and give it a tab bar).

`egui_tiles` is chosen over `egui_dock` precisely for this: `egui_dock` gives every leaf a draggable
tab bar that accepts drops, with no way to exempt one — so a fixed canvas would have to sit outside
the dock, which breaks native cross-side drag-docking. `egui_tiles` is pure tiling (no floating
windows), so panels always stay docked. Dockable panels — the first is the **modules palette** —
live in draggable tab tiles; drag one to the canvas's left/right/bottom edge to dock it there. The
canvas resizes to whatever space the panels leave.

Because the canvas is not the whole window, two things are rect-relative:

- **Scissor (pass 1).** The canvas pass is clipped to the central rect (physical px), so node
  geometry never bleeds under a docked panel. An empty rect skips the canvas geometry entirely.
- **Camera.** Screen↔world mapping is relative to the central rect, not the window: the camera's
  `pan` world point sits at the rect's center, and the camera uniform carries the rect's origin and
  size so the vertex shader places world geometry inside it (then normalizes to NDC over the full
  surface). Pointer interaction is read from an egui `Response` over the canvas tile (so it respects
  which surface the pointer is over), and the world position uses the same rect.

**Adding modules — drag from the palette.** Each palette row is an egui drag source carrying its
module type id. On the frame the pointer is released over the central rect, the host maps the drop
point through the camera to a world position and adds a node there (`11-pipeline-model.md`); a drop
over a panel is discarded. Adding a module of a new type rebuilds the bounded module-icon atlas.

The key property for R5: **egui's cost scales with what egui draws**, which is chrome (constant,
a few primitives) plus per-node widgets that exist only for nodes that are both opted-in to
custom UI *and* zoomed-in enough to be readable (bounded by LOD, typically a handful). The
thousands of generic nodes are 100% canvas-instanced and emit **zero egui draw calls**, so egui
can never be the high-cardinality bottleneck.

> **Gotcha — per-node widgets live in world space.** egui works in screen points, but a
> per-node widget must pan/zoom with its node. Each frame the host projects the node's world
> rect → screen rect via the camera and places that node's egui area there, clipped. Cheap,
> because it is only the few readable nodes and egui is immediate-mode (positions are recomputed
> each frame).
>
> **Gotcha — egui does not scale a `Ui` smoothly by an arbitrary zoom factor.** v1 rule:
> per-node widgets appear only within a near-readable zoom band and render at screen scale (they
> do not shrink/grow continuously with zoom). Smooth-scaling widgets, if ever wanted, use the
> texture-bake path below.

## Optional: caching egui regions to textures

Not built in v1, but the architecture above keeps it available as a performance escape hatch,
so egui can never silently dominate a frame.

egui can render to an offscreen texture instead of the surface. A static region (chrome panel, a
non-animated per-node widget) can be rendered **once** to a texture and then composited as a
plain quad on idle frames — skipping egui's tessellation and draws while the canvas keeps
animating (live scopes, dragging, pan) at full rate.

- egui already supplies most of this at the window level via reactive repaint
  (`has_requested_repaint` / `repaint_after` covers hover, focus, caret blink, animations); the
  texture cache is the finer-grained version for "canvas animates, chrome is static."
- **The crux is dirty detection.** Invalidate the cache on: egui's repaint request; a
  pointer/key event in the region; external state the panel reflects (a param moved by
  automation, new tap data, `07-signal-observation.md`); resize / DPI / theme change. A cheap,
  robust "go live" trigger is a coarse rect hit-test — pointer inside the region → render live
  this frame. Stale UI is the only failure mode, and it comes solely from missing an
  invalidation trigger.
- **Bonus.** Baking a widget to a texture is also the clean way to make per-node widgets scale
  smoothly with zoom — the canvas draws the baked texture as a scaled quad at any zoom.
  Animated content (scopes, meters) is dirty every frame, so it just renders live; caching only
  applies to static widgets.

## Open questions

- **Spatial index** for culling thousands of node rects (grid vs. loose quadtree) — choose when
  the node counts that stress a linear scan are measured.
- **Trackpad gestures** on macOS (pinch-zoom, momentum pan) vs. scroll/modifier conventions.
- **Zoom limits** — the concrete `[min, max]` zoom values (and whether they adapt to patch
  extent, e.g. a "zoom to fit" that respects the clamp).
- **MSDF cutover** — whether to ship `glyphon` only, or build the MSDF path at all. Bounded
  zoom weakens the case for it; leaning `glyphon`-only.
