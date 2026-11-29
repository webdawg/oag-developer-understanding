# 0304 — Mesh anonymous prune is local, explicit, and not a tombstone

Claim `B-0304`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`AnonymousEventLog::prune_before` removes old reports and bumps the log
sequence, but nothing calls it automatically. The operator endpoint takes an
explicit Unix-second cutoff, acts only on this node's log, and keeps resolved
nonce bookkeeping. Peers can reintroduce pruned events through anti-entropy.

## Order of behavior

1. `prune_before(cutoff)` retains only events with `observed_at >= cutoff`.
   Empty nonce buckets are removed from the map.
2. If any event was removed, `sequence` increments once, making the change
   visible to `pull_and_merge`'s store-heads comparison.
3. `prune_expired(now, max_age)` is a convenience that computes
   `now.saturating_sub(max_age)` and delegates; it is not scheduled anywhere.
4. `POST /oag-mesh/v1/anonymous-event/prune` takes JSON `{"before": i64}`,
   calls `prune_before` under the event-log write lock, and returns
   `{"removed": n}`. The endpoint is node-local and unauthenticated like the
   other mesh endpoints.
5. `DEFAULT_EVENT_RETENTION_SECONDS` is 30 days, but a source search finds no
   automatic caller; the module calls the choice of cutoff and schedule a
   deployment decision.
6. The `resolved` nonce set is not pruned; `AllClear` state remains even when
   all events under a nonce are removed. Anti-entropy `merge` adds any peer
   event not already exactly present, with no tombstone check.

## What is durable, rejected, and left behind

Durable after prune: the reduced event map, retained resolved nonces, and a
higher sequence. A pruned event is gone from this node's local log and from its
snapshot on the next save.

Rejected: nothing by the prune function for an invalid cutoff—it accepts any
`i64`, and a future cutoff removes everything. The endpoint has no signature or
authorization check, only JSON extraction.

A prune is not a network-wide deletion. Because merge has no tombstone concept,
a peer that still holds the removed event can send it back in a later pull;
this follows from the shown merge rule and is labeled `Inferred`. No prune was
executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0304a | Implemented prune semantics | `crates/oag-mesh/src/anonymous_event.rs:462-488` |
| B-0304b | Implemented log fields and resolved state | `crates/oag-mesh/src/anonymous_event.rs:330-350`, `371-385` |
| B-0304c | Implemented merge without tombstones | `crates/oag-mesh/src/anonymous_event.rs:429-460` |
| B-0304d | Implemented operator endpoint and default constant | `crates/oag-mesh/src/transport.rs:120-122`, `459`, `698-711` |
| B-0304e | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/anonymous_event.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show`, `git grep`, and a scoped diff.
No prune or pull was executed.

## Change since the previously explained commit

`prune_before`, `prune_expired`, the prune endpoint, and the 30-day default
constant are new between
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c` and
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Finding 0158 records the snapshot
store this changes; this finding records the retention primitive itself.

## Next investigation

Trace `oag_mesh::dispatch::ResponderSubscriptionRegistry` and `ResponderInbox`
at the current head: registration capabilities, matching, polling, and what
persistence stores for each.
