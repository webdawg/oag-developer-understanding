# 0306 — Responder acks are latest signed state per nonce

Claim `B-0306`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`ResponderAcknowledgmentLog` keeps one current acknowledgment per
`(corroboration_nonce, responder_peer_id)`. A newer `active`/stand-down state
replaces the previous one; a strictly older delivery is ignored. Snapshots are
persisted in the seven-store set and merged without re-verifying signatures.

## Order of behavior

1. A responder signs canonical `UnsignedResponderAcknowledgment` bytes with
   `OAG-MESH:RESPONDER_ACKNOWLEDGMENT:v1:` over responder ID/key, nonce,
   `active`, and `acknowledged_at`.
2. `verify` checks the peer ID/key derivation, 64-byte signature, domain
   signature, and 300-second clock skew. It does not check that the nonce
   exists in any anonymous event log.
3. The transport verifies once, applies the per-identity limiter, then calls
   `add_verified`; `add` is the verify-and-add variant.
4. `add_verified` looks up `(nonce, peer_id)`. It ignores an incoming record
   only when the stored `acknowledged_at` is strictly newer; equal or newer
   timestamps replace it and bump `sequence`.
5. `active_responders_for(nonce)` returns the peer IDs whose current record has
   `active = true`. This is advisory: it is a signed claim of "handling," not
   proof of real action.
6. `snapshot` serializes `(nonce, peer ID string, active, acknowledged_at)`.
   `from_snapshot`/`merge_snapshot` rebuild or merge state, dropping unparsable
   peer IDs with a warning and keeping the more recent timestamp.

## What is durable, rejected, and left behind

Durable: one current record per responder/nonce, a monotonic sequence for
anti-entropy heads, and the snapshot file when `save_to_dir` runs. Replaced
signed acknowledgments are not retained as history; only current state is.

Rejected: malformed peer IDs/keys, key/ID mismatch, bad signature encoding or
verification, and clock skew. Stale acknowledgments are not errors—they are
silently ignored, with no counter surfaced here. Merge trusts snapshots from
configured peers and does not re-check signatures because the original signed
records were collapsed into state.

No proof-of-work is required: the source explains that acknowledgments do not
inflate a corroboration count, so escalation would only slow genuine
responders. No acknowledgment was submitted.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0306a | Implemented signed ack schema and verification | `crates/oag-mesh/src/responder.rs:35-142` |
| B-0306b | Implemented current-state log and latest-wins | `crates/oag-mesh/src/responder.rs:144-215` |
| B-0306c | Implemented snapshot and merge | `crates/oag-mesh/src/responder.rs:217-295` |
| B-0306d | Implemented transport verify/limit/add order | `crates/oag-mesh/src/transport.rs:865-880`; finding 0164 |
| B-0306e | New since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/responder.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No message
was signed or merged.

## Change since the previously explained commit

`responder.rs` did not exist at
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c`; it is new at
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Finding 0164 records the wire
boundary; this finding records the log's replacement, snapshot, and advisory
boundaries.

## Next investigation

Trace `oag_mesh::membership::MembershipRegistry` at the current head: what a
self-asserted attestation proves, how distinct attesters are counted, and how
snapshots merge.
