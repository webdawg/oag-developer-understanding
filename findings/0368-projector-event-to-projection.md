# 0368 — The projector maps validated event payloads to projections, with caller-enforced idempotence and cross-event ordering

Claim `B-0368`: at `open-agent-graph` `fb54e431332a030a566099c76fb2558084765422`,
`oag_events::projector::project` is the write-side dispatcher from a
validated `EventPayload` to the SQLite projection tables. It is
exhaustive over the payload enum: `AssertRelation`, `AddEvidence`,
`VerifyAssertion`, `DisputeAssertion`, `RetractAssertion`,
`SupersedeAssertion`, `ActorDeclare`, `ActorKeyAdd`, `ActorKeyRevoke`,
and `NodeAlias` are the ten arms; the match is exhaustive. It is not
self-idempotent: it
assumes the caller has already checked the event id is new, as the doc
says and as the rebuild transaction's wipe makes true. It runs inside
the transaction that inserts the raw event row on commit, or inside the
rebuild transaction after wiping the projections. It inserts/updates the
projection rows and, for several events, `event_refs`; it does not
insert the raw event row or `event_origins`. It validates structural
references and enums, not signatures or actor permissions; the commit/
ingest layer handles those before projection. It is redaction-blind:
redactions are re-applied after a full replay by the rebuild, not by
the projector. Cross-event references are checked at projection time
(assertion/node exists), so replay order matters; `AssertRelation` is
the one arm that auto-creates nodes. A forward reference fails with
`NotFound` and aborts the rebuild/transaction.

## Why it matters

The projector is the bridge between the immutable event log and the
derived projection. A developer may see the rebuild replay and assume it
is a simple pass over events; it is a sequence of event-specific writes
with different reference requirements and side effects. `AssertRelation`
can create nodes and an edge, but `AddEvidence`/`VerifyAssertion`/
`DisputeAssertion`/`RetractAssertion`/`SupersedeAssertion` require an
existing assertion; `NodeAlias` requires an existing node; `ActorDeclare`
derives a deterministic actor id but does not check for an existing
actor; `ActorKeyAdd`/`Revoke` do not check the actor explicitly (the key
table's foreign key/revoke behavior applies). The projector does not
check the event id itself; the caller does. It does not apply
redactions; the rebuild re-applies them after replay. It does not
re-run signatures or permissions; those are commit/ingest concerns. The
rebuild's correctness depends on replaying in insertion/rowid order and
on the projector's reference checks; a forward reference aborts the
rebuild. The projector's return value matters for `ActorDeclare` (the
actor id) but is otherwise `Unit`.

## Order of behavior

### The dispatch and contract

`projector::project` (`crates/oag-events/src/projector.rs:28-76`) takes
a `&mut SqliteConnection`, the `event_id`, `created_at`, and
`&EventPayload`, and matches the payload. The doc at `22-27` says the
call applies the payload inside the same transaction the raw event row
was inserted in, and that the caller is expected to have already checked
`event_id` wasn't already present; duplicate delivery must be a no-op
via that guard. The function itself has no event-id uniqueness check
and does not insert the `events` row or `event_origins`. It returns
`ProjectionOutcome::Unit` for most arms and
`ProjectionOutcome::ActorDeclared { actor_id }` for `ActorDeclare`, so
the caller can immediately attach a key using the derived id. The match
covers the ten payload variants; the function is exhaustive, so a new
payload variant requires a new arm.

The projector is a pure write-side projection of the payload. It does
not verify signatures, check actor permissions, or enforce the event
log's uniqueness; those happen before projection in the commit/ingest
path. It is also redaction-blind: it writes the payload's values, and
the rebuild re-applies `redactions`/`actor_identity_uri_redactions`
after replaying.

### Representative event mappings

| Payload | Projection writes | Cross-event requirement / notes |
| --- | --- | --- |
| `AssertRelation` | Resolve/create subject and object nodes by canonical identifier and node type; `edges::insert_if_missing`; insert `Assertion` with id = event id, status Active; add `event_refs` for assertion, edge, subject, object | No existing assertion required; it is the arm that auto-creates nodes. The actor id is parsed from the payload but not checked here; the edge is insert-or-missing, the assertion is inserted. |
| `AddEvidence` | Require the assertion to exist; build evidence metadata by merging `pinned_cid` into `metadata` (`ipfs_cid` wins; non-object metadata starts empty); insert `Evidence` with id = event id; add `event_refs` for the assertion | The assertion must already exist. No actor/observer field; the evidence payload is what it is. |
| `VerifyAssertion` | Require the assertion; insert `Observation` with id = event id, observer actor, result, observed_at, created_at; add `event_refs` for the assertion | The assertion must exist. The observer actor is parsed but not checked here. |
| `DisputeAssertion` | Require the assertion; insert `Dispute` with id = event id; set the assertion status to `Disputed`; add `event_refs` for the assertion | The assertion must exist. A second dispute inserts another dispute and keeps the status. |
| `RetractAssertion` | Require the assertion; insert `Retraction` with id = event id; set status `Retracted`; add `event_refs` for the assertion | The assertion must exist. A second retraction inserts another retraction and keeps the status. |
| `SupersedeAssertion` | Require both old and new assertions; insert `Supersession` with id = event id; set the old assertion status `Superseded`; add refs for old and new | Both assertions must exist. It does not check that the new assertion is not already superseded or that the old/new relationship is otherwise valid. |
| `ActorDeclare` | Parse actor type and optional public key; derive actor id from the public key or, if absent, the event id; insert `Actor` (metadata `{}`); return `ActorDeclared { actor_id }` | It does not check for an existing actor before inserting. A repeated declaration with the same public key but a different event id derives the same actor id and is not made idempotent by this arm. |
| `ActorKeyAdd` | Parse actor id and 32-byte key hash; parse permissions (unparseable entries are filtered, not rejected); `actors::create_key` | It does not check that the actor exists explicitly; the key table's foreign key/behavior applies. No event-ref insertion. |
| `ActorKeyRevoke` | Parse the 32-byte key hash; `actors::revoke_key`, which tolerates already revoked/unknown keys | No event-ref insertion; the comment says this mirrors the other arms' tolerance for a no-op rather than assuming a prior state. |
| `NodeAlias` | Parse node id and alias type; require the node to exist; insert `NodeAlias` with `source_assertion: None` | The node must exist. It does not check for an existing alias; the alias insert's behavior applies. |

The table is a summary of the code at `projector.rs:92-421`; the exact
row functions are in `oag-storage::repo` (nodes/edges/assertions/
actors). The projector adds `event_refs` for `AssertRelation`,
`AddEvidence`, `VerifyAssertion`, `DisputeAssertion`, `RetractAssertion`,
and `SupersedeAssertion`; `ActorDeclare`, `ActorKeyAdd`,
`ActorKeyRevoke`, and `NodeAlias` do not add refs in this file.

### Ordering, idempotence, and rebuild

The projector's cross-event checks make replay order significant.
`AssertRelation` is the only arm that creates nodes; the other arms
require existing assertions or a node. The rebuild reads events with
`ORDER BY rowid` (the same insertion order used by commit), so a later
`AddEvidence` after its assertion, a later `NodeAlias` after its node,
and a later `SupersedeAssertion` after both assertions will project
correctly. A forward reference would return `NotFound` and abort the
transaction; the rebuild does not auto-create the missing target.
The `AssertRelation` node creation is idempotent per identifier (it
checks `get_by_id` before `insert_if_missing`), and the edge is
`insert_if_missing`, so re-running that arm after the node/edge exists
does not duplicate them; the assertion, however, is inserted with the
event id, so the projector itself is not idempotent without the caller's
event-id guard. The rebuild wipes the projections before replaying, so
the event-id guard is not needed there; the commit path relies on the
caller having checked the event id. The projector does not insert
`event_origins`; that is the commit/ingest path's responsibility.

Redactions are not applied by the projector. The rebuild replays all
events through the projector, then lists `redactions` and
`actor_identity_uri_redactions` and re-applies them
(`oag-graph/src/rebuild.rs:65-73`), because the events themselves are
immutable and would otherwise resurrect redacted evidence/actor values.
The projector's `AddEvidence` metadata merge (`build_evidence_metadata`)
is separate from redaction: it merges the validated `pinned_cid` into
the evidence metadata with `ipfs_cid` winning on collision; a
non-object metadata value starts from an empty object.

The projector is a SQLite write-side projection (plus reads for
reference checks);
it does not mutate the event log, the peer tables, `node_authority`, or
the redaction tables. It does not commit; the caller owns the
transaction. It does not return the new rows, except the actor id for
`ActorDeclare`; the caller already has the event id/payload. It does
not run the row-level `migrate_to_current` shim or convert-perm
functions explicitly; the write path inserts current-shape rows, and
the read conversions use the no-op version-1 shim from 0366.

## What is durable, rejected, and left behind

Durable:

- A projected event writes the projection rows and any `event_refs`
  inside the caller's transaction; the raw event row is written by the
  commit/ingest path in the same transaction. The projection is
  durable only as part of that transaction; the projector itself does
  not commit.
- `AssertRelation` can create nodes and an edge and inserts the
  assertion; `AddEvidence` and the lifecycle arms require an existing
  assertion; `NodeAlias` requires an existing node. The projector's
  reference checks make the dependency explicit.
- The rebuild's wipe/replay/redaction is one transaction (0365); the
  projector is the replay step. A successful replay commits the
  projection and reapplies redactions; the event log is untouched.

Rejected:

- A forward/missing reference returns `EventsError::NotFound` (for
  assertion/node) or a parse/type error; the caller's transaction
  aborts, so no partial projection is committed. The projector does not
  auto-create an assertion/actor for these arms, and it does not skip
  the event.
- `ActorKeyAdd` filters unparseable permissions rather than rejecting
  the event; that is a projection-time tolerance, not a rejection. A
  malformed key hash length returns `BadSignatureLength`; a malformed
  actor id/key hex returns a parse error. `ActorDeclare` errors on an
  unknown actor type, bad public-key hex, or bad key length.
- The projector does not reject a duplicate logical actor declaration
  with a different event id; it derives the same actor id from the
  public key and inserts, which may conflict with the actor primary
  key. The caller's event-id guard, not the projector, is the
  idempotence boundary.
- The projector does not apply redactions; a redacted event is replayed
  with its original values and then the redaction is re-applied. If the
  rebuild stops before the redaction re-application, the transaction
  rolls back (0365).

Left behind / failure scenarios:

- A projector error inside the commit transaction rolls back the raw
  event row and the projection writes; the event is not committed. A
  projector error inside the rebuild transaction rolls back the wipe/
  replay/redactions; the projection returns to its pre-rebuild state
  (SQLite transaction semantics).
- A forward reference or a missing target is a hard failure, not a
  skip. The rebuild aborts; the local event log still contains the
  event, and the projection remains at the pre-rebuild state. The
  operator/next rebuild must resolve the ordering or the event's
  references; the projector does not repair forward references.
- `ActorKeyAdd`'s filtered permissions mean an unknown permission
  string is silently dropped from the key's permission list. That is a
  projection-time behavior, not an event rejection; the event still
  commits with the parsed subset. The actor key row's foreign key still
  applies.
- `ActorDeclare`'s deterministic actor id and lack of an existence check
  mean a repeated logical declaration with a different event id is not
  idempotent at the actor table. The rebuild wipes first, so a normal
  rebuild is not affected; the local duplicate-event path is protected
  by the caller's event-id check. A different event id with the same
  public key is a different event and may conflict.
- The projector does not insert `event_origins`; if the commit/ingest
  path fails before that, the event row/origin and projection are not
  committed together. The projector assumes the caller's transaction
  includes the raw event row.

## Evidence labels

- `Implemented`: the exhaustive dispatch, the representative mappings,
  the reference checks, the actor id derivation, the metadata merge,
  the `event_refs` writes, the no-event-id/self-idempotence contract,
  and the caller/rebuild transaction usage. Source-level facts only;
  no target test, server, migration, or client was run.
- `Inferred`: that a duplicate logical actor declaration with a
  different event id conflicts at the actor primary key (the projector
  does not check; the actor insert's key behavior applies); that a
  forward reference aborts the rebuild (the code returns `NotFound`);
  and that the commit/ingest path owns signature/authorization/origin
  writes. These follow from the code and the surrounding architecture;
  no live commit/rebuild test was run.
- `Unknown`: whether every payload variant has the same cross-event
  contract (the table covers the ten arms in this file), whether any
  caller relies on the projector being self-idempotent without the
  event-id guard, and whether the projector's filtered permissions are
  intended or a gap. The spec's event/rebuild sections are design
  intent; the code is the implementation.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0368a | Exhaustive `project` dispatch; same-transaction/caller-event-id contract; `ProjectionOutcome`; no event/origin insert | `oag-events/src/projector.rs:11-76` |
| B-0368b | `AssertRelation` node/edge/assertion/refs; `AddEvidence` assertion requirement/metadata merge/ref; `VerifyAssertion` observation/ref; `DisputeAssertion`/`RetractAssertion`/`SupersedeAssertion` assertions/status/refs; `ActorDeclare` deterministic id/insert/return; `ActorKeyAdd`/`Revoke`; `NodeAlias` node requirement/insert | `oag-events/src/projector.rs:78-421` |
| B-0368c | Rebuild/commit transaction usage; rowid ordering; redaction re-application after replay; projector redaction-blind | `oag-graph/src/rebuild.rs:31-82`; `oag-storage/src/repo/events.rs:175-183` |
| B-0368d | Tests: rebuild reproduces graph state and includes cross-event ordering dependencies; storage/graph rebuild/redaction tests | `oag-graph/src/tests.rs:1051-1169`; `oag-graph/src/redaction.rs:354-593` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0367 covered the database backup/identity-restore surface and
named the projector as the next gap. This finding documents the
projector's dispatch, per-event projections, cross-event reference
requirements, the caller-enforced idempotence contract, the
redaction-blind/replay-reapply split, and the rebuild ordering. No
source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the commit/ingest path that calls `project`
and owns the event-row insert, `event_origins`, duplicate-event guard,
signature/authorization checks, and the `ProjectionOutcome::ActorDeclared`
use; then the repo write functions each projector arm calls.
