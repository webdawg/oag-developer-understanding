# 0405 — Data-pad split, attach, gather, and reconstruct: the shard manifest, the empty tail, and the order/hash checks

**Claim.** `oag-imagination`'s `datapad` module is a split/attach/gather/
reconstruct library, not an erasure-coded store. `split(data, shard_count)`
rejects a zero count, computes a ceiling shard size (`len.div_ceil(count).max(1)`),
chunks the data, pads the shard vector with empty shards until it has exactly
`shard_count` shards, and returns a manifest whose `file_id` is the blake3 hash
of the whole file, whose `shard_size` is that ceiling, and whose default
`pad_ids` are `pad-0` through `pad-{n-1}`. `split_to_pads` uses the supplied
pad IDs in order and the same shard count. `attach` puts a shard on a
`DataPad` without validating the shard index or pad ID. `gather` builds a
`pad_id` -> `DataPad` map, walks `manifest.pad_ids` in order, clones the
shard from each pad, and returns `CountMismatch` if a pad is missing or has
no shard; its `actual` field is the manifest index, not the number of pads
supplied. `reconstruct` checks the shard count, sorts by `shard.index`, rejects
a gap or duplicate with `OutOfOrder`, concatenates, and compares the blake3
hash of the result with `manifest.file_id`; it never uses `manifest.shard_size`.
The module does not replicate shards, does not use erasure coding, and does
not decide which pads to ask; a missing shard is an error, not a guess. The
socket carrier's 32-way fan-out and all-or-nothing gather are 0401's subject;
this finding is the library's split/attach/gather/reconstruct math and
edge cases.

## Why it matters

A developer needs to know how a file becomes shards and a manifest, what the
manifest fields mean, why a small file still names the default 1,000 pads, how
the order and hash checks work, and which errors mean what. The manifest is
caller-authored, not agreed; `gather` trusts the pad IDs and `reconstruct`
trusts the shard indices after sorting. The `shard_size` ceiling is not a
per-shard length record and is not used by `reconstruct`; the hash is the
integrity check. The empty-tail behavior is easy to miss: a 10-shard split of
a 4-byte file has four non-empty shards and six empty shards, and the manifest
still names ten pads. The `gather` error's `actual` field being the manifest
index, rather than the number of pads, is a real difference between the error
variant's documentation and its use in this path. The module is the storage
half of the file-gather story; the socket carrier is the transport half.

## The types and the manifest

`DEFAULT_SHARD_COUNT` is `1_000` (`datapad.rs:21-23`). The public types are
`Shard { index: usize, data: Vec<u8> }` (`:25-29`), `FileManifest {
file_id: String, shard_count: usize, shard_size: usize, pad_ids: Vec<String> }`
(`:31-39`), `DataPad { pad_id: String, values: Vec<f32>, shard: Option<Shard> }`
(`:41-48`), and `DataPadError` (`:50-66`). The manifest is the authority for
which pad holds which shard, in shard order: `pad_ids[i]` is the pad for shard
`i`. `shard_count` is the number of shards the manifest promises; `shard_size`
is the ceiling used by `split` (the maximum shard length), not the length of
the last shard; `file_id` is the blake3 hash of the whole original file. The
`DataPad.values` are the routing weights, and the datapad functions do not
inspect them; `DataPad.shard` is `None` for a pad that has no shard.

The module's errors are `EmptyShardCount` (zero shard count),
`CountMismatch { declared, actual }`, `OutOfOrder { index, expected }`,
`HashMismatch`, plus `NodeUnreachable`, `NotAPad`, and `Transport`, which are
carrier-level variants in the same enum. The library functions themselves
produce `EmptyShardCount`, `CountMismatch`, `OutOfOrder`, and `HashMismatch`;
the last three carrier variants belong to the socket/gather layer (0401
documents the socket's `NotAPad`/`CountMismatch`/`OutOfOrder`/`HashMismatch`
behavior).

## `split` and `split_to_pads`: the shard math

`split(data, shard_count)` (`datapad.rs:68-93`):

1. Rejects `shard_count == 0` with `EmptyShardCount`.
2. Computes `shard_size = data.len().div_ceil(shard_count).max(1)`. The
   `max(1)` means an empty input still gets a shard size of 1.
3. Chunks `data` into `shard_size`-byte pieces, enumerates them, and builds
   `Shard { index, data: chunk.to_vec() }` for each. The last piece may be
   shorter than `shard_size`.
4. Pads the vector with `Shard { index: shards.len(), data: vec![] }` until
   its length is exactly `shard_count`. The manifest therefore always names
   `shard_count` shards, even when the file is shorter; the tail shards are
   empty.
5. Builds the manifest with `file_id = blake3::hash(data).to_hex()`,
   `shard_count`, the computed `shard_size`, and default
   `pad_ids = (0..shards.len()).map(|i| format!("pad-{i}"))`.

Consequences:

- A 5,000-byte file with 1,000 shards gets a 5-byte shard size and 1,000
  non-empty shards. A 4-byte file with 10 shards gets a 1-byte shard size,
  four non-empty shards, and six empty tail shards; the manifest still has
  `shard_count = 10` and ten `pad_ids`.
- A 0-byte file with 10 shards gets `shard_size = 1`, ten empty shards, and
  `file_id = blake3("")`. `reconstruct` of the ten empty shards returns the
  empty vector and the hash matches.
- `shard_size` is a ceiling, not the actual length of every shard. The last
  non-empty shard may be shorter; the manifest does not record per-shard
  lengths. `reconstruct` does not read `shard_size`, so it cannot detect a
  manifest that lies about the ceiling as long as the shards and the final
  hash are correct.
- `split_to_pads(data, pad_ids)` (`:95-104`) calls `split(data,
  pad_ids.len())` and replaces the default `pad_ids` with the supplied slice.
  The supplied length becomes the shard count; the shards keep indices
  `0..pad_ids.len()`. It does not validate that the pad IDs are unique,
  non-empty, or valid; duplicate IDs are allowed at this point and become
  ambiguous in `gather`'s map.
- `split` does not check that `shard_count` is reasonable or that the data
  fits; a huge count creates that many empty shards (and a manifest with that
  many pad IDs). The function has no upper bound.

## `attach`

`attach(pad_id, values, shard)` (`:106-109`) returns
`DataPad { pad_id, values, shard: Some(shard) }`. It does not check that the
shard index matches the pad's position in any manifest, does not check the pad
ID against a manifest, and does not inspect `values`. The caller is
responsible for pairing a pad ID with the shard the manifest says that pad
holds. The engine's `data_pad` (`engine.rs:501-508`) returns the node's
`pad_id`, the pad weights, and the optional `shard`; the datapad functions
treat the shard as attached data, not as routing state.

## `gather`: manifest order, the pad map, and the misleading `actual`

`gather(manifest, pads)` (`datapad.rs:131-149`):

1. Builds `HashMap<&str, &DataPad>` from `pads`, keyed by `pad_id`. If two
   pads have the same `pad_id`, the later input entry overwrites the earlier
   one in the map (standard `HashMap` insert behavior); the first pad with
   that ID is not retained.
2. Iterates `manifest.pad_ids` in order, with `index` from `enumerate`.
3. Looks up `pad_id` in the map. If it is absent, returns
   `CountMismatch { declared: manifest.shard_count, actual: index }`.
4. If the pad exists but `pad.shard` is `None`, returns the same
   `CountMismatch` shape with `actual: index`.
5. Otherwise clones the shard and pushes it, preserving manifest order.

The result has one shard per `manifest.pad_ids` entry, in manifest order. It
does not check `manifest.pad_ids.len() == manifest.shard_count`; a manifest
with fewer pad IDs yields fewer shards and a manifest with more yields more,
and `reconstruct` will later reject a count mismatch. It does not check the
shard's `index` against the manifest position; a shard with the wrong index
is passed through and caught by `reconstruct`'s order check. It does not
verify the hash. It does not reject extra pads that are not referenced by the
manifest; they are ignored. It does not check that the pad IDs are unique in
the manifest; duplicate manifest entries resolve to the same map entry, so
the same shard can be gathered twice if the manifest lists the same pad ID
twice.

The error detail: for a missing pad or a pad with no shard, `actual` is the
loop `index`, not `pads.len()`. The variant's message says "the manifest
declares {declared} shards but {actual} were given"; in this path `actual`
is the manifest position, not the number of pads supplied. The `reconstruct`
count mismatch, by contrast, uses `actual: shards.len()`, which is the actual
shard count. A developer reading only the error variant can be misled by the
`gather` case.

## `reconstruct`: count, sort, order, concatenate, hash

`reconstruct(manifest, shards)` (`datapad.rs:111-129`):

1. If `shards.len() != manifest.shard_count`, returns
   `CountMismatch { declared: manifest.shard_count, actual: shards.len() }`.
2. Sorts the shard vector by `shard.index` (ascending).
3. Iterates the sorted vector with `expected` starting at 0. For each shard,
   if `shard.index != expected`, returns
   `OutOfOrder { index: shard.index, expected }`. Then it extends the output
   with `shard.data`.
4. Computes `blake3::hash(&out).to_hex()` and compares it with
   `manifest.file_id`; on mismatch returns `HashMismatch`.
5. Returns the concatenated bytes.

The sort means the input vector's order is not the requirement: a shuffled
vector of correctly indexed shards is accepted and reconstructed. The
`OutOfOrder` error is about the index values after sorting, not the input
order: a gap (e.g., a shard with index 5 where index 4 is missing) or a
duplicate (two shards with the same index) fails because the sorted sequence
no longer equals `0,1,2,...`. The source test
`a_shard_with_a_wrong_index_is_an_error` (`:186-194`) corrupts shard 1's index
to 5 and expects `OutOfOrder`; its comment explicitly notes that `reconstruct`
sorts by index, so the test is about the index value, not the vector order.
The test `a_missing_shard_is_an_error_not_a_guess` (`:175-184`) removes a
shard and expects `CountMismatch` from the length check. The hash check is
the only integrity check on the concatenated bytes; `shard_size` is not used,
so a manifest with a wrong `shard_size` but correct shards and a correct
`file_id` still reconstructs. A missing shard is an error, not a zero-filled
guess; the module is explicitly not erasure coding and not redundant
(`:13-17`).

## What is durable, rejected, and left behind

The datapad module is pure in-memory data movement: no I/O, no persistence,
no network, no locks. `split`, `split_to_pads`, `attach`, `gather`, and
`reconstruct` operate on slices/vectors and return values; the socket carrier
owns the network and the `DataPad` collection. The manifest and shards are
caller-owned; the module does not store them. The `DataPad.values` are
pass-through routing weights; the datapad functions do not read or validate
them. A missing or extra pad is a `CountMismatch` at `gather` or
`reconstruct`, not a repair; a missing shard is an error, not a zero fill
(except that `split` itself intentionally creates empty tail shards when the
file is shorter than the shard count, which is a padding choice, not a
reconstruction guess). A wrong shard index, a duplicate/gapped index, or a
hash mismatch is rejected. A manifest with a wrong `shard_size` but correct
shards/hash reconstructs, because `shard_size` is not used. A manifest with
a wrong `pad_ids` length is caught by `reconstruct`'s count check only if the
gathered shard count differs; a manifest with the right count but wrong pad
IDs that resolve to the wrong shards will fail the hash if the bytes are
wrong, or may succeed if the wrong pad ID happens to hold the same shard
data. Duplicate pad IDs in the input resolve to the last pad in `gather`'s
map; duplicate pad IDs in the manifest can gather the same shard twice and
then fail the order/count check or the hash depending on the rest of the
manifest. These are caller-authored-manifest edge cases; the module does not
validate them beyond the count/order/hash checks.

The `DataPadError` carrier variants (`NodeUnreachable`, `NotAPad`,
`Transport`) are not produced by the datapad functions; they belong to the
socket/gather layer. The socket's `gather_file_with` fans out to the manifest
pads with a 32-way concurrency limit, requires every response to be a
`PadResponse`, and then calls `datapad::gather` and `datapad::reconstruct`
(0401). A single missing or malformed shard aborts the whole reconstruction;
the datapad library itself has no partial-success mode.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0405a | Types, `DEFAULT_SHARD_COUNT`, `DataPadError`, and the split/pad/reconstruct/gather implementations | `datapad.rs:21-149` |
| B-0405b | Source tests for the exact split/reconstruct round trip, the short-file empty tails, the missing shard, the wrong index, the 1,000-pad construction, and manifest-order gathering | `datapad.rs:151-224` |
| B-0405c | The public exports and the socket call sites; the socket fan-out/behavior is 0401 | `lib.rs:25-28`, `socket.rs:552-607,840-932`, finding 0401 |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No split, gather, reconstruct, socket, test, server, or
client was run. The source tests are inspected, not executed. The imagination
head is unchanged from 0404.

## Labels

- **Implemented:** the types and constants; `split`/`split_to_pads` shard
  math, padding, default pad IDs, and `file_id`; `attach`; `gather` map/order/
  missing-pad/missing-shard behavior and the `actual: index` error value;
  `reconstruct` count/sort/order/concatenate/hash behavior and its
  `shard_size` non-use; the public exports; the socket's use of the library.
  The source tests' assertions are Documented intent/recorded results, not
  executed here.
- **Documented intent / recorded experiment result:** the module's
  "not erasure-coded / not redundant / not consensus / no transport" comments;
  the "a missing shard is an error, not a guess" behavior; the 1,000-pad
  example; the source tests' expectations; and the socket's all-or-nothing
  32-way gather description in 0401.
- **Inferred:** that the caller is responsible for manifest/shard/pad-ID
  consistency; that duplicate pad IDs in the input resolve to the last pad
  (standard `HashMap` insert behavior); that the wrong-`shard_size`-but-correct-
  hash reconstruction case is intended or at least not prevented; and that
  the `gather` `actual: index` value is a misleading error detail rather than
  a deliberate count.
- **Unknown:** whether `shard_size` is intended as a per-shard length record
  somewhere else (the datapad functions do not use it); whether duplicate or
  ambiguous pad IDs should be rejected by a manifest validator; whether the
  `gather` `actual` field should be the pad count rather than the index; whether
  a wrong `shard_size` should be rejected; whether the carrier-level
  `NodeUnreachable`/`NotAPad`/`Transport` variants are meant to be produced by
  a lower layer; and whether the empty-tail padding is the intended manifest
  shape for tiny files. The finding does not propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0404. 0405 documents the datapad split/attach/gather/
reconstruct library that 0401 only summarized at the socket-gather level. It
does not supersede 0401.

## Next investigation

Named next file/symbol: `source.rs` `RandomSource`, `MixedSource`,
`HardwareRandom`, and `DeviceRandom`, especially the mixed-source probability
quantization and the device fallback. The datapad library has no persistence
or transport gap in this module; the next mechanism is the contribution
randomness source that `Engine::handle` consumes at `engine.rs:518`.