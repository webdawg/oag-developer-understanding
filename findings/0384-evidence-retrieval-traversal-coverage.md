# 0384 — Evidence retrieval traversal and coverage: node sources vs assertion reads

Claim `B-0384`: Evidence is read by two complementary relational
paths. `GraphService::find_sources(node_id)` returns every
`Evidence` row for every assertion on every edge whose subject or
object is the node: it calls `edges::list_touching` (`OR` on
`subject_node_id`/`object_node_id`), then
`assertions_repo::list_by_edge` per edge, then
`assertions_repo::list_evidence` per assertion. It has no status
filter, no deduplication, no pagination, and no `ORDER BY`; it
returns a flat `Vec<Evidence>` (each `Evidence` includes its
`assertion_id`, but not the edge/node/assertion-status context).
`GraphService::list_evidence(assertion_id)` is
`SELECT * FROM evidence WHERE assertion_id = ?`, also with no status
filter, no order, and no dedup. The API `/nodes/{id}/sources` and
MCP `graph_find_sources` expose the flat node-traversal list; the API
`/assertions/{id}` and MCP `graph_get_assertion` expose the
assertion plus evidence, observations, disputes, and retractions;
the CLI `oag assertion get` exposes the assertion plus evidence only;
the human UI node/assertion pages add rendered views. The
coverage is complete for evidence that is in the projection and
attached to an assertion/edge that is also in the projection: such
evidence is reachable by its assertion id or by either endpoint
node’s `/sources` traversal. A self-loop edge is returned once by
the `OR` query, so a consistent projection does not duplicate its
evidence. The `/nodes/{id}/sources` and `find_sources` include
evidence from retracted/superseded/disputed assertions if those
rows remain, because there is no status filter; the
`/assertions/{id}` shows the assertion status. Evidence read paths
do not apply `search_suppressions` and do not filter redacted
evidence: a suppressed node’s evidence is still returned by
`/assertions/{id}` and `/nodes/{id}/sources`, and redacted evidence
still appears with NULL title/excerpt (the `redactions` tombstone is
separate). The evidence FTS is not used (0383). The only evidence
not reachable by these paths is evidence not in the projection
(e.g. a fork branch not ingested/applied, or an inconsistent
projection with a dangling/missing assertion/edge); fork evidence is
separate in `peer_forks`/`oag peer forks`. The order of
`find_sources`/`list_evidence` is whatever SQLite returns; the
surfaces do not sort or dedupe.

## The two traversals

`crates/oag-graph/src/sources.rs:7-27`,
`crates/oag-graph/src/assert.rs:371-381`,
`crates/oag-storage/src/repo/edges.rs:111-124`,
`crates/oag-storage/src/repo/assertions.rs:117-126,204-213`:

- `find_sources` acquires a connection, calls
  `edges::list_touching(conn, node)`, and for each returned edge
  calls `assertions_repo::list_by_edge(conn, edge.id)`, then
  `assertions_repo::list_evidence(conn, assertion.id)` and extends
  the result. The `edges::list_touching` SQL is
  `SELECT * FROM edges WHERE subject_node_id = ? OR object_node_id
  = ?`; a self-loop matches once, not twice. `list_by_edge` is
  `SELECT * FROM assertions WHERE edge_id = ?`; it has no status
  filter. `list_evidence` is `SELECT * FROM evidence WHERE
  assertion_id = ?`; it has no status filter, no `ORDER BY`, and no
  dedup. The result is concatenated in edge/assertion/evidence
  iteration order. The `Evidence` struct includes `id`,
  `assertion_id`, `evidence_type`, `uri`, `title`, `excerpt`,
  `content_hash`, `observed_at`, `retrieved_at`, and `metadata`
  (`oag-core/src/evidence.rs:69-83`), so the flat list preserves
  the assertion id but not the edge or node id.
- `list_evidence` is the direct assertion read. It has no status
  filter and no order; it returns all evidence rows for the
  assertion, including evidence on assertions whose status is
  retracted/superseded/disputed if the evidence rows remain. The
  `list_by_edge`/`list_evidence` path has no status filter either,
  so the node traversal includes the same historical evidence.
- There is no dedup in `find_sources`. A consistent projection has
  one evidence row per evidence id and one assertion per edge, so
  the same evidence is not returned twice through a normal
  traversal. The `OR` edge query returns a self-loop once; there is
  no UNION or two-query path that would duplicate a self-loop. The
  absence of dedup is still a property: if a caller passes the same
  edge/assertion twice through a different future traversal, the
  current code would duplicate; the present `find_sources` does not
  have that shape.
- The order is not a documented contract. None of
  `list_touching`/`list_by_edge`/`list_evidence` has `ORDER BY`;
  the API/MCP/CLI do not sort. The `Evidence` order is therefore
  the SQLite row/scan order for the projection. The `/nodes/{id}/sources`
  and `graph_find_sources` responses are flat; the `Evidence`
  `assertion_id` lets a caller group by assertion, but the edge/node
  that led to the assertion is not in the response. The
  `/assertions/{id}` view is the per-assertion explainability
  context; the `/nodes/{id}/sources` view is the aggregate.

## The surfaces and their coverage shape

`crates/oag-api/src/handlers.rs:89-128`,
`crates/oag-api/src/lib.rs:45-65`,
`crates/oag-mcp/src/server.rs:333-379`,
`crates/oag-cli/src/commands.rs:379-396`,
`crates/oag-api/src/human.rs:334-355,430-455`:

- API `/api/v1/nodes/{id}/sources` -> `get_node_sources` ->
  `GraphService::find_sources` -> `{"sources": [Evidence, ...]}`.
  It is the single-call node traversal. It does not check
  `search_suppressions`; suppression is a keyword-search filter
  (0379/0380), not an evidence-visibility filter.
- API `/api/v1/assertions/{id}` -> `get_assertion` ->
  `get_assertion` + `list_evidence` + `list_observations` +
  `list_disputes` + `list_retractions` ->
  `{"assertion", "evidence", "observations", "disputes",
  "retractions"}`. This is the detailed per-assertion explainability
  view. It includes evidence even if the assertion is retracted or
  superseded; the assertion object carries its status.
- MCP `graph_find_sources` -> `find_sources` ->
  `{"sources": [...]}`; MCP `graph_get_assertion` ->
  `get_assertion` + `list_evidence` + observations/disputes/
  retractions -> the same detailed object as the API
  `/assertions/{id}`.
- CLI `oag assertion get <id>` -> `get_assertion` +
  `list_evidence` -> `{"assertion", "evidence"}` only; it does not
  include observations/disputes/retractions. The CLI has no
  `node sources` command in the inspected source; the node/edge/assertion
  `get` commands return the object, not the evidence traversal. The
  human UI `/ui/nodes/{id}` builds per-assertion evidence/disputes/
  retractions/last observation from `list_assertions_for_node` and
  `list_evidence`/`list_disputes`/`list_retractions`/
  `list_observations`; `/ui/assertions/{id}` does the same for one
  assertion plus supersession/history. The human views therefore
  provide the context that the flat `/nodes/{id}/sources` omits.
- API `/nodes/{id}/assertions` -> `list_assertions_for_node` ->
  `{"assertions": [...]}`; it lists assertions, not evidence. The
  caller must use `/assertions/{id}` or the evidence traversal to
  get evidence. The human node page includes evidence per assertion;
  the API `/assertions/{id}` is the detailed per-assertion view.
- The evidence read paths do not apply `search_suppressions`. The
  suppression table affects only the keyword `nodes::search`/
  `search_after` `NOT IN` filter (0379/0380). A suppressed node’s
  evidence is still returned by `/assertions/{id}` and
  `/nodes/{id}/sources`; the `/nodes/{id}/assertions` still lists
  its assertions. The evidence read paths do not filter
  redacted evidence either: `redact_evidence` nulls
  `title`/`excerpt` and inserts a `redactions` tombstone, but the
  evidence row remains and these reads return it with NULL text.
  The `redactions` tombstone is the audit record, not a filter in
  these reads. The evidence FTS is not used by any of these paths
  (0383).

## Coverage boundary

The schema is a relational chain: `evidence.assertion_id` ->
`assertions.id` -> `assertions.edge_id` -> `edges.id` ->
`edges.subject_node_id`/`object_node_id` -> `nodes.id`. The evidence
table has a FK to `assertions`; the assertion has a FK to the edge;
the edge has FKs to the two nodes. Every evidence row that is in the
projection and has its assertion/edge/nodes in the projection is
reachable in two ways:

1. By assertion id: `list_evidence`/`/assertions/{id}`/
   `graph_get_assertion`/`oag assertion get`/human assertion page.
2. By either endpoint node: `find_sources`/`./nodes/{id}/sources`/
   `graph_find_sources` starts from a node, takes all edges touching
   it in either direction, and collects evidence from all assertions
   on those edges. The other endpoint node gives the same coverage
   for the same edge.

A self-loop edge touches the node in both directions but the `OR`
query returns the edge once, so the evidence is not duplicated by
the traversal. The traversal includes assertions of every status
because `list_by_edge` and `list_evidence` have no status filter; the
assertion status is visible in the `/assertions/{id}`/MCP
`graph_get_assertion` view but not in the flat `/nodes/{id}/sources`
response (only the evidence’s `assertion_id` is available). The
CLI `oag assertion get` is the only inspected surface that omits the
observations/disputes/retractions that the API/MCP/human views
include; it is still a complete evidence read for one assertion. The
node-assertions endpoint lists assertions but not evidence; the
human node page supplies the per-assertion evidence context.

The boundary is the projection, not the event log. Evidence that was
never ingested/applied (for example a fork branch parked in
`peer_forks`) is not in `evidence` and is not returned by these
paths; the fork evidence is separate and is read by `oag peer
forks`. Evidence whose assertion/edge is missing from the projection
would also be unreachable from these paths, though the FKs and the
rebuild/replay normally keep the projection consistent; a
manual/inconsistent database could violate that assumption. The
`rebuild_projection` replays the event log and reapplies redactions;
if the ADD_EVIDENCE event is in the log, the evidence returns. The
`redact_evidence` update leaves the evidence row with NULL
title/excerpt, so the evidence is still reachable but no longer
contains the free text; the `redactions` tombstone is the record of
that. The `search_suppressions` table does not hide evidence through
these paths; it only filters the keyword node search.

## Evidence labels

- `Implemented`: the `find_sources` edge/assertion/evidence traversal;
  the `OR` `list_touching` query and self-loop-once behavior;
  `list_by_edge`/`list_evidence` with no status filter/order/dedup;
  the `Evidence` fields and the flat-list shape (assertion id but no
  edge/node context); the API/MCP/CLI/human surfaces and their
  differing context (flat sources vs per-assertion
  evidence+observations+disputes+retractions vs CLI
  assertion+evidence only); the absence of suppression/redaction
  filters in these reads; the `redact_evidence` NULL update and the
  separate `redactions` tombstone; the projection/event-log boundary
  and the fork-evidence separation. Source-level facts only; no
  target test, server, migration, or client was run.
- `Documented intent`: the spec section 81 explainability requirement
  and the docs/api descriptions of `/nodes/{id}/sources` and
  `/assertions/{id}`; the human-UI evidence views; the test claims
  for the read paths (source evidence, not executed).
- `Inferred`: that the coverage is complete for all projection
  evidence (the FK/relational chain and the two read paths imply
  it, but no exhaustive property/test was executed); that a
  self-loop is returned once and does not duplicate evidence (the
  `OR` query is clear; no self-loop traversal was executed); that
  redacted/suppressed evidence is still returned with NULL/visible
  fields (the read paths do not filter, but no redaction/suppression
  read traversal was executed); and that evidence not in the
  projection is unreachable from these paths (the projection/event-log
  boundary is clear, but no fork/orphan read was executed).
- `Unknown`: whether the flat `/nodes/{id}/sources` should include
  edge/assertion-status context; whether the CLI `oag assertion get`
  should include observations/disputes/retractions like the API/MCP;
  whether the evidence read paths should filter redacted or
  suppressed evidence (they currently do not); whether the
  unspecified order is intentional; and whether any evidence is
  unreachable from the public read surfaces in a real deployment
  (the projection/event-log boundary and fork evidence are the
  known gaps, but no exhaustive deployment audit was run).

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0384a | `find_sources` traversal, `OR` list_touching/self-loop, no status/order/dedup, flat Evidence list | `oag-graph/src/sources.rs:7-27`; `oag-storage/src/repo/edges.rs:111-124`; `oag-storage/src/repo/assertions.rs:117-126,204-213`; `oag-core/src/evidence.rs:69-83` |
| B-0384b | API/MCP/CLI/human surfaces and their differing context; suppression/redaction not filtered | `oag-api/src/handlers.rs:89-128`; `oag-api/src/lib.rs:45-65`; `oag-mcp/src/server.rs:333-379`; `oag-cli/src/commands.rs:379-396`; `oag-api/src/human.rs:334-355,430-455`; 0379/0380 |
| B-0384c | Coverage boundary: projection/event-log, fork evidence separate, evidence FTS unused, rebuild/reapply | `0001_init.sql:109-122`; `oag-graph/src/rebuild.rs:53-75`; `oag-storage/src/repo/rebuild.rs:18-43`; 0383 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` unless a different
source branch is named. Verification: source inspection and
`git grep` only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0383 established that the evidence FTS is a
schema/trigger-only index and that evidence reads are relational. This
finding closes the journal’s named retrieval-traversal item: it
documents the `find_sources` edge/assertion/evidence traversal and
the `list_evidence` direct read, the `OR` self-loop-once behavior,
the absence of status/order/dedup, the flat `Evidence` list and the
per-assertion vs CLI/human context differences, the API/MCP/CLI/human
surfaces, the suppression/redaction non-filtering, the
projection/event-log coverage boundary, and the fork-evidence
separation. It does not implement a resolver, a search, or a
context-enrichment change. No source head moved; the revision table
is unchanged.

## Next investigation

Named next file/symbol: the evidence read-path context/parity and
ordering — `GraphService::find_sources`/`list_evidence`, the API
`get_node_sources`/`get_assertion`, the MCP
`graph_find_sources`/`graph_get_assertion`, the CLI
`oag assertion get`, and the human evidence views — to document
whether the flat `/nodes/{id}/sources` should include
edge/assertion-status context, whether the CLI should include
observations/disputes/retractions like the API/MCP, whether the
unspecified order is intentional, and whether the read paths should
filter redacted/suppressed evidence. That is the remaining
read-surface follow-up after 0384; the evidence-FTS intended-use
remains the separate `Unknown`.
