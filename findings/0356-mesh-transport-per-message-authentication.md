# 0356 — Mesh transport authentication is per-message, not per-connection

Claim `B-0356`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
the mesh transport has no transport-level peer authentication. It serves a
plain axum router over TCP with no TLS, client certificate, handshake,
session token, source-identity check, or authentication middleware. What it
has is per-message Ed25519 verification for four signed message types:
bridge declarations, claim reports, membership attestations, and responder
acknowledgments. For each, the receiver parses the claimed peer ID and
public key out of the payload, checks that they pair, verifies the
domain-separated signature and a bounded clock skew, applies the
type-specific checks (including the membership self-attestation check;
the bridge self-reference check exists only in the signing constructor),
then applies proof-of-work. The peer ID the
receiver records is the signer's ID from the payload, not the TCP source.
Anonymous events carry no identity; the transport exposes the submitting
connection's source IP to the receiver but the stored event does not.
The onion and route-search endpoints are deliberately unauthenticated and
are limited by node-wide token buckets, not per-requester limits. The
read-only GET, subscription, and prune endpoints are also unauthenticated;
the responder inbox is keyed by an opaque subscription ID, and the node
never learns the responder's identity. The signed receivers do not bind a
message to the connection that carried it.

## Why it matters

A developer who sees “signed messages” may assume the mesh has an
authenticated peer channel. It does not. The signature proves that a
message was made by the holder of the key named in the payload; it does
not prove that the TCP connection came from that peer, that the message
was sent directly rather than through a relay, or that the message has
not been replayed. The transport is a collection of independently
verified HTTP endpoints. The only identity-based rate limits are on the
signed message types after their peer ID is verified; the anonymous,
onion, and route-search endpoints have no requester identity, so their
limits are node-wide. The unauthenticated read/prune/subscription surface
is a separate boundary: anyone who can reach the port can use it, subject
only to any application-level limits that exist. This finding records
that boundary without claiming the project intends it otherwise; the doc
comments themselves describe the anonymous/onion/route-search endpoints
as unauthenticated and the GET endpoints as node-local/no-auth.

## Order of behavior

### The server and router

1. `MeshState` carries the local identity, the seven stores, HTTP client,
   rate limiters, and the peer list (`transport.rs:231-450`). The router
   (`transport.rs:454-498`) registers the paths directly on axum; there is
   no `from_fn`/middleware layer for authentication, and `run`
   (`transport.rs:503-507`) binds a TCP listener and serves that router.
   The code does not configure TLS.
2. The handlers extract only `State`, `Json`, `Query`, or `Path`. None
   extracts a connection/peer identity such as `ConnectInfo`, and none
   reads a source address or a caller-supplied sender header as
   authentication. The only peer IDs in the signed messages come from the
   JSON payloads.

### Signed messages: what is verified

The four signed submission types are:
`BridgeDeclarationSubmission` (`transport.rs:143-151`),
`ClaimReportSubmission` (`133-141`), `MembershipAttestationSubmission`
(`153-161`), and `ResponderAcknowledgmentSubmission`
(`163-170`). The responder acknowledgment deliberately has no PoW; the
other three carry one.

1. **Bridge declaration.** `receive_bridge_declaration`
   (`transport.rs:514-530`) calls `MeshTree::add`
   (`bridge.rs:273-289`), which calls `bridge::verify`
   (`bridge.rs:200-226`). `verify` parses `unsigned.peer_id`, decodes
   `unsigned.public_key`, builds the `VerifyingKey`, and rejects the
   message if `peer_id != PeerId::from_public_key(&verifying_key)`
   (`PeerIdKeyMismatch`). It canonicalizes `unsigned`, decodes the 64-byte
   signature, verifies it with `verify_with_domain` under
   `BRIDGE_DOMAIN`, and rejects a timestamp more than
   `MAX_CLOCK_SKEW_SECONDS` from the receiver clock
   (`ClockSkew`). Only then does `MeshTree::add` check the
   proof-of-work for `(mesh_group, member, peer_id)` and insert the
   declaring peer ID. The `SelfReference` check that rejects a member
   equal to the mesh group lives in `bridge::build_and_sign`
   (`bridge.rs:176-198`), not in `verify` or `add`. A declaration
   constructed by that builder cannot have this shape, but the receiver
   does not re-check it, so a validly signed declaration with
   `member == mesh_group` that passes PoW is recorded. The constructor
   check is a signing-side guard, not a receiver-side authorization.
2. **Claim report.** `receive_claim_report` (`transport.rs:765-781`)
   calls `ClaimCorroboration::add`
   (`corroboration.rs:312-325`), which calls `corroboration::verify`
   (`corroboration.rs:196-220`). The same three checks apply: peer ID
   binds the public key, the domain-separated Ed25519 signature validates,
   and the `observed_at` timestamp is within the skew window. Then the
   proof-of-work for `(claim_id, reporter_cluster)` is checked and the
   report is recorded. `reporter_cluster` is a self-asserted string; the
   verifier does not check that the reporter is really in that cluster.
3. **Membership attestation.** `receive_membership_attestation`
   (`transport.rs:803-838`) first calls `membership::verify`
   (`membership.rs:200-233`), which parses the attester and subject peer
   IDs, rejects `attester == subject` (`SelfAttestation`), checks the
   attester public key binds to the attester peer ID, verifies the
   domain-separated signature, and checks the timestamp skew. It then
   applies a per-attester rate limit
   (`membership_attestation_limiter.check(&attester_peer_id)`) and calls
   `MembershipRegistry::add_verified`
   (`membership.rs:286-305`), which checks the proof-of-work for
   `(cluster, subject_peer_id, attester_peer_id)` and records the
   attestation. The verifier does not check that the attester has any
   real standing in the cluster.
4. **Responder acknowledgment.** `receive_responder_acknowledgment`
   (`transport.rs:860-889`) calls `responder::verify`
   (`responder.rs:116-142`), which parses the responder peer ID, checks
   the public key pairing, verifies the domain-separated Ed25519
   signature, and checks the timestamp skew. It then applies a
   per-identity rate limit (`responder_ack_limiter.check(&peer_id)`) and
   records the acknowledgment. There is no PoW and no check that the
   `corroboration_nonce` corresponds to a real event; that is a separate
   concern of the acknowledgment log.

In every case, the `PeerId` returned by `verify` is the ID parsed from the
payload and bound to the embedded public key. The receiver uses that ID
for the rate limiter and for the recorded set. It does not compare it to
the TCP source, to a header, or to the local identity. The signature
proves key possession and the payload's internal consistency; it does not
prove the network source.

### Anonymous events: no identity by design

`receive_anonymous_event` (`transport.rs:559-564`) passes the submission
to `record_anonymous_event` (`569-599`). The payload is
`AnonymousEventSubmission { event, pow }` (`transport.rs:124-131`). The
event carries no peer ID, and the handler passes only the event and the
PoW to the log. It records the event, dispatches it to matching blinded
responder inboxes, and optionally forwards a clone to a configured
one-hop relay. The receiving TCP stack sees the submitting source IP, but
the handler does not read or store it as identity; the doc comment says
the transport is not anonymous at the network level. The PoW is the
anti-spam/anti-replay mechanism for this payload; there is no peer
authentication because the payload is designed to be identity-free.

### Onion: deliberately unauthenticated, volume-limited

`receive_onion_layer` (`transport.rs:615-658`) first takes a node-wide
token bucket (`onion_limiter`); there is no requester identity, so the
limit cannot be per-caller. It then peels one layer with
`crate::onion::peel_layer`. If the payload is another layer, it forwards
it to the peeled `next_hop`; if it is a final submission, it forwards the
event and PoW to the `next_hop` direct endpoint. The comment says the
feature is deliberately unauthenticated and the target still enforces
its own PoW. The endpoint makes this node send traffic to a
caller-chosen address, which is why the volume bound exists; it is not an
authentication boundary.

### Route search: no requester identity

`receive_route_search` (`transport.rs:1023-1059`) first takes a node-wide
`route_search_limiter`, then calls `search_for_route` with the request's
`from`, `target`, `min_corroboration`, `remaining_hops`, `already_asked`,
and `fanout_budget`. The comment says the transport has no requester
identity, so it cannot tell one caller from another. The `from` field is a
`MeshMember` in the query, not an authenticated sender; it is used to
compute/forward a path, not to authenticate the caller. The per-search
fan-out budget and the node-wide token bucket bound amplification, not
who may ask.

### Read, prune, subscription, and snapshot endpoints

The GET and mutation endpoints are unauthenticated node-local operations:

- `search_anonymous_events` (`682-696`) searches this node's own log;
  anyone who can reach the port can run a search.
- `prune_anonymous_events` (`708-711`) deletes events older than
  `before`; there is no auth check.
- `register_responder_subscription` (`724-734`),
  `unregister_responder_subscription` (`737-746`), and
  `get_responder_inbox` (`750-753`) use an opaque `subscription_id`
  chosen by the responder. The node never records the responder's peer
  ID. Anyone who knows the ID can register/unregister/drain that inbox;
  the design is blindness, not access control.
- `get_active_responders` (`909-914`), the claim-value GETs
  (`1131+`), and the sync snapshot GETs (`1206+`) are node-local reads
  with the same no-auth scope. The doc comments say so explicitly for
  the search, prune, active-responders, and sync endpoints.

The signed POST endpoints are the only ones that establish a peer ID, and
only after verifying the message. They do not make the connection
authenticated; they make the message attributable to a key holder.

## What is durable, rejected, and left behind

Durable:

- A signed message is recorded only after the verifier accepts the
  `(peer_id, public_key)` pairing, the signature, the timestamp skew, the
  type-specific verifier checks (including membership self-attestation;
  the bridge self-reference check is not in the verifier), and the
  proof-of-work (for the three PoW types). The recorded peer ID is the
  verified signer ID. The stores are node-local; the receiver does not
  create a remote peer identity from the TCP source.
- An anonymous event is recorded with its event and PoW; the handler does
  not pass the source IP into the log. The source IP is visible at the
  socket but is not part of the event payload or the recorded anonymous
  event.
- The responder inbox and subscription registry are keyed by the
  responder-chosen opaque ID. The node does not learn or store the
  responder's peer identity for that subscription.
- The sync snapshots expose the node's local stores to any caller who can
  reach the port. The data exposed is whatever the node holds locally; no
  remote peer is authenticated for the read.

Rejected:

- Bad signature encoding, malformed peer ID/public key, public key/peer
  ID mismatch, bad signature, clock skew, membership self-attestation,
  and insufficient proof-of-work return 400 (or the type-specific error
  mapping) before the message is recorded. The verifier runs before the
  store mutation in every signed path. The bridge self-reference case is
  not rejected by the receiver: it is rejected only by the signing
  constructor, so a validly signed declaration with
  `member == mesh_group` can pass the verifier and PoW and be recorded.
- Insufficient PoW is rejected by the `add`/`add_verified` functions
  before insertion. A declaration/report/attestation that fails any
  check is not partially recorded.
- The per-attester membership rate limit and per-responder-acknowledgment
  rate limit return 429 after verification, so an invalid signature does
  not consume a token. The onion and route-search node-wide limits return
  429 before the layer/peeling/search work; they are not per-requester.
- The unauthenticated read/prune/subscription endpoints are not rejected
  by authentication at all. A caller who can reach the port can search,
  prune, register/unregister a subscription ID, or drain an inbox it
  knows. The only bounds are the endpoint's own limits (for example, the
  search's `limit`/`offset` clamping), not caller identity.

Left behind / failure scenarios:

- A rejected signed message leaves no store mutation; the verifier runs
  before the `add`/`add_verified` insertion. A rate-limited request after
  verification leaves the existing store unchanged.
- An accepted anonymous event is recorded and dispatched; if the optional
  one-hop relay forwarding fails, the submission is still accepted and
  the event remains local (the relay failure is logged and does not
  reject the submission). The source IP is not written into the event.
- An accepted signed message is attributed to the payload's verified
  signer ID. If the same signed message is later replayed, this finding
  does not establish whether the message type's own fields/dedup prevent
  it; the receiver has no connection-level nonce or session binding.
  Replay protection, where it exists, is a property of the message type,
  not of the transport's connection authentication.
- The responder inbox is drain-on-read: `get_responder_inbox` drains the
  subscription. Anyone who knows the opaque ID can remove those events
  from the inbox. The node's blindness to the responder's identity means
  it cannot distinguish the legitimate responder from another caller who
  learned the ID.
- A malformed or oversized JSON body is handled by axum's JSON extractor
  / router; the application does not add an authentication or body-size
  policy in the shown router. The signed handlers return 400 for
  deserialization/verification failures; the exact axum status for a
  malformed body is the framework default, not a custom policy.

## Evidence labels

- Implemented: the router/run without transport auth; the per-message
  verification calls and their checks; the returned payload peer IDs;
  the anonymous/onion/route-search no-identity paths; the
  unauthenticated read/prune/subscription endpoints; and the
  identity-based vs node-wide rate limits are all visible in the cited
  source.
- Inferred: the receiver cannot distinguish the TCP source from the
  claimed signer, and anyone who can reach the port can submit a valid
  signed message from their own key or an unsigned payload from the
  unauthenticated endpoints. This follows from the absence of a
  connection identity and the handler signatures; no network test was
  run.
- Unknown: whether a given signed message is replayable; whether the
  deployment wraps the transport in TLS or an outer authenticating proxy
  outside this crate; and the exact source-IP handling in a particular
  deployment. The code itself does not authenticate the connection.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0356a | Plain axum router, no auth/TLS middleware; TCP listener | `oag-mesh/src/transport.rs:454-507` |
| B-0356b | Submission shapes: signed types carry payload + PoW; ack has no PoW; anonymous has no identity | `oag-mesh/src/transport.rs:124-170` |
| B-0356c | Bridge verify/add: key pairing, domain-separated signature, skew, PoW; the self-reference check is in `build_and_sign`, not the verifier | `oag-mesh/src/bridge.rs:176-198`, `200-226`, `273-289` |
| B-0356d | Claim verify/add: same checks; self-asserted cluster; PoW | `oag-mesh/src/corroboration.rs:196-220`, `312-325` |
| B-0356e | Membership verify/add_verified: self-attestation, key pairing, signature, skew, per-attester limit, PoW | `oag-mesh/src/membership.rs:200-233`, `286-305` |
| B-0356f | Responder ack verify: key pairing, signature, skew; no PoW | `oag-mesh/src/responder.rs:116-142` |
| B-0356g | Receive handlers call verify/add and the rate limits | `oag-mesh/src/transport.rs:514-530`, `765-781`, `803-838`, `860-889` |
| B-0356h | Anonymous, onion, and route-search paths have no requester identity; onion/route limits are node-wide | `oag-mesh/src/transport.rs:559-599`, `615-658`, `1023-1059` |
| B-0356i | Unauthenticated GET/prune/subscription/inbox/snapshot paths; opaque subscription ID | `oag-mesh/src/transport.rs:682-711`, `724-753`, `909-914`, `1131+`, `1206+` |
| B-0356j | Per-attester/per-identity limits after verification; node-wide onion/route limits before identity | `oag-mesh/src/transport.rs:616-627`, `812-826`, `869-882`, `1023-1046` |

All source locations are at `oag-mesh`
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Verification: source
inspection only. No target test, server, or service was run.

## Change since the previously explained commit

Finding 0355 was the next named investigation for the shared
`tensor_pads` row; that is closed at the source level. This finding
takes the journal's next candidate, the mesh transport peer
authentication. The individual signed-message mechanisms are covered by
the mesh findings (for example 0330-0349); this finding is the
cross-cutting boundary: what the transport authenticates (the message's
signer), what it does not (the connection, the source, the claim's
truth, or replay). No source head moved; the revision table is
unchanged.

## Next investigation

The next open question is replay/nonce behavior per message type: the
transport has no connection-level replay binding, so whether a captured
signed message can be reused depends on the message type's own fields and
deduplication. The next files to read are
`crates/oag-mesh/src/anonymous_event.rs` (the anonymous PoW/nonce
mechanism) and the message structs/dedup logic in `bridge.rs`,
`corroboration.rs`, `membership.rs`, and `responder.rs`. If that is
closed, the next candidate is the unauthenticated sync snapshot/read
surface in `transport.rs` (`1131+`, `1206+`) and what a deployment must
put in front of it.