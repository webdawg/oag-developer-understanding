# 0337 — Mesh AllClear resolved-nonce view (spec/03)

Claim `OAG-MESH-ANCLEAR-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
an `AllClear` event marks its `corroboration_nonce` as *resolved*. `AnonymousEventLog`
tracks a `resolved` set; `search` hides resolved nonces by default
(`include_resolved: false`), but keeps the underlying events on disk, so the
record is preserved while the situation is removed from view. `merge` carries the
resolved set across peers, so an AllClear seen by any node resolves the nonce
everywhere after anti-entropy.

## Why it matters

The anonymous-event RFC's "Retention/expiry" open question asked whether an
AllClear removes a resolved situation from view or just adds another entry under
the same nonce. Before this commit, an AllClear was only a normal event stored
under the nonce: a consumer reading `reports_for(nonce)` had to notice it
themselves and treat it as superseding the reports above it. After
`fd45c4a`, the log's `resolved` set implements exactly the resolved-nonce view
that spec/03 asked for.

## What changed since the explained commit

The jump from `9f5d89e9` to `45f9fa8a` (44 commits) added:

- `crates/oag-mesh/src/anonymous_event.rs`: new `resolved` set in
  `AnonymousEventLog`, `record` inserts into `resolved` on `AllClear`,
  `search` filters out resolved nonces by default, `merge` propagates the
  resolved set, and `is_resolved` reports the state.
- `transport.rs`: the `EventFilter.include_resolved` query-string bool, which
  accepts `"true"`/`"false"` as well as a JSON boolean.

## The mechanism

### State

`AnonymousEventLog` has three fields:

- `events`: `HashMap<String, Vec<AnonymousEvent>>` — every event keyed by
  corroboration nonce.
- `resolved`: `HashSet<String>` — nonces that an `AllClear` has marked resolved.
- `sequence`: u64 — the monotonic version stamp, bumped on every change
  (event insert, resolved insert, prune).

### Recording

`record(event, pow)`:

1. Validates `event`.
2. Checks `pow` against `required_difficulty_bits` for this nonce (the
   escalation check that happens inside the log, not in the payload).
3. Inserts the event under `corroboration_nonce`.
4. If `event.kind == EventKind::AllClear`, inserts the nonce into `resolved`
   **and** bumps the sequence again.

So a nonce with an AllClear stays in `events` but is also in `resolved`.

### Searching

`search(filter)`:

1. Filters nonces: keep a nonce if `filter.include_resolved` is true **or**
   if the nonce is not in `resolved`.
2. Within each kept nonce, keep events that match `filter` (kind, min
   severity, location prefix, recency).

Default `include_resolved: false` means a resolved nonce returns no events at
all. To see everything, set `include_resolved: true` (the query-string form
accepts `"true"`/`"false"` as well as a JSON boolean).

### Merging

`merge(other)`:

1. Inserts all events from `other` (dedup by exact equality, not by
   `corroboration_nonce` — the nonce is the same across nodes, so dedup must
   be by full event record).
2. Inserts every `other.resolved` nonce into `self.resolved`.

So an AllClear seen by any node resolves the nonce everywhere. The resolved set
is carried across peers by the merge operation.

### Reporting

`is_resolved(nonce)` returns whether the nonce has been marked resolved.
`reports_for(nonce)` returns the raw event list (including AllClears) — a
consumer that wants to notice supersession itself must read `reports_for` and
spot the AllClear.

## Durability and failure boundaries

- `resolved` is in-memory; a restart loses the resolution state. The events
  themselves are persisted to `anonymous_events.json` (the first store file).
- `record` does not reject an AllClear for a nonce that is already resolved —
  it appends it again and leaves the nonce in `resolved`. A second AllClear is
  a no-op for the resolved set; it is not an error.
- `merge` is idempotent on the resolved set: a nonce already resolved stays
  resolved. A nonce that was resolved by node A and then re-reported by node B
  (without a new AllClear) stays resolved — the events are appended but the
  resolution is preserved.
- `prune_before` removes old events; an event under a resolved nonce that is
  pruned is gone, but the nonce remains in `resolved` unless it is pruned away
  too (the code only removes nonces whose event vector is empty, and an
  AllClear's own event may remain).

## Evidence

Source: `crates/oag-mesh/src/anonymous_event.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Key lines shown:

- `resolved` field (lines ~343-346): `HashSet<String>` of resolved nonces.
- `record` (lines ~360-390): sequence bump on event insert, second sequence
  bump on AllClear, `resolved.insert(nonce)`.
- `is_resolved` (lines ~394-397).
- `search` (lines ~400-410): filters with `include_resolved || !resolved`.
- `merge` (lines ~430-460): events plus `other.resolved` propagated.
- `prune_before` (lines ~465-480).

The same module's tests (`AnonymousEventLog`) cover: AllClear marks resolved,
`include_resolved` recovers resolved events, `merge` carries the resolved set,
and the heads-sequencing. The transport tests confirm the `include_resolved`
query-string parsing.

## Bearing on the original claim

The AllClear is no longer a manual "look for this special event" contract. It is
a first-class resolved-nonce marker, with a default view that hides resolved
situations while keeping the underlying events. This is theimplemented form of
spec/03's retention question.

## Open items

- The `AllClear` event is stored in `events` and shown by `reports_for` — a
  consumer must explicitly check for it. The log does not auto-treat the
  latest report as "resolved" beyond the `resolved` set.
- The `include_resolved` flag is per-query, so a consumer that wants the full
  picture must always re-request with the flag.
- `prune_before` runs on every node independently; a node that prunes after a
  merge may delete the events under a resolved nonce, leaving the nonce itself
  in `resolved` with no events.
