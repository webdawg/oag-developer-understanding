# 0327 — Tensor pads and gravity levels use different write semantics

Claim `B-0327`: at core `fb54e431332a030a566099c76fb2558084765422`,
`tensor_pads` stores a peer's little-endian `f32` vector with overwriting upserts,
while `node_gravity` stores one stable level per peer with `INSERT OR IGNORE`.
Both are keyed by raw peer-ID bytes and survive projection rebuild.

## Order of behavior

1. `tensor_pads::encode_values` writes each `f32` as four little-endian bytes.
   `decode_values` reads chunks of four and silently ignores any trailing bytes.
2. `tensor_pads::get` selects the row by `peer_id`; `upsert` inserts or replaces
   `pad_values` and `updated_at` for that peer.
3. The only v1 writer in this module's comment is `oag_sync`, which nudges its
   own pad after a sync round. `oag-brain` is described as an out-of-workspace
   reader/writer.
4. `node_gravity::get` reads `gravity_level` as `f64` and casts it to `f32`.
   `insert_if_missing` writes the level as `f64` with `INSERT OR IGNORE`.
5. A second insert for the same peer cannot reroll the value; this is how the
   rolling caller's post-insert re-read converges on one persisted level.
6. Neither table appears in `clear_projection_tables`'s wipe list, so a rebuild
   leaves both caches intact.

## What is durable, rejected, and left behind

Durable: the pad vector blob with its update timestamp, and the immutable
gravity level with its generation timestamp. Both are local SQLite rows.

Rejected: duplicate gravity inserts are ignored, not errors. Malformed pad blobs
are not rejected at this layer; trailing bytes are dropped by `decode_values`,
and no length/dimension check is shown. Storage errors propagate.

The two writes express different lifetimes: tensor pads are meant to be learned
and changed, while gravity is rolled once per identity and then fixed. No
database query or migration was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0327a | Implemented tensor encoding and upsert | `crates/oag-storage/src/repo/tensor_pads.rs:1-53` |
| B-0327b | Implemented gravity get and insert-if-missing | `crates/oag-storage/src/repo/node_gravity.rs:1-37` |
| B-0327c | Implemented writers/meanings | `crates/oag-sync/src/service.rs:461-484`; `crates/oag-sync/src/gravity.rs:40-55`; findings 0292/0294 |
| B-0327d | Implemented rebuild exclusion | `crates/oag-storage/src/repo/rebuild.rs:1-32`; finding 0216 |
| B-0327e | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-storage/src/repo/tensor_pads.rs crates/oag-storage/src/repo/node_gravity.rs` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No database
query was run.

## Change since the previously explained commit

Both repositories are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. Finding 0292 records the CLI reads;
this finding records the storage encodings and overwrite rules.

## Next investigation

Trace `oag_storage::repo::search_suppressions` and node suppression at the
current head: how a suppressed node is hidden, what survives rebuild, and how
it is reversed.
