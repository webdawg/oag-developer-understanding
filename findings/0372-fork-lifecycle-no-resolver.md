# 0372 — Fork lifecycle: evidence, sticky forked flag, two pull loops, and no resolver/merge path

Claim `B-0372`: a fork is a durable evidence row plus a sticky
`peers.forked` flag, and the origin head is parked before the fork.
The incoming conflicting event is not projected; the existing event
remains as previously projected. The inspected core and
Reticulum pull loops both break on `Forked`, retry the same fork point
on the next tick, and contain no resolver/merge that advances past the
fork or combines the two chains. The only exposed operations are read
(`oag peer forks`, `oag peer list`) and peer removal
(`oag peer remove`), which deletes the peer/addresses and the forked
flag but leaves `peer_forks` rows orphaned; a projection rebuild
excludes peer tables. There is no command, API endpoint, or background
path in the inspected source that resolves or merges a fork.

## Why it matters

A fork is not a transient error that the next sync tick clears. It is a
persistent partial-sync state: the origin head is before the fork, the
evidence row records both event ids and the incoming signed JSON, and
the forked flag persists across ordinary `hello`/`upsert_peer` calls.
The default trust policy still syncs with the origin (minimum trust
0.0), so the gossip loop will keep fetching the same page and hitting
the same fork point, incrementing `summary.forks` each time while the
`peer_forks` row is not duplicated and the origin head does not move.
Under a nonzero minimum trust, the same forked flag makes
`federation_allows` refuse the origin before the fetch unless the
same-cluster exception applies. The operator
can see the fork and read the evidence, but the inspected code offers
no merge/resolution command; the only way to clear the flag is to
remove the peer row, which does not remove the evidence and does not
supply the missing chain. This is a real operational gap, not just a
missing code path: the system can get stuck at a fork indefinitely.

## Fork detection and state

`oag-events/src/ingest.rs:88-121`:

1. `find_event_id_at(origin, sequence)` finds a different event id at
   the same `(origin, sequence)`. If it found the same id, the result
   is `AlreadyKnown`, not a fork.
2. For a fork, the ingest upserts the peer, calls `record_fork` with
   the existing id (`event_id_a`), the incoming id (`event_id_b`),
   the received time, and the incoming signed JSON; calls
   `mark_forked`; commits; returns `Forked { existing, incoming }`.
   The fork transaction projects neither event and the origin head is
   not advanced (the existing event was projected when it was first
   accepted).
3. `record_fork` (`oag-storage/src/repo/peers.rs:138-161`) is
   `INSERT OR IGNORE INTO peer_forks (peer_id, sequence, event_id_a,
   event_id_b, detected_at, event_b_signed_json)`. The primary key is
   `(peer_id, sequence)` (`0002_peers.sql:22-29`), so a repeated
   detection at the same peer/sequence does not add a second evidence
   row. `event_b_signed_json` was added by migration
   `0007_fork_evidence.sql` because the earlier table stored only the
   bare ids and the rejected event's content was otherwise lost
   (`OPEN_QUESTIONS.md:431-440`). `mark_forked`
   (`peers.rs:127-136`) is `UPDATE peers SET forked = 1 WHERE
   peer_id = ?`.
4. `upsert_peer` (`peers.rs:32-53`) updates `last_seen` and
   `name = COALESCE(excluded.name, peers.name)`; it does not touch
   `forked`. The `forked` column is therefore sticky across later
   hellos/upserts. The only inspected way it becomes 0 is deleting
   the peer row (`remove_peer`, `peers.rs:94-107`), which also
   deletes `peer_addresses`; it does not delete `peer_forks` (that
   table has no foreign key to `peers` in `0002_peers.sql`).
   `oag peer remove`'s help says it "does not affect already-
   replicated events" and does not mention fork evidence.

The incoming event is not inserted into `events`; only its signed JSON
is in `peer_forks.event_b_signed_json`. The existing event is in the
event log by id. The local origin head remains at the sequence before
the fork; the projector does not process the incoming event, and the
fork transaction does not re-project the existing event, so the
projection has no fork-derived rows and no origin-head advance past
the fork.

## The two pull loops

Both pull paths call the same `oag_events::ingest_remote_event` and
therefore record the same evidence/flag and stop at the same point;
they differ in transport and call site, not in fork handling.

### Core HTTP pull: `SyncService::sync_with_peer`

`oag-sync/src/service.rs:349-459` (re-read for this finding):

- Iterates `hello.heads` (a `HashMap<String,u64>`) in the client's
  HashMap order, fetches `local_seq+1..remote_seq` in pages capped at
  1000 by `get_events`, and ingests in the returned sequence order.
- On `IngestOutcome::Forked`, increments `summary.forks` and `break`s
  the inner per-origin event loop; the outer origin loop continues.
  The origin head did not advance, so the next tick requests the same
  range starting at the fork sequence. The next tick sees the same
  fork, `record_fork` ignores the duplicate, `mark_forked` re-sets the
  flag, `summary.forks` increments again, and the loop breaks again.
  There is no merge/resolution call and no advance of the origin head.
- A per-event `Err` behaves the same way for containment: it records
  the error and breaks the inner loop. The whole `sync_with_peer`
  returns `Ok(summary)` for per-event errors; only a pre-loop failure
  returns `Err` and is counted by `record_sync_error`. The gossip
  loop logs a summary when `applied > 0 || !summary.errors.is_empty()`;
  forks alone may not be logged, but the tensor-pad signal includes
  them. `peer_sync_errors` does not count per-event forks/errors
  (the code comment and `OPEN_QUESTIONS.md:141-144` leave the
  per-event accounting open).
- `federation_allows(origin)` is checked per origin before the fetch.
  With the default `minimum_trust = 0.0`, a forked origin is still
  allowed (unless the same-cluster policy says otherwise), so the
  default loop keeps retrying. With a positive minimum trust,
  `trust_score` returns 0.0 for a forked peer (`trust.rs:69-83,113-
  141`), so the origin is refused before the fetch. The sync loop
  does not skip forked origins unconditionally and does not clear the
  flag.

### Reticulum one-shot pull: `oag_reticulum::sync_with_peer`

`oag-reticulum/src/client.rs:71-184`:

- It brings up a throwaway Reticulum transport, establishes a link,
  sends `Hello`, verifies the remote peer id/key, upserts the peer and
  replication known heads, calls `discover_peers`, snapshots local
  heads, and iterates the same `hello.heads` map. It fetches
  `RnRequest::Events { origin, from: local_seq+1, to: remote_seq }`
  and ingests each event with the same `ingest_remote_event`.
- On `Forked` it increments `summary.forks` and `break`s the inner
  loop; on `Err` it records and breaks. It does not resolve, merge, or
  advance past the fork, and the one-shot transport is torn down
  after the call. The same `peer_forks` evidence/flag is written.
- The CLI `oag peer add-reticulum` (`oag-cli/src/commands.rs:269-285`)
  prints "synced with ...", the applied/known/forks counts, and the
  warnings; the core `oag peer add`/`oag peer sync` print the same
  summary (`commands.rs:30-42,44-76`). The fork count is visible in
  the CLI output, but there is no resolution command. `oag peer
  sync` rejects a stored `reticulum:` address and directs the user to
  `oag peer add-reticulum` (`commands.rs:58-64`).

The `oag-reticulum` loop is one-shot, not a gossip loop; the core
loop is the periodic one. Both are pull-only; the `/events` POST
push path is separate (0371) and also has no fork resolution — it
counts a fork as `skipped` and continues with later submitted events.

## Visibility, trust, removal, and rebuild

- `oag peer list` prints each peer's `forked` boolean
  (`oag-cli/src/commands.rs:210-222`); `oag peer forks <peer_id>`
  prints each evidence row's sequence, both event ids, `detected_at`,
  and `event_b_signed_json` (`commands.rs:237-259`). The `Forks`
  command help says it shows both conflicting ids and the incoming
  signed JSON, with the already-accepted side retrievable by id
  (`main.rs:542-550`).
- `trust_score` returns 0.0 immediately when `forked` is true
  (`trust.rs:69-83`); `compute_trust` reads the flag
  (`trust.rs:113-141`). `federation_allows` compares the score to the
  service's `minimum_trust`; the default is 0.0, and only ephemeral
  mode sets a nonzero threshold (`service.rs:63-66,119`,
  `trust.rs:33-39`). With positive minimum trust, a forked origin is
  refused before the fetch unless the same-cluster exception applies;
  with the default, the loop still tries.
- `oag peer remove <peer_id>` calls `remove_peer`
  (`commands.rs:226-235`; `peers.rs:94-107`), which deletes
  `peer_addresses` and the `peers` row. It does not delete
  `peer_forks`; that table has no FK to `peers`, so the evidence rows
  remain and can still be listed by `oag peer forks <peer_id>`
  (the peer row/flag is gone). `rebuild_projection`'s
  `clear_projection_tables` list (`oag-storage/src/repo/rebuild.rs:
  1-44`) covers graph projection tables, not `peer_forks`/`peers`; the
  rebuild doc says peer-network tables are not derived. A projection
  rebuild therefore leaves the fork evidence and flag intact. The
  wipe helper is also not a database reset; it does not clear
  `peer_forks`.
- The local origin head is a projection/`event_origins` value, not a
  peer table; a fork does not advance it. No resolver/merge code path
  was found in `oag-sync`, `oag-reticulum`, `oag-cli`, `oag-api`,
  `oag-graph`, or `oag-storage`, and no `fork` logic appeared in
  `oag-mesh`'s crates. The only fork-related commands found are the
  read-only `peer forks` and the forked status in `peer list`.

## What is durable, rejected, and left behind

Durable:

- The first fork at a `(peer_id, sequence)` commits a `peer_forks`
  row with both ids, the detection time, and the incoming signed
  JSON; later detections at the same pair do not duplicate the row.
- `peers.forked` is set to 1 and stays 1 across later hellos/upserts
  (the upsert does not reset it). It is cleared only by deleting the
  peer row via `oag peer remove`.
- The origin head stays before the fork; the existing event remains
  in the event log; the incoming event remains only in
  `peer_forks.event_b_signed_json`; the incoming event is not
  projected and the fork transaction does not re-project the existing
  event. Later events on either branch are not pulled past the fork by
  the sync loop.
- `peer_forks` and `peers` survive a projection rebuild (peer
  tables are outside the wipe list). `oag peer remove` leaves the
  evidence orphaned but readable by peer id; it deletes the flag
  with the peer row.

Rejected / not applied:

- The incoming event at the fork is not inserted into `events` and is
  not projected. The existing event at that sequence was already
  projected when accepted and is not replaced or projected twice by
  the fork transaction. The origin head does not advance.
- The sync loop records the fork and breaks the inner loop; it does
  not retry the same tick, does not merge, and does not skip the
  origin by default. The next tick re-encounters the fork, re-counts
  it, and re-applies the same evidence insert (ignored).
- `oag peer remove` is not a resolution: it removes the peer and
  flag but leaves the evidence and does not fetch/merge either
  chain. A projection rebuild is not a resolution; it leaves the
  fork state.

Left behind / unknown:

- The forked origin is parked. The operator has read-only visibility
  and a peer-removal action, but no inspected command/background path
  advances past the fork or combines the chains. Whether the stored
  evidence is sufficient for a policy-compliant merge is not
  established by the code; the existing event is in the event log and
  the incoming signed JSON is in `peer_forks`, so both sides are
  individually recoverable, but no merge implementation or policy is
  present. Whether a resolver exists outside these six repositories
  is not claimed; the finding covers the inspected source trees.
- The `peers.forked` flag being sticky means a corrected peer or a
  repaired chain does not automatically clear trust or unstick the
  sync; removing the peer is the only inspected clearing action and
  is destructive to the peer row/addresses and does not remove the
  evidence. The default trust policy will keep retrying the fork; a
  positive minimum trust will refuse the origin but will not resolve
  it.

## Evidence labels

- `Implemented`: the fork detection/return, `peer_forks` PK and
  `INSERT OR IGNORE`, `event_b_signed_json` migration, `mark_forked`,
  the sticky `upsert_peer`, the two pull loops' break/continue and
  no-resolver behavior, the read-only CLI commands, the trust hard
  floor, the `remove_peer` scope, the rebuild exclusion of peer
  tables, and the fact that the incoming event is not projected and
  the origin head does not advance (the existing event remains as
  previously projected). Source-level facts only;
  no target test, server, or client was run.
- `Inferred`: that the default loop will keep retrying the same fork
  point and re-counting it indefinitely until an external actor
  changes state (the loop/head/evidence code implies it; not
  executed); that `oag peer remove` leaves the evidence readable but
  orphaned (the remove scope and the missing FK imply it); and that
  both sides are individually recoverable from `events` and
  `peer_forks.event_b_signed_json` (the storage contents; not a merge
  execution).
- `Unknown`: whether any resolver/merge path exists outside the
  inspected six repositories; whether the protocol intends operator
  resolution, automatic merge, or a future feature; whether the
  stored evidence is sufficient for a policy-compliant merge; and
  whether the sticky forked flag should be cleared by a successful
  later hello or a chain repair (the code does not do so).

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0372a | Fork detection/return, `peer_forks` PK/`INSERT OR IGNORE`, `mark_forked`, sticky `upsert_peer`, `remove_peer` scope, rebuild exclusion | `oag-events/src/ingest.rs:88-121`; `oag-storage/src/repo/peers.rs:32-53,94-107,127-161`; `0002_peers.sql:20-29`; `0007_fork_evidence.sql`; `oag-storage/src/repo/rebuild.rs:1-44` |
| B-0372b | Core pull loop fork break/retry, no resolver, per-error accounting, trust default | `oag-sync/src/service.rs:349-459`; `oag-sync/src/gossip.rs:13-45`; `oag-sync/src/trust.rs:33-39,69-83,113-141` |
| B-0372c | Reticulum one-shot pull loop, same fork break, CLI summary | `oag-reticulum/src/client.rs:71-184`; `oag-cli/src/commands.rs:30-76,226-285`; `oag-cli/src/main.rs:531-572` |
| B-0372d | Read-only evidence/list, no resolver in core/mesh; open questions on evidence | `oag-cli/src/commands.rs:210-259`; `oag-cli/src/main.rs:542-550`; `OPEN_QUESTIONS.md:431-440`; `oag-mesh` grep for fork (no source hits) |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422` (and the recorded oag-mesh
head for the negative search). Verification: source inspection only.
No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0371 documented the sync apply order, the 1000-event page,
the fork break/retry, the push path, and the actor dependency. This
finding closes the fork lifecycle itself: the evidence/flag state, the
sticky upsert, the two pull loops, the read-only CLI and peer-removal
scope, the rebuild exclusion, the trust floor, and the absence of a
resolver/merge path in the inspected core and Reticulum trees. No
source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: actor-key re-add and duplicate semantics —
`ActorKeyAdd`/`ActorKeyRevoke` in the payload/CLI surface,
`oag-cli/src/commands.rs` key add/revoke commands,
`oag-storage/src/repo/actors.rs::create_key`/`revoke_key`, and the
protocol/spec text, to separate the hard duplicate-key failure and the
committed revoke no-op from any intended re-add/merge policy.
