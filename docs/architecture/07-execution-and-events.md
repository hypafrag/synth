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
- **Feedback wires** read the *previous* tick's value via a unit delay, so a cyclic graph is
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

## Producing one buffer

### Constant pure tone

`ConstGenerator → SineOscillator.frequency`, `SineOscillator → AudioOutput`. The engine
evaluates each node once in dependency order and caches its output for the tick.

```mermaid
sequenceDiagram
    participant Drv as Audio driver
    participant Eng as Engine
    participant Const as ConstGenerator
    participant Osc as SineOscillator
    participant Out as AudioOutput

    Drv->>Eng: fill buffer (N frames) — one tick
    Note over Eng: evaluate nodes in dependency order,<br/>each once, output cached
    Eng->>Const: process(io)
    Const-->>Eng: out = 440, N frames
    Eng->>Osc: process(io)
    Note right of Osc: reads cached Const out as frequency,<br/>advances phase across N frames
    Osc-->>Eng: out = sine, N frames
    Eng->>Out: process(io)
    Note right of Out: copies Osc out into ch0 and ch1 (fan-out)
    Out-->>Eng: device buffer filled
    Eng-->>Drv: buffer ready
```

### Keyboard input (polyphonic)

`MidiKeyboard.pitch/gate → voice region (SineOscillator → VCA) → AudioOutput`. MIDI arrives
asynchronously; the keyboard drains it per block, and the engine runs the voice region once
per active note (`08-polyphony.md`), summing at the output.

```mermaid
sequenceDiagram
    participant Midi as MIDI thread
    participant Q as Event queue (lock-free)
    participant Drv as Audio driver
    participant Eng as Engine
    participant Kbd as MidiKeyboard
    participant Voice as voice region (Sine to VCA)
    participant Out as AudioOutput

    Note over Midi,Q: asynchronous — any time before the tick
    Midi->>Q: note-on(60), note-on(64)

    Drv->>Eng: fill buffer (N frames) — one tick
    Eng->>Kbd: process(io)
    Kbd->>Q: drain events within this block
    Q-->>Kbd: note-on(60)@offset, note-on(64)@offset
    Note over Kbd: one voice per held note,<br/>emit per-voice pitch and gate
    Kbd-->>Eng: active voices = [v60, v64]

    loop each active voice
        Eng->>Voice: process(io) with this voice's pitch and gate
        Note right of Voice: own phase and envelope per voice
        Voice-->>Eng: voice out, N frames
    end

    Eng->>Out: process(io)
    Note right of Out: sum all voice outputs into ch0 and ch1
    Out-->>Eng: device buffer filled
    Eng-->>Drv: buffer ready
```

