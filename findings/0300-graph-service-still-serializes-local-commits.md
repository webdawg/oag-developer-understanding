# 0300 — GraphService still serializes local commits

Claim `B-0300`: at core `fb54e431332a030a566099c76fb2558084765422`,
every `GraphService` local write goes through `commit_event`, which holds a
Tokio mutex across `commit_local_event`. The lock is now defence in depth:
`commit_local_event` itself uses `BEGIN IMMEDIATE`, so it no longer needs the
lock to avoid `SQLITE_BUSY_SNAPSHOT`.

## Order of behavior

1. `GraphService` owns `commit_lock: tokio::sync::Mutex<()>`.
2. `commit_event(payload, created_at)` acquires that guard and awaits
   `commit_local_event(&pool, &identity, ...)` before returning.
3. The guard is held for the whole commit—sequence read, signing, event insert,
   projection, origin head advance, and transaction commit—and is released on
   success or error.
4. The method is `pub(crate)`; the source says it is the only path any
   `GraphService` method should use for local events. All transports converge
   on those methods.
5. The lock's doc comment records that the original `SQLITE_BUSY_SNAPSHOT`
   hazard was fixed at its cause by `BEGIN IMMEDIATE`; the lock remains for any
   future read-then-write path that opens its own transaction.

## What is durable, rejected, and left behind

Durable: whatever `commit_local_event` commits—event row, projections, and
origin head. A projection error rolls that transaction back; no separate
in-memory graph cache is mutated by `commit_event`, so no cache rollback is
shown here.

Rejected: lock acquisition cannot fail; commit/storage/projection errors
propagate after the guard is released. Concurrent local writers wait in
process instead of racing at SQLite, even though the immediate transaction
would now handle them.

This serialization is per `GraphService` instance. Multiple processes sharing
one database still rely on SQLite locking and `BEGIN IMMEDIATE`; the mutex is
not a distributed lock. No concurrent write was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0300a | Implemented service lock field and rationale | `crates/oag-graph/src/service.rs:71-96` |
| B-0300b | Implemented commit_event wrapper | `crates/oag-graph/src/service.rs:158-167` |
| B-0300c | Implemented underlying immediate transaction | `crates/oag-events/src/commit.rs:27-95` |
| B-0300d | Implemented shared service layer boundary | `crates/oag-graph/src/service.rs:71-72`; finding 0228 |
| B-0300e | Changed lock rationale since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/service.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No commit was
executed.

## Change since the previously explained commit

`commit_event` is unchanged, but the `commit_lock` comment changed from
load-bearing protection to defence in depth because
`commit_local_event` now opens `BEGIN IMMEDIATE`. Finding 0229's serialization
claim still holds; this finding records the updated rationale and rollback
boundary.

## Next investigation

Re-fetch all source branches, then choose the largest remaining gap from the
journal and revision table rather than assuming this mechanism list is complete.
