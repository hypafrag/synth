# Polyphony (voices)

How several notes sound at once, built from monophonic primitives.

## One oscillator is one voice

A `SineGenerator` produces one tone; it has one phase. Polyphony is not a property of an
oscillator — it is **running a voice path N times and summing**, plus deciding which held
note maps to which copy. Three parts:

1. **Voice allocation** — turn the note on/off `Event` stream into K voice slots. Each voice
   yields a **pitch** and a **gate** (1 while held, 0 once released) as `Sample` signals.
2. **The voice path** — per voice, a subgraph built from primitives (e.g.
   `SineGenerator(frequency = pitch) × gate`) producing a mono `Sample`.
3. **Sum** the K voice outputs into one mono `Sample`.

## Poly group

A **Poly group** is a container in the graph. You author *one* voice subgraph inside it; the
Engine runs **K instances** of that subgraph, feeds each its own per-voice pitch/gate from
the allocator, and sums their outputs to the group's mono output. Monophonic is just K = 1.

```mermaid
flowchart LR
  notes["Note events (Event)"]
  alloc["Voice allocator"]
  subgraph poly["Poly group — K voice instances"]
    v1["voice 1 subgraph"]
    v2["voice 2 subgraph"]
    vk["voice K subgraph"]
  end
  sum["Sum"]
  out["mono Sample out"]

  notes --> alloc
  alloc -->|"per-voice pitch + gate"| poly
  v1 --> sum
  v2 --> sum
  vk --> sum
  sum --> out
```

Each instance keeps its **own state** — independent phase, envelope, filter memory. That is
exactly why two keys held at once sit at different points in their waveforms/envelopes.

Primitives stay monophonic and signals stay scalar (consistent with `04-signal-and-ports.md`):
the "do it N times" lives only in the Poly group, and oscillators never know polyphony exists.
The modular payoff is that any per-voice timbre (sine → filter → envelope → …) is built from
primitives, rather than needing a bespoke polyphonic module.

## Voice lifecycle

- **Note-on** assigns the note to a free voice and raises its gate at the event's sample
  offset (see `07-execution-and-events.md`).
- **Note-off** lowers the gate. The voice is **not** freed immediately — it stays active
  until its release tail finishes (a gated raw sine ends at once; a voice with an envelope
  rings out), then returns to the free pool.
- **Voice stealing**: when a note-on arrives with no free voice, the allocator reclaims one
  (e.g. the oldest) and reassigns it.

## Example: MIDI keyboard → polyphonic pure tones

```
MidiInput (Event) -> Poly group { voice: SineGenerator(frequency = pitch) * gate } -> AudioOutput
```

Holding three keys assigns three voices, each a sine at its note's pitch gated while held;
the group sums them to mono and the audio output plays the result.
