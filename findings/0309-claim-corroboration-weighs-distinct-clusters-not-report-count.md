# 0309 — Claim corroboration weighs distinct clusters, not report count

Claim `B-0309`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`ClaimCorroboration` groups verified `ClaimReport`s by claim and observed value
hash, then chooses the value with the most distinct reporting clusters, not the
most messages. Two optional cross-check levels drop reports whose cluster name
or reporter membership is not attested.

## Order of behavior

1. `ClaimReport` signs peer/key, claim ID, self-asserted cluster, value hash,
   and time. `verify` checks key derivation, signature, and clock skew; it does
   not check the cluster at all.
2. Proof-of-work difficulty is 16 leading bits for a new distinct cluster on a
   claim, rising by 4 per already-present cluster. A repeated report from a
   cluster already on that claim costs 0 bits because it cannot increase the
   distinct-cluster count.
3. `add` verifies, checks current proof-of-work, appends a reduced report, and
   bumps `sequence`.
4. `best_corroborated_value` groups reports by `observed_value_hash` and counts
   distinct clusters and distinct peers with HashSets. It selects
   `(distinct_clusters, distinct_peers)` maximum; ties beyond those keys are
   arbitrary.
5. `best_corroborated_value_cross_checked` first drops reports whose cluster
   name is not attested in `MeshTree`; it returns `None` only when the claim has
   no reports at all, otherwise a struct may contain `best: None` and a drop
   count.
6. `best_corroborated_value_fully_cross_checked` also drops reports whose peer
   is not attested as a member of that cluster in `MembershipRegistry`, tracking
   that reason separately.
7. `merge_snapshot` appends exact `(peer, cluster, value)` triples not already
   recorded, drops unparsable peer IDs with warnings, and does not re-verify
   signatures or proof-of-work.

## What is durable, rejected, and left behind

Durable: report lists and sequence in the seven-store snapshot. Merge is
additive and idempotent but trusts the source peer's prior verification.

Rejected: bad signatures/key bindings, clock skew, and insufficient
proof-of-work. Cross-check drops are not errors; they are counted in the result
so callers can distinguish "nothing survived" from "nothing was reported."

Neither cross-check validates the standing of the attesters one level deeper.
The fully cross-checked answer is still a count of self-asserting identities,
not a root-of-trust decision. No claim report was submitted.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0309a | Implemented signed report and verification | `crates/oag-mesh/src/corroboration.rs:180-220` |
| B-0309b | Implemented distinct-cluster aggregation and PoW | `crates/oag-mesh/src/corroboration.rs:268-355` |
| B-0309c | Implemented bridge-name cross-check | `crates/oag-mesh/src/corroboration.rs:357-407` |
| B-0309d | Implemented membership cross-check | `crates/oag-mesh/src/corroboration.rs:409-455` |
| B-0309e | Implemented snapshot merge | `crates/oag-mesh/src/corroboration.rs:504-549` |
| B-0309f | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/corroboration.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No report was
submitted.

## Change since the previously explained commit

`corroboration.rs` changed substantially between
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c` and
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`; the current distinct-cluster model,
two cross-checks, and snapshot behavior are documented at the new head.

## Next investigation

Trace `oag_mesh::anonymous_event` proof-of-work difficulty escalation at the
current head: how report number maps to required bits, what the hash binds, and
what a repeated report costs.
