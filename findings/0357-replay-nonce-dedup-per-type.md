# 0357 — Replay, nonce, and dedup are per-type; only some paths are idempotent

Claim `B-0357`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
the signed and anonymous message paths do not share one replay rule. Each
content-bound proof-of-work prevents a proof from being reused for a
different message, but the log-level dedup differs. Bridge declarations and
membership attestations are set-based: re-submitting the same peer/attester
is accepted at 0-bit work, inserts no new element, and does not bump the
sequence. Claim reports are list-based: a repeat report from an
already-counted cluster is accepted at 0-bit work and appends a duplicate
`RecordedReport`; distinct cluster/peer counting in
`best_corroborated_value` keeps the corroboration number from inflating, but
the duplicate is durable and bumps the sequence. Responder acknowledgments
are timestamp last-writer-wins per `(corroboration_nonce, responder)`: a
stale ack is ignored, while an equal-timestamp or newer ack replaces and
bumps the sequence. Anonymous events are list-based with no duplicate
`event_id` check: `record` pushes unconditionally after checking a PoW whose
required bits escalate with the current count, so a stale replay may be
rejected for insufficient PoW or accepted as a duplicate if it carries a
fresh proof at the current difficulty; `merge` skips exact equality only.
The claim merge skips exact `(peer_id, reporter_cluster, observed_value_hash)`
entries and does not re-check signatures or PoW; the anonymous merge skips
exact event equality and also does not re-check validity or PoW. The result
is that replay is not one property: some replays are no-ops, some become
duplicate records, some are state changes prevented by timestamp, and some
are rejected only by PoW escalation.

## Why it matters

A developer may assume one anti-replay mechanism covers the family. The
proof-of-work is content-bound and anti-cross-message-reuse; the log dedup
is type-specific. Replaying a valid signed message can be a no-op for bridge
and membership, a duplicate durable record for claim, a sequence bump for
a responder acknowledgment with an equal timestamp, or a rejected or
duplicate anonymous event depending on the current count and the replay's
PoW. The corroboration number may or may not change. The merge paths
skip exact duplicates and trust the snapshot source, so re-pulling a log
is idempotent for exact entries but is not a substitute for the push-path
dedup. This finding records the code's behavior, not a security verdict:
the anonymous PoW escalation makes duplicate reports cost more, but it does
not forbid them, and the claim duplicate does not inflate the distinct
count even though it grows the stored log and sequence.

## Order of behavior

### Common shape

1. A signed handler verifies the message and obtains the peer ID (finding
   0356), then calls the type's `add` or `add_verified` with the PoW.
   `add` computes the current required difficulty from the log, checks the
   PoW, then applies the type's dedup/insert and bumps the sequence only
   when the set or vector actually changes (claim and anonymous event
   appends always bump).
2. The PoW is content-bound: bridge/claim/membership proofs hash the
   unsigned message and the proof nonce; the anonymous proof hashes the
   event fields and the proof nonce. A proof found for one message is not
   directly reusable for a different one.
3. `required_difficulty_bits` is free (`0`) when the signer/cluster/attester
   is already counted for the relevant key, and otherwise escalates by a
   fixed step per additional distinct peer/cluster/attester. A repeat from
   an already-counted identity is therefore cheap; a new one may be expensive.

### Bridge declaration: set insert, duplicate is a no-op

`MeshTree::required_difficulty_bits` (`bridge.rs:250-264`) returns `0` if the
edge exists and `peers.contains(peer_id)`, and otherwise returns the base
or escalated difficulty for the next distinct peer.
`MeshTree::add` (`bridge.rs:273-289`) verifies, checks the PoW, and inserts
`peer_id` into the set for `(mesh_group, member)`. If the peer is already
present, `insert` returns `false`, the sequence is not bumped, and the
method still returns `Ok(peer_id)`. The declaration's content is not stored,
only the peer ID. A replay of the same signed declaration is therefore a
state no-op; a replay from a new peer ID is a new corroboration and may
require the escalated PoW. The bridge test at `bridge.rs:913-930` records
a fresh-timestamp re-declaration and confirms it needs no PoW and the
corroboration count stays 1.

### Claim report: list append, duplicate durable, counts deduplicated

`ClaimCorroboration::required_difficulty_bits`
(`corroboration.rs:285-302`) returns `0` if any recorded report for the
claim has the same `reporter_cluster`, and otherwise escalates by distinct
cluster count. `ClaimCorroboration::add` (`corroboration.rs:312-325`)
verifies, checks the PoW, and pushes a new
`RecordedReport { peer_id, reporter_cluster, observed_value_hash }`
unconditionally; it does not check for an existing peer/cluster/value
tuple and always bumps the sequence. The doc comment at
`corroboration.rs:304-311` states that a peer re-reporting the same
`(claim_id, observed_value_hash)` does not inflate the signal because
`best_corroborated_value` deduplicates by distinct cluster and distinct peer.
That counting function (`corroboration.rs:333-341`) groups by
`observed_value_hash` and uses sets; `cluster_corroboration_for`
(`corroboration.rs:460-481`) counts distinct clusters for a value. The
test at `corroboration.rs:887-900` records a second peer in an
already-counted cluster with an unsolved PoW and confirms the cluster count
stays 1. The duplicate vector entry is still durable and bumps the
sequence, so a replay grows the stored log and merge payload without
changing the distinct corroboration number.

The merge path is also dedup-only: `ClaimCorroboration::merge_snapshot`
(`corroboration.rs:514-549`) appends any
`(peer_id, reporter_cluster, observed_value_hash)` entry not already
recorded for its claim and does not re-check signature or PoW; the doc
trust note says the snapshot source is trusted the same way the static
peer configuration is. It drops a snapshot entry whose peer ID cannot be
parsed but keeps earlier entries, so the merge is not transactional.

### Membership attestation: set insert, duplicate is a no-op

`MembershipRegistry::required_difficulty_bits`
(`membership.rs:254-267`) returns `0` if the attester is already in the
`(cluster, subject_peer_id)` set, and otherwise escalates by distinct
attester count. `MembershipRegistry::add` (`membership.rs:274-282`) calls
`verify` and then `add_verified` (`membership.rs:286-307`), which checks
the PoW and inserts the attester into the set. A duplicate attester
returns `false` from `HashSet::insert`, leaves the sequence unchanged, and
returns `Ok` with the same `(attester, subject)` pair. The test at
`membership.rs:575-591` records a re-attestation with an unsolved PoW and
confirms the count stays 1. A new attester adds and may require the
escalated PoW.

### Responder acknowledgment: timestamp last-writer-wins per nonce/responder

`ResponderAcknowledgmentLog::add` (`responder.rs:176-180`) verifies the ack
and calls `add_verified`; there is no PoW. `add_verified`
(`responder.rs:184-197`) keeps one `RecordedAcknowledgment` per
`(corroboration_nonce, responder_peer_id)` with
`{active, acknowledged_at}`. If the existing entry has a strictly newer
`acknowledged_at`, the incoming stale ack is ignored. Otherwise the entry
is replaced and the sequence is bumped. Thus a stale out-of-order ack
cannot regress a newer stand-down (the test at `responder.rs:374-386`),
while an equal-timestamp ack is not a no-op: the guard is strict `>`, so
equal replaces and bumps the sequence. A newer ack replaces the prior one
(the test at `responder.rs:360-371`). Different responders accumulate
separately. The log does not check that the `corroboration_nonce`
corresponds to a real event; any structurally valid nonce is an acceptable
key, and a responder can stand down or re-claim with newer timestamps.

### Anonymous event: list append, no duplicate `event_id` check, escalating PoW

`AnonymousEventLog::record` (`anonymous_event.rs:371-386`) first calls
`event.validate()` (location precision and 300-second time rounding), then
computes `required_difficulty_bits` from the current
`corroboration_for(nonce)` count, checks the PoW, and pushes the event
unconditionally into the nonce's vector. It does not check whether
`event_id` already exists. It bumps the sequence for every accepted event;
an `AllClear` also inserts the nonce into `resolved` and bumps the
sequence again. The proof is content-bound
(`anonymous_event.rs:261-274`: domain, event ID, observed time, location,
corroboration nonce, and proof nonce), and the required bits are
`16 + 4 * existing_reports` (`anonymous_event.rs:254-258`,
`362-364`). A replay of an old proof after the count has grown may fail
the higher requirement; a replay with a fresh proof at the current
difficulty is accepted and adds a second entry with the same `event_id`.
If the log is empty, the same replay is accepted as the first report. The
duplicate increases `corroboration_for` and therefore makes the next
duplicate more expensive, but it is not forbidden.

The merge path is exact-equality dedup, not replay prevention:
`AnonymousEventLog::merge` (`anonymous_event.rs:429-460`) skips an event
only when the full `AnonymousEvent` is already present (including
`event_id`) and copies the resolved set. The doc says it does not re-check
PoW or any validity constraint because it assumes the other log is a
verified log from a trusted peer. So a literal re-pull is idempotent, but
two independent reports with different event IDs are distinct by design,
and a duplicate created by `record` is not treated specially by merge.

The `AllClear` path (`anonymous_event.rs:37-44`) is stored like any other
event under the same nonce; it does not remove or mark prior reports
resolved in the event vector. `record` inserts the nonce into `resolved`,
and `search` hides resolved nonces by default, but `record` does not
refuse to record a later event for a resolved nonce. The doc says a
consumer must notice an `AllClear` and treat it as superseding; there is
no enforced resolution state that rejects later events.

## What is durable, rejected, and left behind

Durable:

- Bridge: a repeat from the same peer is a no-op in the edge set and
  sequence; the original peer ID remains. A new distinct peer is durable
  and may require the escalated PoW.
- Claim: a repeat from an already-counted cluster is durable as an extra
  `RecordedReport` and bumps the sequence, although the distinct
  cluster/peer count does not change. A new distinct cluster is durable
  and requires enough PoW for the current cluster count.
- Membership: a repeat from the same attester is a no-op in the
  `(cluster, subject)` set and sequence; a new attester is durable and may
  require the escalated PoW.
- Responder ack: the latest state per responder per nonce is durable. A
  stale ack leaves the newer state unchanged; an equal- or newer-timestamp
  ack replaces the entry and bumps the sequence. Different responders are
  separate entries.
- Anonymous: every accepted `record` is durable, including a duplicate
  `event_id` if it carried a fresh proof at the current difficulty. The
  `resolved` set records an `AllClear`, but the prior events remain in the
  vector and `reports_for` still returns them.

Rejected:

- Bridge/membership: a new peer/attester with insufficient PoW is rejected
  before insertion. A repeat from an already-counted peer/attester is not
  rejected; it is a no-op with any PoW that satisfies 0 bits. A replay of
  a *new* peer's original proof after other peers have joined may be
  rejected if the escalated requirement exceeds the proof.
- Claim: a new cluster with insufficient PoW is rejected; a repeat from an
  already-counted cluster is accepted and appended, not rejected. A stale
  proof from before the cluster count escalated can be rejected. A
  duplicate is not rejected.
- Responder ack: a signature/key/skew failure is rejected by `verify`; a
  stale timestamp is accepted by the handler but ignored by
  `add_verified`. There is no PoW and no duplicate rejection.
- Anonymous: an invalid location/time or insufficient PoW is rejected and
  not recorded. A stale replay with an old proof may be rejected by the
  escalating difficulty; a fresh-proof replay is accepted as a duplicate.
  `merge` does not reject a duplicate or a stale proof; it skips exact
  equality and trusts the input log.

Left behind / failure scenarios:

- A rejected signed message leaves no store mutation because verification
  and the PoW check run before the set/list insert. A rejected anonymous
  event leaves no mutation because validation and PoW run before the
  push. A bridge/membership duplicate returns success but leaves the store
  and sequence unchanged.
- A claim duplicate returns success and appends; the duplicate is not
  removed by the push path. A stale responder ack is a no-op; an equal-
  timestamp ack replaces and bumps the sequence. An anonymous duplicate is
  accepted and remains in the vector.
- Neither merge is transactional. `ClaimCorroboration::merge_snapshot`
  appends entries as it walks and drops only an unparsable peer ID, so
  earlier additions remain if a later entry is bad.
  `AnonymousEventLog::merge` appends as it walks; it does not re-check
  PoW/validity, so a bad trusted input log is merged as given.
- An accepted anonymous event that is an `AllClear` resolves the nonce in
  `search` by default but leaves prior reports in the vector and does not
  prevent later records. The doc puts the superseding behavior on the
  consumer.

## Evidence labels

- `Implemented`: the `required_difficulty_bits`, `add`/`add_verified`,
  `record`, and merge code, and the tests for idempotent bridge/membership
  re-adds, same-cluster claim repeats, stale responder acks, and PoW
  escalation. These are source-level facts; no target test was executed.
- `Inferred`: the security consequence that replay is type-dependent and
  that duplicate claim/anonymous records are possible; the claim duplicate
  is durable while not changing the distinct count, and the anonymous
  duplicate costs escalating PoW but is not forbidden. No network or
  concurrency test was run.
- `Unknown`: whether deployments rely on the merge trust note, whether
  clients call `required_difficulty_bits` before solving, and whether the
  anonymous `AllClear` should be an enforced state rather than a consumer
  convention. The code does not enforce the latter.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0357a | Common order: verify, compute current required bits, check content-bound PoW, dedup/insert, sequence bump | `oag-mesh/src/bridge.rs:250-289`, `corroboration.rs:285-325`, `membership.rs:254-307`, `responder.rs:176-197`, `anonymous_event.rs:261-386` |
| B-0357b | Bridge set insert; duplicate peer is a no-op and does not bump sequence | `oag-mesh/src/bridge.rs:250-289`; test `913-930` |
| B-0357c | Claim list append; same-cluster repeat is free and appends; distinct counts dedupe; merge skips exact tuples and does not re-check | `oag-mesh/src/corroboration.rs:285-341`, `460-481`, `514-549`; test `887-900` |
| B-0357d | Membership set insert; duplicate attester is a no-op and does not bump sequence | `oag-mesh/src/membership.rs:254-307`; test `575-591` |
| B-0357e | Responder timestamp last-writer-wins per nonce/responder; stale ignored, equal/newer replaces and bumps; no PoW | `oag-mesh/src/responder.rs:171-197`; tests `360-386` |
| B-0357f | Anonymous record has no duplicate `event_id` check; PoW escalates with count; `AllClear` resolves but does not remove prior events | `oag-mesh/src/anonymous_event.rs:37-44`, `254-306`, `362-406`; `record` `371-386` |
| B-0357g | Anonymous merge skips exact event equality and does not re-check PoW/validity; claim merge skips exact tuples and trusts the snapshot | `oag-mesh/src/anonymous_event.rs:429-460`; `oag-mesh/src/corroboration.rs:514-549` |

All source locations are at `oag-mesh`
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Verification: source
inspection only. No target test, server, or service was run.

## Change since the previously explained commit

Finding 0356 established that the mesh transport has no connection-level
authentication, that the recorded peer ID is the payload signer, and that
the bridge self-reference check is constructor-only. This finding covers
what happens after a valid submission is replayed or duplicated at the log
level: bridge/membership are idempotent set inserts, claim appends
duplicates while deduplicating the distinct count, responder acks are
timestamp last-writer-wins, and anonymous events append duplicates with
escalating PoW and exact-equality merge dedup. No source head moved; the
revision table is unchanged.

## Next investigation

Named next file/symbol: the anti-entropy merge trust boundary and the
anonymous `AllClear` resolution state. Read `transport::pull_and_merge`
and the merge paths in `bridge.rs`, `corroboration.rs`, and
`anonymous_event.rs` (`merge`, `resolved`), then decide whether the next
finding is the unauthenticated sync snapshot/read surface in
`transport.rs` (`1131+`, `1206+`) or the anonymous event's lack of an
enforced resolution state.