# 0279 — Semantic search is brute force over stored vectors

Claim `B-0279`: at core `fb54e431332a030a566099c76fb2558084765422`,
`GraphService::semantic_search` embeds the query with a caller-supplied
provider, loads every stored node embedding, ranks by cosine similarity, and
returns the corresponding nodes. It does not use the authority cache, an ANN
index, or a vector database. Embeddings are regenerated only by an operator
batch command.

## Order of behavior

1. `recompute_embeddings` lists all nodes, clears `node_embeddings`, and embeds
   each node's canonical identifier plus optional name and description. It
   stores provider name, model name, vector, and computation time.
2. `semantic_search` starts a latency timer, calls `provider.embed(query)`, and
   loads all rows from `node_embeddings`.
3. `oag_embeddings::rank` computes cosine similarity for each candidate, sorts
   descending with `total_cmp`, and truncates. Ties keep input order because
   the sort is stable.
4. The caller's limit is clamped to `[0, 1000]`. Each ranked node ID is loaded
   from the node table; missing nodes are skipped rather than erroring.
5. The timing snapshot is recorded after node resolution and includes the
   embedding provider call (finding 0268).
6. `similarity` returns `0.0` for mismatched vector lengths or zero norms, so
   bad stored vectors score low instead of panicking or producing NaN.

## What is durable, rejected, and left behind

Durable from search: nothing. The provider is passed per call, and results are
derived from the existing `node_embeddings` table. The recompute command is the
only writer shown; it replaces the whole table so provider/model changes do not
mix vector spaces.

Rejected: a disabled or failing provider produces `GraphError::Embedding`, and
storage failures propagate. An embedding row without a current node is silently
omitted. A zero-length or mismatched vector is not rejected by similarity—it
receives zero similarity.

Authority does not participate in this ranking. It is a separate node-level
batch cache read by the node REST view (finding 0278). No embedding, search, or
recompute operation was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0279a | Implemented batch embedding regeneration | `crates/oag-graph/src/semantic_search.rs:22-86` |
| B-0279b | Implemented query and ranking path | `crates/oag-graph/src/semantic_search.rs:88-117` |
| B-0279c | Implemented cosine/rank behavior | `crates/oag-embeddings/src/similarity.rs:1-30` |
| B-0279d | Implemented latency addition since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/semantic_search.rs` |
| B-0279e | Implemented separate authority read | `crates/oag-api/src/handlers.rs:50-65` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No provider
call or search was run.

## Change since the previously explained commit

The only semantic-search diff in the compared range adds the latency timer and
`search_latency.record(...)`; ranking and authority remain unchanged. Finding
0175's brute-force cosine summary still holds at the current head.

## Next investigation

Trace `oag_cli::config::SearchSection::to_embedding_provider` and
`oag_embeddings::provider` at the current head: disabled versus OpenAI-compatible
selection, endpoint/model/config fields, and failure behavior on a malformed
provider response.
