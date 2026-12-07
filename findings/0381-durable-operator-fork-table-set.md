# 0381 — The durable operator/fork table set: FK/no-FK invariants, rebuild reapplication, and tombstone counts

Claim `B-0381`: Four durable tables are not one mechanism. `redactions`
(evidence), `actor_identity_uri_redactions` (actor `identity_uri`), and
`search_suppressions` (node search) are operator-side overlays excluded
from `clear_projection_tables`; `peer_forks` is ingest-side fork evidence
in the peer-network group, also outside the projection clear list. The
FK/no-FK shape tracks the rebuild treatment of the target: `redactions.event_id`
has an FK to `events` (never wiped), while the other two have no FK because
`actors`/`nodes` are wiped and replayed (a FK would make the clear delete
fail while the tombstone survives); `peer_forks` has no FK to `peers`, and
`remove_peer` orphans it. Rebuild replays the event log, then reapplies
the two redaction tombstones (`redact_evidence`, `redact_identity_uri`)
and reports their list lengths as `redactions_reapplied` /
`actor_redactions_reapplied`; it does not touch `search_suppressions` (the
live keyword `NOT IN` applies to replayed nodes) or `peer_forks` (peer
tables are outside projection). The counts are tombstone counts, not rows
changed; the reapply calls ignore the update boolean. Evidence/actor
redactions are irreversible Admin tombstones with `--force` in the CLI
and typed repeat/unknown errors; suppression is reversible, idempotent,
no `--force`, and no reason; `peer_forks` is written by ingest on fork
detection, keeps the first evidence row per `(peer_id, sequence)`, sets a
sticky `peers.forked`, and has no resolver/merge. The `redact list`/
API/MCP combine the three operator tables; `oag peer forks` is the
separate fork-evidence viewer. The evidence FTS is not one of these
tables; it remains a maintained-but-unqueried index.

## The four tables at a glance

| Table | Writer / purpose | Target | FK | In clear list? | Rebuild treatment | Count |
| --- | --- | --- | --- | --- | --- | --- |
| `redactions` | Admin operator, evidence title/excerpt blanking; `redact_evidence`; irreversible | `evidence` row, keyed by the `ADD_EVIDENCE` event id | `event_id` → `events(event_id)` | No (excluded) | Replays the log, then re-applies every tombstone via `assertions::redact_evidence` | `redactions_reapplied` = tombstone list length |
| `actor_identity_uri_redactions` | Admin operator, actor `identity_uri` blanking; `redact_actor_identity_uri`; irreversible | `actors` row | None (actors wiped/replayed) | No (excluded) | Replays the log, then re-applies every tombstone via `actors::redact_identity_uri` | `actor_redactions_reapplied` = tombstone list length |
| `search_suppressions` | Admin operator, hide a node from keyword search; `suppress_node_from_search`/`unsuppress_node_from_search`; reversible | `nodes` row | None (nodes wiped/replayed) | No (excluded) | Not touched; the live `NOT IN` filter excludes replayed nodes | None |
| `peer_forks` | Ingest on fork detection; `record_fork`/`mark_forked`; evidence, no operator command | the conflicting `(origin_peer, sequence)` | None to `peers` (peer tables are not projections) | No (peer tables outside projection) | Not touched by projection rebuild; peer tables are excluded from the projection clear/replay entirely | None |

The first three are named together in the rebuild doc as durable
operator decisions (`rebuild.rs:8-13`); `peer_forks` is named with
the peer-network tables as not projection tables (`rebuild.rs:1-13`,
`0002_peers.sql:20-29`). The 0372/0375/0376/0380 findings document
the individual mechanisms; this finding is the shared invariant and
the differences that matter when reading the rebuild summary.

## Why the FK/no-FK pattern

`crates/oag-storage/migrations/0006_redactions.sql:14-31`,
`crates/oag-storage/migrations/0014_actor_identity_uri_redactions.sql:6-23`,
`crates/oag-storage/migrations/0002_peers.sql:20-29`,
`crates/oag-storage/migrations/0007_fork_evidence.sql`:

- `redactions.event_id BLOB PRIMARY KEY REFERENCES events(event_id)`.
  The event log is the source of truth and is never wiped; the FK
  enforces that a redaction tombstone names an event that still exists.
  The repo test inserts a real `events` row before inserting a
  tombstone (`redactions.rs:73-99`). The live service path also
  requires the evidence projection row (`redact_evidence` returns
  `NotFound` when the update is zero rows), but the FK is the
  storage-level invariant.
- `actor_identity_uri_redactions.actor_id BLOB PRIMARY KEY` and
  `search_suppressions.node_id BLOB PRIMARY KEY` have no FK. The
  schema comments are explicit: `actors` and `nodes` are wiped and
  replayed by rebuild, so a FK would make the clear delete fail with
  a constraint violation for as long as the tombstone survives, which
  it must by design. The reapplication step exists precisely because
  the tombstone must outlive the wiped/replayed target. The
  `redactions` FK is the opposite case: `events` is not wiped, so the
  FK is safe and useful.
- `peer_forks` has no FK to `peers` (`0002_peers.sql:22-29`); the
  `peer_addresses` table does have `REFERENCES peers(peer_id)`, and
  `remove_peer` deletes addresses first, then the peer row
  (`peers.rs:94-107`). `remove_peer` does not delete `peer_forks`, so
  removing a peer orphans its fork evidence. The schema has no FK,
  so there is no cascade or blocking behavior to document; the
  evidence simply remains. The 0372 finding records the orphaned
  `peer_forks` rows; this finding records the shape reason.
- The pool enables `foreign_keys = ON` (`oag-storage/src/pool.rs:13-29`,
  0365), so the `redactions` FK is enforced on writes; the no-FK
  tables cannot accidentally reference a wiped/replayed target. The
  asymmetry is intentional and load-bearing, not a schema oversight:
  the FK is valid only for a table that is never cleared.

## Rebuild and reapplication

`crates/oag-graph/src/rebuild.rs:15-82`,
`crates/oag-storage/src/repo/rebuild.rs:1-43`:

1. `rebuild_projection` opens one `BEGIN IMMEDIATE` transaction.
2. `clear_projection_tables` deletes the 11 base projection tables
   child-first: `evidence`, `observations`, `assertion_disputes`,
   `assertion_retractions`, `assertion_supersessions`, `assertions`,
   `actor_keys`, `node_aliases`, `edges`, `actors`, `nodes`. It does
   not delete `events`, `event_origins`, `event_refs`, the peer
   tables, `node_authority`, `redactions`,
   `actor_identity_uri_redactions`, or `search_suppressions`.
3. It replays the event log in insertion order with the projector.
   This restores the original evidence text, actor `identity_uri`,
   nodes, edges, assertions, etc.
4. It then lists `redactions` and re-applies each with
   `assertions::redact_evidence`, lists
   `actor_identity_uri_redactions` and re-applies each with
   `actors::redact_identity_uri`, and commits. The two reapply loops
   are inside the same transaction; a failure rolls back the replay
   and the reapplication. The summary's `redactions_reapplied` and
   `actor_redactions_reapplied` are the lengths of those two lists,
   not the number of rows updated.
5. `search_suppressions` is not listed or re-applied: it was not
   cleared, and the live keyword `NOT IN` in `nodes::search`/
   `nodes::search_after` excludes replayed nodes whose ids are
   suppressed. The suppression is the overlay; the replay restores
   the node, and the filter still hides it. The 0380 finding records
   the same behavior and the rebuild test.
6. `peer_forks` is not touched: peer tables are not projection
   tables and are not in the clear list; the rebuild doc names
   `peers`/`peer_addresses`/`peer_forks`/`peer_known_heads` as not
   derived from the graph projection. The fork evidence and the sticky
   `peers.forked` flag survive a rebuild; the rebuild does not resolve
   or re-evaluate them (0372).

The count semantics are the cross-table trap: the summary reports
tombstone list lengths, not rows changed. The reapply calls ignore
the `bool` returned by `redact_evidence`/`redact_identity_uri`; if a
target row is missing at rebuild, the update is zero rows but the
tombstone is still counted. The 0375 finding records the
actor-missing rebuild count as `Inferred`; the same code shape applies
to evidence. The `redactions`/`actor` tombstones are not inserted
during rebuild; they are the input to the reapply, and their list
length is the summary value. `search_suppressions` and `peer_forks`
have no summary field, so a rebuild cannot report a suppression or
fork count. The `rebuild` CLI prints the JSON summary; the API/MCP
recompute surfaces (if any) are not part of this table set.

## Lifecycle contrast: operator vs ingest, irreversible vs reversible

`crates/oag-graph/src/redaction.rs:39-168`,
`crates/oag-storage/src/repo/redactions.rs:29-57`,
`crates/oag-storage/src/repo/actor_redactions.rs:20-59`,
`crates/oag-storage/src/repo/search_suppressions.rs:19-64`,
`crates/oag-storage/src/repo/peers.rs:94-172`,
`crates/oag-events/src/ingest.rs:88-121`:

- **Who writes.** The three operator tables are written by Admin
  service methods after a live projection check and an explicit
  pre-check. `redact_evidence` and `redact_actor_identity_uri` each
  open `BEGIN IMMEDIATE`, check the existing tombstone (`AlreadyRedacted`/
  `ActorAlreadyRedacted`), update the target (zero rows → `NotFound`),
  insert the tombstone, and commit. The repo `insert` functions are
  plain `INSERT`; the service pre-check is what prevents a duplicate
  PK in the normal path. `suppress_node_from_search` requires Admin
  but does no pre-check or target lookup; the repo `suppress` is
  `INSERT OR IGNORE`, so a repeat is a no-op and the first
  `suppressed_at` is retained; `unsuppress` is a `DELETE` that is `Ok`
  even if absent. `record_fork` is different again: ingest calls it
  after detecting a different event id at the same
  `(origin, sequence)`, with the existing id (`event_id_a`), the
  incoming id (`event_id_b`), the received time, and the incoming
  signed JSON; it is `INSERT OR IGNORE` on `(peer_id, sequence)`, so
  the first evidence row for that position is retained and a repeated
  detection does not duplicate or replace it. It then calls
  `mark_forked` (`UPDATE peers SET forked = 1`), commits, and returns
  `Forked`; the incoming event is not projected and the head does not
  advance. The three operator tables are operator decisions;
  `peer_forks` is ingest evidence.
- **Reversibility and errors.** Evidence/actor redactions are
  irreversible at the tooling level: no unredact command, no update
  path, and the original content remains only in the event log/other
  peers/backups. A repeat returns `AlreadyRedacted`/
  `ActorAlreadyRedacted`; an unknown target returns `NotFound` before
  the tombstone insert. Suppression is fully reversible: `unsuppress`
  deletes the row, is a no-op if absent, and has no typed repeat
  error. `peer_forks` is not resolved or deleted by any inspected
  command; `remove_peer` orphans the rows rather than deleting them;
  there is no resolver/merge.
- **Fields and surfaces.** `redactions` and
  `actor_identity_uri_redactions` carry `redacted_at` and an optional
  `reason` (≤ 2048 bytes via `MAX_REASON_LEN`), and the CLI
  `redact evidence`/`redact actor-identity-uri` require `--force` with
  an irreversible/local-only warning; the API/MCP redact paths have
  no `--force` and inherit Admin. `search_suppressions` carries only
  `suppressed_at` (no reason) and the CLI suppression commands have
  no `--force`; they are Admin-gated via a synthetic local operator.
  The `redact list`/API `GET /api/v1/redactions`/MCP
  `graph_list_redactions` combine `redactions`, `suppressed_nodes`,
  and `actor_redactions` in one JSON. `oag peer forks <peer_id>` is a
  separate read-only CLI viewer for `peer_forks` (sequence, both ids,
  detected time, and the incoming signed JSON); there is no API/MCP
  peer-fork surface in the inspected source. The 0372 finding has the
  fork viewer and resolver absence; the 0375/0376/0380 findings have
  the redaction/suppression surfaces and `--force` asymmetry.

## The evidence FTS boundary

The four-table set does not include `evidence_fts`. `evidence_fts` is
a derived FTS index, not an operator tombstone or fork evidence: it
is created and maintained by `0001_init.sql:198-221` triggers on
evidence insert/delete/update, it has no FK, no clear-list membership
question (it is external content over `evidence`), and no reapplication
step. The `redact_evidence` update fires the evidence update trigger,
and rebuild replays evidence/redactions, so the index would reflect a
redacted row if anything queried it. But no inspected source query
references `evidence_fts`; `GraphService::search` and the repo
`nodes::search`/`search_after` use `nodes_fts` only. 0379's correction
and 0380's no-query finding stand: the evidence FTS is a
maintained-but-unqueried index in the inspected system, and its
intended use remains `Unknown`. The four-table audit is complete
without treating the FTS index as a fifth durable operator/fork
table; the FTS is a derived artifact with a different lifecycle
(triggers, no operator write path, no reapplication count).

## Evidence labels

- `Implemented`: the four table shapes and FK/no-FK asymmetry; the
  schema comments' rebuild rationale; the 11-table clear list and the
  exclusion of the durable/peer tables; the rebuild replay/reapply
  order; the two tombstone counts and their list-length semantics;
  the ignored reapply boolean; the absence of suppression/fork
  counts; the operator-vs-ingest writers; the `AlreadyRedacted`/
  `ActorAlreadyRedacted`/`NotFound` live paths; the plain-insert
  vs `INSERT OR IGNORE` idempotence; the reversible `unsuppress`
  no-op; the sticky `forked` flag; `remove_peer` not deleting
  `peer_forks`; the `redact list` combined JSON; the separate
  `oag peer forks` viewer; and the evidence FTS being outside the
  set and unqueried. Source-level facts only; no target test, server,
  migration, or client was run.
- `Documented intent`: the spec/17 "related, third durable audit
  table" fork paragraph, the spec/02 and docs/replication fork
  descriptions, the spec/17 no-FK/rebuild explanations, the schema
  comments, and the test names/claims (the tests are source evidence
  of intended behavior).
- `Inferred`: the reapply counts still include a tombstone whose
  target row is missing at rebuild (the code ignores the update
  boolean, but no missing-target rebuild was executed); the
  `remove_peer` orphan is permanent and visible only by listing
  forks for a removed peer (the code does not delete the rows, but no
  removal-then-list was executed); a repeated fork keeps the first
  evidence row (the `INSERT OR IGNORE` is clear, but no duplicate-
  fork ingest was executed); the evidence FTS being dead/reserved/
  legacy (no query in the inspected branches, but no proof about
  future/other consumers).
- `Unknown`: whether the summary should report rows changed rather
  than tombstone counts; whether the no-FK/no-resolver/orphan shapes
  are intentional beyond the schema comments; whether a fork
  resolver/merge is intended outside the inspected repos; and whether
  the evidence FTS has a consumer in an unmerged or other path.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0381a | The four table shapes, FK/no-FK asymmetry, schema rebuild rationale, peer/address FK contrast, remove_peer scope | `0006_redactions.sql:14-31`; `0014_actor_identity_uri_redactions.sql:6-23`; `0002_peers.sql:20-29`; `0007_fork_evidence.sql:1-9`; `peers.rs:94-172`; `pool.rs:13-29` |
| B-0381b | Rebuild clear list, replay/reapply order, tombstone counts, ignored bool, no suppression/fork counts, peer tables outside | `oag-graph/src/rebuild.rs:15-82`; `oag-storage/src/repo/rebuild.rs:1-43` |
| B-0381c | Operator vs ingest writers, pre-checks/idempotence/errors, reversibility, fields, surfaces, `redact list` vs `peer forks` | `oag-graph/src/redaction.rs:39-168`; `redactions.rs:29-57`; `actor_redactions.rs:20-59`; `search_suppressions.rs:19-64`; `ingest.rs:88-121`; `peers.rs:94-172`; `oag-cli/src/commands.rs:237-259,563-655`; `oag-api/src/redaction.rs:40-88`; `oag-mcp/src/server.rs:612-677` |
| B-0381d | Evidence FTS is outside the set, trigger-maintained, unqueried; 0379 correction/0380 no-query finding | `0001_init.sql:198-221`; `oag-storage/src/repo/nodes.rs:176-180,275-279`; `git grep` across six branches; 0379/0380 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` unless a different
source branch is named. Verification: source inspection and
`git grep` only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0380 corrected 0379's false spec/07 evidence-FTS attribution
and documented the suppression lifecycle (no-FK overlay, idempotent
insert/delete, no-join audit list, rebuild/recompute survival,
local-only Admin-gated surfaces, `--force` asymmetry, combined list,
and the maintained-but-unqueried evidence FTS). This finding
synthesizes the four durable tables: the FK/no-FK invariants tied to
the rebuild treatment of `events` versus `actors`/`nodes`/peers, the
rebuild replay/reapply order and the tombstone-count semantics, the
operator-vs-ingest writer contrast, the irreversibility/reversibility
and `--force` asymmetry, the combined operator list versus the
separate fork viewer, and the evidence-FTS boundary. It does not
re-run the individual findings; it records what they have in common
and where they differ. No source head moved; the revision table is
unchanged.

## Next investigation

Named next file/symbol: the evidence-FTS intended-use and any
unsearched evidence-search path (`evidence_fts`, `0001_init.sql:198-
221`, `GraphService::search`/`nodes::search`/`search_after`), and then
the fork resolver/merge gap from 0372 (`record_fork`/`mark_forked`,
the two pull loops, `oag peer forks`, and the absence of a resolver
command). The first closes the 0380 correction's remaining
`Unknown`; the second is the operational fork-stuck gap that 0372
documents but does not resolve.
