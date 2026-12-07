# 0358 — Anti-entropy merge trusts verified snapshots; AllClear is a marker, not an enforced resolution

Claim `B-0358`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
pull-based anti-entropy merges remote snapshots **without re-checking
signatures or proof-of-work**. The documented trust boundary is the static,
operator-configured peer list in `MeshState.peers`; a peer on that list is
assumed to have verified what it reports. A compromised or malicious peer
on that list can report corroboration it never actually received proof
for, and `pull_and_merge` has no way to catch that. The bridge, claim, and
membership merges union or append exact entries and drop unparsable peer
IDs; the anonymous merge skips exact event equality and copies the peer's
`resolved` set. The anonymous `AllClear` only inserts a nonce into a
separate `resolved` set. It does not remove prior reports, prevent later
records, or guarantee that a merged peer included the `AllClear` event.
`search` hides resolved nonces by default, but `record` does not check
`resolved` before appending, and `prune_before` removes events without
removing resolved entries. Resolution is a consumer-visible marker, not an
enforced state machine.

## Why it matters

A developer may assume that pulling a peer's state is as strongly checked
as pushing a signed message to the border. The code draws the opposite
distinction: the push handlers verify every message and check PoW; the
pull path accepts a collapsed snapshot and trusts the source peer's
earlier verification. That trust is not a new boundary introduced by the
merge—it is the same static peer-list trust used by push targets—but it
is weaker than the push path's independent verification. The anonymous
`AllClear` is a useful visibility marker, but it is not a resolution
enforcement: a consumer that does not honor it, or a merge that copies a
resolved set without the corresponding event, can hide or fail to hide
reports in ways the local `record` path does not prevent.

## Order of behavior

### The pull path and its trust note

`pull_and_merge` (`transport.rs:1527-1566`) first pulls the peer's sync
heads, then computes which stores changed (`heads_changed`,
`1614-1628`). A peer never seen before, or one whose `instance_id` changed,
is fully pulled. It pulls only the changed stores (`pull_changed_stores`,
`1633-1694`) and merges each: bridge, claim, membership, and responder
snapshots through their `merge_snapshot`; the anonymous log through
`AnonymousEventLog::merge`. It records each store's head independently,
so one failing store does not suppress the others or advance its own head;
a failed store is retried on the next pull. A new `instance_id` forces a
full pull.

The function's own doc comment (`transport.rs:1513-1522`) states the trust
model explicitly: the merge does not re-check a signature or PoW because
the snapshot has already collapsed past the original signed message. It
trusts that `address` is a peer on `MeshState.peers`'s static,
operator-configured list—the same trust boundary every push target already
sits inside—and that the peer verified what it reports. A compromised
peer on that list could report corroboration it never received proof of;
this function has no way to catch that.

### Bridge merge: union peer sets, idempotent, no re-verification

`MeshTree::merge_snapshot` (`bridge.rs:479-501`) unions each edge's
declaring-peer set. It drops unparsable peer IDs with a warning, extends
the local set, and bumps the sequence only if the set grew. Merging the
same snapshot repeatedly, or merging several peers' snapshots, is
idempotent and additive. The doc trust note (`bridge.rs:472-478`) says
this does not re-verify a signature or PoW; a snapshot has collapsed each
edge to a bare set of peer IDs, so the merge trusts that the source peer
already verified what it reports. That is the same static-list trust, not
a new boundary, but it is weaker than `add`'s independent verification.

### Claim merge: append exact tuples, no re-verification, not transactional

`ClaimCorroboration::merge_snapshot` (`corroboration.rs:514-549`) appends
each `(peer_id, reporter_cluster, observed_value_hash)` tuple not already
recorded for its claim. It skips exact duplicates, drops a snapshot entry
whose peer ID cannot be parsed, and does not re-check a signature or PoW.
The doc trust note says the snapshot source is trusted the same way the
static peer configuration is. It appends as it walks and returns whether
anything changed; an unparsable peer ID later in the snapshot is dropped
while earlier entries remain, so the merge is not transactional.

### Membership merge: union attester sets, no re-verification

`MembershipRegistry::merge_snapshot` (`membership.rs:367-396`) unions each
`(cluster, subject_peer_id)` pair's attester set. It drops an entry whose
subject peer ID cannot be parsed, drops unparsable attester IDs with a
warning, extends the local set, and bumps the sequence only if the set
grew. Merging the same snapshot repeatedly, or merging several peers'
snapshots, is idempotent and additive. The doc trust note
(`membership.rs:362-366`) says it does not re-check a signature or PoW;
a snapshot has collapsed each attestation past its original signed
`MembershipAttestation`, so the merge trusts the source peer the same way
`MeshState.peers`'s static configuration does. This is the same weaker
guarantee as the bridge and claim merges.

### Anonymous merge: exact event equality and a copied resolved set

`AnonymousEventLog::merge` (`anonymous_event.rs:429-460`) iterates the
other log's nonce/event map, skips an event only when the full
`AnonymousEvent` is already present (including `event_id`), and appends
the rest. It then copies the other log's `resolved` nonces into the
local set and bumps the sequence when the set grows. It does not re-check
PoW or any validity constraint because it assumes the other log is a
verified log from a trusted peer. It also does not verify that a copied
resolved nonce has an `AllClear` event in the merged log; the resolved
set and the event set are merged independently. A peer can therefore
report a resolved nonce without the event that caused the resolution.

### The anonymous `AllClear` marker

`AnonymousEventLog::record` (`anonymous_event.rs:371-386`) appends the
event and, if it is an `AllClear`, inserts the nonce into `resolved` and
bumps the sequence again. It does not remove prior reports, does not
refuse later records for a resolved nonce, and does not mark prior events
resolved in the event vector. `is_resolved` (`394-398`) and `search`
(`420-427`) implement the visibility behavior: `EventFilter::include_resolved`
defaults to `false` (`anonymous_event.rs:90-93`), so `search` hides
resolved nonces unless the caller asks for them. `record` does not check
`is_resolved` before appending, so a later report for the same nonce is
still stored and still counted by `corroboration_for`
(`404-406`); it is hidden from the default search but not removed. The
`AllClear` doc (`37-44`) says the consumer is responsible for noticing it
and treating it as superseding.

`prune_before` (`462-481`) removes events older than a cutoff and removes
now-empty nonce entries, and bumps the sequence if anything was removed.
It does not remove nonces from the `resolved` set. A pruned resolved nonce
can therefore remain in `resolved` with no events; `is_resolved` still
returns true, though there is nothing left to hide.

The responder acknowledgment merge is invoked at
`transport.rs:1681-1685`; this finding does not re-read its dedup or
merge details, so it does not claim a specific rule for that store beyond
the call.

## What is durable, rejected, and left behind

Durable:

- A successful pull merge is additive and idempotent for exact entries:
  bridge unions peer sets, claim appends new tuples, anonymous appends
  non-identical events and copies resolved nonces. Re-pulling the same
  snapshot does not duplicate exact entries.
- The local store head advances only for stores whose pull and merge
  succeeded; failed stores keep their previous head and are retried. A
  changed `instance_id` forces a full pull.
- An accepted `AllClear` makes its nonce resolved and hidden from default
  search, but the events remain in the vector and `reports_for` still
  returns them. A later record for the nonce can still be added.

Rejected:

- The merge paths do not reject unverified but well-formed snapshots.
  They drop entries whose peer IDs cannot be parsed; bridge/claim merges
  then continue with the rest. There is no signature or PoW re-check.
- The pull path can fail to reach a peer or a store; a failed store is
  left at its old head and retried. The function's return value says
  whether all five stores succeeded, which `link_quality` records.
- A stale `acknowledged_at` is not part of this merge finding; the
  responder merge's own behavior is not re-read here.

Left behind / failure scenarios:

- A malicious peer on the static list can inject unverified bridge edges,
  claim tuples, membership attestations, or anonymous events. The merge
  has no way to distinguish a compromised peer's claim from an honest
  one; the trust boundary is the static peer list, not the snapshot's
  contents.
- A malicious peer can report a resolved nonce without an `AllClear`
  event. The local node copies the resolved set and hides the nonce by
  default; it does not check that the resolution is supported by the
  merged events. A consumer using `include_resolved=true` would see the
  reports without the resolution event.
- A partial claim merge can leave earlier appended tuples when a later
  entry has an unparsable peer ID. The merge is idempotent, so a retry
  does not duplicate the earlier tuples, but the merge is not atomic.
- An anonymous merge copies a resolved set independently of the events;
  pruning can leave a resolved nonce with an empty event vector. The
  `AllClear` marker is not enforced by `record`, so a later report for a
  resolved nonce is stored, counted, and hidden only by default search.
- The merge is not transactional: a snapshot can partially apply before
  returning. The per-store head advances after the merge returns, and the
  dedup makes a retry safe for exact entries, but a reader observing
  mid-merge could see a partial store.

## Evidence labels

- `Implemented`: the pull/merge orchestration, the bridge/membership/claim/anon
  merge code, the trust notes, the anonymous `AllClear`/`resolved`/`search`
  behavior, and the prune/residual-set behavior. Source-level facts only;
  no target test or service was run.
- `Inferred`: a compromised static peer can inject unverified state; a
  resolved set without an `AllClear` can hide reports by default; a later
  record for a resolved nonce is stored but hidden. These follow from the
  merge and search code; no network or consumer test was run.
- `Unknown`: whether deployments restrict the peer list or validate
  snapshots outside this crate; whether consumers honor the
  `AllClear`-as-superseding convention; and the responder merge's
  dedup/sequence behavior, which this pass did not re-read.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0358a | `pull_and_merge` pulls heads/changed stores, merges each store, records per-store heads, retries failures; trust note says no signature/PoW re-check and trusts the static peer list | `oag-mesh/src/transport.rs:1513-1566`, `1580-1694` |
| B-0358b | Bridge merge unions peer sets, drops unparsable IDs, bumps sequence only on growth, no re-verification | `oag-mesh/src/bridge.rs:457-501` |
| B-0358c | Membership merge unions attester sets, drops unparsable subject/attester IDs, bumps sequence only on growth, no re-verification | `oag-mesh/src/membership.rs:355-396` |
| B-0358d | Claim merge appends exact tuples, drops unparsable peer IDs, no re-check, not transactional | `oag-mesh/src/corroboration.rs:514-549` |
| B-0358e | Anonymous merge skips exact event equality, copies the resolved set, does not re-check PoW/validity, and does not require an `AllClear` for a resolved nonce | `oag-mesh/src/anonymous_event.rs:429-460` |
| B-0358f | Anonymous `record` appends and inserts `resolved`; `is_resolved`/`search` hide by default; `record` does not refuse resolved nonces; `prune_before` does not remove resolved entries | `oag-mesh/src/anonymous_event.rs:371-386`, `394-427`, `462-481`; `AllClear` doc `37-44` |
| B-0358g | Responder merge is called in the pull path; its implementation was not re-read for this finding | `oag-mesh/src/transport.rs:1681-1685` |

All source locations are at `oag-mesh`
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Verification: source
inspection only. No target test, server, or service was run.

## Change since the previously explained commit

Finding 0357 covered the push/record dedup behavior per type. This
finding covers the pull/merge side and the anonymous resolution marker:
the merge trusts the static peer list and does not re-verify, and
`AllClear` is a `resolved`-set marker plus default search filtering rather
than an enforced state. No source head moved; the revision table is
unchanged.

## Next investigation

Named next file/symbol: `ResponderAcknowledgmentLog::merge_snapshot` in
`crates/oag-mesh/src/responder.rs` and its call at
`transport.rs:1681-1685`, to complete the merge matrix. Then the
unauthenticated sync snapshot/read surface in `transport.rs` (`1131+`,
`1206+`) and what a deployment must put in front of it.