# 0340 — Mesh cluster membership attestation (spec/09)

Claim `OAG-MESH-MEMB-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`membership.rs` implements `MembershipAttestation`, a signed claim that a peer
is a genuine member of a cluster, corroborated by a count of distinct
attesters. Spec/09 adds this to the mesh's cross-check: spec/02's
BridgeDeclaration only ever attests that a cluster *name* is nested under a
mesh-group; spec/05's claim-report cross-check could confirm that half but
never whether a reporting peer actually belongs to the cluster it claims.
Membership attestation is the other half.

## Why it matters

The mesh's trust model has two independent halves:
1. Cluster name is real: attested by `ClaimReport` cross-checked against
   `MeshTree`.
2. Reporter belongs to the cluster: attested by `MembershipAttestation`, then
   cross-checked by `best_corroborated_value_fully_cross_checked`.

Without the second half, a bad-faith peer could claim any cluster name and
corroborate it with fake reports. Spec/09 closes this gap. The same pattern as
BridgeProofOfWork/ClaimReportProofOfWork: escalating proof-of-work for a new
attester, free for repeats.

## What changed since the explained commit

The jump from `9f5d89e9` to `45f9fa8a` (44 commits) added membership attestation
in commit `178c600`:

- `crates/oag-mesh/src/membership.rs`: `MembershipAttestation` (sign and
  verify), `MembershipRegistry` (per-cluster attester counts), `MembershipError`.
- `crates/oag-mesh/src/corroboration.rs`: `ClaimCorroboration::best_corroborated_value_fully_cross_checked` combines cluster-name verification and membership attestation.
- `transport.rs`: routes, push/broadcast, persistence snapshot, and the
  "fully cross-checked" query.

## The mechanism

### Signed attestation

`build_and_sign` (in `membership.rs`) creates a
`MembershipAttestation` with:

- `attester_peer_id`: the attester's own `PeerId`.
- `attester_public_key`: hex-encoded Ed25519 verifying key.
- `cluster`: the claimed cluster name (snake_case, trimmed, lowercased).
- `subject_peer_id`: the peer the attester claims belongs to the cluster.
- `witness_count`: typically 1 (how many other attestations this attester
  observed, used for the escalating proof-of-work).

`verify` checks:

1. `attester_peer_id` parses as a `PeerId`.
2. `attester_public_key` decodes to a 32-byte Ed25519 key.
3. `PeerId::from_public_key(&verifying_key)` matches `attester_peer_id` (key
   pairing check).
4. Signature verifies under the domain string `OAG-MESH:MEMBERSHIP_ATTESTATION:v1:`.
5. `attester_peer_id` does **not** equal `subject_peer_id` (self-attestation
   is rejected).
6. Timestamp freshness: `abs(acknowledged_at - now) <= MAX_CLOCK_SKEW_SECONDS`
   (300 seconds).

Self-attestation is rejected both at construction and independently in verify --
you cannot attest that you belong to a cluster you claim to be the same person.

### Membership registry

`MembershipRegistry` stores, for each `(cluster, subject_peer_id)` pair, a
`HashSet` of distinct attester `PeerId`s. Key methods:

- `add(attestation)`: verifies the attestation, then inserts the attester's
  peer id into the cluster's set. A repeat attester adds nothing.
- `count(cluster, subject)`: returns the number of distinct attesters.
- `verify_attestation(attestation)`: the same three checks as `verify` plus
  cluster name validation.
- `snapshot()` / `from_snapshot()`: persist and restore the registry.

New attesters pay escalating proof-of-work; repeats are free. The difficulty
starts at 16 bits and grows by 4 bits per additional distinct attester for the
same cluster-subject pair.

### Fully cross-checked value

`ClaimCorroboration::best_corroborated_value_fully_cross_checked` combines
both checks:

1. Cluster-name real: `is_attested_base_cluster` checks the cluster name
   exists in `MeshTree`.
2. Membership attested: `membership_registry.count(cluster, subject)` exceeds
   the minimum threshold.

The two checks together: "this claim report is about a real cluster, and the
reporter is a genuine member."

## Durability and failure boundaries

- `MembershipRegistry` is persisted via `transport.rs`'s snapshot mechanism
  alongside the other stores (`membership_registry.json`).
- `verify` does not check the attester's standing: any verified, fresh,
  non-self-attestation adds to the count. Proof-of-work only prevents free
  inflation of *how many* distinct attesters can claim, not their quality.
- Time skew beyond 300 seconds is rejected (ClockSkew error).
- Invalid signatures, key mismatches, and bad encodings are each distinct
  `ResponderAcknowledgmentError` variants, retrievable by `is_*` predicates.

## Evidence

Source: `crates/oag-mesh/src/membership.rs` and `crates/oag-mesh/src/corroboration.rs`
(corroboration) at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Key lines shown:

- `build_and_sign` (lines ~20-35): canonical JSON, domain-separated signing.
- `verify` (lines ~45-85): three checks (key pairing, signature, clock skew)
  plus self-attestation rejection.
- `MembershipRegistry` (lines ~90-300): per-cluster HashSet of attesters.
- `best_corroborated_value_fully_cross_checked` (corroboration.rs, lines ~200-300):
  both checks combined.

## Bearing on the original claim

Membership attestation is the definitive implementation of spec/09: cluster
names are attested by distinct signers, and a reporter's membership is
separately attested and cross-checked against their cluster claim.

## Open items

- The attestation does not verify the attester's standing: any verified
  identity can attest membership for any cluster. Proof-of-work only prevents
  free inflation; it doesn't certify honesty.
- `subject_peer_id` is verified to not equal the attester's own id, but the
  subject's actual cluster membership is not verified by this function.
- `best_corroborated_value_fully_cross_checked` requires a minimum threshold;
  if the caller does not pass one, the attestation alone does not prove
  standing beyond the count itself.
