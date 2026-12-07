# 0359 — Responder merge is timestamp last-writer-wins, but equal-timestamp re-merge is not sequence-idempotent

Claim `B-0359`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`ResponderAcknowledgmentLog::merge_snapshot` (`responder.rs:255-279`)
merges a remote acknowledgment snapshot per
`(corroboration_nonce, responder_peer_id)`, keeping whichever of the
existing and incoming entries has the more recent `acknowledged_at`. It
drops an entry whose responder peer ID cannot be parsed, does not
re-check a signature or PoW, and trusts that the source peer already
verified the original acknowledgment—the same static-peer-list trust as
the other merge paths. The state converges to the most recent timestamp:
a strictly newer entry replaces and an older entry is ignored, but the
merge is **not sequence-idempotent for equal timestamps**: the guard
is strict `>`, so merging an equal-timestamp entry inserts the same
`{active, acknowledged_at}` value and bumps the sequence again. The test at `responder.rs:415-432` covers a newer
stand-down winning and an older claim not regressing, but it does not
merge an equal-timestamp snapshot twice. The pull path normally skips an
unchanged store via the heads check (`transport.rs:1527-1566`, `1681-1685`),
so this is not the steady-state path, but the merge function itself is
not a pure data-changed counter, and a direct `merge_snapshot` call or a
heads mismatch/instance change can re-apply equal timestamps.

## Why it matters

The other merge paths are described as idempotent and additive, and the
bridge/membership/claim merges skip exact entries or union sets. The
responder merge uses the push path's freshness rule rather than an
exact-entry skip. A stale snapshot cannot regress the state, and a newer
snapshot can advance it, but re-merging the same equal-timestamp snapshot
changes the store's sequence without changing the acknowledgment state.
If that sequence is used as a version/head or snapshot discriminator, a
re-merge can make the local responder log look newer than the data it
holds. The merge also trusts the collapsed snapshot: a malicious peer on
the static list can supply a newer timestamp for a responder it does not
control, and the local node has no signature or PoW check to reject it;
the original signed acknowledgment was verified by the source peer, not
here.

## Order of behavior

1. `ResponderAcknowledgmentLog::snapshot` (`responder.rs:221-236`) emits a
   `ResponderAcknowledgmentSnapshot` per nonce, with one
   `RecordedAcknowledgmentSnapshot` per responder:
   `{responder_peer_id, active, acknowledged_at}`. `from_snapshot`
   (`242-246`) creates an empty log and calls `merge_snapshot`.
2. `merge_snapshot` (`255-279`) iterates the snapshot entries and, for
   each responder, parses `responder_peer_id`. An unparsable ID is
   dropped with a warning and the loop continues. It builds
   `candidate = {active, acknowledged_at}` and compares it with the
   existing entry for that peer:
   - if `existing.acknowledged_at > candidate.acknowledged_at`, the
     incoming entry is ignored and the sequence is not bumped;
   - otherwise the entry is inserted (including the equal-timestamp case)
     and `sequence` is bumped.
   There is no exact-entry skip and no deduplication by
   `(nonce, responder, active, acknowledged_at)`.
3. The trust note (`responder.rs:248-254`) says no signature is
   re-checked, because the snapshot has collapsed past the original
   signed `ResponderAcknowledgment`; merging trusts the source peer's own
   prior verification. The push path's `add_verified`
   (`184-197`) uses the same strict `>` rule, so a duplicate equal-
   timestamp push also replaces and bumps the sequence; finding 0357
   recorded that.
4. `pull_and_merge` (`transport.rs:1527-1566`) calls the merge only when
   the responder store is in the changed set (`1681-1685`). The heads
   check (`1614-1628`) and `merge_heads` (`1580-1609`) normally prevent
   re-merging an unchanged store, and a new `instance_id` forces a full
   pull. The function's non-idempotence is therefore latent in the normal
   pull loop, but it is visible to a direct merge or to a path that
   re-pulls after a heads mismatch. The merge is not transactional: it
   inserts as it walks; an unparsable responder ID later in the
   snapshot is dropped while earlier entries remain.

## What is durable, rejected, and left behind

Durable:

- The local responder log keeps the most recent
  `{active, acknowledged_at}` per `(nonce, responder)`. A newer snapshot
  replaces the old entry; an older snapshot does not regress it. The
  state is additive in the sense that a newer acknowledgment can be
  introduced, but an equal-timestamp merge does not change the values.
- A successful merge bumps the sequence when it inserts, including the
  equal-timestamp case. The sequence is therefore not a clean
  "data changed" counter for this store.

Rejected:

- The merge does not reject a well-formed snapshot, even if it contains a
  newer timestamp for a responder the source peer did not verify. It
  trusts the source peer's prior verification. Unparsable responder IDs
  are dropped with a warning, not fatal.
- The pull path does not merge a store whose head is unchanged; a failed
  store keeps its old head and is retried. A new `instance_id` forces a
  full pull. A merge failure (for example, an unparsable ID is not a
  failure; it is skipped) is handled per store in the pull orchestration.

Left behind / failure scenarios:

- A malicious static peer can inject a fabricated newer
  `(responder_peer_id, active, acknowledged_at)` for a nonce. The merge
  accepts it if the timestamp is newer than the local value; the local
  node cannot tell that the source peer did not verify a real signed
  acknowledgment. This is the same static-trust boundary the other merges
  document, but the responder merge is the one whose equal-timestamp
  behavior is not idempotent.
- Merging the same snapshot twice with equal timestamps preserves the
  values but bumps the sequence twice; the state looks unchanged while
  the version changes. Repeated direct merges can keep bumping the
  sequence. The test does not cover this.
- A partial merge can leave earlier entries inserted when a later entry
  has an unparsable responder ID. The merge is not transactional.
- The pull path's heads check normally avoids the equal-timestamp
  re-merge, but a direct `from_snapshot`/`merge_snapshot` call, or a
  changed heads/instance condition, can exercise it.

## Evidence labels

- `Implemented`: the snapshot shape, the strict `>` freshness rule, the
  equal-timestamp insert/bump, the unparsable-ID drop, the trust note,
  and the pull-path call. Source-level facts only; no target test or
  service was run.
- `Inferred`: that the sequence can change without a state change on
  equal-timestamp re-merge, and that a malicious static peer can inject
  a newer collapsed timestamp. These follow from the code; no network or
  concurrency test was run.
- `Unknown`: whether the sequence is relied on as a strict
  data-changed counter, whether the same snapshot is re-merged outside
  the normal heads check, and whether deployments validate snapshots
  outside this crate.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0359a | Responder snapshot/from_snapshot shape and the merge trust note: no signature/PoW re-check, source peer's prior verification trusted | `oag-mesh/src/responder.rs:221-279` |
| B-0359b | Strict `>` freshness rule; equal timestamps insert and bump the sequence | `oag-mesh/src/responder.rs:255-279` |
| B-0359c | Pull path calls the responder merge only for a changed store; heads/instance logic normally prevents re-merging an unchanged store | `oag-mesh/src/transport.rs:1527-1566`, `1614-1628`, `1681-1685` |
| B-0359d | Push `add_verified` uses the same strict `>` rule; the merge test covers a newer stand-down and an older claim but not equal-timestamp re-merge | `oag-mesh/src/responder.rs:184-197`; test `415-432` |

All source locations are at `oag-mesh`
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Verification: source
inspection only. No target test, server, or service was run.

## Change since the previously explained commit

Finding 0358 left the responder merge unread. This finding closes that
gap: the responder merge is timestamp last-writer-wins, trusts the
snapshot source, and is not sequence-idempotent for equal timestamps.
No source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the unauthenticated sync snapshot/read surface in
`crates/oag-mesh/src/transport.rs` (`1131+`, `1206+`)—the read-only
`/sync/*` endpoints that expose the local stores and are used by the
pull path—and what a deployment must put in front of them.