# 0248 — A transfer cache miss distinguishes no relay from failed relay

Claim `B-0248`: at core `fb54e431332a030a566099c76fb2558084765422`,
`fetch_with_receipt_inner` verifies the signed caller and applies a per-caller
budget before touching IPFS. If the local provider fetch fails with anything
other than `Disabled`, the server may relay to its own configured peers. A miss
with no permitted relay returns the original IPFS error as `404`; a miss with
relays available but all failing returns `502`. Only after content is available
does it sign a receipt, record a local `sent_to` assertion, and return the bytes.

## Order of behavior

1. `fetch_with_receipt` delegates to the inner function and converts any
   `TransferError` into a JSON error response.
2. The inner function reads the clock, calls `verify_request`, and uses the
   verified client `PeerId` as the key for the transfer rate limiter. Bad peer
   IDs, mismatched key/ID pairs, malformed or invalid signatures, clock skew,
   and malformed nonces map to `401`; a full budget maps to `429`.
3. It requires `state.pinning_provider`; absence or `IpfsError::Disabled` maps
   to `503`. Any other local fetch error enters the relay branch.
4. `relay_fetch` returns immediately when there are no configured relays or
   `relay_hops_remaining == 0`. Otherwise it appends this server's peer ID to
   the path, skips any configured relay already in that path, and calls
   `fetch_and_verify` against each remaining relay in order with one fewer
   hop. Each attempt re-signs a fresh request as this server, verifies the
   upstream receipt, and records this server's own client-side transfer. The
   first success wins; individual failures are logged and do not abort the
   loop.
5. Back in the server handler, a successful relay supplies the content and the
   upstream server ID. No relays or no hops leaves the original IPFS error,
   which maps to `404`. Relays existed and were permitted but all failed maps
   to `RelayFailed` / `502`.
6. On success the handler computes a BLAKE3 content hash, creates a random
   32-byte server nonce, and signs a receipt using the `now` captured at the
   start of the request. It records the server-side transfer with
   `peer_role = "server"`, `ExtractionMethod::Direct`, and `relayed_via` only
   when the bytes came from an upstream peer.
7. The response puts `application/octet-stream` and
   `x-oag-transfer-receipt` on the full content vector. No transfer-specific
   byte cap is applied here.

## What is durable, rejected, and left behind

Durable before the response is built: the server's local graph gets its own
`sent_to` assertion and `service_receipt` evidence row (finding 0231). A relay
also leaves a separate client-side record on this same server for the upstream
hop. Those records are local; sync may later expose both sides.

Rejected before content is fetched: unauthenticated or stale signed requests,
nonce/signature/peer-ID failures, over-budget callers, and disabled pinning.
Rejected after content exists: a graph write error becomes `500` and no
successful response is constructed. The source does not show whether an
assertion that succeeded before a later evidence failure is rolled back, so
that partial-write state is `Unknown`.

A failed local fetch leaves no receipt and no server-side transfer record for
the caller's request; a failed relay attempt may still have written its own
client-side record if verification against that upstream succeeded before a
later failure. This path is separate from `/ipfs-site/{cid}`: the source comment
says bitswap's wire protocol is not forked to inject transfer nonces.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0248a | Implemented handler and error mapping | `crates/oag-api/src/transfer.rs:101-158`, `553-629` |
| B-0248b | Implemented verification and rate-limit order | `crates/oag-api/src/transfer.rs:199-223`, `560-566` |
| B-0248c | Implemented relay policy and sequential attempts | `crates/oag-api/src/transfer.rs:512-551` |
| B-0248d | Implemented client-side relay verification | `crates/oag-api/src/transfer.rs:417-510` |
| B-0248e | Implemented receipt and graph write before response | `crates/oag-api/src/transfer.rs:303-395`, `589-628` |
| B-0248f | Documented non-integration with the browser IPFS path | `crates/oag-api/src/transfer.rs:10-14` |
| B-0248g | Unchanged functional path since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/transfer.rs` (only the test at lines 631-673 was added) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No transfer
request, relay, IPFS fetch, or graph write was executed.

## Change since the previously explained commit

The functional transfer handler, `relay_fetch`, and response construction are
unchanged between `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. The only change is a regression
test proving a relay skips a peer already in its path. Findings 0066-0069 and
0231 therefore still hold at the current head; this finding states their
combined branch behavior and status mapping explicitly.

## Next investigation

Trace `oag_cli::commands::peer_fetch` at the current head: CLI argument flow,
default hop count, output file behavior, and what `fetch_and_verify` leaves in
the caller's graph.
