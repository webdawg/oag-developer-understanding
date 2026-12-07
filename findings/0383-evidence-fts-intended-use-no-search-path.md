# 0383 — Evidence-FTS intended use and the absence of an unsearched evidence-search path

Claim `B-0383`: The evidence FTS is a schema/trigger-only derived
index. `evidence_fts` is an FTS5 external-content table over
`evidence(title, excerpt, uri)` with `ai/ad/au` triggers
(`0001_init.sql:198-221`), but no inspected source query references
`evidence_fts`. The only `MATCH` queries in the inspected source are
the `nodes_fts` queries in `oag-storage/src/repo/nodes.rs` (the
keyword search and the cursor’s `current_rank`); the semantic path
uses embeddings, not FTS. Evidence retrieval is relational, not
full-text: `GraphService::list_evidence(assertion_id)` and
`GraphService::find_sources(node_id)` (plus the API/CLI/MCP/human
read paths that call them) query by assertion id or traverse a
node’s edges to collect evidence. There is no evidence
full-text/search-by-title/excerpt/uri endpoint, tool, or CLI command
in the inspected source. The `redact_evidence` update nulls
`title`/`excerpt` and fires the evidence update trigger; the rebuild
replays evidence and reapplies redactions, so the index would reflect
a redacted row if anything queried it, but nothing does. The schema
comment’s claim that FTS5 covers evidence title/excerpt/uri is a
documented design statement, not an implemented search path. The
other five inspected repositories have no `evidence_fts` hits, so
there is no unsearched evidence-search path in the cross-repo
surface either; the index is open-agent-graph-specific. The
intended use of the evidence FTS (reserved/unbuilt evidence search,
legacy, or accidental unbuilt feature) is `Unknown`; the
no-consumer conclusion is `Implemented` for the inspected branches.
The evidence FTS is not one of the durable operator/fork tables from
0381; it is a derived index with a different lifecycle and no
reapplication count.

## The evidence table and the FTS schema

`crates/oag-storage/migrations/0001_init.sql:109-122,198-221`:

- `evidence` is `(id BLOB PRIMARY KEY, assertion_id BLOB NOT NULL
  REFERENCES assertions(id), evidence_type TEXT NOT NULL, uri TEXT,
  title TEXT, excerpt TEXT, content_hash TEXT, observed_at INTEGER,
  retrieved_at INTEGER, metadata TEXT NOT NULL DEFAULT '{}')`, with
  `idx_evidence_assertion_id` on `assertion_id`. The `id` is the
  `ADD_EVIDENCE` event’s id, the same convention as the redaction
  tombstone’s `event_id`.
- `evidence_fts` is `CREATE VIRTUAL TABLE evidence_fts USING fts5(
  title, excerpt, uri, content='evidence', content_rowid='rowid')`.
  The three triggers are `evidence_fts_ai` (insert), `evidence_fts_ad`
  (delete), and `evidence_fts_au` (delete old + insert new). The
  schema comment at `165-172` says FTS5 covers “node
  name/description/canonical identifier and evidence
  title/excerpt/uri”; the node half is implemented by `nodes_fts` and
  the keyword search, while the evidence half has no query.
- The `evidence_fts` table is external content over `evidence`, so it
  does not duplicate the text; the triggers maintain the index on
  evidence insert/delete/update. The `redact_evidence` update
  (`UPDATE evidence SET title=NULL, excerpt=NULL`) fires
  `evidence_fts_au`, so the index would contain NULL title/excerpt
  for a redacted row if queried. The rebuild clears `evidence` and
  replays the event log, then reapplies redactions; the triggers fire
  during the clear/replay/reapply, so the index would remain in sync
  if anything queried it. The `RebuildSummary` has no evidence-FTS
  count; the FTS is a derived index, not a durable operator/fork
  table (0381).

## No query and no unsearched evidence-search path

`git grep -n evidence_fts origin/main` returns only the schema/trigger
lines at `0001_init.sql:198-221`; no `crates/*/src` file references
the table. The only `MATCH` queries in the inspected source are:

- `oag-storage/src/repo/nodes.rs:178` — `nodes_fts MATCH ?` in
  `nodes::search` (keyword offset path).
- `oag-storage/src/repo/nodes.rs:232` — `nodes_fts MATCH ? AND
  nodes.node_id = ?` in `current_rank` (cursor path).
- `oag-storage/src/repo/nodes.rs:278` — `nodes_fts MATCH ?` inside
  the `search_after` subquery.

The semantic path (`semantic_search`) embeds the query and reads
`node_embeddings`; it does not use FTS. The `evidence_fts` is not
referenced by the evidence repo, the graph service, the API, the
CLI, the MCP, the human UI, or a test. The evidence read paths are
relational:

- `GraphService::list_evidence(assertion_id)` in
  `oag-graph/src/assert.rs:371-380` calls
  `oag-storage/src/repo/assertions.rs:204` (`list_evidence` by
  assertion id). The API `GET /api/v1/assertions/{id}` handler
  (`oag-api/src/handlers.rs:90-123`) calls it and returns the
  assertion plus evidence; the route is in `lib.rs:58`. The human UI
  assertion/node pages call it (`human.rs:341,443`). The CLI `oag
  assertion get` (`commands.rs:379-395`) calls it. The MCP
  `graph_get_assertion` (`server.rs:348-379`) calls it and also
  lists observations/disputes/retractions.
- `GraphService::find_sources(node_id)` in
  `oag-graph/src/sources.rs:23` collects evidence from every
  assertion on edges touching the node; the API `GET
  /api/v1/nodes/{id}/sources` (`lib.rs:53`, handler) and the MCP
  `graph_find_sources` (`server.rs:333-346`) expose it. This is a
  graph traversal, not a text search.
- There is no evidence search by `title`/`excerpt`/`uri` in the
  inspected API/CLI/MCP/human surfaces. The only evidence-specific
  command is redaction (`oag redact evidence`, `POST
  /evidence/{id}/redact`, `graph_redact_evidence`), which is
  Admin-gated and updates the row; it is not a search. The evidence
  FTS’s schema comment describes the intended full-text coverage,
  but the inspected search surface is node-only
  (`GraphService::search` over `nodes_fts`) and the evidence reads
  are by id/traversal. The spec/07 has no `evidence` mention; the
  spec/17 is redaction/suppression. The docs/api evidence endpoints
  are `/assertions/{id}` and `/nodes/{id}/sources`, both
  relational, not a search.

## Cross-repo non-connection

`git grep evidence_fts` across the six inspected branches returns hits
only in open-agent-graph’s `0001_init.sql:198-221`; oag-mesh,
oag-listend, oag-collisions, oag-imagination-random-data-compute, and
data-roads have no hits. The other repositories do not use this
schema/index; any evidence search in them would be a separate
mechanism, not this FTS. The finding is scoped to
open-agent-graph’s `evidence_fts`; it does not infer anything about
uninspected branches or future work.

## Labels and the remaining Unknown

- `Implemented`: the evidence table schema; the FTS external-content
  table and ai/ad/au triggers; the no-`evidence_fts` query across the
  inspected source; the only `MATCH` queries being `nodes_fts`; the
  evidence read paths (`list_evidence` by assertion id and
  `find_sources` by node traversal) and the API/CLI/MCP/human
  surfaces; the redaction update firing the FTS update trigger; the
  rebuild replay/redaction/reapply and the absence of an FTS count;
  and the five other repositories’ no hits. Source-level facts only;
  no target test, server, migration, or client was run.
- `Documented intent`: the schema comment’s “evidence
  title/excerpt/uri” FTS coverage; the spec/07 node-only keyword
  search and its lack of an evidence section; the spec/17
  redaction/suppression scope; and the docs/api evidence endpoints
  being relational. The tests are source evidence of intended
  behavior; none queries `evidence_fts`.
- `Inferred`: that the index is dead, reserved for an unbuilt
  evidence search, or legacy (no query in the inspected branches,
  but no proof about future/other consumers); that a redacted row
  would be excluded or return NULL text if an evidence search used
  the FTS (the update trigger and NULL columns are clear, but no
  evidence search was executed); and that the evidence read paths
  cover all evidence reachable by assertion/node traversal (the
  code paths are clear, but no completeness audit was executed).
- `Unknown`: the intended use of `evidence_fts` (reserved/unbuilt
  evidence search, legacy, or accidental unbuilt feature); whether
  the spec/07’s omission of an evidence search is intentional;
  whether an evidence full-text search is planned outside the
  inspected repositories; whether the index should be dropped or
  left as schema-only; and whether the evidence read paths have any
  unreachable evidence. The finding does not implement or remove the
  index.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0383a | Evidence table schema; FTS external content/triggers; no query; only `nodes_fts` MATCH queries | `0001_init.sql:109-122,198-221`; `git grep evidence_fts`/`MATCH` across `crates/*/src`; `nodes.rs:176-180,229-232,274-279` |
| B-0383b | Evidence read paths by assertion id and node traversal; API/CLI/MCP/human surfaces; no full-text search | `oag-graph/src/assert.rs:371-380`; `oag-storage/src/repo/assertions.rs:204`; `oag-graph/src/sources.rs:23`; `oag-api/src/handlers.rs:90-123`; `oag-api/src/lib.rs:53,58`; `oag-cli/src/commands.rs:379-395`; `oag-mcp/src/server.rs:333-379`; `oag-api/src/human.rs:341,443` |
| B-0383c | Redaction update/rebuild trigger maintenance; no FTS count; other five repos’ no hits | `oag-graph/src/redaction.rs:49-79`; `oag-graph/src/rebuild.rs:53-75`; `oag-storage/src/repo/rebuild.rs:18-43`; `git grep evidence_fts` across six branches; 0381 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` unless a different
source branch is named. Verification: source inspection and
`git grep` only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0382 documented the fork resolver/merge gap. This finding
closes the other item named by the journal after 0380’s correction:
the evidence-FTS intended-use investigation. It records that the
evidence FTS is a schema/trigger-only derived index, that no inspected
source query references it, that the only `MATCH` queries are
`nodes_fts`, that evidence retrieval is relational by assertion id or
node traversal (API/CLI/MCP/human), that there is no unsearched
evidence-search path in the inspected source or the other five
repositories, and that the index’s intended use remains `Unknown`.
It does not change the index. No source head moved; the revision
table is unchanged.

## Next investigation

Named next file/symbol: the evidence retrieval traversal and its
coverage — `GraphService::list_evidence` (`oag-graph/src/assert.rs:
371-380`, `oag-storage/src/repo/assertions.rs:204`),
`GraphService::find_sources` (`oag-graph/src/sources.rs:23`), the API
`/assertions/{id}` and `/nodes/{id}/sources` handlers, the CLI
`oag assertion get`, the MCP `graph_get_assertion`/`graph_find_sources`,
and the human UI evidence views — to document whether the relational
read paths cover every evidence/assertion/edge combination and whether
any evidence is unreachable from the public read surfaces. The
evidence-FTS intended-use remains the separate `Unknown` above; the
next gap is the retrieval traversal, not the FTS schema.
