# 0293 — Gossip applies gravity after backoff skips

Claim `B-0293`: at core `fb54e431332a030a566099c76fb2558084765422`,
each gossip round visits addresses sequentially. It first skips addresses in a
rate-limit backoff window, then applies the peer's persisted gravity delay once
per remaining address, then attempts sync. Both the global and cluster gossip
loops share this `sync_round`; only their address sources and intervals differ.

## Order of behavior

1. Each spawned loop calls `get_or_generate` once at task start and keeps the
   level for the process lifetime, falling back to `0.0` on storage error.
2. The global loop refreshes its address list each tick from bootstrap peers
   plus all known peer addresses, sorts and deduplicates it. The cluster loop
   asks `cluster_peer_addrs()` for its list.
3. `sync_round` iterates addresses one at a time. `backed_off(addr)` is checked
   first; a backed-off address is skipped with a debug log and receives no
   gravity delay or sync attempt.
4. For every other address, `apply_slowdown(gravity_level)` sleeps between zero
   and 500 microseconds. Then `sync_with_peer(addr)` runs.
5. Successes log only when assertions were applied or errors occurred. A
   whole-attempt error increments the shared `peer_sync_errors` counter. A
   `RateLimited` client error records a backoff deadline for that address.

## What is durable, rejected, and left behind

Durable: the gravity level is stored in `node_gravity`; backoff deadlines are
process-local `Instant` values in a mutex map. No per-round state is persisted.

Rejected by the loop: backed-off addresses are not contacted. Failures to sync
do not stop later addresses or later ticks. A storage failure while rolling
gravity yields level `0.0` for that loop rather than aborting it.

Gravity slows only this peer's outbound loop, once per attempted address; it
does not throttle inbound replication. The source comment says "one at a
time," and the code's sequential `for` loop is the mechanism. No gossip loop
was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0293a | Implemented shared sync round and backoff skip | `crates/oag-sync/src/gossip.rs:7-45` |
| B-0293b | Implemented global loop address refresh | `crates/oag-sync/src/gossip.rs:47-83` |
| B-0293c | Implemented cluster loop and shared level | `crates/oag-sync/src/gossip.rs:85-108` |
| B-0293d | Implemented gravity roll/delay | `crates/oag-sync/src/gravity.rs:22-71` |
| B-0293e | Implemented backoff storage and rate-limit recording | `crates/oag-sync/src/service.rs:130-146` |
| B-0293f | Added backoff since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-sync/src/gossip.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No gossip
attempt was executed.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, `sync_round` contacted every
supplied address. The current code skips addresses whose prior `429` backoff is
still active before applying gravity. Finding 0292 records the persisted level;
this finding records where the delay is actually applied.

## Next investigation

Trace `oag_sync::SyncService::sync_with_peer` at the current head: hello/heads/
events order, per-event errors, rate-limit error classification, and what its
returned summary counts.
