# 0307 — Membership attestations count distinct attesters without expiry

Claim `B-0307`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`MembershipRegistry` stores a set of distinct attesting peer IDs for each
`(cluster, subject_peer_id)`. Re-attesting by the same peer is free and adds no
count; a new distinct attester pays escalating proof-of-work. No attestation
expires, and snapshots merge by set union.

## Order of behavior

1. `build_and_sign` rejects self-attestation and signs canonical fields
   (attester ID/key, subject ID, cluster, timestamp) under
   `OAG-MESH:MEMBERSHIP_ATTESTATION:v1:`.
2. `verify` checks ID/key derivation, signature, 300-second clock skew, and
   self-attestation. It does not verify that the subject consented or that the
   attester is genuinely established in the cluster.
3. Proof-of-work hashes a domain prefix plus attester ID, subject ID, cluster,
   and nonce with BLAKE3. Required leading-zero bits start at 16 and rise by 4
   per already-distinct attester.
4. `required_difficulty_bits` returns `0` for an attester that already attested
   this exact fact, because repeating it cannot increase the count.
5. `add_verified` inserts the attester into a `HashSet`; only a genuinely new
   attester bumps `sequence`. `attester_count` is the set length and
   `is_attested_member` compares it to a caller-supplied threshold.
6. `snapshot` persists peer IDs as strings. `merge_snapshot` unions attester
   sets, is idempotent, bumps sequence on additions, and drops unparsable IDs
   with warnings. It does not re-check signatures or proof-of-work.

## What is durable, rejected, and left behind

Durable: the attester sets and sequence in the seven-store snapshot. Old
attestations have no TTL; a set persists until the process state is replaced.
Merge trusts a configured peer's snapshot more than `add` trusts a raw
submission, because the signed records were already collapsed.

Rejected: malformed peer IDs, key/ID mismatch, bad signature, clock skew,
self-attestation, and insufficient proof-of-work. A failed `add` writes nothing.

This is a count of self-asserting identities, not a root of trust. The module
states that attesters' own standing is unverified and that proof-of-work bounds
cost, not identity. No attestation was submitted.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0307a | Implemented attestation schema and signing | `crates/oag-mesh/src/membership.rs:1-29`, `62-83`, `174-198` |
| B-0307b | Implemented verification and self-attestation gate | `crates/oag-mesh/src/membership.rs:200-233` |
| B-0307c | Implemented proof-of-work difficulty | `crates/oag-mesh/src/membership.rs:41-60`, `109-164`, `254-267` |
| B-0307d | Implemented registry counting | `crates/oag-mesh/src/membership.rs:235-327` |
| B-0307e | Implemented snapshot merge | `crates/oag-mesh/src/membership.rs:329-380` |
| B-0307f | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/membership.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No
attestation was submitted.

## Change since the previously explained commit

`membership.rs` did not exist at
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c`; it is new at
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Finding 0163 records the transport
level; this finding records the registry's count, proof-of-work, and snapshot
boundaries.

## Next investigation

Trace `oag_mesh::bridge::MeshTree` corroboration and peer-attestation snapshot
merge at the current head: what distinctness it counts and what it still leaves
unverified.
