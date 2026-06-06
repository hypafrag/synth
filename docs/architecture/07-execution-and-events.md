# Execution & events

How the graph is driven, and how asynchronous input (MIDI/HID) enters a graph whose clock
comes from audio.

## One clock

A running graph is advanced by a single driver: the **output sink's demand for buffers**.
With a live audio device that is the device callback; for offline rendering it is the
renderer loop. Either way, one demand for a buffer of N frames = one engine **tick**.

```mermaid
flowchart LR
  subgraph io["Input device thread (async)"]
    dev["MIDI / HID device"]
    q["lock-free<br/>timestamped queue"]
    dev -->|push| q
  end

  subgraph audio["Driver: one tick per output buffer"]
    cb["Output demand<br/>(N frames)"]
    eval["Evaluate graph<br/>in dependency order"]
    out["Output buffer"]
    cb --> eval --> out
  end

  q -.->|"drain events within this block"| eval
```

## Per-tick evaluation

Within a tick the Engine evaluates nodes in **dependency order**, each node computed **once**
and its output cached for this tick. Consequences:

- **Fan-out is cheap.** A producer feeding many inputs is computed once; consumers read the
  cached output.
- **Feedback edges** read the *previous* tick's value via a unit delay, so a cyclic graph is
  still computable in one pass (see `04-signal-and-ports.md`).

The audio-output node is simply where the schedule ends; it is not a special "puller".

## Asynchronous input

Input devices do **not** drive the graph — they cannot push through it on their own
timeline. Instead:

1. The device's OS thread delivers messages asynchronously. The input module (e.g.
   `MidiInput`) pushes each one into a **lock-free, timestamped queue** (the same
   real-time-safe handoff used by observation taps, see `06-signal-observation.md`).
2. During each tick, when the schedule reaches the input module, it **drains the events
   whose timestamps fall within this block** and presents them as its `Event` output, each
   tagged with a **sample offset** inside the block.
3. Consumers act on each event at its offset.

So input is *captured continuously* but *consumed at tick boundaries*. A note arriving
mid-block takes effect partway through the block — sample-accurate, not snapped to the block
edge. The only cost is up to one block of input latency (≈1–3 ms at 64–128 frames).

The exact in-memory event representation and the `process` signature depend on the deferred
processing model (see `05-processing-model.md`); the driver model and per-block draining
above hold regardless of that choice.
