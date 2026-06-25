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

A tick walks the precompiled **processing plan** — a single buffer of module records in
**dependency order** (`06-processing-plan.md`). There is no per-tick scheduling: the order is
baked in, each module runs **once**, and its output buffers live in the plan. Consequences:

- **Fan-out is cheap.** A producer is computed once into its output buffer; consumers reference
  it by offset.
- **Feedback wires** read the *previous* tick's value via a unit delay, so a cyclic graph is
  still computable in one pass (see `04-signal-and-ports.md`).

The audio-output record is simply where the walk ends (it writes the device buffer); it is not
a special "puller".

## Asynchronous input

Input devices do **not** drive the graph — they cannot push through it on their own
timeline. Instead:

1. The device's OS thread delivers messages asynchronously. The input module (e.g.
   `MidiKeyboard`) pushes each one into a **lock-free, timestamped queue** (the same
   real-time-safe handoff used by observation taps, see `07-signal-observation.md`).
2. During each tick, when the schedule reaches the input module, it **drains the messages whose
   timestamps fall within this block** and converts them into its **sample-stream outputs** (e.g.
   note-on drives `pitch` and raises `gate`), writing each transition at the sample offset inside
   the block where it occurred. There are no event ports — discrete input becomes the one unified
   channel type at the source (`04-signal-and-ports.md`).
3. Downstream modules read those sample streams as usual.

So input is *captured continuously* but *consumed at tick boundaries*. A note arriving mid-block
takes effect partway through the block — sample-accurate, not snapped to the block edge — when the
source writes the transition at its true offset. The only cost is up to one block of input latency
(≈1–3 ms at 64–128 frames).

## Producing one buffer

### Constant pure tone

`ConstGenerator → SineGenerator.frequency`, `SineGenerator → AudioOutput`. The walk processes
each record once in plan (dependency) order; each module writes its own output buffer in the
plan and returns `Tail` (`06-processing-plan.md`).

```mermaid
sequenceDiagram
    participant Drv as Audio driver
    participant Eng as Engine (plan walk)
    participant Const as ConstGenerator
    participant Osc as SineGenerator
    participant Out as AudioOutput

    Drv->>Eng: fill buffer (N frames) — one tick
    Note over Eng: walk the processing plan,<br/>records in dependency order
    Eng->>Const: process(state, ctx)
    Note right of Const: writes its output buffer = 440
    Const-->>Eng: Tail = Done
    Eng->>Osc: process(state, ctx)
    Note right of Osc: reads Const's buffer as frequency,<br/>writes sine into its output buffer
    Osc-->>Eng: Tail = Done
    Eng->>Out: process(state, ctx)
    Note right of Out: copies/interleaves Osc's buffer into the device buffer
    Out-->>Eng: Tail = Done
    Eng-->>Drv: buffer ready
```

### Keyboard input (polyphonic)

`MidiKeyboard.pitch/gate → voice slot (SineGenerator → VCA) → AudioOutput`. MIDI arrives
asynchronously; the keyboard drains it per block, its note events enable/release **voice slots**
in the plan, and the walk processes whatever slots are active; the engine sums them at the
output (`06-processing-plan.md`, `09-polyphony.md`).

```mermaid
sequenceDiagram
    participant Midi as MIDI thread
    participant Q as Input queue (lock-free)
    participant Drv as Audio driver
    participant Eng as Engine (plan walk)
    participant Kbd as MidiKeyboard
    participant Out as AudioOutput

    Note over Midi,Q: asynchronous — any time before the tick
    Midi->>Q: note-on(60), note-on(64)

    Drv->>Eng: fill buffer (N frames) — one tick
    Eng->>Kbd: process(state, ctx)
    Kbd->>Q: drain events within this block
    Q-->>Kbd: note-on(60)@offset, note-on(64)@offset
    Note over Kbd: note-on enables a voice slot (init state),<br/>note-off releases one — slots in the plan, not a per-tick list
    loop each active voice slot, in plan order
        Note over Eng: process the slot's records (osc, vca, …),<br/>each with its own state
    end
    Eng->>Out: process(state, ctx)
    Note right of Out: sum the active voice slots,<br/>interleave into the device buffer
    Out-->>Eng: Tail = Done
    Eng-->>Drv: buffer ready
```

