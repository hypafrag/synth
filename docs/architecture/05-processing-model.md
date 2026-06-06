# Processing model (deferred)

We are **not** committing to a sample-by-sample vs block-based engine yet. This note
records why the decision can wait and what it will affect, so the rest of the
architecture can proceed.

## Why it can be deferred

The pipeline model, signal-kind taxonomy, port typing, registry, serialization, and
networking are all independent of how many samples the engine computes per step. The only
contract that depends on the choice is `Module::process`. By keeping that trait minimal
and behind the **Engine** boundary, everything else is free to stabilize first.

## What it will affect (when decided)

- The exact `Module::process` signature and the buffer types for each signal kind.
- How feedback wires get their unit delay (one sample vs one block of latency).
- Whether modulation needs smoothing across a block (only relevant if block-based; all
  `Sample` signals run at the engine sample rate, so there is no separate control rate).
- Real-time-safety strategy on the audio thread (allocation/locking rules).

## Candidate shapes

### A. Block-based
```text
fn process(&mut self, ctx: &ProcessCtx, inputs: &Ports, outputs: &mut Ports)
// each Sample buffer holds `ctx.frames` samples (e.g. 64–128)
// Events are a timestamped slice covering the block
// Feedback wire latency = 1 block
```
Pros: throughput, cache-friendly.
Cons: coarser feedback latency; inner per-sample loops needed for tight feedback.

### B. Sample-by-sample
```text
fn process(&mut self, ctx: &ProcessCtx, inputs: &Frame, outputs: &mut Frame)
// one sample per kind per call; Events delivered at their exact sample
// Feedback wire latency = 1 sample
```
Pros: simplest mental model, tightest feedback, classic modular feel.
Cons: per-call overhead, harder to hit real-time budgets at scale.

### C. Unified (block contract, N can be 1)
Write modules against a block contract where the frame count is a runtime parameter; the
engine may choose N=1 to behave sample-accurate. Lets us delay the *performance* tradeoff
while standardizing the *interface*.

## Decision criteria (to revisit)

- Feedback fidelity required by target effects (delay/FM feedback).
- Real-time CPU budget and target graph sizes.
- Implementation complexity of the scheduler.

We will pick one (likely A or C) once the module trait and a first oscillator/filter are
prototyped against a throwaway harness.
