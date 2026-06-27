# Processing plan (single-buffer layout)

The runtime form of a patch: **one contiguous buffer** holding the whole graph's processing
plan — every module's state, every module's output buffers, and the schedule itself, in
processing order. The audio callback just walks this buffer front-to-back; all
ordering/planning/allocation happens **before** the callback.

This is an in-memory, process-local layout — **not** a persisted or transmitted format (that
is the YAML patch, `11-pipeline-model.md`). It is native-endian, uses native `f32`, and is
rebuilt from the patch at load. Offsets and a function table (below) make it relocatable
within this process; it is never written to disk.

Key properties:

- **No allocation in the callback.** The buffer is built/grown off the audio thread.
- **No per-tick scheduling.** Walk order *is* the schedule (topological: a module's inputs
  always point *backwards* to already-processed modules).
- **Stable when unchanged.** If the graph isn't edited and no new voice slot is needed, the
  buffer is never relaid out — only state structs / output buffers mutate, and skip fields
  toggle. Reallocation happens only when active voices exceed the previous maximum.
- **References are offsets, dispatch is an index** (see rationale at top).

## Buffer layout

```
[ Header ]
[ ModuleRecord ] [ ModuleRecord ] … [ terminator ]
```

### Header (at offset 0)

| field | type | meaning |
|-------|------|---------|
| `block_size` | `u32` | samples per output buffer (frames per tick) |

Records begin at the first `RECORD_ALIGN`-aligned offset after the header.

### ModuleRecord

Fields in order (all multi-byte values native-endian; `STATE_ALIGN`/`BUF_ALIGN` below):

| field | type | meaning |
|-------|------|---------|
| `skip` | `u32` | `0` = active (process, advance sequentially); `0xFFFF_FFFF` = **terminator** (end of plan); else = **byte offset of the next record to run** (this region is a disabled voice — jump over it) |
| `fn_index` | `u32` | index into the engine's function table → this module's `process` fn |
| `params_off` | `u32` | byte offset of this record's read-only **param block** in the params section (shared by a module's voices) |
| `state_size` | `u32` | bytes of state |
| `num_inputs` | `u32` | number of input source references |
| `num_outputs` | `u32` | number of output buffers |
| *(pad)* | | to `STATE_ALIGN` |
| `state` | `state_size` bytes | the module's POD state struct |
| *(pad)* | | to 4 |
| `inputs` | `num_inputs × u32` | each = byte offset of an upstream **output buffer** in this same buffer (or the shared zero-buffer offset if unconnected). Always points *backwards*. |
| *(pad)* | | to `BUF_ALIGN` |
| `outputs` | `num_outputs × (block_size × f32)` | this module's output buffers, contiguous; downstream `inputs` point here |
| *(pad)* | | to `RECORD_ALIGN` |

Alignment: `STATE_ALIGN` = 16 (covers any module state). Output buffers and the record stride
use `BUF_ALIGN` = 64 — a cache line, which also satisfies SIMD up to AVX-512 and keeps adjacent
modules' buffers off each other's cache lines (no false sharing). Each output buffer is thus
64-byte-aligned and `block_size` `f32`s long, ready for aligned SIMD loads/stores. A record's
full size is computable from its header words + `block_size`, so the walker advances an active
record without a stored "next" field.

The module's read-only **params** (its configuration) are *not* inside the record — they live in
a separate **params section** near the front of the buffer (alongside the zero buffer), one block
per module, and the record reaches them through `params_off`. Keeping them out of the record is
what lets all of a module's voices share a single block: each voice's record carries the same
`params_off`, so there is one source of truth and no per-voice duplication. (Params can't be
inlined between records anyway — the walker only steps over *records*, so buffer data may not sit
in the record stream.)

## Walk (the audio callback)

```text
offset = records_start
loop {
    skip = u32 @ offset
    if skip == 0xFFFF_FFFF { break }              // terminator
    if skip != 0 { offset = skip; continue }      // disabled voice — jump over it
    // active record: resolve regions (pointer arithmetic, no allocation) and dispatch
    rec = parse_header(offset)
    fn  = fn_table[rec.fn_index]
    fn(base, ctx, rec.state, rec.params, rec.inputs, rec.outputs)  // ctx carries sample_rate + time
    offset = align(rec.outputs_end, RECORD_ALIGN)  // advance sequentially
}
```

Each `process` fn reinterprets its `state` bytes as its own struct, reads each input offset
as a `&[f32; block_size]`, and writes its output buffers — all by offset arithmetic from
`base`, so the walk allocates nothing. Inputs resolve to already-written buffers because the
records are in topological order.

## Voices in the buffer

Polyphony replicates a voice's subgraph once per voice. The records are grouped **by module**:
all the copies of one module sit together, then the next module's, in signal-flow order. For a
voiced `lfo -> tone` chain with N voices the buffer is:

```
[ Header ] [ zero buffer ]
[ source-output region: max_voices × (source outputs) ]   ← written by the source, NOT walked
[ params section: one read-only block per module ]        ← read via params_off, NOT walked
[ shared/mono records ]                                    ← walk starts here
[ lfo_v0 lfo_v1 … lfo_vN ] [ tone_v0 tone_v1 … tone_vN ] [ terminator ]
```

So a voice is **not** one contiguous block — voice K is the K-th record of every module
(`lfo_vK`, then `tone_vK`). Grouping by module means the walk runs the same `process` for every
voice back to back, which keeps that module's code and data hot and lets its voices be batched;
it also leaves each module's outputs contiguous, so summing the active voices streams through.

The source's per-voice outputs (`pitch`/`gate`/`velocity` for each voice) live in a dedicated
region **outside the walk path** — the walker only ever steps over *records*, so buffer data may
not sit between them. The walk runs the shared records, then each module's voices in turn. A
per-voice record reads buffers for **its own voice**: `tone_vK` reads `lfo_vK`'s output and voice
K's source outputs, never another voice's. The `audio_output` sink owns no records at all; the
engine sums the active voices' outputs after the walk (see *Output to the audio queue*).

- **Disable a voice (note-off finished):** in every module block, set that voice's record `skip`
  to the next voice of the same module, so the walker jumps it. A voice spans one record per
  module, so this is one small skip-write per module. The records aren't relaid out; the engine
  simply stops summing the voice.
- **Spawn a voice (note-on):** take a free voice index, clear its `skip` to `0` in every module
  block, and init its state structs (memset/default). No relayout, no registry, no `Box`.
- **Grow (active voices exceed the previous maximum):** allocate a larger buffer off the audio
  thread with more voices per module, copy/rebuild, and swap it in atomically. The only relayout
  case.

There is no in-graph collapse: every voice produces its outputs, and the engine sums the
**active** voices once, at the output (next section). Disabled voices are skipped, not summed.

A voice's subgraph may itself contain a poly source, so a voice can include nested voices — that
nesting is a **mental model**; there is no separate tree structure. It falls out of the
per-module grouping and the engine's active-voice set.

## Voice sources in the plan

A voice source (a `PolyphonicModule` such as `MidiKeyboard`, `10-module-contract.md`) is a
**shared record at the head of the plan** — it runs once and holds resources (its MIDI
connection, a `VoiceAllocator`). Its outputs are **per-voice**: there is one set of source
outputs (`pitch`/`gate`/`velocity`) per voice, which that voice's records read. The source
writes one set of outputs per active voice; output set *i* ↔ voice *i*.

- **note-on:** the source calls `allocate()` → a `VoiceId` bound to a free voice (the engine
  clears that voice's `skip` in every module block and inits its state). The source writes the
  voice's outputs into its source-output region, with sample-accurate offsets from `ctx.time`.
- **note-off:** the source writes `gate = 0` and calls `release()`; the engine frees the voice
  when all its records report `Tail::Done`.
- **exhaustion:** `allocate()` returns `None`; the engine grows the plan with more voices off the
  audio thread (the *Grow* case above) and the source retries the pending note. No stealing —
  held notes are never cut.

This is the mirror of the output stage: sources **emit** per-voice into the buffer; the output
**sums** per-voice out of it.

## Output to the audio queue

The `audio_output` sink owns no plan output buffers. After the walk, the engine **sums the
active voice slots** at the sink's inputs and writes the **audio-queue (device) buffer** handed
in via `ctx`. This is the single collapse point — there is no in-graph summing. Plan buffers
are **planar mono** (one per channel); the device buffer is **interleaved**, so the engine
sums-and-copies per channel for mono, or sums-and-interleaves per channel for multichannel (a
strided write). Where it makes sense, it could instead route voices to separate API channels
rather than summing.

This step is **not free**: it is O(`frames` × `channels` × `active voices`) every callback and
counts against the per-tick budget, and for more than one channel it cannot be a flat `memcpy`
(planar → interleaved). SIMD-aligned output buffers let the sum/interleave use aligned loads;
the device buffer's alignment is whatever the host provides.

## External metadata (kept by the engine, outside the buffer)

The buffer is self-describing for *walking*, but managing it needs side structures:

- **Function table** — `index → process fn`, built at engine init from the registry
  (`10-module-contract.md`). The registry is used **here, at build time only** — never to
  spawn voices.
- **`block_size`**, and the per-tick `sample_rate` + `time` passed as `ctx`
  (`05-processing-model.md`, `08-execution-and-events.md`).
- **Voice table** — for each module block: its voice-0 record offset and the per-voice stride
  (so any voice's records can be located, disabled, or zeroed); plus per-voice free/active state,
  the current active count, and the max-ever count (drives the grow decision).
- **Node/voice → offset map** — so graph edits and voice toggles can find what to change.

## Rust representation notes

- The plan is a `Box<[u8]>` (or aligned alloc). Walking and reinterpreting regions is `unsafe`
  by nature; it is encapsulated behind a safe cursor API that hands each `process` fn typed
  slices (`&mut State`, `&[f32]`, `&mut [f32]`). The unsafe lives only in offset→slice
  resolution, with the alignment guarantees above.
- `process` fns are ordinary monomorphic Rust functions registered into the function table —
  no trait objects in the hot path, one indirect call (table lookup) per module per block.
- A module's *behavior* (the `process` fn + its descriptor) is separate from its *state* (the
  POD struct living in the buffer). This is the split that makes voices cheap.

## Open design points

- **Variable-size state** (a delay line's ring buffer): keep only a small handle in the record
  and allocate the large buffer at spawn (off-RT), or reserve it inline in the slot.
- **`process` fn signature** — exactly what the cursor passes, kept allocation-free.
