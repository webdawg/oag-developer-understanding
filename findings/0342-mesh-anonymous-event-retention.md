# 0342 — Mesh anonymous-event retention primitive (spec/03)

Claim `OAG-MESH-ANCLEAN-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`AnonymousEventLog` gains `prune_before(cutoff)` and `prune_expired(now,
max_age_seconds)` — the first explicit retention primitive for the anonymous-event
log. `prune_before` removes every event older than `cutoff` (and empties any
nonce entry that becomes empty), returning the count removed. `prune_expired`
is a convenience for "keep the last N seconds". Both bump the store's sequence,
so a prune is visible to `pull_and_merge`'s heads check exactly like any other
state change.

## Why it matters

Spec/03 named the anonymous-event log's unbounded growth as an open question.
Until commit `9578d53`, `AnonymousEventLog` only added events — there was no way
to discard old ones. The log grew forever; the only bounded-length behavior was
the in-memory `dream_log` in the imagination crate, not the mesh's event log. The
operator action endpoint (`POST /oag-mesh/v1/anonymous-event/prune`) gives an
explicit, operator-controlled way to reclaim space.

## What changed since the explained commit

The jump from `9f5d89e9` to `45f9fa8a` (44 commits) added
`crates/oag-mesh/src/anonymous_event.rs`'s `prune_before` and `prune_expired`,
plus the `POST /oag-mesh/v1/anonymous-event/prune` handler in `transport.rs`.

## The mechanism

### The two pruning functions

`prune_before(cutoff: i64) -> usize` removes every event with `observed_at <
cutoff`:

1. Iterates over `events` (a `HashMap<String, Vec<AnonymousEvent>>` keyed by
   corroboration nonce).
2. For each entry, keeps only events with `observed_at >= cutoff`.
3. If an entry becomes empty, removes it from the map.
4. Returns the total number of events removed.
5. Bumps `self.sequence` by the number of removed events (so the heads check
   sees the prune).

`prune_expired(now: i64, max_age_seconds: i64) -> usize` is:
`self.prune_before(now.saturating_sub(max_age_seconds))`.

### The operator action

`POST /oag-mesh/v1/anonymous-event/prune` is an explicit operator action. It
takes a `before` field (unix seconds) and calls
`state.event_log.write().unwrap().prune_before(request.before)`. On success it
returns `200` with `{"removed": N}`; the operator can schedule it however they
want (cron, systemd timer, etc.).

### The heads check

After a prune, `state.event_log.sequence()` increases. `pull_and_merge` in
`transport.rs` compares the last seen heads with the remote's current heads;
a changed sequence makes the remote look changed, so the peer is re-pulled.
This is the same behavior as any other state change.

## Durability and failure boundaries

- Pruning is a local, in-memory operation (plus a durable event log write).
  Events are deleted from memory, but the underlying event-log storage is a
  persistent, append-only log (`anonymous_events.json` is regenerated from the
  log on load — actually, `anonymous_events.json` is the log itself, so pruning
  removes entries from the working set; the file is rewritten on save).
- `prune_expired` uses `saturating_sub`, so a clock set before the epoch cannot
  underflow.
- There is no automatic prune: the operator must schedule the endpoint. The
  doc comment in `anonymous_event.rs` says "the policy — what cutoff to use,
  and when to call this — is deliberately left to the caller."
- A prune is visible to `pull_and_merge`'s heads check like any other state
  change, but the heads check does not cause a prune: it only reports the
  sequence change.

## Evidence

Source: `crates/oag-mesh/src/anonymous_event.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Key lines shown:

- `prune_before` (lines ~466-481): removes old events, empties nonce entries,
  bumps sequence.
- `prune_expired` (lines ~483-487): convenience wrapper over `prune_before`.
- `transport.rs` `/oag-mesh/v1/anonymous-event/prune` handler: maps the
  `before` field to `prune_before`.

The same module's tests cover: pruning old events, keeping recent ones,
no-matches-no-change, prune_expired with now and max_age.

## Bearing on the original claim

The retention primitive gives the anonymous-event log an explicit expiry
mechanism. Without it, the log grows forever and the "reach a responder"
question in spec/03 cannot be answered at scale. The prune is explicit (not
automatic), so a node operator must choose the cutoff — the code does not invent
a policy.

## Open items

- The operator must choose the cutoff. There is no auto-expiry policy.
- The heads check sees the prune (sequence bump), but a pull of a pruned peer
  does not reuse the pruned event set: the events are gone from both nodes,
  since the prune deleted them.
- The `dream_log` in the imagination crate is a separate bounded store with its
  own eviction policy; it is not part of the mesh's anonymous event log.
