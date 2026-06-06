# Signal & Ports model

The typed-port model: signal kinds, ports, and the rules for connecting them.

## Signal kinds

A connection carries one **signal kind**. Ports declare their kind; a wire is legal only
between an output and an input of the *same* kind. There is no implicit coercion —
conversions are ordinary modules (e.g. an `Event → Sample` gate/envelope generator).

| Kind | Meaning | Shape (conceptual) |
|------|---------|--------------------|
| `Sample` | A continuous stream of float samples. Carries both audio and control/modulation — there is no audio-vs-control distinction. Gates and triggers are conventions on top of it. | Continuous float stream at the engine sample rate. |
| `Event` | Discrete, timestamped messages: MIDI, HID input. | Variable-rate queue of timestamped messages. |

Because audio and control share the `Sample` kind, **any output can drive any input**. A
`SineGenerator`'s `frequency` and `amplitude` inputs are `Sample` inputs: feed them a
`ConstGenerator` for a steady tone, or another `SineGenerator` to modulate them (vibrato,
tremolo). The patch decides a signal's role; the type system never separates "audio" from
"control".

> The concrete in-memory representation of each kind depends on the deferred processing
> model (see `05-processing-model.md`). The *kind taxonomy* above is stable regardless of
> that choice.
>
> Signal inspection (scopes/meters/spectra) is a UI-only concern that observes ports
> out-of-band, deliberately outside the graph and the signal-kind model. See
> `06-signal-observation.md`.

## Ports

A port has: a stable **name**, a **direction** (input | output), a **kind**, and optional
metadata (display label; and, for a `Sample` input, the author-defined value read when it is
unconnected).

A module declares its ports as part of its type metadata so the UI and the registry can
introspect a module without instantiating it.

## Connection rules

1. **Kind match.** Output kind must equal input kind.
2. **One wire per input port.** An input port accepts at most one incoming wire.
3. **Fan-out is free.** An output port may feed many input ports.
4. **Fan-in is explicit.** To combine multiple sources, route `Sample` signals through a
   `Mixer` (sum) and `Event` streams through a `Merge`. This keeps semantics unambiguous —
   there is no hidden summing.
5. **Cycles are allowed.** The Engine inserts a unit delay on a feedback wire so a cyclic
   graph is still computable (mechanism is part of the deferred Engine design; see
   `05-processing-model.md`).

## Channels

A `Sample` port is mono — one channel. Multichannel output is wiring, not a property of the
signal:

- The audio output module exposes **one input slot per channel** (e.g. `left`, `right`).
- To play one signal on several channels, **fan its output out** to multiple slots — fan-out
  is free (rule 3 above), so no part of the graph is duplicated.
- When channels should differ, they are simply distinct wires/paths — that difference is the
  intent, not overhead.
- A genuinely multichannel effect (true-stereo reverb, mid/side) is one module with several
  mono ports (e.g. `in_l`, `in_r`, `out_l`, `out_r`).

This keeps connection legality pure kind-match, and is consistent with `Sample` doubling as
control (which is inherently mono).
