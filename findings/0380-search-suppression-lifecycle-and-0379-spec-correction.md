# 0380 — Correction to 0379's spec/07 evidence-FTS citation, plus the search-suppression lifecycle

Claim `B-0380`: Correction first. Finding 0379 said the spec/07
describes the evidence FTS. It does not. `spec/07-search.md` has no
`evidence` mention; its keyword-search section is node-only over
`nodes_fts` (`name`/`description`/`canonical_identifier`). The
evidence FTS appears only in `0001_init.sql:165-221` (schema comment,
virtual table, and triggers). 0379's conclusion that no inspected
source queries the evidence FTS stands; only its spec attribution is
wrong. This finding is a correction plus the suppression lifecycle:
suppression is a local, reversible, Admin-gated overlay table, not an
event. `search_suppressions(node_id, suppressed_at)` has no FK to
`nodes`, is excluded from the projection wipe, and survives rebuild;
the two keyword search paths apply it with a live `NOT IN`, while the
semantic path does not. `suppress` is `INSERT OR IGNORE` (first
`suppressed_at` wins, repeat is a no-op), `unsuppress` is a `DELETE`
(no-op if absent), and `list_all` returns every row with no node join,
so a suppression of an unknown/missing node id is accepted and
remains in the audit list while being inert for search. The CLI
suppression commands use a synthetic admin and no `--force`
(evidence/actor redactions do require `--force`); the API/MCP require
real admin and have no `--force`; the combined list is
`{"redactions": [...], "suppressed_nodes": [...],
"actor_redactions": [...]}`. Separately, `evidence_fts` and its
triggers are maintained by evidence insert/delete/update, but no
inspected source query references it: `GraphService::search` uses
`nodes_fts` only, and the other five source branches have no
`evidence_fts` hits. It is a maintained-but-unqueried index in the
inspected system.

## Correction to 0379

`git grep -n -i evidence origin/main:spec/07-search.md` returns no
lines. The file's headings are keyword search, semantic search, the
`limit` fix, the `offset` pagination, the `cursor` keyset section,
recomputing embeddings, the CLI surface, and tests (`6-135`); the
keyword section at `6-32` is explicitly over
`nodes.name`/`description`/`canonical_identifier`. The evidence FTS
mention is in the migration comment at
`0001_init.sql:165-172` ("node name/description/canonical identifier
and evidence title/excerpt/uri") and the `evidence_fts` definition
at `198-221`; it is not in spec/07. 0379's B-0379e row cited
"spec/07 ... evidence-FTS coverage statement"; that citation is
wrong. 0379's conclusion — no inspected source query references
`evidence_fts` — remains correct, and the 0379 finding is not
rewritten. The correction is this finding.

## Suppression lifecycle: schema and repo

`crates/oag-storage/migrations/0006_redactions.sql:20-31`,
`crates/oag-storage/src/repo/search_suppressions.rs:19-64`,
`crates/oag-graph/src/redaction.rs:89-96,150-168`:

- `search_suppressions` is `(node_id BLOB PRIMARY KEY,
  suppressed_at INTEGER NOT NULL)`. It deliberately has **no foreign
  key to `nodes`**. The schema comment explains: `nodes` is wiped and
  replayed by `oag rebuild`, and a FK would make that delete fail
  with a constraint violation for as long as any suppression row
  survives rebuild, which it must by design. This is the same
  no-FK reasoning as `actor_identity_uri_redactions` (actors are
  wiped/replayed) and the opposite of `redactions.event_id`, which
  has an FK to `events` because the event log is never wiped. The
  0375/0376 findings document those two sides; 0380 documents the
  suppression side.
- `suppress` is
  `INSERT OR IGNORE INTO search_suppressions (node_id, suppressed_at)
  VALUES (?, ?)`. `unsuppress` is
  `DELETE FROM search_suppressions WHERE node_id = ?`. `list_all`
  selects `node_id, suppressed_at` and maps each row to
  `SuppressedNode { node_id, suppressed_at }`. `is_suppressed` is a
  separate `SELECT 1` helper. The service
  `list_suppressed_nodes` (`redaction.rs:92-96`) calls
  `list_all` under `auth.require(Permission::Admin)`; `suppress_node_from_search`
  (`150-159`) and `unsuppress_node_from_search` (`161-168`) also
  require Admin and call the repo functions with no node lookup,
  no existence check, and no event.
- `suppress` is idempotent by SQL: a repeat is ignored, so the
  existing row and its original `suppressed_at` are retained; the
  test suppresses twice with different timestamps and asserts only
  the boolean (`search_suppressions.rs:81-98`). The repo `suppress`
  takes `self.now()` from the service; the table has no reason,
  actor, scope, or expiry. `unsuppress` returns `Ok(())` even when
  the row is absent; there is no "not suppressed" error. `list_all`
  has no `ORDER BY` and no join to `nodes`, so its order is not a
  documented contract and a suppression row whose node is missing is
  still listed.
- The service doc frames the contrast: suppression hides a node from
  `search` only; the node, its edges, and its assertions are
  untouched; `unsuppress` fully reverses it. Evidence redaction is
  the stronger, irreversible, `--force`-guarded operation that blanks
  title/excerpt and writes an `AlreadyRedacted` tombstone with an FK
  to `events` (`redaction.rs:1-16,49-79`; `0006_redactions.sql:14-18`).
  Suppression is not a data-minimization control; the spec/17 calls
  it a UI-layer omission, not privacy (`spec/17:36-41`).

## Lifecycle edges and the search application

`crates/oag-storage/src/repo/nodes.rs:157-188,252-281`,
`crates/oag-storage/src/repo/rebuild.rs:18-43`,
`crates/oag-graph/src/rebuild.rs:41-82`:

- Both keyword paths apply the live filter:
  `nodes::search` and `nodes::search_after` each include
  `AND nodes.node_id NOT IN (SELECT node_id FROM search_suppressions)`.
  The semantic path does not; it reads `node_embeddings` and
  resolves nodes (0378). The suppression is therefore a keyword-path
  filter, not a global node visibility control: direct
  resolve/get-node/edges/assertions still see the node (the graph
  test asserts this), and the semantic path can still return a
  suppressed node if it has an embedding.
- The table is not in `clear_projection_tables`'s 11-table list; the
  rebuild clears `nodes`/`evidence` and replays events, but leaves
  `search_suppressions` in place. The `NOT IN` filter is live, so a
  replayed node with a suppressed id is still excluded. The graph
  test `search_suppression_survives_rebuild` suppresses a node,
  rebuilds, and asserts the search is still empty; the source test
  is evidence of intended behavior, not executed here. The
  `recompute_embeddings` command clears only `node_embeddings`
  (0378); it does not touch `search_suppressions`, so the suppression
  row survives and the keyword filter still applies. The semantic
  path still does not filter it.
- The table is local-only and is not an event: it is not written to
  `events`, not signed, not replicated, and not part of a rebuild
  replay. The 0376/0379 findings record the local-only/no-distributed-
  erasure scope. Other peers do not know about the suppression; a
  backup of this database contains the table, while a rebuild from a
  different database/event log without the row does not. The table is
  a durable operator overlay, not a derived projection and not a
  replicated decision.
- Unknown/missing node ids: the service and repo perform no node
  existence lookup. An admin can suppress an arbitrary 64-hex node id
  that has no row; the insert succeeds, the list shows it, and the
  `NOT IN` filter excludes nothing because there is no matching node.
  The code path is visible, but no inspected test suppresses a
  missing id as an admin; the API/MCP non-admin tests use a fake
  `"0".repeat(64)` id only to prove the admin gate. The stale-list
  behavior (a suppression of a node deleted later is still listed
  but inert for search) follows from `list_all` having no join; it
  is not asserted. The 0376 finding's suppression edge (no
  unknown-node error, stale row still listed) is consistent with
  these lines; 0380 records the lifecycle explicitly.

## Surfaces: who may suppress, and what `--force` is for

`crates/oag-cli/src/main.rs:320-338,649-659`,
`crates/oag-cli/src/commands.rs:563-655`,
`crates/oag-api/src/lib.rs:95-105`, `crates/oag-api/src/redaction.rs:40-88`,
`crates/oag-mcp/src/server.rs:612-677`:

- CLI: `oag redact suppress-node <id>` and
  `oag redact unsuppress-node <id>` parse a node id, build a
  synthetic local-operator `AuthContext` carrying `Permission::Admin`
  (not persisted/looked up), and call the service. They do not take
  `--force`. `oag redact list` calls
  `list_redactions`/`list_suppressed_nodes`/`list_actor_redactions`
  and prints the three-array JSON. By contrast,
  `redact_evidence` and `redact_actor_identity_uri` require
  `--force` and print an irreversible/local-only warning. The
  suppression commands print a reversibility note. The CLI's trust
  boundary is filesystem access to the data directory.
- REST: `POST /api/v1/nodes/{id}/suppress` and
  `POST /api/v1/nodes/{id}/unsuppress` parse the node id and call
  the service with a real authenticated `AuthContext`; there is no
  `--force` and no warning. `GET /api/v1/redactions` calls the three
  list methods and returns the combined JSON. The routes and
  handlers are in `oag-api`'s `redaction` module; the route table is
  in `lib.rs`.
- MCP: `graph_suppress_node`, `graph_unsuppress_node`, and
  `graph_list_redactions` are the corresponding tools; they parse
  the node id / list the three arrays and use the real MCP
  authentication. There is no `--force` or warning. The tool
  descriptions say suppression is fully reversible and the list is
  the audit view.
- All three surfaces inherit the `Permission::Admin` check from the
  service; there is no separate authorization. The API non-admin
  test posts to `/api/v1/nodes/000.../suppress` with a non-admin
  key and expects `403`; the MCP non-admin test calls
  `graph_suppress_node` with a fake id and expects an error. The
  admin round-trip tests suppress a real node, list it, unsuppress,
  and list empty. The CLI test suppresses through the CLI helper,
  lists, unsuppresses, and lists empty.
- The spec/17 records the listing fix (`list_all`,
  `GraphService::list_suppressed_nodes`, folded into
  `oag redact list`'s output) and the live verification claims:
  a non-admin key gets `403`, an admin redact returns `200` then
  `409` on repeat, title/excerpt blank while `uri` survives, and the
  suppress/unsuppress round trip changes `GET /search` counts. Those
  are `Documented intent`/spec claims; the tests are source evidence,
  and no server was run for 0380. The code facts (Admin check,
  insert/delete/list, no force, combined JSON) are `Implemented`.

## Evidence FTS: maintained but not queried

`crates/oag-storage/migrations/0001_init.sql:198-221` and the
`git grep` across the six inspected branches:

- `evidence_fts` is an FTS5 external-content table over `evidence`
  (`title`, `excerpt`, `uri`, `content='evidence'`,
  `content_rowid='rowid'`) with `evidence_fts_ai/ad/au` triggers.
  The same pattern as `nodes_fts` maintains the index on evidence
  insert/delete/update. The `redact_evidence` update
  (`UPDATE evidence SET title=NULL, excerpt=NULL`) fires the update
  trigger, so the index would reflect NULL title/excerpt if queried.
  The rebuild replays evidence and reapplies redactions, so the
  triggers would maintain it across rebuild.
- However, `git grep -n 'evidence_fts'` across
  `origin/main`/`origin/master` of all six inspected source
  branches returns hits only in open-agent-graph's
  `0001_init.sql:198-221`; no query in any inspected repo references
  the table. `GraphService::search` and the repo `nodes::search`/
  `search_after` query `nodes_fts` only. The semantic path uses
  embeddings, not FTS. The `evidence_fts` table/triggers are thus
  schema/trigger maintenance with no inspected consumer. The
  schema comment and the 0379 finding's "no consumer" conclusion
  stand; the 0379 attribution to spec/07 is the correction. The
  spec/07 has no evidence-FTS statement; the only spec-like
  description is the migration comment. Whether the table is dead
  schema, reserved for an unsearched evidence search, or legacy is
  not shown by the inspected source; the other five repos have no
  hits, but absence in these branches is not proof about future or
  unmerged consumers.

## Evidence labels

- `Implemented`: the `search_suppressions` schema/no-FK rationale;
  `suppress`/`unsuppress`/`list_all`/`is_suppressed`; the service
  Admin checks and the absence of a node lookup/event; the
  `INSERT OR IGNORE` first-row/no-op and `DELETE` no-op behavior; the
  `list_all` no-join/no-`ORDER BY` shape; the live `NOT IN` in both
  keyword paths; the table's absence from the clear list and the
  rebuild transaction; the CLI/API/MCP routes/handlers/tools and the
  Admin/synthetic-admin distinction; the `--force` asymmetry;
  the combined list JSON; the evidence FTS schema/triggers; and the
  no-`evidence_fts` query across the six inspected branches.
  Source-level facts only; no target test, server, migration, or
  client was run.
- `Documented intent`: the spec/17 listing fix, the spec/17
  live-verification claims, the spec/17 no-FK/rebuild explanation,
  the spec/17 "UI-layer omission, not data minimization" framing,
  the spec/17 `--force`-is-not-security-boundary statement, and the
  test names/claims (the tests are source evidence of intended
  behavior).
- `Inferred`: an admin can suppress a missing/unknown node id and the
  row remains in the list while being inert for search (the code has
  no existence check and the list has no join, but no admin
  unknown-id test was run); the stale-suppression-after-delete
  lifecycle; the repeat-suppress timestamp retention (the SQL is
  explicit but the test does not assert the timestamp); the evidence
  FTS being dead/reserved/legacy (no query in the inspected branches,
  but no proof about future/other consumers).
- `Unknown`: whether suppression of a missing node id should be
  rejected; whether the audit list should join/filter missing nodes
  or keep them; whether the first-wins `suppressed_at` is intended;
  whether suppression should be replicated or is intentionally
  local-only; whether the API/MCP should have a `--force` or a
  warning; whether the evidence FTS is meant for an evidence search
  or is reserved/legacy; and whether the spec/17 live verification
  still holds at the current head.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0380a | Correction: spec/07 has no evidence FTS mention; evidence FTS is schema/trigger-only | `spec/07-search.md:1-135` (no `evidence`); `oag-storage/migrations/0001_init.sql:165-221`; `git grep` across six branches |
| B-0380b | Suppression schema/no-FK, repo ops, Admin service methods, list no-join/no-order, idempotence/no-op | `oag-storage/migrations/0006_redactions.sql:20-31`; `oag-storage/src/repo/search_suppressions.rs:19-64`; `oag-graph/src/redaction.rs:89-96,150-168` |
| B-0380c | Live keyword `NOT IN` in both paths, rebuild exclusion/transaction, recompute non-touch, semantic asymmetry | `oag-storage/src/repo/nodes.rs:157-188,252-281`; `oag-storage/src/repo/rebuild.rs:18-43`; `oag-graph/src/rebuild.rs:41-82`; 0378/0379 |
| B-0380d | CLI/API/MCP surfaces, synthetic vs real admin, no `--force` for suppression vs `--force` for evidence/actor redactions, combined list, tests/spec | `oag-cli/src/main.rs:320-338,649-659`; `oag-cli/src/commands.rs:563-655`; `oag-api/src/lib.rs:95-105`; `oag-api/src/redaction.rs:40-88`; `oag-mcp/src/server.rs:612-677`; `spec/17-redaction-and-suppression.md:36-159` |
| B-0380e | Evidence FTS schema/triggers, redaction update trigger, no query in any inspected repo, node search uses `nodes_fts` | `oag-storage/migrations/0001_init.sql:198-221`; `oag-storage/src/repo/nodes.rs:176-180,275-279`; `git grep` across six branches; 0379 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` unless a different
source branch is named. Verification: source inspection and
`git grep` only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0379 documented the keyword pagination/cursor contract, the
trigger-maintained FTS index, the rebuild transaction, the evidence-FTS
no-query conclusion, and the semantic/keyword surface asymmetry. This
finding (a) corrects 0379's false attribution of the evidence FTS to
spec/07 — spec/07 has no evidence mention — while preserving 0379's
no-consumer conclusion; and (b) closes the suppression lifecycle:
the no-FK overlay, idempotent `INSERT OR IGNORE`/`DELETE` no-op,
no-join audit list, rebuild/recompute survival, local-only scope, the
Admin-gated CLI/API/MCP surfaces, the `--force` asymmetry, the
combined list, and the evidence-FTS maintained-but-unqueried
boundary. No source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the durable-operator-table set as a whole —
`redactions` (FK to `events`, irreversible, `--force`, already-redacted
error), `actor_identity_uri_redactions` (no FK to `actors`, rebuild
reapplication), `search_suppressions` (no FK to `nodes`, live keyword
filter, rebuild-surviving), and `peer_forks` (durable fork evidence,
separate migration) — to audit the table invariants, the rebuild
reapplication counts, and the FK/no-FK asymmetry in one place, and
to resolve the evidence-FTS intended-use question (`evidence_fts` and
any unsearched evidence-search path) after 0380's correction.
