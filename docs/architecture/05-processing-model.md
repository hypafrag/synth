# Processing model

The engine processes audio in **blocks**: one tick computes `frames` samples for every node.
A module's `process` operates on its **externally-owned state** plus a `ProcessCtx`, and loops
sample-by-sample internally where it needs to (e.g. per-sample frequency control, or feedback).

## The contract

```rust
pub struct ProcessCtx<'a> {
    pub frames: usize,           // samples in this block
    pub sample_rate: f32,
    pub time: f64,               // seconds at the block's first sample (voice-local)
    pub inputs: &'a [&'a [f32]],          // by input-port index
    pub outputs: &'a mut [&'a mut [f32]], // by output-port index
}

// Behavior is a free function over the module's state — not a method on a boxed object. The
// engine resolves inputs/outputs and dispatches via a function table (see 06-processing-plan.md).
fn process(state: &mut State, ctx: &mut ProcessCtx) -> Tail;
```

- A `Sample` buffer holds `ctx.frames` values. (Event ports will extend `ProcessCtx`; not
  built yet.)
- `sample_rate` and `time` come from the engine each tick — a module does not store them.
- **State lives outside the module**, in the processing-plan buffer (`06-processing-plan.md`):
  a POD struct, initialized when a voice spawns (off the audio thread). There is no per-node
  boxed object.
- Feedback wires take a one-block unit delay.
- `process` must not allocate or lock.

## Why block-based

- **Throughput & cache locality.** Processing a block amortizes per-call (dynamic-dispatch)
  overhead and keeps inner loops tight and vectorizable — central to the cache-friendly
  engine requirement.
- **Per-sample control is still exact.** A module iterates the block internally, so a
  frequency or amplitude signal controls the output sample-by-sample (e.g. the sine generator
  accumulates phase per sample from that sample's `frequency`, which integrates frequency over
  time so modulation/FM is correct).
- Pure **sample-by-sample dispatch** (one call per sample) is rejected: per-call overhead and
  no room to vectorize. The block contract can use a block size of 1 when sample-accurate
  behavior is required, at the cost of that overhead.

## Open within this model

- Block-size policy: device-driven (cpal's buffer) vs a fixed internal size.
- Event-port representation in `ProcessCtx` (a timestamped slice per block).
