# 0315 — Listend startup mirror runs beside live traffic

Claim `B-0315`: at listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`,
`mirror_existing_shared` offers already-stored audio to IPFS after the carriers
are serving. It holds the store lock only to snapshot items and record outcomes;
the network add and CID sidecar write occur without the lock and under a shared
time budget.

## Order of behavior

1. `main` starts native/HTTP/UDP/Unix/Reticulum run tasks, then, if `--ipfs-api`
   was given, calls `mirror_existing_shared` with `STARTUP_MIRROR_BUDGET`.
2. The pass takes a short lock, snapshots `Arc<AudioItem>` handles via `serve`,
   and releases the lock before any network call.
3. For each item it computes remaining time from one deadline. When the budget
   is exhausted it breaks, leaving later items untouched.
4. `offer_shared` takes another short lock to read the IPFS publisher, store
   directory, and whether that hash was already mirrored. No publisher or
   already-mirrored hash means no attempt.
5. The add runs under `tokio::time::timeout(remaining, ...)`. A timeout becomes
   a `Failed` outcome with reason "the node did not answer in time".
6. A mirrored result writes `<hash>.cid` beside the audio, then records the
   outcome in the store under a short lock. The return value counts attempts,
   not successes.

## What is durable, rejected, and left behind

Durable: `mirror_cids` and mirror log entries in memory, plus `.cid` sidecars for
mirrored hashes when a directory is configured. A restart can use a valid CID
sidecar to avoid re-adding the same bytes.

Rejected internally: no configured IPFS publisher and already-mirrored hashes
are skipped with no attempt. A failed or timed-out add is recorded as a failure;
it does not abort the pass or stop serving. The whole pass stops when its budget
elapses, not when a fixed item count is reached.

The old owned-store pass had to run before binding; the shared-store version is
why a slow node no longer delays the daemon. No IPFS node or daemon was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0315a | Implemented post-bind mirror call | `crates/oag-listend/src/main.rs:453-472`; finding 0190 |
| B-0315b | Implemented shared snapshot and deadline loop | `crates/oag-listend/src/lib.rs:1012-1040` |
| B-0315c | Implemented short-lock offer, timeout, and recording | `crates/oag-listend/src/lib.rs:974-1010` |
| B-0315d | Implemented add outcome construction | `crates/oag-listend/src/lib.rs:959-972` |
| B-0315e | New since explained commit | `git diff aad2d9b2..b87dcac9 -- crates/oag-listend/src/lib.rs` |

All source locations are at listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`.
Verification: source inspection via `git show` and a scoped diff. No daemon or
IPFS add was executed.

## Change since the previously explained commit

The explained commit had an owned-store startup mirror that had to run before
carriers bound. The current commit adds `mirror_existing_shared`, short-lock
offers, per-item use of one shared deadline, and explicit timeout outcomes.
Finding 0154 already records the post-bind/shared-lock behavior at this head;
this finding adds the per-item `offer_shared` details and outcome recording
without rewriting that finding.

## Next investigation

Trace `AudioStore::record_mirror`, `mirror_cids`, and CID sidecar reload at the
current head: which outcomes suppress repeat offers and what a failed mirror
leaves behind.
