# 0299 — Local commit reads its own head, then atomically projects

Claim `B-0299`: at core `fb54e431332a030a566099c76fb2558084765422`,
`commit_local_event` assigns the next sequence from this peer's own
`event_origins` row inside a `BEGIN IMMEDIATE` transaction, signs the event,
inserts it, projects it, advances the head, and commits. It is not safe for
concurrent same-peer calls; `GraphService::commit_event` serializes them.

## Order of behavior

1. A `BEGIN IMMEDIATE` transaction is opened before reading the local origin
   row, avoiding a deferred read-to-write `SQLITE_BUSY_SNAPSHOT` failure.
2. `get_origin` supplies `highest_contiguous_sequence + 1` and the current
   head event ID, or `(1, None)` for a new origin.
3. `build_and_sign` signs that sequence/previous pair with this peer's
   identity and derives the event ID from the signed envelope.
4. The canonical unsigned payload and decoded signature are stored with the
   event ID, origin, sequence, previous ID, type, and creation time.
5. If insertion reports the event already existed, the function errors rather
   than projecting twice.
6. Projection runs in the same transaction, then `advance_origin` updates the
   sequence/head, then the transaction commits.
7. The function returns the event ID and projection outcome. Callers reach it
   through `GraphService::commit_event`, which holds a process-level mutex.

## What is durable, rejected, and left behind

Durable: the event row, all projected graph rows, and the advanced origin
head. A crash or projector error rolls the transaction back, so a projected
effect cannot exist without its event.

Rejected: transaction/storage errors, build/sign failures, and an unexpected
duplicate event ID. The duplicate case is considered unreachable because
sequence numbers come from committed local state.

The source comment explicitly says direct concurrent calls for the same peer
are unsafe; serialization lives one layer above in `GraphService`, not inside
this function. No local event was committed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0299a | Implemented local commit transaction and sequence read | `crates/oag-events/src/commit.rs:11-58` |
| B-0299b | Implemented insert/project/advance order | `crates/oag-events/src/commit.rs:60-95` |
| B-0299c | Implemented concurrency boundary comment | `crates/oag-events/src/commit.rs:16-26` |
| B-0299d | Implemented one-layer-up serialization | `crates/oag-graph/src/service.rs`; finding 0229 |
| B-0299e | Changed transaction mode since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-events/src/commit.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No event or
projection was executed.

## Change since the previously explained commit

The only commit-path diff changes `pool.begin()` to
`begin_with("BEGIN IMMEDIATE")` with an explanatory concurrency comment.
Finding 0229 records the GraphService mutex; this finding records the writer
it protects.

## Next investigation

Re-audit `oag_graph::GraphService::commit_event` at the current head: mutex
scope, how it calls `commit_local_event`, and what happens to a failed
projection's in-memory state.
