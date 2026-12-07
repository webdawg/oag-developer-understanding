# 0379 — Keyword search: sanitize → FTS5 rank, offset vs cursor, and trigger-maintained FTS across rebuild

Claim `B-0379`: Keyword search is a two-contract service. Without a cursor, `GraphService::search` is the
offset contract: sanitize the query into an FTS5 token query, run `nodes_fts` MATCH over
`nodes.name`/`description`/`canonical_identifier`, exclude live `search_suppressions`, order by bm25
`rank` then `node_id`, and return `LIMIT ? OFFSET ?` with `limit` clamped to `[0,1000]` and a negative
offset clamped to 0. With a cursor, `GraphService::search_page` calls `search_after`: the cursor is the
last seen node id (hex), the query resolves that row's current FTS rank, and returns rows strictly
after `(rank, node_id)`, fetching `limit + 1` to decide whether another page exists. A malformed or
stale cursor restarts from the beginning; a cursor from a different query is not detected. Offset pages
are not stable under insertions because bm25 ranks are corpus-dependent; the cursor is a moving
boundary and can repeat or skip if a row's rank moves across it. The FTS index is external content and
trigger-maintained: `clear_projection_tables` deletes the base tables, `rebuild_projection` replays
events in one `BEGIN IMMEDIATE` transaction firing delete/insert/update triggers, and neither
`search_suppressions` nor redactions is cleared. The evidence FTS is schema/trigger-only in the
inspected source and is not queried by the node search. Semantic search is a different contract:
limit-only, no offset/cursor, no suppression filter.

## Why it matters

A caller has two pagination promises, not one. Offset is simple but shifts under writes; cursor is the
walk contract and moves the boundary with the last row the caller saw. The code implements both and
lets `search_page` choose: cursor wins when both are supplied. The FTS index is not a separate snapshot;
it is derived from the base tables by triggers, so a rebuild that replays events keeps the index in
sync without an explicit FTS rebuild command. The suppression and redaction tables are operator
decisions that survive the projection rebuild, and the live `NOT IN` filter keeps suppressed nodes out
of both keyword paths. The semantic path is not part of this contract: it has no offset/cursor and no
suppression filter, so the two search surfaces can disagree about which nodes are visible.

## Entry points and the two contracts

`crates/oag-graph/src/search.rs:42-150`, `crates/oag-api/src/handlers.rs:15-32`,
`crates/oag-api/src/human.rs:196-230`, `crates/oag-cli/src/commands.rs:319-357`,
`crates/oag-mcp/src/server.rs:136-165`:

- REST `GET /api/v1/search` with `semantic=1` calls `semantic_search(provider, q, limit.unwrap_or(20))`
  and returns `{"results": ranked}` only. The keyword path calls
  `search_page(q, limit.unwrap_or(20), offset.unwrap_or(0), cursor)` and returns
  `{"results": page.results, "next_cursor": page.next_cursor}`. The API's `SearchQuery.q` is a required
  string; `limit`/`offset`/`cursor` are optional and default to 20/0/absent; `semantic` defaults to
  false. In the semantic branch, `offset` and `cursor` are ignored.
- MCP `graph_search` mirrors this: `semantic: true` calls `semantic_search` with `limit.unwrap_or(20)`
  and returns results only; otherwise `search_page(query, limit.unwrap_or(20), offset.unwrap_or(0),
  cursor)` and returns results plus `next_cursor`. The MCP `SearchParams.query` is required;
  limit/offset/cursor are optional.
- The CLI `oag search` resolves the config `search.semantic_enabled`; `--semantic` forces it. The
  semantic branch calls `semantic_search(provider, query, limit)` and prints the results array; it
  ignores `offset`/`cursor`. The keyword branch calls `search_page(query, limit, offset, cursor)` and
  prints `{"results": ..., "next_cursor": ...}`.
- The Human Interface `/ui/search` uses the offset-only `search` path with a fixed page size of 50 and
  the caller's offset (default 0); it does not use `search_page`, does not accept a cursor, and computes
  `has_next` as `results.len() == 50`. Its `SearchQuery.q` is optional and an empty/blank query renders
  no results.

The semantic/keyword asymmetry is at the surface: the API/MCP/CLI expose `offset`/`cursor` on the
keyword path only; the semantic path accepts `limit` and nothing else. The human UI exposes only
`offset`. The `search_page` cursor-wins rule is in the service, so REST and MCP cannot drift; the human
UI does not implement the cursor contract at all.

## Offset path: sanitize, FTS5 rank, `LIMIT`/`OFFSET`

`crates/oag-graph/src/search.rs:27-68` and `crates/oag-storage/src/repo/nodes.rs:157-188`:

- `sanitize_fts_query` replaces every character that is not alphanumeric or whitespace with a space,
  splits on whitespace, double-quotes each word, and joins the quoted words with spaces. An empty
  result is returned as an empty `Vec` (offset path) or an empty `SearchPage` (cursor path). The
  sanitized string is passed as a bound parameter; the SQL text is static. The sanitizer is aimed at
  FTS5 operators/column filters and syntax errors, not at SQL injection (the binding handles SQL).
  The doc comment says it closes any SQL-injection surface; the binding is the SQL-injection control,
  and the sanitizer is the FTS-query control.
- `GraphService::search` clamps `limit` to `0..1000` and `offset` to `>=0`, then calls
  `nodes::search` with the sanitized query, limit, and offset. The clamp is at the service layer, not
  the repo. The repo's `search` comment says `OFFSET` without `LIMIT` is a syntax error and that the
  service clamps both; a direct repo caller passing a negative limit would hit SQLite's negative-LIMIT
  unlimited behavior. The service is the layer every inspected surface calls through for keyword
  search.
- `nodes::search` joins `nodes_fts` to `nodes` on `nodes.rowid = nodes_fts.rowid`, requires
  `nodes_fts MATCH ?`, excludes `nodes.node_id NOT IN (SELECT node_id FROM search_suppressions)`,
  orders by `rank, nodes.node_id`, and applies `LIMIT ? OFFSET ?`. The FTS table has
  `name`, `description`, and `canonical_identifier` columns; the MATCH has no column filter, so it
  searches all three. `rank` is FTS5 bm25; the `node_id` tie-breaker makes the order total. The result
  is `Vec<Node>`; the `rank` is not returned by the offset path.
- The offset path is the static paging contract: a caller can jump to `offset` rows from the start. It
  is not stable under insertion because bm25 ranks are computed from the current corpus. The spec/07
  records that inserting a document preserves the relative order of existing matches but moves their
  ranks; the code's `search_after` doc repeats the measured insertion example. The offset test
  `search_pages_through_results_with_an_offset` walks 12 fixed matches with pages of 5 and asserts
  disjointness/order/coverage and that a negative offset behaves like 0 and an offset past the end is
  empty; it does not insert during the walk. The `search_after` test
  `search_cursor_walk_covers_every_match_once_across_an_insertion` is the insertion test.
- The `search_page` offset path calls `search` and offers a next cursor when the returned page is full
  (`results.len() == limit.max(0)`), using the last node id. It does not fetch one extra row, so a full
  page at the exact end of the result set still offers a cursor; the next page is empty. The offset
  path's `next_cursor` is a "may be more" signal, not a proof. The cursor path below is the accurate
  one. With `limit = 0`, the offset path returns an empty page and no next cursor (there is no last
  row to name); the cursor path with `limit = 0` fetches one row, sees whether any exists, truncates to
  zero, and also returns no next cursor. The clamp permits `0`, and `0` is a terminal empty page, not a
  page of zero-width results that can be advanced.

## Cursor path: a row id, not a rank

`crates/oag-graph/src/search.rs:100-150`, `crates/oag-storage/src/repo/nodes.rs:204-311`:

- `SearchCursor` is `{ node_id: NodeId }`; `encode` is the node id's 64 hex digits and `decode` parses
  that hex. It is opaque to callers and names a row, not a rank and not a query hash. The service
  passes it to `nodes::search_after`.
- `search_after` sanitizes, clamps `limit`, sets `fetch = limit.saturating_add(1)`, decodes the cursor
  (a malformed token becomes `None`), and calls the repo with the fetch limit. It records latency,
  computes `has_more = rows.len() > limit`, truncates to `limit`, and sets `next_cursor` from the last
  returned row only when `has_more`. The extra fetch is what distinguishes the last page from a full
  page without a second query.
- The repo `search_after` first resolves the cursor row's current rank with `current_rank`: a query
  `SELECT nodes_fts.rank ... WHERE nodes_fts MATCH ? AND nodes.node_id = ?`. If the cursor row no
  longer matches (deleted, or its text changed so the query no longer hits it), the result is `None`.
  The boundary is `(None, cursor_id)`; the query's `WHERE ? IS NULL OR search_rank > ? OR
  (search_rank = ? AND node_id > ?)` then returns the first page, because the first bind is NULL. A
  malformed cursor is handled before the query by `decode`; either way, a stale cursor restarts rather
  than erroring.
- With a valid cursor, the subquery selects `nodes.*` plus `nodes_fts.rank AS search_rank` from the FTS
  join with the MATCH and the live suppression filter; the outer filter keeps rows after the boundary
  in `(search_rank, node_id)` order. The boundary is the cursor row's *current* rank, not the rank
  stored when the page was served, so an insertion that shifts all ranks does not shift the boundary.
  The `search_rank > boundary` / `(= boundary AND node_id > boundary_id)` predicate excludes the cursor
  row itself and the rows before it. The query orders by `search_rank, node_id` and limits to the fetch
  count. The service returns `(Node, rank)` pairs but discards the rank; the next cursor is the last
  node id. The next call re-resolves that id's current rank, so the boundary moves with the data.
- A cursor from a different query is not detected. If the named node does not match the new query,
  `current_rank` returns `None` and the walk restarts; if it happens to match, the service treats it
  as the boundary and resumes after that row. The cursor has no query hash, so there is no way to tell
  the two cases from the token alone. The spec/07 says a cursor from a different query is not detected
  and the result is the same restart; the code path also allows the matching-row resume.
- Reordering: the code's doc (`nodes.rs:201-203`) says a corpus change that moves a row across the
  boundary can make a row repeat or skip; no pagination scheme can survive the ordering itself changing.
  The insertion-above-boundary case is different: the new row does not move the last seen row's current
  rank, so the walk can cover the rows visible when it started without repeating them. The test
  `search_cursor_walk_covers_every_match_once_across_an_insertion` seeds 11 matches, inserts a new
  match that outranks the first page, continues with the cursor, asserts no duplicate ids and that the
  11 rows visible at the start are covered exactly once, and explicitly says the late arrival is
  legitimately absent. It does not test a reorder of existing rows.
- The spec/07 says the cursor guarantees a walk never repeats a row it has already seen. The code's
  own doc is narrower: the moving boundary guarantees no repeat for the insertion-above case and
  survives corpus-wide rank shifts, but a reorder across the boundary can repeat or skip. The
  implemented behavior is the moving-boundary contract; the spec's stronger "never repeats" sentence
  is not what the code can guarantee under arbitrary reordering. The `search_after` test covers the
  insertion case, not a reorder.

The two cursor forms are the same wire format: the offset path's `next_cursor` is the last node id of a
full page; the cursor path's `next_cursor` is the last node id of a page when `limit + 1` rows were
fetched. Both are `SearchCursor` hex. A caller can switch from the offset path to the cursor path
mid-walk because the offset path offers a cursor when the page is full; the cursor path is the one with
the accurate has-more and moving boundary.

## FTS maintenance: triggers, rebuild, and operator tables

`crates/oag-storage/migrations/0001_init.sql:165-221`,
`crates/oag-storage/src/repo/rebuild.rs:18-43`, `crates/oag-graph/src/rebuild.rs:31-82`:

- `nodes_fts` is an FTS5 external-content table over `nodes` (`content='nodes'`,
  `content_rowid='rowid'`) with columns `name`, `description`, and
  `canonical_identifier`. The schema comment explains that canonical identifier is included because
  most nodes created as an assertion's subject/object have no name/description yet; without it, a node
  created from a canonical URL would be unfindable by any search term. Three triggers keep the index in
  sync: `nodes_fts_ai` inserts the new row, `nodes_fts_ad` deletes the old row using the FTS5 delete
  command, and `nodes_fts_au` deletes the old row and inserts the new one. The `evidence_fts` table has
  the same shape over `evidence` (`title`, `excerpt`, `uri`) with `evidence_fts_ai/ad/au`.
- `clear_projection_tables` deletes the base tables in child-first order: `evidence`, `observations`,
  `assertion_disputes`, `assertion_retractions`, `assertion_supersessions`, `assertions`, `actor_keys`,
  `node_aliases`, `edges`, `actors`, `nodes`. It does not delete the FTS virtual tables, and it does
  not delete `search_suppressions`, `redactions`, `actor_identity_uri_redactions`, the peer tables, or
  `node_authority`. The delete of `nodes`/`evidence` fires the corresponding `..._ad` triggers, so the
  FTS index is updated as the base tables are emptied. The rebuild then replays the event log in
  insertion order; each projected node/evidence insert fires the `..._ai` triggers. Redactions are
  reapplied after replay: evidence redaction is an `UPDATE evidence SET title=NULL, excerpt=NULL`, which
  fires the `evidence_fts_au` trigger, and actor identity-URI redaction updates `actors` (not FTS).
- `rebuild_projection` wraps the clear, the replay, and the redaction reapplication in one
  `BEGIN IMMEDIATE` transaction and commits at the end. A failure rolls back the whole rebuild, including
  the FTS index changes; the FTS index is derived and is not separately rebuilt or counted in
  `RebuildSummary` (which has `events_replayed`, `redactions_reapplied`, and
  `actor_redactions_reapplied`). The rebuild is safe against a live server per its doc (SQLite's
  busy timeout serializes writers) but is a long write transaction that can stall readers/writers; it
  is best run with the server stopped. During the transaction, readers see the pre-rebuild state until
  commit; after commit, the base tables and the trigger-maintained FTS index reflect the replay.
- The clear list is the same 11 projection tables documented for the authority/redaction rebuilds; the
  FTS virtual tables are external-content views over those base tables, so they are not wiped or
  rebuilt explicitly. The invariant is that the application mutates the base tables through the normal
  `DELETE`/`INSERT`/`UPDATE` paths, which fire the triggers. The clear/replay paths do exactly that. The
  FTS index is not a second source of truth; it is a derived index over `nodes`/`evidence`.
- `search_suppressions` is not in the clear list and is not replayed; it is a durable operator decision.
  The keyword queries apply it as a live `NOT IN` subquery, so suppression survives a rebuild without
  a rebuild-time filter. The `redactions` and `actor_identity_uri_redactions` tables are also not in the
  clear list; the rebuild reapplies them after replay. The suppression commands are admin-gated and
  reversible; `list_suppressed_nodes` is the audit view. The 0376 finding documents the schema and
  live-filter facts; this finding connects them to the rebuild/trigger invariant.
- The evidence FTS is a sibling of `nodes_fts`, but within the inspected `open-agent-graph` source
  no query references `evidence_fts`; the node search uses `nodes_fts` only. The spec/07 describes the
  FTS5 index over evidence title/excerpt/uri, and the schema/triggers maintain it, but the inspected
  keyword-search path is node-only. Whether an evidence search is intended to use that index, or whether
  the index is reserved for another path, is not shown by the inspected query code. The evidence
  redaction update still fires the evidence FTS update trigger, so the index would reflect a redacted
  row (NULL title/excerpt) if something queried it.

## Semantic/keyword asymmetry at the surface

The API/MCP/CLI expose one `semantic` flag. When true, the semantic path is used and the keyword
pagination fields are ignored: `semantic_search` takes only the query and limit, clamps the limit to
`[0,1000]`, and returns a flat result list with no `next_cursor` and no suppression filter. When false,
the keyword path uses `search_page` and returns `next_cursor`; the offset path is available when no
cursor is sent. The human UI is offset-only and fixed at 50. The semantic path's node set is whatever
is in `node_embeddings`; the keyword path's node set is whatever matches the FTS and is not suppressed.
The two paths can therefore return different nodes for the same query even with identical data:
suppressed nodes are in the semantic set (0378) and out of the keyword set, and the ranking is bm25
versus embedding cosine. The `search_page` cursor contract is keyword-only; the semantic path has no
offset/cursor and no "next" cursor.

## Evidence labels

- `Implemented`: the sanitize/token/empty behavior; the `GraphService::search` limit/offset clamps; the
  `nodes::search` SQL (join, MATCH, suppression, order, `LIMIT`/`OFFSET`); the `SearchCursor` node-id
  wire format and decode; `current_rank` and the `search_after` boundary predicate and `limit + 1`
  fetch/has-more logic; the offset path's full-page next-cursor heuristic; the service layer's
  cursor-wins choice; the API/MCP/CLI/human routing and defaults; the FTS schema/triggers; the
  `clear_projection_tables` 11-table list and the exclusion of suppressions/redactions/FTS virtual
  tables; the `rebuild_projection` transaction/replay/redaction reapplication; and the fact that the
  inspected source has no `evidence_fts` query. These are source-level facts; no target test, server,
  migration, or client was run.
- `Documented intent`: the spec/07's historical claim that the negative-`LIMIT` unlimited behavior was
  confirmed live and fixed at the service layer; the spec/07's "cursor guarantees no repeats" sentence;
  the spec/07's evidence-FTS coverage statement; and the test names/claims in `tests.rs` and the spec
  (the tests are source evidence of intended behavior, not executed here).
- `Inferred`: the exact end-of-result behavior of the offset path when the result set is exactly one
  page (the code offers a cursor; the next page would be empty, but the empty next page was not
  executed); the reorder repeat/skip outcome under a moving row (the code doc says it, but no reorder
  test was run); and the claim that the FTS index remains consistent through a rebuild rollback/commit
  (the transaction/trigger facts are implemented; the crash/rollback behavior was not executed).
- `Unknown`: whether the spec's "never repeats" sentence is intended as a universal guarantee or a
  statement limited to corpus-wide shifts; whether the evidence FTS is meant to be queried by an
  evidence search or is reserved; whether the service-layer clamp is the intended boundary rather than
  a repo-level clamp; and whether a cursor from another query that happens to match the new query should
  be rejected rather than treated as a boundary. The suppression/rebuild/recompute semantics are
  `Documented intent` from 0376 and the schema, not re-tested here.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0379a | sanitize, empty query, limit/offset clamp, offset path SQL/order/suppression, next-cursor heuristic | `oag-graph/src/search.rs:27-98`; `oag-storage/src/repo/nodes.rs:157-188` |
| B-0379b | SearchCursor node-id wire format, current_rank, keyset boundary, limit+1/has-more, stale restart, reorder doc, tests | `oag-storage/src/repo/nodes.rs:204-311`; `oag-graph/src/search.rs:100-150`; `oag-graph/src/tests.rs:1319-1451` |
| B-0379c | FTS schema/triggers, clear list/rebuild transaction, suppression/redaction survival, evidence FTS not queried | `oag-storage/migrations/0001_init.sql:165-221`; `oag-storage/src/repo/rebuild.rs:18-43`; `oag-graph/src/rebuild.rs:31-82`; `git grep` for `evidence_fts`/`nodes_fts` |
| B-0379d | API/MCP/CLI/human routing and defaults, semantic/keyword asymmetry | `oag-api/src/dto.rs:138-159`; `oag-api/src/handlers.rs:15-32`; `oag-api/src/human.rs:196-230`; `oag-cli/src/commands.rs:319-357`; `oag-mcp/src/server.rs:136-165`; `oag-mcp/src/params.rs:5-23` |
| B-0379e | spec/07 sanitize/limit/offset/cursor/recompute/CLI/test claims | `spec/07-search.md:6-135` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source inspection only. No target test,
server, migration, or client was run.

## Change since the previously explained commit

Finding 0378 documented the embedding cache/recompute and the semantic read path, including that the
semantic path has no suppression filter, no provider/model validation, and no offset/cursor. This
finding closes the keyword side of the same pair: sanitize and FTS5 ranking, the offset contract, the
cursor contract, the stale/reorder limitations, the full-page next-cursor heuristic, the
trigger-maintained FTS index and rebuild transaction, the suppression/redaction survival, the evidence
FTS consumer gap, and the surface asymmetry. No source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the `search_suppressions` lifecycle and the evidence FTS consumer —
`GraphService::suppress_node_from_search`/`unsuppress_node_from_search`/`list_suppressed_nodes`,
the CLI/MCP admin commands around `redact_suppress_node`/`redact_unsuppress_node`, and whether any
code queries `evidence_fts`; to document who may suppress, whether suppression survives rebuild and
embedding recompute, whether the semantic/keyword asymmetry is intended, and whether the evidence FTS
is dead schema or has an unsearched consumer.
