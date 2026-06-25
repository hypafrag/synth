# Signal observation (taps)

How the UI inspects live signals for debugging. Signal inspection is a UI-only concern,
deliberately outside the synth graph.

## What it is

While designing or testing a patch you want to see a signal at some point in the graph — a
scope, a level meter, a spectrum. The UI provides this by observing the **live signal at
any module's output port** through a non-invasive tap that the Engine exposes. You probe an
existing port; nothing is added to the graph.

## Why observation is out-of-band, not a module

Three design constraints place observation outside the graph (rather than as a "scope
module" wired into a signal path):

- **Patch portability.** The graph/patch must transfer and run identically on a headless
  host (see `01-system-overview.md`). UI-specific concerns must stay out of the serialized
  patch.
- **Non-invasiveness.** Attaching or removing observation must never change what you hear;
  an extra node in the path could alter buffering, latency, or summing.
- **Layering.** Rendering scopes is inherently UI; `synth-core` and a headless `synth-cli`
  only make samples observable — they never draw them.

## Design

The Engine exposes a tap on any output port with these properties:

1. **Read-only / non-invasive.** Taps observe; they never feed back into processing, change
   the graph topology, or affect the audio result.
2. **Runtime-only.** Taps are UI state, never serialized. The same patch runs identically
   on headless with zero taps.
3. **Any output port is observable.** Since each input port has exactly one incoming wire
   (see `04-signal-and-ports.md`), tapping output ports covers every signal in the graph.
4. **Thread-safe, real-time-safe handoff.** On a real-time engine the tap copies samples
   off the audio thread via a lock-free SPSC ring buffer; the audio thread never blocks,
   allocates, or locks for a tap. A slow UI reader drops/overwrites old samples rather than
   stalling audio. (Exact buffer shape ties into the processing model; see
   `05-processing-model.md`.)
5. **Sample-stream views.** Every port carries the one unified channel type (a float-sample
   stream; `04-signal-and-ports.md`), so the UI offers scope / meter / spectrum visualizations.

### Conceptual shape (illustrative, not final)

```text
// synth-core (Engine): out-of-band, runtime-only
fn add_tap(&mut self, node: NodeId, port: PortId) -> TapHandle;   // returns a reader
fn remove_tap(&mut self, handle: TapHandle);
// TapHandle exposes a lock-free reader the UI polls for recent samples/events.
```

The UI owns all rendering; `synth-core` only makes the samples observable.

## Networking alignment

A tap is "expose this port's recent signal," so the same capability exposed over the LAN
lets the UI observe a **remote headless instance's** signals — remote debugging of a pushed
pipeline, fitting the discovery/push story (see `01-system-overview.md`). Out of scope for
v1; the tap design must not preclude it.

## Open sub-questions

- Tap granularity/cost: always-available vs. explicitly armed per port? Leaning explicit
  (only arm what the UI is currently showing) to bound overhead.
- History depth the Engine retains per tap (single block vs. a rolling window for scopes).
- Whether taps support light pre-reduction on the engine side (e.g. peak/RMS for meters) to
  cut data volume, or always ship raw samples and reduce in the UI. **Unresolved.**
