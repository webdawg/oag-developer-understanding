# 0297 — Sync wire claims are self-certifying, not envelope-signed

Claim `B-0297`: at core `fb54e431332a030a566099c76fb2558084765422`,
the sync wire DTOs carry protocol/version, hello heads, event batches, and peer
records. Only each `SignedEvent` has its own signature. Hello and peer records
are trusted through the self-certifying `peer_id`/public-key relation; heads,
addresses, and timestamps remain claims from the remote peer.

## Order of behavior

1. `SYNC_PROTOCOL` is `oag-sync` and `SYNC_VERSION` is `1`. `HelloResponse`
   carries those, the responder peer ID, its public key, and a heads map from
   hex origin ID to highest contiguous sequence.
2. `HeadsResponse` is the cheap subset containing only the heads map.
3. `EventsResponse` contains `Vec<SignedEvent>`; each event's signature is
   checked on ingest rather than by a signature over the response envelope.
4. `PeerRecord` contains peer ID, public key, addresses, and `last_seen`.
   `discover_peers` parses both identities, derives the peer ID from the key,
   and drops the record if they disagree or name this peer.
5. Discovery acts on at most 200 records per response, at most five addresses
   each, and stops if the local peer table already has 10,000 rows.
6. Hello heads are persisted as replication-known head claims. They do not
   cause local event ingestion; later event pulls verify the actual events.

## What is durable, rejected, and left behind

Durable from accepted wire data: peer rows, addresses, and known-head claims
from hello; applied events from event responses. Address strings are stored as
supplied; this discovery function does not validate their scheme before
`add_address`.

Rejected: a peer ID/key mismatch, this peer's own ID, malformed hex/IDs, and
records beyond the per-response or global caps. A bad address insert is
ignored without rejecting the peer. Envelope-level replay of a hello or peer
response is not prevented by these DTOs; the trust is in the later event
signatures and key derivation.

No peer response was received.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0297a | Implemented wire DTOs and constants | `crates/oag-sync/src/wire.rs:1-50` |
| B-0297b | Implemented hello identity/head handling | `crates/oag-sync/src/service.rs:349-394` |
| B-0297c | Implemented discovery caps and key check | `crates/oag-sync/src/service.rs:553-618` |
| B-0297d | Implemented event ingestion by signed event | `crates/oag-sync/src/server.rs:116-169`; `crates/oag-sync/src/service.rs:427-453` |
| B-0297e | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-sync/src/wire.rs` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No wire
message was exchanged.

## Change since the previously explained commit

The wire DTOs are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. Finding 0296 records the router
bounds; this finding records which fields are authenticated and which are
claims.

## Next investigation

Trace `oag_events::ingest_remote_event` at the current head: origin key
mismatch, sequence/fork checks, signature verification domain, and projection
outcomes.
