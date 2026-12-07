# 0376 — Evidence redaction and search suppression: durable tombstones, rebuild reapplication, and what they do not change

Claim `B-0376`: evidence redaction blanks only `evidence.title` and
`evidence.excerpt` on the local projection row and records a durable
`redactions` tombstone keyed by the `ADD_EVIDENCE` event id; the
signed event, evidence type, URI, content hash, and timestamps are
untouched, and the evidence still contributes to
`evidence_strength`/source grouping because those computations use
type/URI/content hash, not the blanked free text. Search suppression
inserts a durable `search_suppressions` row and excludes the node
only from `nodes::search` via a live `NOT IN` SQL filter; the node,
its edges, and its assertions remain directly retrievable, and
`unsuppress` reverses it. Both are Admin-gated local operator
decisions, excluded from `clear_projection_tables`; evidence redactions
are reapplied after rebuild replay, while suppressions survive
because they are never wiped. Neither is a distributed erasure or a
privacy guarantee against replicated copies/backups.

## Why it matters

The two interventions are often described as "removing" data. The
code is more precise: evidence redaction removes free text from the
local projection but keeps the evidence row and its metadata, so the
evidence still counts for corroboration; search suppression hides a
node only from one search query, not from the graph or direct reads.
Both are durable local operator decisions that survive rebuild by
design. The evidence tombstone has an FK to `events` because the
event log is the immutable source of truth and is never wiped; the
suppression and actor-redaction tables deliberately have no FK to
`nodes`/`actors` because those projections are wiped and replayed.
The rebuild reapplication counts distinguish evidence and actor
redactions; suppressions need no reapplication because they survive.
The practical privacy boundary is local-only: no peer is told, and
an earlier backup or another peer's copy still contains the data.

## Evidence redaction

`oag-graph/src/redaction.rs:39-87`,
`oag-storage/src/repo/assertions.rs:186-202`,
`oag-storage/src/repo/redactions.rs:1-57`, and
`0006_redactions.sql:7-18`:

1. `redact_evidence(auth, evidence_id, reason)` requires
   `Permission::Admin` and a reason of at most 2048 bytes
   (`MAX_REASON_LEN`, the shared limit). It opens
   `BEGIN IMMEDIATE` (read-then-write; a deferred transaction could
   hit `SQLITE_BUSY_SNAPSHOT`).
2. It checks `redactions_repo::exists(evidence_id)`; a tombstone
   already present returns `GraphError::AlreadyRedacted(evidence_id)`
   before touching the evidence row or inserting anything.
3. It calls `assertions::redact_evidence`, which is
   `UPDATE evidence SET title = NULL, excerpt = NULL WHERE id = ?`
   (the evidence id is the `ADD_EVIDENCE` event id). If 0 rows are
   affected, the function returns `GraphError::NotFound(evidence id)`
   before inserting a tombstone. If 1, it inserts
   `redactions(event_id PRIMARY KEY REFERENCES events(event_id),
   redacted_at, reason)` and commits. The blank and tombstone are
   atomic: a failed tombstone insert rolls back the blank. The
   service checks the evidence projection row, not the event log; a
   missing evidence row with an existing event would return
   `NotFound` even though the event could be replayed, while the
   tombstone's FK to `events` means the tombstone cannot outlive the
   event.
4. The evidence row keeps `evidence_type`, `uri`, `content_hash`,
   `observed_at`, and `retrieved_at`; only `title`/`excerpt` are
   NULL. `list_evidence` still returns the row (with null free text).
   The original signed event in `events.canonical_payload` and its
   signature are untouched; the spec/17 says this keeps the event
   log's cryptographic integrity intact while removing the content
   from what `oag search`/REST/MCP surface locally. The `redactions`
   table is durable operator state, excluded from
   `clear_projection_tables`; the rebuild replays the `ADD_EVIDENCE`
   event (restoring title/excerpt), then reapplies the evidence
   redaction and the actor redaction, so the projection stays blank.
   `RebuildSummary.redactions_reapplied` is the count of evidence
   tombstones; the actor count is separate. Suppressions have no
   rebuild count because they are not wiped.
5. The evidence-strength computation does not read `title`/`excerpt`.
   `get_edge_corroboration` (`corroboration.rs:239-260`) calls
   `list_evidence` for each active assertion and builds items from
   `item.content_hash`, `item.uri`, and `item.evidence_type`; the
   weight comes from `evidence_type_weight` (`corroboration.rs:110-125`),
   and the source grouping uses `content_hash`/URI. A redacted
   evidence row still has those fields, so it still contributes to
   `evidence_strength`, `source_groups`, and `source_independence`
   exactly as before. The redaction removes the free text from the
   projection and from local search/REST/MCP rendering, not the
   evidence's corroboration contribution. The spec/17's
   "what `oag search`/REST/MCP will ever surface locally" is about
   the free-text content; the metadata and weight remain.

The service is atomic and the repeat/unknown/admin behavior is
typed: repeat -> `AlreadyRedacted`; missing evidence projection row ->
`NotFound`; non-admin -> `PermissionDenied`; oversized reason ->
`InvalidInput` (the `check_opt_len` path). There is no unredact. The
CLI `oag redact evidence <id> [--reason] --force` requires `--force`
and prints the limitation/irreversibility warning (the spec/17 says
it prints the warning every time); it uses a synthetic Admin
`AuthContext`. The API/MCP `POST /api/v1/evidence/{id}/redact` /
`graph_redact_evidence` require admin and have no `--force`; the
`admin` permission is the security boundary, `--force` is a human
guard. `GET /api/v1/redactions` / `graph_list_redactions` and
`oag redact list` return the combined `{redactions,
suppressed_nodes, actor_redactions}` view. The local-only scope is
explicit: no peer is told, and an earlier backup or another peer's
copy retains the original. The spec/17 says backups contain
everything not redacted and redacting after a backup does not
retroactively redact the backup.

## Search suppression

`oag-graph/src/redaction.rs:150-168`,
`oag-storage/src/repo/search_suppressions.rs:1-64`, and
`0006_redactions.sql:20-31`:

1. `suppress_node_from_search(auth, node_id)` requires Admin and calls
   `search_suppressions_repo::suppress`, which is
   `INSERT OR IGNORE INTO search_suppressions (node_id,
   suppressed_at) VALUES (?, ?)`. Suppressing an already-suppressed
   node is a no-op and keeps the first `suppressed_at`; the service
   does not check existence, and the repo's `INSERT OR IGNORE` makes
   it idempotent.
2. `unsuppress_node_from_search(auth, node_id)` requires Admin and
   calls `DELETE FROM search_suppressions WHERE node_id = ?`.
   Suppressing/unsuppressing is not an event; the table is local
   durable state. `unsuppress` is a no-op if the row is absent.
   `list_suppressed_nodes` requires Admin and returns every
   `SuppressedNode { node_id, suppressed_at }`.
3. `nodes::search` (`nodes.rs:157-188`) is the live filter: its SQL
   includes `AND nodes.node_id NOT IN (SELECT node_id FROM
   search_suppressions)` after the FTS match. This is a live query
   filter, not a cached `suppressed` column on `nodes`, so it stays
   correct across rebuild without special-casing. The node, its
   edges, and its assertions are untouched; direct lookup by id,
   corroboration, and other reads still see them. The spec/17 calls
   this a UI-layer omission, not a data-minimization control, and
   says it should not be relied on to keep anything actually private.
4. The table has no FK to `nodes` because `nodes` is wiped and
   replayed by rebuild; a FK would make the wipe fail while a
   suppression row survives. The suppression therefore survives
   rebuild as durable local state; the node is replayed and the
   `NOT IN` filter still excludes it. There is no reapplication step
   and no suppression count in `RebuildSummary`. The `unsuppress`
   deletes the row; the node reappears in search. If a suppression
   row outlives a missing node row (manual DB operation), the table
   still lists it and the `NOT IN` excludes nothing; the node table
   is rebuilt from the event log if the event exists.
5. Surfaces: CLI `oag redact suppress-node <id>` /
   `unsuppress-node <id>`; REST
   `POST /api/v1/nodes/{id}/suppress` /
   `/unsuppress`; MCP `graph_suppress_node` /
   `graph_unsuppress_node`. All require admin; the CLI/API/MCP have
   no `--force` for suppression (it is reversible and non-destructive
   at the tooling level). `oag redact list` / `GET /api/v1/redactions`
   / `graph_list_redactions` include `suppressed_nodes`. The
   suppression is local-only: other peers and their search indexes
   are not told, and the spec/17 explicitly says it is not a privacy
   control.

## What is durable, rejected, and left behind

Evidence redaction:

- Durable: the local evidence row has NULL title/excerpt; the
  `redactions` tombstone `(event_id, redacted_at, reason)` is
  committed; the signed event, evidence type/URI/content hash/
  timestamps, assertion link, and corroboration contribution remain.
  The rebuild replays the event and reapplies the tombstone; the
  projection stays redacted. The event log and other peers' copies
  retain the original; an earlier backup retains it. No unredact.
- Rejected/left behind: repeat -> `AlreadyRedacted` (no second
  tombstone/reason); missing evidence projection row ->
  `NotFound` (no tombstone; the event may still be replayable by a
  rebuild); non-admin -> `PermissionDenied`; oversized reason ->
  `InvalidInput`. If the tombstone insert fails, the blank rolls
  back. The evidence still counts for `evidence_strength`/
  source grouping because only title/excerpt are nulled. The
  `redactions` table has an FK to `events`, so it cannot outlive the
  event; the evidence/actor redaction tables are durable decisions,
  while the suppression table has no FK because its parent projection
  is wiped/replayed.

Search suppression:

- Durable: the `search_suppressions(node_id, suppressed_at)` row
  survives rebuild; `nodes::search` excludes the node; the node,
  edges, assertions, direct reads, and corroboration remain. The
  `unsuppress` deletes the row and the node reappears in search.
  Suppressing twice keeps the first `suppressed_at`
  (`INSERT OR IGNORE`); unsuppressing twice is a no-op.
- Rejected/left behind: non-admin -> `PermissionDenied`; there is no
  unknown-node error for suppression/unsuppression (the row is
  inserted/deleted regardless of whether a node row exists); the
  suppression is local-only and does not reach other peers/search
  indexes. The table has no FK to `nodes`, so a suppression can
  outlive a missing node row and still be listed; the `NOT IN` then
  excludes nothing. The `redact list` shows suppressed nodes; the
  `RebuildSummary` has no suppression count because the table is not
  wiped. The suppression is not a privacy control (spec/17).

## Evidence labels

- `Implemented`: the evidence redaction service/repo/schema/tombstone/
  atomic commit and typed errors; the blank-only fields and retained
  metadata; the evidence-strength use of type/URI/content hash and
  the conclusion that redacted evidence still contributes; the
  suppression service/repo/INSERT OR IGNORE/DELETE/live `NOT IN`
  filter/no-FK/survives-rebuild; the rebuild reapplication counts;
  the CLI/API/MCP surfaces and local-only scope; the spec/17
  descriptions. Source-level facts only; no target test, server,
  migration, or client was run.
- `Inferred`: that the evidence-strength/source-group values are
  numerically unchanged by redaction (the code shows the fields used
  are retained, but no redaction-plus-corroboration comparison was
  executed); that the suppression's live filter applies to every
  search surface built on `nodes::search` (the function is the
  filter; other possible index/search paths were not audited); and
  that the FK/no-FK asymmetry is intentional (the schema comments
  and spec/17 say so, but the intent is documented, not executed).
- `Unknown`: whether other search/index paths outside `nodes::search`
  should honor suppression; whether evidence redaction should also
  alter type/URI/content hash for some privacy model (the code
  deliberately retains them for event integrity/corroboration);
  whether the missing-evidence-row `NotFound` versus replayable
  event behavior is intended; and whether all API/MCP surfaces use
  the same service (the spec/17 says so; the MCP source was not the
  primary evidence for this finding).

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0376a | Evidence redaction service/repo/schema/tombstone/atomic commit/errors; blank-only fields and retained metadata | `oag-graph/src/redaction.rs:39-87`; `oag-storage/src/repo/assertions.rs:186-202`; `oag-storage/src/repo/redactions.rs:1-57`; `0006_redactions.sql:7-18` |
| B-0376b | Search suppression service/repo/INSERT OR IGNORE/DELETE/live `NOT IN`/no-FK/survives rebuild; surfaces | `oag-graph/src/redaction.rs:150-168`; `oag-storage/src/repo/search_suppressions.rs:1-64`; `oag-storage/src/repo/nodes.rs:157-188`; `0006_redactions.sql:20-31` |
| B-0376c | Rebuild exclusion/reapplication and summary counts; durable-table categories | `oag-graph/src/rebuild.rs:15-82`; `oag-storage/src/repo/rebuild.rs:1-43`; `spec/17-redaction-and-suppression.md:87-131` |
| B-0376d | Evidence-strength computation and retained type/URI/content hash; spec/17 privacy/backup/CLI/test statements | `oag-graph/src/corroboration.rs:110-125,239-260,322-326`; `spec/17-redaction-and-suppression.md:10-100,133-159` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0375 documented the actor `identity_uri` redaction and its
assurance drop. This finding closes the evidence redaction and
search-suppression path: the blank-only evidence fields and durable
`redactions` tombstone with an FK to `events`; the retained
type/URI/content hash and the conclusion that redacted evidence
still contributes to `evidence_strength`/source grouping; the
`search_suppressions` live `NOT IN` filter and reversible node
hide; the rebuild exclusion/reapplication asymmetry; the typed
repeat/unknown/admin behavior; and the local-only/no-distributed-
erasure scope. No source head moved; the revision table is
unchanged.

## Next investigation

Named next file/symbol: the authority/PageRank recomputation path —
`oag-graph/src/authority.rs` and its CLI/REST/MCP exposure — to
document what feeds the node authority score (evidence/assertion
structure, redacted/suppressed data, recompute trigger/caching) and
whether redaction or search suppression can change a previously
recomputed authority rank without a recomputation.
