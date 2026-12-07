# 0382 — Fork resolver/merge gap: durable evidence, parked head, and the absence of an accept/merge path

Claim `B-0382`: A fork is a durable, sticky, parked state, not a
recoverable transient. On a different event id at an
`(origin_peer, sequence)`, ingest records a `peer_forks` row with the
existing id (`event_id_a`), the incoming id (`event_id_b`), the
detection time, and the incoming event's full signed JSON
(`event_b_signed_json`), upserts the peer, sets `peers.forked = 1`,
commits, and returns `Forked` without inserting or projecting the
incoming event and without advancing the origin head. The existing
event remains in `events` and its prior projection stands. The core
and Reticulum pull loops break/return on `Forked` and re-encounter the
same fork point on the next pass; the default `minimum_trust = 0.0`
keeps allowing the origin and retrying, while a positive minimum
trust refuses a forked origin (`trust_score` returns 0.0 for
`forked`) unless the same-cluster exception applies. The only
inspected operations are `oag peer forks` (read-only evidence), `oag
peer list` (shows `forked`), and `oag peer remove` (deletes addresses
and the peer row, not `peer_forks`, and does not advance the origin
head). There is no resolver/merge/accept command, API/MCP endpoint, or
background path. The data a resolver would need is present: the
existing event is in `events` by `event_id_a`; the incoming event is
not in `events` but its full signed JSON is in
`peer_forks.event_b_signed_json`; both ids, the sequence, and the
detection time are in `peer_forks`. The current non-fork ingest path
would insert/project/advance for a new id at the expected sequence,
but the fork branch returns before that, and the code has no explicit
accept/merge/advance path. A resolver would need to choose or merge,
insert/project the chosen incoming (or a merged event), advance
`event_origins` past the fork, and clear `peers.forked`; the inspected
code does none of this. The spec/docs say "until an operator
investigates"; the inspection is read-only, and the resolution is
absent. `oag peer remove` hides the sync peer and clears the
`forked` flag with the peer row, but leaves the fork evidence
orphaned and the origin head parked; it does not supply the missing
branch. A rebuild replays the local event log (the existing branch)
and preserves the fork evidence; it does not resolve. The
operational consequence is an indefinite stuck state (or a hidden one
after peer removal) with the rejected branch only inspectable as
signed JSON; the system does not choose a winner.

## Fork detection and the parked head

`crates/oag-events/src/ingest.rs:88-121,123-167`,
`crates/oag-storage/src/repo/peers.rs:94-172`,
`crates/oag-storage/migrations/0001_init.sql:34-39`:

1. `ingest_remote_event` opens `BEGIN IMMEDIATE`, calls
   `find_event_id_at(origin, sequence)`. If the existing id equals the
   incoming id, it returns `AlreadyKnown`. If it differs, it is a
   fork: it upserts the peer, calls `record_fork` with
   `event_id_a = existing`, `event_id_b = incoming`, the received
   time, and the incoming signed JSON; calls `mark_forked` on the
   origin peer; commits; returns `Forked { existing, incoming }`. The
   incoming event is not inserted into `events`; only its signed JSON
   is retained in `peer_forks.event_b_signed_json`.
2. The non-fork path continues at `get_origin`, computes the expected
   next sequence/head, calls `validate_chain`, inserts the event,
   projects it, calls `advance_origin`, and commits. The fork branch
   returns before all of that, so the origin head remains at the
   sequence before the fork and the projection has no fork-derived
   rows. The existing event was projected when it was first accepted;
   the fork transaction does not re-project it. The spec/02 bullet
   "Neither event is projected into the graph" should be read as
   "the fork transaction projects neither new event": the existing
   event's prior projection stands, and the incoming is not
   projected. The 0372 finding makes this distinction; 0382 records
   the resolver consequence.
3. `record_fork` (`peers.rs:138-161`) is
   `INSERT OR IGNORE INTO peer_forks (peer_id, sequence, event_id_a,
   event_id_b, detected_at, event_b_signed_json)`. The PK is
   `(peer_id, sequence)` (`0002_peers.sql:22-29`), so a repeated
   detection at the same position does not add or replace the first
   evidence row. `event_b_signed_json` was added by migration
   `0007_fork_evidence.sql` because the earlier table stored only
   bare ids and the rejected event's content was otherwise lost.
   `mark_forked` (`peers.rs:127-136`) is `UPDATE peers SET forked = 1
   WHERE peer_id = ?`. `upsert_peer` (`peers.rs:32-53`) updates
   `last_seen` and the name but not `forked`, so the flag is sticky
   across later hellos/upserts. The only inspected way the flag
   becomes 0 is deleting the peer row (`remove_peer`,
   `peers.rs:94-107`), which also deletes `peer_addresses`; it does
   not delete `peer_forks` (that table has no FK to `peers` in
   `0002_peers.sql`), so the evidence orphans but remains listable.
4. `event_origins` (`0001_init.sql:34-39`) stores
   `origin_peer_id`, `highest_contiguous_sequence`,
   `highest_seen_sequence`, and `head_event_id`. The non-fork path
   advances the head to the new event; the fork path does not. The
   origin head is therefore before the fork, and the local projection
   contains the existing branch only.

## The retry loops and the trust floor

`crates/oag-sync/src/service.rs:439-453,119`,
`crates/oag-reticulum/src/client.rs:166-180`,
`crates/oag-sync/src/trust.rs:65-141`:

- The core `sync_with_peer` iterates `hello.heads`, skips origins
  that `federation_allows` refuses, fetches the origin range, and
  ingests the returned events in order. On `IngestOutcome::Forked` it
  increments `summary.forks` and `break`s the inner per-origin event
  loop; the outer origin loop continues. The origin head did not
  advance, so the next tick requests the same range from the fork
  sequence. The next tick sees the same fork, `record_fork` ignores
  the duplicate, `mark_forked` re-sets the flag, `summary.forks`
  increments again, and the loop breaks again. The Reticulum
  one-shot `sync_with_peer` does the same `break` in its event loop
  and returns the summary; its transport is torn down after the call.
  The core loop is also used by the automatic gossip/serve path, so
  the same fork point can be retried on the next tick; the Reticulum
  path is a one-shot call.
- `minimum_trust` defaults to `0.0` (`service.rs:119`). With the
  default, a forked origin is still allowed by
  `federation_allows` (unless the same-cluster policy says otherwise)
  and the loop retries. With a positive minimum trust,
  `compute_trust` looks up the peer's `forked` flag and `trust_score`
  returns `0.0` for a forked peer (`trust.rs:81-83,113-141`), so the
  origin is refused before the fetch unless the same-cluster
  exception applies. The 0372 finding documents the
  `federation_allows`/same-cluster behavior; this finding records the
  operational consequence: default retry, positive-trust refusal,
  neither resolution.
- `oag peer sync <peer_id_or_url>` calls the chosen pull once and
  prints `applied`, `already_known`, and `forks` plus warnings
  (`commands.rs:44-75`). It does not loop past the fork and does not
  expose a resolution. The Reticulum variant is a one-shot
  `oag peer sync`/`add-reticulum` path. The automatic core loop keeps
  retrying the fork point while the origin is allowed.

## Exposed operations and the missing resolver

`crates/oag-cli/src/commands.rs:196-259`,
`crates/oag-storage/src/repo/peers.rs:94-172`,
`crates/oag-api`/`crates/oag-mcp` (no resolver):

- `oag peer forks <peer_id>` reads `list_forks` and prints the
  sequence, both event ids, the detection time, and the incoming
  signed JSON (`commands.rs:237-259`). It is read-only. `oag peer
  list` prints `forked=<bool>`, trust, cluster, last seen, and
  addresses (`commands.rs:196-224`); a forked peer shows
  `forked=1` and, with the default trust config, trust 0.0 because
  `trust_score` returns 0.0 for a forked peer.
- `oag peer remove <peer_id>` calls `remove_peer`
  (`commands.rs:226-235`), which deletes `peer_addresses` and the
  `peers` row (`peers.rs:94-107`). It does not delete `peer_forks`
  (no FK), does not advance the origin head, and does not clear the
  fork evidence. It removes the peer from sync, so the parked head is
  hidden from the automatic loop, but the local event log still
  contains only the existing branch and the fork evidence remains
  listable. It is not a resolution.
- There is no resolver/merge/accept command, API endpoint, or MCP
  tool in the inspected source. The API/MCP `git grep -i fork` hits
  only an unrelated transfer-module comment; the spec/12
  `oag peer resolve <peer_id>` is DNS long-word resolution, not fork
  resolution. `docs/api.md` documents `oag peer forks` as
  "show recorded fork evidence" and nothing more. The 0372 finding
  is the primary record; 0382 is the resolver-gap analysis.
- The `peer_forks` table has no FK to `peers`; `rebuild_projection`
  does not touch peer tables, so a rebuild preserves the fork
  evidence and the sticky flag (the rebuild doc names
  `peers`/`peer_addresses`/`peer_forks`/`peer_known_heads` as not
  projection tables). The rebuild replays the local event log, which
  has the existing branch, not the incoming signed JSON; it does not
  resolve or re-evaluate the fork. The 0372/0381 findings cover the
  rebuild/peer-table exclusion; 0382 records the resolver gap.

## What a resolver would need (analysis, not implemented)

The inspected data is sufficient in principle for an explicit
accept/merge operation, but no inspected code provides it:

- The existing event is in `events` by `event_id_a`; the incoming
  event is not, but `peer_forks.event_b_signed_json` is its full
  signed JSON. A resolver could parse that JSON to obtain the
  incoming unsigned payload, origin, sequence, previous id, and
  signature, and insert/project it like the non-fork path.
- The fork branch returns before `get_origin`/`validate_chain`/
  `insert_event`/`project`/`advance_origin`, so the non-fork code
  cannot simply be re-run on the incoming id: `find_event_id_at` would
  still see the existing id at the sequence and classify the
  incoming as a fork again. An explicit accept path would need to
  bypass that branch (or a separate resolver command) and perform
  the insert/project/advance for the chosen event. The origin head
  and `previous_event_id` chain are the constraints; the resolver
  would need to choose the new head and advance
  `event_origins` past the fork.
- A merge is not a simple append in this per-peer hash chain: the
  resolver would need to define a canonical successor (or a new
  event/history) and decide what happens to the non-chosen branch,
  while keeping the `peer_forks` evidence. The inspected code has no
  merge primitive, no command to choose/merge, no way to clear
  `peers.forked` except deleting the peer row, and no way to advance
  the head without an event. The incoming signed JSON is evidence,
  not an event in `events`; the `peer_forks` row is not replayed by
  `rebuild_projection`. The `event_origins` head is before the fork;
  the local projection has the existing branch. These are
  `Inferred` requirements from the code, not an implemented design.
  The finding does not propose or implement a resolver.

## Operational consequence

- Default trust: the origin is allowed and the fork point is
  retried; `summary.forks` increments on each sync that reaches the
  fork, the evidence row is not duplicated, the head does not move,
  and the local projection stays on the existing branch. This is a
  persistent partial-sync state, not a transient error.
- Positive minimum trust: the forked origin is refused before the
  fetch (unless the same-cluster exception), so the sync stops
  attempting the origin; the parked head and evidence remain.
- `oag peer remove`: the peer is removed from sync and the
  `forked` flag disappears with the peer row, but the origin events
  and the parked head remain local; the fork evidence orphans and is
  still listable; the incoming branch is still not in the graph. It
  hides the stuck state rather than resolving it.
- `oag rebuild`: replays the local event log (the existing branch)
  and preserves `peer_forks`/`peers.forked` (peer tables are not
  projection tables); it does not resolve.
- `oag peer forks`: the operator can see both ids and the incoming
  signed JSON, but the inspected code offers no accept/merge/choose
  action. The spec/docs say "until an operator investigates"; the
  investigation is read-only.

## Evidence labels

- `Implemented`: the fork branch in `ingest_remote_event` (record,
  mark, commit, return `Forked`, no insert/project/head advance); the
  `peer_forks` PK/`INSERT OR IGNORE`/incoming signed JSON; the sticky
  `forked` flag and `upsert_peer` not clearing it; `remove_peer`
  deleting addresses/peer but not `peer_forks`; the two pull loops'
  `break`/`return` on `Forked`; the default `minimum_trust = 0.0`
  and `trust_score` returning 0.0 for a forked peer; the CLI
  `peer forks`/`peer list`/`peer remove` behavior; the absence of a
  resolver/merge/accept command/endpoint/tool in the inspected
  source; and the rebuild/peer-table exclusion. Source-level facts
  only; no target test, server, migration, or client was run.
- `Documented intent`: the spec/02 fork bullets (including the
  "neither event is projected" wording, read with the 0372
  distinction that the existing event's prior projection stands),
  the docs/replication "until an operator investigates" language,
  the spec/17 durable-audit paragraph, the `docs/api.md`
  `oag peer forks` description, and the test claims in 0372.
- `Inferred`: the resolver requirements (parse the incoming JSON,
  choose/merge, insert/project/advance, clear the flag, keep the
  evidence) and the claim that the non-fork path cannot simply be
  re-run because `find_event_id_at` would classify the incoming as a
  fork again; the claim that `oag peer remove` hides rather than
  resolves; the claim that a merge is not a simple append in the
  per-peer hash chain. No resolver or removal-then-list was
  executed.
- `Unknown`: whether a resolver/merge is intended outside the
  inspected repos; whether the incoming signed JSON is sufficient or
  appropriate for a merge; whether the operator is expected to do
  manual/database-level intervention; whether the same-cluster
  exception applies to a given deployment; and whether the system
  should choose the existing branch, the incoming branch, or a new
  merged event on resolution. The finding does not implement or
  prescribe a resolution.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0382a | Fork branch, incoming signed JSON, no insert/project/head advance, sticky flag, remove_peer scope, rebuild/peer exclusion | `oag-events/src/ingest.rs:88-167`; `oag-storage/src/repo/peers.rs:94-172`; `0001_init.sql:34-39`; `0002_peers.sql:20-29`; `0007_fork_evidence.sql:1-9`; `oag-graph/src/rebuild.rs:15-82` |
| B-0382b | Core/Reticulum break/retry, default minimum trust, forked trust 0.0, federation refusal/exception | `oag-sync/src/service.rs:119,439-453`; `oag-reticulum/src/client.rs:166-180`; `oag-sync/src/trust.rs:65-141`; 0372 |
| B-0382c | Read-only viewer/list/remove, no resolver/API/MCP/background path, spec/docs intent | `oag-cli/src/commands.rs:196-259`; `oag-storage/src/repo/peers.rs:94-172`; `git grep -i fork` in API/MCP; `spec/02-event-protocol.md:105-119`; `docs/replication.md:73-81`; `spec/17-redaction-and-suppression.md:79-85`; `docs/api.md:182`; `spec/12-cli.md:19-24`; 0372 |
| B-0382d | Resolver requirements as analysis; existing event in `events`, incoming JSON in `peer_forks`, head before fork, no merge primitive | `ingest.rs:88-167`; `peers.rs:138-172`; `0001_init.sql:34-39`; 0372/0381 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` unless a different
source branch is named. Verification: source inspection and
`git grep` only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0381 synthesized the four durable tables, including the fork
evidence and the no-FK/`remove_peer` orphan, but left the resolver
gap to 0372. This finding closes the operational gap from the other
direction: it records the parked head, the retry/trust-floor
behavior, the read-only viewer/list/remove surface, the absence of a
resolver/merge/accept path, the data a resolver would need, and the
indefinite-stuck/hidden-state consequence. It does not implement a
resolver or change the source. No source head moved; the revision
table is unchanged.

## Next investigation

Named next file/symbol: the evidence-FTS intended-use and any
unsearched evidence-search path (`evidence_fts`, `0001_init.sql:198-
221`, `GraphService::search`/`nodes::search`/`search_after`), which
is the other item named by the journal after 0380's correction. The
fork resolver/merge gap is now documented as an absence (0382); if
the next gap is chosen elsewhere, the fork resolver would be the
operational follow-up, but no source path exists to implement in
this repository.
