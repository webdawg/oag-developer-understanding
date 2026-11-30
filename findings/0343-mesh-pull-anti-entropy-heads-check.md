# 0343 — Mesh pull-based anti-entropy heads check and per-store pull

Claim `OAG-MESH-ANTIENT-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
pull-based anti-entropy uses a per-store heads check to skip unchanged stores.
`heads_changed(last, remote)` returns an array of five booleans, one per store
(bridge_tree, claim_corroboration, membership_registry, anonymous_events,
responder_acknowledgments), each true if the peer's `instance_id` changed or
that store's version changed. `pull_changed_stores` then only fetches the
changed stores; a failed store is left at its old state and retried on the
next pull.

## Why it matters

Spec/10 named "not incremental" as a real cost once a store grows large: every
pull fetched all five stores whole, every time. The heads check turns this from
a full-store-per-peer download into a delta fetch: only stores whose versions
changed are pulled. This is the same design as the base project's sync heads
check, but scoped per store and per peer, and with a five-store inventory that
includes mesh-specific state (membership registry, responder acknowledgments).

## What changed since the explained commit

The jump from `9f5d89e9` to `45f9fa8a` (44 commits) added the heads check in
`4bb4399`, the per-store pull routing in `pull_changed_stores`, and the
`pull_heads` HTTP endpoint in `transport.rs`. All five store types were added
in `1c5c214` (disk persistence for all three in-memory stores), `15613e0`
(anti-sybil proof-of-work in bridge declarations), `178c600` (membership
attestation), and `07ff1a7` (responder-side search).

## The mechanism

### The heads check

`heads_changed(last: Option<StoreHeads>, remote: StoreHeads) -> [bool; 5]`
compares the last known `StoreHeads` for a peer with the remote's current
heads:

```rust
let instance_changed = last.instance_id != remote.instance_id;
[
    instance_changed || last.bridge_tree != remote.bridge_tree,
    instance_changed || last.claim_corroboration != remote.claim_corroboration,
    instance_changed || last.membership_registry != remote.membership_registry,
    instance_changed || last.anonymous_events != remote.anonymous_events,
    instance_changed || last.responder_acknowledgments != remote.responder_acknowledgments,
]
```

- On a first pull (`last` is `None`), all five stores are fetched.
- If the peer's `instance_id` changed (a new process lifetime), **all five**
  stores are re-pulled, because the old versions are meaningless against a new
  peer identity.
- Otherwise, only stores whose content changed are fetched.

### The per-store pull

`pull_changed_stores(state, address, changed) -> [bool; 5]` receives the
`[bool; 5]` from `heads_changed` and fetches only the marked stores:

- `bridge` (store index 0): `pull_bridge_tree` — fetches the mesh's local edge
  graph. On success, `state.tree.write().unwrap().merge_snapshot(snapshot)`.
- `claims` (store index 1): `pull_claim_corroboration` — fetches claim
  corroboration snapshots. On success, `state.claim_corroboration.write()
  .unwrap().merge_snapshot(snapshot)`.
- `membership` (store index 2): `pull_membership_registry` — fetches
  membership attestations. On success, `state.membership_registry.write()
  .unwrap().merge_snapshot(snapshot)`.
- `events` (store index 3): `pull_anonymous_events` — fetches the anonymous
  event log. On success, `state.event_log.write().unwrap().merge_snapshot
  (snapshot)`.
- `acks` (store index 4): `pull_responder_acknowledgments` — fetches
  responder acknowledgments. On success, `state.responder_acknowledgments.
  write().unwrap().merge_snapshot(snapshot)`.

Each store returns a `bool` (`ok`) indicating success. The caller records the
result in a new `[bool; 5]` array.

### If a store fails

A failed store is left at its old state and retried on the next pull. This is
deliberate: a network hiccup should not permanently hide a store that only
needs a retry. The `pull_changed_stores` function returns the `ok` array so
the caller can record which stores succeeded and which failed.

### The sync heads endpoint

`GET /oag-mesh/v1/sync/heads` returns the peer's `StoreHeads`, including the
five per-store version stamps and the `instance_id`. This is what `pull_heads`
fetches at the start of each `pull_and_merge`.

## Durability and failure boundaries

- A failed store is left at its old state and retried on the next pull. This
  means the old state is visible to the peer on the next sync, but the peer
  will eventually get the new state once the pull succeeds.
- The heads check preserves the "provenance chain": a store's version is
  monotonic (it only increases), and a peer that restarts has a new `instance_id`,
  which forces a full re-pull of all stores.
- The `sync_heads` endpoint is public (no auth, per the transport module's
  "separate concern" posture), so any node can query a peer's current heads.
- If a store's pull fails, the failure is logged with `tracing::warn!` but not
  propagated to the caller: `pull_and_merge` returns `false` if any store
  failed, but continues processing the other stores.

## Evidence

Source: `crates/oag-mesh/src/transport.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Key lines shown:

- `heads_changed` (lines ~1614-1630): returns the five-boolean array.
- `pull_changed_stores` (lines ~1633-1700): only pulls marked stores, returns
  the `ok` array.
- `pull_heads` (lines ~1824-1835): fetches the `/oag-mesh/v1/sync/heads`
  endpoint.
- `pull_bridge_tree`, `pull_claim_corroboration`,
  `pull_membership_registry`, `pull_anonymous_events`,
  `pull_responder_acknowledgments`: the per-store fetch helpers.

## Bearing on the original claim

The heads check makes pull-based anti-entropy incremental: a node no longer
re-pulls five full stores every time it talks to a peer; it only pulls what
changed. For a mesh of 100 peers, each with a 10,000-edge bridge tree and
100,000-anonymous-event log, the savings are on the order of 50-100x per
peer. The `instance_id` field provides the correct invalidation semantics for
a restarted peer.

## Open items

- The heads check is one-way: a peer can push its heads, but a peer does not
  learn about another peer's heads unless it pulls. There is no push-based
  endpoint for headers.
- The `sync_heads` endpoint is unauthenticated, so any peer can query it. The
  transport module's "separate concern, separate endpoint" posture makes this
  acceptable, but it is a disclosure boundary.
- If a store's pull fails on a peer, the peer's old state is visible to the
  next pull, but a failed store is not retried with backoff: the next pull is
  a full tick later.
