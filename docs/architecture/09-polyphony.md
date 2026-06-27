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
- **Voices are summed once, at the output.** There is no in-graph collapse: everything
  downstream of a source is per-voice all the way to the sink, and the engine sums the active
  voices when it writes the device buffer (`06-processing-plan.md`) — or routes them per-voice
  to the audio API where that is wanted. (A future explicit *voice-sum* module could collapse
  mid-graph for shared post-mix effects.)
- **Each voice has independent state** (its own phase, envelope, filter memory). That is why
  two notes held at once sit at different points in their waveforms/envelopes.
- **Voices are dynamic and unbounded.** One is created per active note and released when its
  tail finishes; there is no fixed voice count to configure and no hard cap (bounded only by
  available CPU).

The patch stays a flat, ordinary graph. The engine infers the per-voice region from
connectivity — nothing in the file marks it. At build time it does two traversals: **upstream**
from the audio output's inputs (the live subgraph that contributes to output), and
**downstream** from each source's outputs (the per-voice region). Live ∩ downstream-of-a-source
= per-voice; live but not downstream of any source = shared (run once, broadcast into voices).

```mermaid
flowchart LR
  midi["MidiKeyboard<br/>(polyphonic source)"]
  subgraph voice["per-voice region — inferred, run once per active note"]
    osc["SineGenerator"]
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

Wire `MidiKeyboard.pitch → SineGenerator.frequency`, `MidiKeyboard.gate → VCA.gain`,
`SineGenerator → VCA → AudioOutput`. Holding three keys runs the `SineGenerator`+`VCA` path
three times (one voice per note, each with its own phase), and the audio output sums them. A
single held key runs it once — monophony is just the one-voice case, with no special handling.

## Voice lifecycle

A voice is **alive while it is held, or while any module in it still reports an active tail**:

- A **note-on** creates a voice (held); no slot assignment, no stealing by design.
- A **note-off** marks the voice released (its `gate` goes low) but does **not** free it.
- Each tick every module reports whether it is **still producing a tail**
  (`10-module-contract.md`). Most modules report *done*; tail modules — envelopes, delays,
  reverbs — report *active* while they still have residual to emit.
- The engine **frees the voice once it is released and no module reports an active tail**.

This needs no silence guessing: the tail authority states exactly when it is finished, which
is precise for an envelope and robust for a decaying reverb. Under extreme load the engine may
shed voices to protect the audio thread, but that is a runtime safeguard, not a configured
limit.

### Worked example: ADSR envelope

An `ADSREnvelope` takes a `gate` `Sample` (plus `attack_duration`, `attack_level`,
`decay_duration`, `sustain_level`, `release_duration` as `Sample` inputs) and outputs an
envelope `Sample`, used to modulate amplitude through a multiply (a VCA):

- A **rising** `gate` edge starts attack, decay, then holds sustain; the envelope reports its
  tail **active**.
- A **falling** `gate` edge (note-off) starts the release ramp from the current level to 0
  over `release_duration`; the envelope still reports **active**, so the engine keeps
  processing the whole voice and the release residual flows through the VCA to the mix.
- When the release reaches 0 the envelope reports **done**; with the voice released and no
  other tail active, the engine frees it.

The downstream VCA and audio output never decide to "keep pulling" — the engine keeps the
voice scheduled while it is alive, so the residual is produced naturally.

```mermaid
sequenceDiagram
    participant Drv as Audio driver
    participant Eng as Engine (voice manager)
    participant Kbd as MidiKeyboard
    participant Env as ADSREnvelope
    participant Out as AudioOutput

    Kbd->>Eng: note-on, create voice (held)
    loop ticks while held
        Drv->>Eng: fill buffer
        Eng->>Env: process (gate high)
        Env-->>Eng: out = attack/decay/sustain, tail active
        Eng->>Out: process (voice summed in)
    end

    Kbd->>Eng: note-off, mark voice released (gate low)
    Note over Env: falling gate begins the release ramp
    loop ticks during release
        Drv->>Eng: fill buffer
        Eng->>Env: process (gate low)
        Env-->>Eng: out = release ramp, tail active
        Eng->>Out: process (residual still summed in)
    end

    Drv->>Eng: fill buffer
    Eng->>Env: process
    Env-->>Eng: out = 0, tail done
    Note over Eng: released and no tail active, free voice
    Eng->>Out: process (voice no longer contributes)
```

## Consistency with the rest of the design

Modules remain polyphony-unaware (`10-module-contract.md`) — a generator is always one
voice and never knows it is replicated. Signals remain mono (`04-signal-and-ports.md`); a
"polyphonic signal" is simply the engine running mono signals once per voice, not a new signal
kind or a channel count.

At runtime the plan replicates a voice's records once per voice, grouped by module
(`06-processing-plan.md`): spawning clears that voice's skip field in each module block and
initializes its state, freeing sets those skip fields, and the engine sums the active voices at
the output.
