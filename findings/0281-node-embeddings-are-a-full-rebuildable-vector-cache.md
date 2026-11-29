# 0281 — Node embeddings are a full rebuildable vector cache

Claim `B-0281`: at core `fb54e431332a030a566099c76fb2558084765422`,
`node_embeddings` stores one little-endian `f32` vector per node with provider,
model, dimension, and computation time. The only writer clears and regenerates
the whole table; semantic search loads every row and does no filtering by
provider, model, or dimension.

## Order of behavior

1. `encode_embedding` writes each `f32` as four little-endian bytes. `upsert`
   stores `node_id`, `provider`, `model`, `dim`, the encoded blob, and
   `computed_at`, replacing any row for the same node.
2. `clear_all` deletes every row. `recompute_embeddings` calls it before
   iterating current nodes, so a provider/model change is not supposed to mix
   vector spaces.
3. `get` decodes one node's vector. `decode_embedding` uses
   `as_chunks::<4>()` and ignores any trailing bytes.
4. `list_all` returns every `(NodeId, Vec<f32>)` pair without consulting stored
   provider, model, or dim. The semantic search path ranks all of them.
5. Projection rebuild does not include this table in its wipe list, so cached
   vectors survive a replay even when graph rows are rebuilt.

## What is durable, rejected, and left behind

Durable: the vector cache rows, including provenance labels. Storage failures
propagate. A failed partial recompute can leave the table empty or partly
regenerated because clear and upserts are separate statements; this follows
from the shown repository calls and is labeled `Inferred`.

A malformed blob whose length is not a multiple of four is silently truncated
at decode rather than rejected. The stored `dim` column is descriptive here;
`list_all` does not use it to filter or validate vectors. A provider switch
remains observable in stored labels but does not stop an old vector from being
ranked until an operator reruns recompute.

No database query or recompute was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0281a | Implemented encoding and upsert | `crates/oag-storage/src/repo/node_embeddings.rs:14-50`, `27-49` |
| B-0281b | Implemented clear and decode | `crates/oag-storage/src/repo/node_embeddings.rs:52-65`, `22-25` |
| B-0281c | Implemented full-row scan | `crates/oag-storage/src/repo/node_embeddings.rs:68-81` |
| B-0281d | Implemented batch recompute ordering | `crates/oag-graph/src/semantic_search.rs:48-86` |
| B-0281e | Documented rebuild survival | `crates/oag-storage/src/repo/rebuild.rs:1-13`, `20-32`; finding 0216 |
| B-0281f | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-storage/src/repo/node_embeddings.rs` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No database
operation was run.

## Change since the previously explained commit

The embedding repository is unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. Findings 0177 and 0216 already
describe the clear-before-failure and rebuild-survival boundaries; this finding
records the storage encoding and lack of rank-time filtering.

## Next investigation

Trace `oag_graph::node_source` and `GET /api/v1/nodes/{id}/sources` at the
current head: how provider actors and evidence URIs become a source list.
