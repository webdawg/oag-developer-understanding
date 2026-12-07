# 0378 — Embedding recompute/cache, the semantic read path, and the provider/model/suppression boundary

Claim `B-0378`: `node_embeddings` is a batch cache written only by
`GraphService::recompute_embeddings`, which clears the whole table
and regenerates vectors from the current node text — canonical
identifier, name, and description, whichever are present, joined by
spaces — using the configured `EmbeddingProvider`. The semantic read
`semantic_search` embeds the query with the provider passed by the
caller, loads every stored embedding, brute-forces cosine similarity,
resolves nodes, clamps the limit to `[0,1000]`, and records latency.
It does **not** apply the keyword path's `search_suppressions` filter,
does **not** validate the query provider/model/dimension against the
stored rows' provider/model/dim metadata, and has no offset/cursor
pagination. The recompute is CLI-only, not atomic (clear-all then
embed/upsert), and not triggered on writes or startup; `rebuild_
projection` does not clear/recompute `node_embeddings`, so the cache
survives a rebuild with the same nodes/text but is stale for new or
changed node text. Evidence redaction (title/excerpt) and actor
identity-URI redaction do not change the node text used for
embeddings; search suppression does not remove nodes from the
embedding table or the recompute, and the semantic path still
returns suppressed nodes because it lacks the keyword-path filter.
A provider/model change without recompute mixes vector spaces
(dimension mismatch yields 0.0 similarities; same-dimension model
changes yield meaningless but nonzero scores), and the recompute
with a disabled/failing provider clears the table before failing.

## Why it matters

The embedding cache is described as a fully rebuildable projection,
but the rebuild does not rebuild it; the explicit CLI recompute is
the rebuild. The read path trusts whatever provider/config is
currently wired, not the provider/model recorded with each vector,
so a configuration change without a recompute can silently mix
vector spaces. The recompute clears before embedding, so failure or
a disabled provider leaves the old cache gone (empty/partial), not
rolled back. Search suppression is implemented only in the keyword
SQL filter; the semantic path has its own query and does not apply
it. Evidence/actor redaction leave the embedding text alone, so they
do not invalidate vectors; suppressed nodes still have vectors and
can still be returned semantically. The next operator question is
when to recompute and how to detect a provider/model/node-text
change; the code records `provider`/`model`/`dim`/`computed_at` but
the read path does not use them for validation.

## Recompute and cache shape

`oag-graph/src/semantic_search.rs:1-117`,
`oag-storage/src/repo/node_embeddings.rs:1-80`,
`oag-storage/migrations/0005_node_embeddings.sql:1-17`:

- `embeddable_text(node)` (`36-46`) joins
  `canonical_identifier`, then `name`, then `description` (present
  fields only, separated by spaces). The doc comment says
  "`name` + `description` + `canonical_identifier`", but the code
  order is canonical-identifier first; the test
  (`137-147`) asserts canonical-first. The canonical identifier is
  required, so the text is non-empty in practice; the empty check
  in the loop is defensive.
- `recompute_embeddings(provider)` (`48-86`): acquires a
  connection, reads all nodes with `nodes_repo::list_all`, calls
  `node_embeddings_repo::clear_all` (deletes every row), takes
  `now`, and loops nodes. For each node it builds the text, skips
  empty text with `nodes_skipped += 1`, calls
  `provider.embed(&text)`, and upserts
  `(node_id, provider.provider_name(), provider.model_name(),
  embedding.len(), embedding, now)`. It returns
  `EmbeddingSummary { nodes_embedded, nodes_skipped }`. The clear
  happens before any embedding; the loop has no transaction and no
  error rollback. The first provider error (including
  `DisabledProvider`) returns `Err` immediately, leaving the table
  empty or containing only the nodes embedded before the failure.
  The old vectors are not preserved. The `node_embeddings` table
  schema is `(node_id PK, provider TEXT, model TEXT, dim INTEGER,
  embedding BLOB, computed_at INTEGER)`; `upsert` is
  `INSERT ... ON CONFLICT(node_id) DO UPDATE`, `clear_all` is
  `DELETE`, `get` decodes a little-endian f32 blob, and `list_all`
  returns every `(node_id, vector)`. The migration calls it a thin,
  fully-rebuildable cache and says `recompute_embeddings` is the
  only writer; there is no ANN index, and `semantic_search` brute
  forces cosine similarity in Rust.
- The input is node text only: canonical identifier, name, and
  description. It does not use evidence title/excerpt, assertion
  text, actor metadata, or the actor identity URI. Evidence redaction
  (blanking evidence title/excerpt) and actor identity-URI redaction
  therefore do not change the embedding input or invalidate stored
  vectors. Search suppression does not remove nodes from `nodes` or
  from the recompute; `recompute_embeddings` includes suppressed
  nodes and regenerates their vectors. The keyword search's
  `search_suppressions` filter is separate and not applied here.

## Semantic read path and its gaps

`semantic_search(provider, query, limit)` (`88-117`):

- Embeds the query with the passed provider, lists every stored
  embedding, calls `oag_embeddings::rank(query, candidates,
  limit.clamp(0, 1000))`, resolves each returned node id with
  `nodes_repo::get_by_id`, skips missing nodes, records
  `search_latency` including the query-embedding call, and returns
  `(Node, score)` pairs.
- `cosine_similarity` (`oag-embeddings/src/similarity.rs:7-18`)
  returns 0.0 for mismatched lengths or an empty vector, and for a
  zero-magnitude vector; it does not panic. `rank` (`22-30`) sorts
  descending by `f32::total_cmp`, stable ties, and truncates; there
  is no minimum-similarity threshold, so a zero/mismatched vector can
  still occupy a result slot (up to the limit) with score 0.0.
- The read path does not compare the query provider to the stored
  rows' `provider`/`model`/`dim`, and does not filter by
  `search_suppressions`. The stored metadata is written by the
  recompute but unused by `semantic_search`. If the provider/model
  changes and the operator does not recompute, a dimension mismatch
  yields 0.0 for every candidate (not an error), and a
  same-dimension model change yields cosine scores across
  incompatible vector spaces. The API/MCP and CLI each resolve/own
  a provider (`AppState.embedding_provider`,
  `OagMcpServer.embedding_provider`, or the CLI's
  `resolve_search_section(...).to_embedding_provider()`); they could
  be configured differently from the CLI recompute, and the search
  does not detect it. A recompute with the intended provider/model
  clears the old rows and fixes the space.
- The semantic path has no offset/cursor; only a `limit` (clamped
  0..1000). The keyword `search_page` path has offset/cursor
  pagination and the `search_suppressions` `NOT IN` filter
  (`nodes.rs:157-188`). The spec/07's offset/cursor sections are
  under the keyword search; the semantic function is limit-only. The
  API/MCP semantic handlers pass `limit` (default 20) and no
  offset/cursor; the CLI `--semantic` path passes the CLI limit.
- The semantic path does not lazily embed missing/new nodes. It only
  reads `node_embeddings`; a node created after the last recompute
  has no row and does not appear in semantic results until the next
  recompute, even though the keyword search can find it. It also
  does not filter nodes by suppression; a suppressed node with a
  stored vector can still be returned. The recompute includes all
  non-empty nodes, including suppressed ones, and clears the table
  first.

## Rebuild, trigger, and failure interaction

`rebuild_projection` (`oag-graph/src/rebuild.rs:41-82`) wipes and
replays the eleven projection tables (including nodes/edges) and
reapplies evidence/actor redactions. `node_embeddings` is not in
`clear_projection_tables` (`oag-storage/src/repo/rebuild.rs:1-43`),
and the rebuild does not call `recompute_embeddings`. The
`node_embeddings` table therefore survives a rebuild. If the event
log is unchanged, the rebuilt nodes have the same text and the
stored vectors remain valid; if new/changed node text or a
different event log/backup is involved, the vectors are stale until
`oag embeddings recompute`. The rebuild summary has no embedding
field. The recompute is CLI-only (`oag embeddings recompute`,
`commands.rs:351-357`) and is not triggered on writes or at serve
startup; the `semantic_search` path never regenerates missing rows.
The API/MCP have no recompute endpoint; they use their configured
provider for the query and the stored table for nodes.

The recompute is non-atomic: `clear_all` before the embed/upsert
loop, no transaction, and no rollback. A provider failure or
interruption leaves the table empty or partially populated; the
`EmbeddingSummary` is returned only on success. A disabled provider
(clear, then the first `embed` returns `Disabled`) leaves the table
empty and the CLI returns the typed error; the old vectors are gone.
A concurrent `semantic_search` can read the empty/partial table
because the recompute is not serialized with reads. The CLI prints
the summary JSON on success; there is no `--force`/dry-run and no
automatic fallback to keyword search when the provider is disabled
(the typed `Embedding(Disabled)` is returned for semantic search;
the CLI keyword path is chosen by `--semantic`/config). The
`node_embeddings` table has no FK to `nodes`; orphans can survive a
rebuild if nodes are missing, and `semantic_search` skips missing
nodes, while `recompute_embeddings` clears and regenerates.

## Evidence labels

- `Implemented`: the `embeddable_text` order/content, the clear-all
  then embed/upsert recompute, the `EmbeddingSummary`, the
  provider/model/dim/computed_at schema/repo, the query embedding
  and brute-force ranking/limit clamp/zero-length handling, the
  absence of a suppression filter/provider-model check/offset-cursor,
  the CLI-only recompute and the API/MCP configured-provider reads,
  the rebuild non-clear/non-recompute, and the non-atomic
  clear/upsert. Source-level facts only; no target test, server,
  migration, or client was run.
- `Inferred`: that a same-dimension provider/model change yields
  meaningless nonzero scores while a dimension change yields 0.0
  (the `cosine_similarity` behavior is implemented; no
  provider-switch search was executed); that a concurrent search
  can observe the empty/partial recompute table (the code has no
  transaction/serialization; not executed); and that the rebuild's
  same-node-text case leaves valid vectors (the table is not
  touched and the text is reconstructed; not executed end-to-end).
- `Unknown`: whether the intended contract requires a recompute
  whenever the provider/model or node text changes (the spec says
  provider/model change requires recompute; node-text changes are
  not detected); whether the search path should validate the stored
  provider/model/dim or refuse mismatched spaces (the metadata is
  stored but unused); whether search suppression should also apply
  to semantic search (the keyword path filters, the semantic path
  does not; the spec/07 suppression section is under keyword
  search); and whether the non-atomic recompute should be
  transactional/preflighted (the code does not say).

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0378a | `embeddable_text`, clear-all then embed/upsert recompute, summary, non-atomic disabled/failure behavior | `oag-graph/src/semantic_search.rs:36-86`; `oag-storage/src/repo/node_embeddings.rs:1-80` |
| B-0378b | Schema/migration cache shape, provider/model/dim/computed_at, no ANN, only writer | `oag-storage/migrations/0005_node_embeddings.sql:1-17` |
| B-0378c | Semantic query embedding/list/rank/limit/latency, no suppression/provider check/offset-cursor, zero/mismatched vectors | `oag-graph/src/semantic_search.rs:88-117`; `oag-embeddings/src/similarity.rs:7-30` |
| B-0378d | CLI/API/MCP provider wiring and recompute/keyword asymmetry; rebuild non-clear/non-recompute; spec/07 recompute/suppression/pagination | `oag-cli/src/commands.rs:319-357`; `oag-api/src/handlers.rs:20-25`; `oag-api/src/state.rs:25,128,157-158`; `oag-mcp/src/server.rs:74,146-147`; `oag-graph/src/rebuild.rs:15-82`; `oag-storage/src/repo/rebuild.rs:1-43`; `spec/07-search.md:34-127` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0377 documented the batch PageRank authority and its
CLI-only/non-atomic/stale cache. This finding closes the embedding
cache/recompute path: the node-text input and clear-then-embed
recompute, the provider/model/dim/computed_at schema, the semantic
query path's limit-only/no-suppression/no-provider-check behavior,
the non-atomic/partial recompute and disabled-provider clear, the
rebuild non-clear/non-recompute and same/different-text staleness,
and the evidence/actor redaction vs. search-suppression answer.
No source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the keyword search pagination/cursor and FTS
maintenance path — `GraphService::search`/`search_page`,
`oag-graph/src/search.rs`, the cursor/offset logic and FTS triggers
— including the semantic/keyword pagination asymmetry, the
search-suppression scope, and the FTS index maintenance across
rebuild/insert/delete.
