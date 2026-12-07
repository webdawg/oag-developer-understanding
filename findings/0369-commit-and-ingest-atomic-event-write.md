# 0369 — Commit and ingest: one-transaction event write, projection, origin advance, duplicate/fork/gap handling

Claim `B-0369`: at `open-agent-graph` `fb54e431332a030a566099c76fb2558084765422`,
the commit/ingest boundary is two paths that share the projector and the
same atomic write shape. `commit_local_event` builds and signs a new
event from the local identity, reads the local peer's `event_origins`
head, inserts the raw event, projects it, advances the origin, and
commits all three in one `BEGIN IMMEDIATE` transaction. If the insert
reports the event id already existed, it refuses rather than projecting
twice. `ingest_remote_event` takes an already-trusted verifying key,
verifies the signature and derives the event id (never trusting a
caller-supplied id), checks the claimed origin matches that key, opens
`BEGIN IMMEDIATE`, and then either returns `AlreadyKnown` for the same
`(origin, sequence)`, records a `Forked` outcome (and peer/fork evidence)
without projecting either event or advancing the origin, validates the
contiguous chain, or inserts/projects/advances and commits. Both paths
project inside the same transaction as the event row and origin advance;
a projector error rolls the whole thing back. The projector's
idempotence is the caller's contract (0368): the local path relies on
the insert guard, the remote path on the duplicate/fork checks. The
remote path trusts the caller-supplied verifying key for the origin and
does not decide which key to trust; it also does not check the acting
actor's permissions, only the origin's signature/chain. The `ActorDeclare`
outcome is returned so the caller can attach a key using the derived
actor id.

## Why it matters

A developer may see a single `project` call and assume the event and its
projection are independently durable. The commit/ingest paths make the
raw event, the projection, and the origin head one atomic unit: a crash
or projector error leaves none of them committed. The paths also
distinguish the cases that look similar but must not be treated the
same: an exact duplicate is a no-op, a different event at the same
origin/sequence is a fork that is recorded but not applied, and a
sequence gap or wrong previous event is rejected. The remote path
verifies the origin's signature and derives the id, but it trusts the
caller's key for the origin and does not authorize the acting actor
inside the event; the local path signs and does not verify. The
`ProjectionOutcome::ActorDeclared` return is not just a convenience: it
is how a caller learns the deterministic actor id created by
`ActorDeclare` so it can attach a key in the same logical flow. The
commit path is not safe to call concurrently for the same peer on its
own; the service layer serializes in-process and `BEGIN IMMEDIATE` avoids
the deferred-transaction busy-snapshot failure.

## Order of behavior

### Local commit: `commit_local_event`

`crates/oag-events/src/commit.rs:27-95`:

1. Opens `BEGIN IMMEDIATE` (not deferred). The comment explains a
   deferred transaction would read `event_origins` and then write, and a
   concurrent commit could invalidate the read snapshot, producing
   `SQLITE_BUSY_SNAPSHOT` that `busy_timeout` does not cover.
2. Reads the local peer's `event_origins` row. If present, the next
   sequence is `highest_contiguous_sequence + 1` and the previous event
   is `head_event_id`; if absent, sequence 1 and no previous. It does
   not use `highest_seen_sequence` for the local head.
3. Calls `build_and_sign(identity, next_sequence, previous_event,
   created_at, payload)` to produce the signed event and event id.
   The local identity signs; this path does not verify a remote
   signature.
4. Canonicalizes the signed payload and decodes the signature, then
   calls `events_repo::insert_event` with the `StoredEvent` (event id,
   origin peer, sequence, previous event, event type string, canonical
   payload, created_at, signature) and the same `created_at` for
   `received_at`. `insert_event` returns whether the insert happened; if
   false, the function returns `EventsError::NotFound` with
   "event ... already existed unexpectedly." The comment says this
   should be unreachable for self-generated events but projecting twice
   would violate invariant 8, so it refuses rather than guess.
5. Calls `project(&mut tx, event_id, created_at, &signed.unsigned.payload)`
   in the same transaction. The `ProjectionOutcome` (including
   `ActorDeclared`) is kept.
6. Calls `events_repo::advance_origin` for the local peer with the next
   sequence and event id, then commits. On any error before commit, the
   transaction rolls back, so the raw event, projection, and origin
   advance are not partially committed.
7. Returns `(event_id, ProjectionOutcome)`.

The function is documented as not safe to call concurrently for the same
peer on its own: interleaved calls can fail with `SQLITE_BUSY_SNAPSHOT`
rather than wait. `GraphService::commit_event`
(`crates/oag-graph/src/service.rs:158-167`) takes the service's
`commit_lock` (`tokio::sync::Mutex<()>`, documented at `76-95`) before
calling `commit_local_event`; the doc says the `BEGIN IMMEDIATE` fix
removes the `SQLITE_BUSY_SNAPSHOT` hazard at its cause and the lock
remains defense in depth. `commit_event` is the only path any
`GraphService` method should use. The return `ProjectionOutcome` lets a
caller use the `ActorDeclared` id (for example, to attach a key) after
the commit succeeds.

### Remote ingest: `ingest_remote_event`

`crates/oag-events/src/ingest.rs:46-167`:

1. Calls `verify_and_derive_id(&signed, &verifying_key)`
   (`validate.rs:10-25`): canonicalizes the unsigned envelope, decodes
   the 64-byte signature, verifies it under `EVENT_ID_DOMAIN` with the
   supplied key, canonicalizes the signed envelope, and derives the
   event id from it. The caller-supplied id is not trusted; the id is
   recomputed. A bad signature/length returns an error before any
   transaction.
2. Parses the claimed `origin_peer` and checks it equals
   `PeerId::from_public_key(&verifying_key)`; a mismatch returns
   `OriginKeyMismatch`. The caller must pass the already-trusted key for
   the origin (from a prior hello or the peers table); this function
   does not decide which key to trust. The doc says this explicitly.
3. Opens `BEGIN IMMEDIATE` (same deferred-transaction reason as local
   commit). It checks `find_event_id_at(origin, sequence)`:
   - If the existing event id equals the incoming id, commits the empty
     transaction and returns `IngestOutcome::AlreadyKnown(event_id)`.
     No projection, no origin advance.
   - If a different event exists at that sequence, it upserts the peer,
     records a fork (`record_fork` with existing/incoming ids, received
     at, and the signed JSON), marks the origin forked, commits, and
     returns `Forked { existing, incoming }`. Neither event is projected
     and the origin head is not advanced. The fork is recorded as
     evidence even if the origin is new.
4. If no event exists at that sequence, reads the origin row and
   computes the expected next sequence/head (`highest_contiguous_sequence
   + 1`, head; 1/None for a new origin), then calls
   `validate_chain(expected_next_sequence, expected_head, sequence,
   previous_event)` (`validate.rs:31-50`). A sequence mismatch returns
   `SequenceGap`; a previous-event mismatch returns
   `PreviousEventMismatch`. Out-of-order/gap delivery is rejected
   outright, not queued.
5. Canonicalizes the payload/signature, calls `insert_event` (the
   return value is ignored here; the duplicate/fork check above is the
   guard), calls `project` in the same transaction with the signed
   event's `created_at`, calls `advance_origin` for the remote origin,
   and commits. A projector error rolls back the event/projection/origin
   change. Returns `IngestOutcome::Applied(event_id, outcome)`.

The remote path's trust boundary is the caller-supplied verifying key:
it verifies that the signature belongs to that key and that the key
derives to the claimed origin, but it does not decide whether that key
is trustworthy. It also does not check the acting actor's permissions
for an assertion; it verifies the event's origin signature and chain.
The local path signs with the local identity and does not verify a
remote signature. The `IngestOutcome` distinguishes `Applied`,
`AlreadyKnown`, and `Forked`; the caller can decide what to do with a
fork (the code records it and does not resolve it).

### Shared shape and differences

Both paths use one transaction, `BEGIN IMMEDIATE`, insert the raw event,
call the projector, advance the origin, and commit. The local path
computes the next sequence/head from the local origin and signs; the
remote path verifies the signature/derives the id, checks the key/origin
binding, handles duplicate/fork/chain cases, and uses the signed
`created_at`/`received_at` as appropriate. The local path's duplicate
guard is the insert result; the remote path's duplicate/fork guard is
the `find_event_id_at` check before the insert/chain validation. The
projector is the same code in both (0368), so the projection semantics
and cross-event ordering requirements are shared. The remote path does
not project a fork or a duplicate; the local path does not encounter a
remote fork (it is the origin). The `ProjectionOutcome::ActorDeclared`
is returned by both when the projected event is an `ActorDeclare`; the
remote caller can use it, but the remote path is not normally the one
attaching a key to the declared actor.

## What is durable, rejected, and left behind

Durable:

- A successful local commit writes the signed event row, the projection
  rows/refs, and the local origin head in one transaction; a successful
  remote ingest does the same for the remote origin. The projector's
  writes are durable only with the event row and origin advance; a
  projector error rolls them back.
- An exact duplicate remote event is a committed no-op (the empty
  transaction commits and returns `AlreadyKnown`); it does not project
  or advance the origin. A fork is committed as peer/fork evidence but
  neither event is projected and the origin head is not advanced; the
  caller must resolve the fork. A gap/wrong previous event is rejected
  before insert/projection; no partial state is committed.
- The local commit's return `(event_id, ProjectionOutcome)` is durable
  only after commit; the actor id from `ActorDeclared` is available to
  the caller after the commit succeeds.

Rejected:

- A bad signature, bad signature length, origin/key mismatch, sequence
  gap, wrong previous event, or duplicate/fork case is handled before
  or without a partial applied projection. A projector error or a
  constraint violation aborts the transaction; the event row and origin
  advance are not committed. The local path's insert guard returns
  `NotFound` if the event id already exists, refusing to project twice.
- The remote path trusts the caller's key and does not verify the
  acting actor's permissions; it also does not decide key trust. Those
  are caller/architecture responsibilities, not ingest checks. The
  local path does not verify a remote signature because it signs; a
  caller that passes a foreign identity/payload to `commit_local_event`
  would be signing as that local identity, which is a caller error, not
  a validation the function performs.

Left behind / failure scenarios:

- A crash before commit leaves no event/projection/origin change (the
  transaction is rolled back). A crash after commit leaves the event,
  projection, and origin head together. A projector failure during
  commit/ingest rolls back the transaction; the caller sees the error
  and no applied event.
- A remote duplicate that arrives after a fork is still handled by the
  duplicate/fork logic: if the same sequence now has a different event,
  the incoming is a fork; if it has the same event id, it is
  `AlreadyKnown`. The fork evidence is not automatically resolved; a
  later event at the same sequence can be another fork, and the origin
  head is not advanced by forks. The caller/sync layer must decide how
  to merge or reject the fork.
- The remote path's out-of-order rejection means a client that fetches
  out of order will see `SequenceGap`; the sync client's contiguous
  ascending fetch avoids this in the current design, but the ingest
  itself does not queue gaps. A fork is recorded, not auto-merged; the
  incoming event is not applied.
- The local commit's "should be unreachable" duplicate error is a
  refusal, not a silent no-op; if it ever fires, the transaction is
  not committed and the caller gets an error. The in-process
  `commit_lock` and `BEGIN IMMEDIATE` reduce the race but do not make
  the function safe for arbitrary concurrent external callers; the
  doc says every real caller goes through `GraphService::commit_event`.
- The `ProjectionOutcome::ActorDeclared` id is available after commit;
  if the caller uses it to attach a key, that is a separate commit. The
  actor declaration and the key add are not one atomic operation unless
  the caller makes them so.

## Evidence labels

- `Implemented`: the local commit sequence, insert guard, projector
  call, origin advance, single commit, service lock, remote
  verify/derive/key check, duplicate/fork/chain handling, projection,
  origin advance, commit, and the `IngestOutcome` variants.
  Source-level facts only; no target test, server, migration, or client
  was run.
- `Inferred`: that the local duplicate error is effectively unreachable
  for self-generated events (the code says so; the test coverage for a
  same-peer concurrent duplicate is limited); that the service lock and
  `BEGIN IMMEDIATE` together prevent the `SQLITE_BUSY_SNAPSHOT` hazard
  for the real `GraphService` path (the doc says so; the code's lock
  and immediate transaction are present); and that the remote path
  does not authorize the acting actor (it has no `AuthContext`; the
  event's origin signature is what it verifies). These follow from the
  code/doc; no live concurrent ingest test was run.
- `Unknown`: whether every caller goes through `GraphService::commit_event`
  (the doc says it is the only path any method should use), whether the
  sync layer ever presents out-of-order or fork events in a way the
  caller handles, and whether the remote path should perform acting-actor
  authorization in some deployment. The code's scope is the origin
  signature/chain/duplicate/fork handling.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0369a | Local commit: BEGIN IMMEDIATE, origin head, build/sign, insert guard, project, advance origin, commit; not safe concurrently on its own; service lock | `oag-events/src/commit.rs:11-95`; `oag-graph/src/service.rs:76-95,158-167` |
| B-0369b | Remote ingest: verify/derive id, key/origin binding, BEGIN IMMEDIATE, duplicate/fork/chain cases, project, advance origin, commit; `IngestOutcome` variants | `oag-events/src/ingest.rs:11-167`; `oag-events/src/validate.rs:7-50` |
| B-0369c | Shared projector/redaction/ordering behavior; `ActorDeclared` return | `oag-events/src/projector.rs:11-76`; `oag-graph/src/rebuild.rs:31-82` |
| B-0369d | Tests: apply/idempotent replay, sequence gap, fork/chain behavior; rebuild/redaction tests | `oag-events/src/ingest.rs:229-260` and later fork/chain tests; `oag-graph/src/tests.rs:1051-1169` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0368 documented the projector's event-to-projection mapping and
ordering. This finding closes the commit/ingest boundary: the local
sign/commit path, the remote verify/derive/duplicate/fork/chain path,
the shared atomic transaction and origin advance, the caller/remote
trust boundaries, and the `ProjectionOutcome::ActorDeclared` use. No
source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the repo write functions each projector arm
calls (`oag-storage/src/repo/{nodes,edges,assertions,actors}.rs`), to
document insert/insert-if-missing behavior, foreign keys, and the
duplicate/actor-key edge cases; then the sync client's fetch/apply
order and how it handles the `IngestOutcome::Forked` case.
