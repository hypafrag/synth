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
full size is computable from its five header words + `block_size`, so the walker advances an
active record without a stored "next" field.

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
    fn(base, ctx, rec.state, rec.inputs, rec.outputs)   // ctx carries sample_rate + time
    offset = align(rec.outputs_end, RECORD_ALIGN)  // advance sequentially
}
```

Each `process` fn reinterprets its `state` bytes as its own struct, reads each input offset
as a `&[f32; block_size]`, and writes its output buffers — all by offset arithmetic from
`base`, so the walk allocates nothing. Inputs resolve to already-written buffers because the
records are in topological order.

## Voices in the buffer

A voice = a contiguous run of records (its subgraph's modules). The buffer is laid out as:

```
[ Header ] [ zero buffer ]
[ source-output region: max_voices × (source outputs) ]   ← written by the source, NOT walked
[ shared/mono records ]                                    ← walk starts here
[ voice slot 0 records ] [ voice slot 1 records ] … [ terminator ]
```

The source's per-voice outputs (`pitch`/`gate`/`velocity` for each slot) live in a dedicated
region **outside the walk path** — the walker only ever steps over *records*, so buffer data may
not sit between them. The walk runs the shared records, then flows straight into the contiguous
voice slots (each slot is just its per-voice records). A per-voice record reads its own slot's
source-output buffers by offset. The `audio_output` sink owns no records at all; the engine sums
the active slots' outputs after the walk (see *Output to the audio queue*).

- **Disable a voice (note-off finished):** set the slot's first record's `skip` to the offset
  *after* the slot — the walker jumps the whole slot in O(1). The records aren't relaid out;
  the engine simply stops including the slot in the output sum.
- **Spawn a voice (note-on):** take a free slot, clear its first `skip` to `0`, init its state
  structs (memset/default). No relayout, no registry, no `Box`.
- **Grow (active voices exceed the previous maximum):** allocate a larger buffer off the audio
  thread with more slots, copy/rebuild, and swap it in atomically. The only relayout case.

There is no in-graph collapse: every per-voice slot produces its outputs, and the engine sums
the **active** slots once, at the output (next section). Disabled slots are skipped, not summed.

A voice's region may itself contain a poly source, so a voice can include other voices — but
that nesting is just slots within slots. The "voice hierarchy" is a **mental model**; there is
no separate tree structure. It falls out of slot layout and the engine's active-slot set.

## Voice sources in the plan

A voice source (a `PolyphonicModule` such as `MidiKeyboard`, `10-module-contract.md`) is a
**shared record at the head of the plan** — it runs once and holds resources (its MIDI
connection, a `VoiceAllocator`). Its outputs are **per-voice**: each voice slot begins with the
source's outputs *for that voice* (`pitch`/`gate`/`velocity`), which the slot's per-voice
records read. The source writes one set of outputs per active slot; slot *i* ↔ voice *i*.

- **note-on:** the source calls `allocate()` → a `VoiceId` bound to a free slot (the engine
  clears the slot's `skip` and inits its state). The source writes that voice's outputs into the
  slot's source-output region, with sample-accurate offsets from `ctx.time`.
- **note-off:** the source writes `gate = 0` and calls `release()`; the engine frees the slot
  when the slot's modules report `Tail::Done`.
- **exhaustion:** `allocate()` returns `None`; the engine grows the plan with more slots off the
  audio thread (the *Grow* case above) and the source retries the pending note. No stealing —
  held notes are never cut.

This is the mirror of the output stage: sources **emit** per-voice into the slots; the output
**sums** per-voice out of them.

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
- **Voice/slot table** — for each slot: its first-record offset, the skip-target to disable it,
  the output-buffer offsets to zero on disable, and free/active state. Plus the current active
  count and the max-ever count (drives the grow decision).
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
