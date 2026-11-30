## 2026-11-29 — finding 0342: mesh anonymous-event retention primitive

All six source branches re-fetched at 2026-11-29; heads unchanged. Compared
`oag-mesh` `45f9fa8a` with the pre-retention state: `AnonymousEventLog` gains
`prune_before(cutoff)` and `prune_expired(now, max_age_seconds)` — the first
explicit retention primitive for the anonymous-event log. `prune_before`
removes every event older than `cutoff` (and empties any nonce entry that
becomes empty), returning the count removed. `prune_expired` is a
convenience for "keep the last N seconds". Both bump the store's sequence, so
a prune is visible to pull_merge's heads check exactly like any other state
change.

- Learn: prune_before iterates events by observed_at, removes old events,
  empties nonce entries, and bumps sequence. The operator action endpoint
  (POST /oag-mesh/v1/anonymous-event/prune) exposes the same function.
- Learn: there is no automatic prune — the operator must schedule the
  endpoint. The heads check sees the sequence bump but does not cause a prune.

Next: trace the mesh heads check added to pull-based anti-entropy in
4bb4399 and the anchor of pull-based anti-entropy (pull_changed_stores) for
all five stores.