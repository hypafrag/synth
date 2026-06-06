# Polyphony (voices)

Polyphony is **implicit and topological**. There is no group node, no nesting, and no voice
count in the patch — you wire ordinary modules, and the engine runs the region driven by a
polyphonic source once per active voice.

## How it works

- **Polyphonic sources** emit several concurrent voices. A `MidiKeyboard` holding a chord of
  three notes produces three concurrent `(pitch, gate)` voices on its outputs.
- **Polyphony propagates along wires.** A module is **per-voice** if any of its inputs carry a
  polyphonic signal (directly or transitively from a poly source); a module whose inputs are
  all monophonic is **shared** and runs once. A mono signal feeding a per-voice module is
  **broadcast** to every voice.
- **Polyphony collapses at a sum.** A `Mixer` (or the audio output) takes a polyphonic input
  and produces a single mixed mono output — that is where voices recombine.
- **Each voice has independent state** (its own phase, envelope, filter memory). That is why
  two notes held at once sit at different points in their waveforms/envelopes.
- **Voices are dynamic and unbounded.** One is created per active note and released when its
  tail finishes; there is no fixed voice count to configure and no hard cap (bounded only by
  available CPU).

The patch stays a flat, ordinary graph. The engine infers the per-voice region from
connectivity — nothing in the file marks it.

```mermaid
flowchart LR
  midi["MidiKeyboard<br/>(polyphonic source)"]
  subgraph voice["per-voice region — inferred, run once per active note"]
    osc["SineOscillator"]
    vca["VCA"]
  end
  out["AudioOutput<br/>(sums voices)"]

  midi -->|pitch| osc
  midi -->|gate| vca
  osc --> vca
  vca --> out
```

The dashed region is **not** authored or stored — it is the engine's view of which nodes are
reachable from a poly source before voices are summed.

## Example: MIDI keyboard → tones

Wire `MidiKeyboard.pitch → SineOscillator.frequency`, `MidiKeyboard.gate → VCA.gain`,
`SineOscillator → VCA → AudioOutput`. Holding three keys runs the `SineOscillator`+`VCA` path
three times (one voice per note, each with its own phase), and the audio output sums them. A
single held key runs it once — monophony is just the one-voice case, with no special handling.

## Voice lifecycle

- A note-on **creates** a voice (no slot assignment, no stealing by design).
- A note-off releases it; the voice keeps running until its output tail is silent (a gated raw
  sine ends at once; a voice with an envelope rings out), then the engine reclaims it.
- Under extreme load the engine may shed voices to protect the audio thread, but that is a
  runtime safeguard, not a configured limit.

## Consistency with the rest of the design

Modules remain polyphony-unaware (`09-module-contract.md`) — an oscillator is always one
voice and never knows it is replicated. Signals remain mono (`04-signal-and-ports.md`); a
"polyphonic signal" is simply the engine running mono signals once per voice, not a new signal
kind or a channel count.
