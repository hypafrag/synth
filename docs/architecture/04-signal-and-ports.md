# Signal & Ports model

The port model: a **single unified channel type**, ports, and the rules for connecting them.

## The unified channel

Every connection carries the same thing: a **continuous stream of float samples** at the engine
sample rate. There is exactly one channel type — there is no audio-vs-control distinction, and no
separate "event" type — so **any output can drive any input**. A `SineGenerator`'s `frequency` and
`amplitude` inputs are ordinary sample inputs: feed them a `ConstGenerator` for a steady tone, or
another `SineGenerator` to modulate them (vibrato, tremolo). The patch decides a signal's role; the
type system never separates "audio" from "control".

Gates, triggers, and pitch are **conventions on top of the one stream**, not distinct types: a gate
is a sample that is high while a note sounds, a trigger is a brief spike, pitch is a sample holding a
frequency. Discrete input — MIDI, the computer keyboard, HID — is converted to these continuous
streams **at the source module** (e.g. a keyboard source outputs `pitch` and `gate` sample streams),
not carried as a separate message type on a wire.

### Why one type, not two (or three)

A discrete, timestamped *event* type (MIDI-style messages) was considered and deliberately left out:

- **It adds no capability here.** Anything an event stream would carry is expressible as sample
  streams — a value channel plus a gate/trigger channel — and the discreteness is recovered by
  edge-detecting the gate. Sources already convert hardware input this way, so the reverse (sample →
  MIDI out) is just the mirror module.
- **It keeps the model uniform.** One buffer representation (`05-processing-model.md`), one
  connection rule, "any output drives any input." A second type would pull in its own queue
  representation, a `Merge` for fan-in, and explicit event↔sample conversion modules.
- **The cost is bounded.** The only things a dedicated event type buys are sparse-rate efficiency
  (a few messages vs a dense buffer) and native sub-block timestamps, plus an ergonomic home for
  note-transforming modules (arpeggiator, chord) that sit *before* voice allocation. None are worth
  a second signal type for this synth; if one ever is, it returns as a deliberate addition with a
  real port using it — not as speculative surface.

> The concrete in-memory representation of the channel is described by the processing model
> (see `05-processing-model.md`).
>
> Signal inspection (scopes/meters/spectra) is a UI-only concern that observes ports out-of-band,
> deliberately outside the graph and the signal model. See `07-signal-observation.md`.

## Ports

A port has: a stable **name**, a **direction** (input | output), and optional metadata (display
label; and, for an input, the author-defined value read when it is unconnected). All ports carry the
one channel type, so there is no per-port kind.

A module declares its ports as part of its type metadata so the UI and the registry can introspect a
module without instantiating it.

Most modules have a **fixed** set of named input ports. A few are **variadic**: they expose one
input port that may be wired any number of times (`mix`, `mul`). A variadic port is referenced in
the patch exactly like a fixed one — by name — but the same name may appear on many wires, and each
wire materializes one input into the module. The module sums/multiplies/etc. over however many it
receives; its logic must be **order-independent** (see `10-module-contract.md`).

## Connection rules

1. **One wire per input port.** An input port accepts at most one incoming wire — *except* a
   **variadic port**, which accepts many wires referencing the same port name (see
   `10-module-contract.md`). Variadic ports are the only fan-in inlet, so summing/combining is
   always an explicit module, never a hidden behavior of an ordinary port.
2. **Fan-out is free.** An output port may feed many input ports.
3. **Fan-in is explicit.** To combine multiple sources, route them into the variadic input of a
   `mix` (sum) or `mul` (product) module. This keeps semantics unambiguous — there is no hidden
   summing on a fixed port.
4. **No self-trivial wires.** An output and input on the *same* node are not connected directly.
5. **Cycles are allowed.** The Engine inserts a unit delay on a feedback wire so a cyclic graph is
   still computable (a one-block unit delay; see `05-processing-model.md`).

## Channels

A port is mono — one channel. Multichannel output is wiring, not a property of the signal:

- The audio output module exposes **one input slot per channel** (e.g. `left`, `right`).
- To play one signal on several channels, **fan its output out** to multiple slots — fan-out is free
  (rule 2 above), so no part of the graph is duplicated.
- When channels should differ, they are simply distinct wires/paths — that difference is the intent,
  not overhead.
- A genuinely multichannel effect (true-stereo reverb, mid/side) is one module with several mono
  ports (e.g. `in_l`, `in_r`, `out_l`, `out_r`).

This is consistent with the one channel type doubling as control, which is inherently mono.
