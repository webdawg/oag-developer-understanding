# 0298 — Remote ingest verifies, then commits in one immediate transaction

Claim `B-0298`: at core `fb54e431332a030a566099c76fb2558084765422`,
`ingest_remote_event` verifies the signature and derives the event ID itself,
checks the origin/key relationship, then uses a `BEGIN IMMEDIATE` transaction
to idempotently apply, skip, or flag a fork. A different event at the same
origin sequence is recorded as fork evidence, not projected.

## Order of behavior

1. `verify_and_derive_id` canonicalizes the unsigned envelope, decodes a
   64-byte signature, verifies it with `EVENT_ID_DOMAIN`, and derives the event
   ID from canonical bytes of the whole signed envelope. Caller-supplied IDs
   are never trusted.
2. The claimed origin peer ID is parsed and compared with the ID derived from
   the caller-provided verifying key. The caller, not this function, decides
   which key is trusted for that origin.
3. A `BEGIN IMMEDIATE` transaction starts before reading `find_event_id_at`
   and `get_origin`; the source explains this avoids `SQLITE_BUSY_SNAPSHOT`
   read-to-write upgrade failures.
4. If the origin/sequence already holds the same event ID, the transaction
   commits and returns `AlreadyKnown`. A different ID creates/updates the peer
   row, records the fork with both IDs and the incoming signed JSON, marks the
   peer forked, commits, and returns `Forked` without advancing the head.
5. Otherwise the local origin row supplies the expected next sequence and
   head. `validate_chain` requires exact sequence continuation and an exact
   previous-event match; gaps are rejected rather than queued.
6. The event row is inserted, its payload projected, and the origin head
   advanced inside the same transaction before commit. The outcome is
   `Applied`.

## What is durable, rejected, and left behind

Durable: applied events, projected graph rows, and origin head rows; for a
fork, a peer row, fork evidence row, and forked marker. A replay leaves no
second event. The tracing span records event ID, origin, and result for all
paths.

Rejected: invalid signature length/signature, malformed origin/previous IDs,
origin/key mismatch, sequence gaps, previous-event mismatch, and storage
errors. Rejected events leave no event row; a fork path is the exception that
intentionally records evidence.

The transaction spans insert, projection, and head advance, so a projector
failure rolls the whole application back. No remote event was ingested.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0298a | Implemented signature verify and ID derivation | `crates/oag-events/src/validate.rs:1-25` |
| B-0298b | Implemented ingest order and outcomes | `crates/oag-events/src/ingest.rs:11-23`, `46-76`, `83-167` |
| B-0298c | Implemented chain validation | `crates/oag-events/src/validate.rs:27-50` |
| B-0298d | Implemented fork recording | `crates/oag-events/src/ingest.rs:88-121` |
| B-0298e | Changed transaction mode since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-events/src/ingest.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No event was
ingested.

## Change since the previously explained commit

The only ingest diff in the compared range changes `pool.begin()` to
`begin_with("BEGIN IMMEDIATE")` and documents the concurrency failure it
prevents. Findings 0134 and 0132 still describe ordering and missing-evidence
behavior; this finding records the current verify/commit boundary.

## Next investigation

Trace `oag_events::commit::commit_local_event` at the current head: how local
writes compare with remote ingest, sequence assignment, and projection
atomicity.
