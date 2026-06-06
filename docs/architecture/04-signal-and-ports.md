# Signal & Ports model

The typed-port model: signal kinds, ports, and the rules for connecting them.

## Signal kinds

A connection carries one **signal kind**. Ports declare their kind; an edge is legal only
between an output and an input of the *same* kind. There is no implicit coercion —
conversions are ordinary modules (e.g. an `Event → Control` envelope follower).

| Kind | Meaning | Shape (conceptual) |
|------|---------|--------------------|
| `Audio` | Audio-rate signal, the main sound path. | Continuous float stream. |
| `Control` | Modulation / CV. Gates and triggers are conventions on top of this. | Continuous float stream (possibly lower rate). |
| `Event` | Discrete, timestamped messages: MIDI, HID input. | Variable-rate queue of timestamped messages. |

> The concrete in-memory representation of each kind depends on the deferred processing
> model (see `05-processing-model.md`). The *kind taxonomy* above is stable regardless of
> that choice.
>
> Signal inspection (scopes/meters/spectra) is a UI-only concern that observes ports
> out-of-band, deliberately outside the graph and the signal-kind model. See
> `06-signal-observation.md`.

## Ports

A port has: a stable **name**, a **direction** (input | output), a **kind**, and optional
metadata (display label, default value, range — for params exposed as control inputs).

A module declares its ports as part of its type metadata so the UI and the registry can
introspect a module without instantiating it.

## Connection rules

1. **Kind match.** Output kind must equal input kind.
2. **One edge per input port.** An input port accepts at most one incoming edge.
3. **Fan-out is free.** An output port may feed many input ports.
4. **Fan-in is explicit.** To combine multiple sources, route them into a `Mixer` (audio),
   a summing/`Combine` module (control), or a `Merge` module (events). This keeps
   semantics unambiguous — there is no hidden summing.
5. **Cycles are allowed.** The Engine inserts a unit delay on a feedback edge so a cyclic
   graph is still computable (mechanism is part of the deferred Engine design; see
   `05-processing-model.md`).

## Open sub-questions

- Do `Control` ports carry a sample rate, or are they resampled at the Engine boundary?
  (Tied to the processing model; see `05-processing-model.md`.)
- Multi-channel audio (stereo, N-channel): one `Audio` port carrying N channels, or N
  mono ports? Leaning toward a channel count on the `Audio` kind. **Unresolved.**
