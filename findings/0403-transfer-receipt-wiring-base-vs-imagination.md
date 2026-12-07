# 0403 — The transfer receipt wiring: a complete base path and an unwired imagination clone

**Claim.** The base project has a fully wired transfer receipt path. `oag peer fetch`
calls `oag_api::transfer::fetch_and_verify`, which signs a request, POSTs it, requires the
`x-oag-transfer-receipt` header, recomputes the content hash, verifies the receipt against
the expected CID and client nonce, checks the verified server peer ID, records a
`(peer:<server>, sent_to, peer:<client>)` assertion plus `service_receipt` evidence, and
returns the content. The server endpoint verifies the request, rate-limits it, fetches or
relays it, builds and signs a receipt with the mutual receipt hash, records its own
assertion and evidence, and returns the content with the receipt header. The imagination
crate has a local `PeerFetcher`/`HttpPeerFetcher` and a local `verify_receipt`, but
`PeerResolver` calls `fetch` and drops the receipt; its local verifier checks only the
client nonce, content hash, and signature under a caller-supplied public key. It does not
bind the receipt to the requested CID, does not check the mutual `receipt_hash`, does not
check the served timestamp/clock skew, and does not check that the receipt's
`server_peer_id` is derived from the supplied public key. The imagination crate does not
depend on `oag-api`, does not implement the base transfer route, and has no adapter to the
base `fetch_and_verify`. Its `HttpPeerFetcher` is written to the same wire route and header,
but the only wired full receipt verification in the inspected tree is the base CLI/relay
path. The typed `Target::Store` path is still not reachable through `Target::infer`: no
request path constructs it from JSON, and the base has no imagination `Target::Store`. The receipt gap
is therefore a wiring and trust-boundary gap, not a missing route that the imagination crate
could simply call.

## Why it matters

A developer needs to know which transfer path actually verifies, binds, and
records. The base path is the reference: it checks the content, the exchange
nonce, the server identity/key, and the mutual nonce hash, and it writes a
`sent_to` assertion and `service_receipt` evidence on both sides. The
imagination path can fetch bytes, but its resolver drops the receipt, its
local verifier is a subset of the base check, and it writes no graph fact.
A developer relying on the imagination peer resolver would get unverified
content with no transfer record; a developer using the base CLI gets the
full wired behavior. The typed `Target::Store` gap is a separate inference
limitation, not a transfer-integrity issue. The two repositories look related
because they share the route and receipt wire shapes, but the inspected
code shows a base implementation and a local imagination clone, not one
shared verifier.

## The two paths at a glance

| Step | Base `oag-api` / `oag-cli` | Imagination `target.rs` |
| --- | --- | --- |
| Build/sign request | `build_and_sign_request` with explicit `requested_at`, `relay_hops_remaining`, `relay_path` (`transfer.rs:174-197`) | `build_transfer_request` fixes `requested_at: now`, `relay_hops_remaining: 0`, `relay_path: []` (`target.rs:444-459`) |
| Route | `POST /oag/transfer/v1/fetch` (`lib.rs:121`) | same route string from the client (`target.rs:501`) |
| Receipt | full `verify_receipt`: CID, client nonce, peer/key pairing, signature, 300s skew, mutual `receipt_hash` (`transfer.rs:262-301`) | local verifier: client nonce, content hash, canonical unsigned, signature under supplied key (`target.rs:326-352`) |
| Relay | `relay_fetch` tries configured peers, skips the path, decrements hops, re-signs (`transfer.rs:512-551`) | none; the request is fixed at zero hops/empty path (`target.rs:444-459`) |
| Record | client and server each call `record_transfer` (`transfer.rs:311-395`, `:486-502`, `:600-616`) | none; the fetcher returns bytes or `(bytes, receipt)` with no graph write |
| Dependency | `oag-api` and `oag-cli` in the base workspace | imagination depends on `oag-core`, `oag-crypto`, `oag-storage`, serde/JSON/hex/blake3/tokio/reqwest; no `oag-api` |

## Base API: the wired request/receipt path

### Client: `oag peer fetch` -> `fetch_and_verify`

The CLI command `peer_fetch` parses the expected server peer ID, opens the graph, builds a
`reqwest::Client` with the API connect/request timeouts, and calls
`oag_api::transfer::fetch_and_verify(http, graph, identity, address,
&expected_server_peer_id, cid, max_hops, &[])`
(`crates/oag-cli/src/commands.rs:91-123`). The empty slice is the initial relay path; the
`max_hops` value is the initial remaining-hop count.

`fetch_and_verify` (`crates/oag-api/src/transfer.rs:425-510`) then does this, in order:

1. Generates a fresh 32-byte client nonce and builds/signs a request with
   `requested_at: now_unix()`, the caller's `relay_hops_remaining`, and the caller's
   `relay_path` (`:435-443`). The signature is over the canonical unsigned request under
   `OAG:TRANSFER_REQUEST:v1:` (`:174-197`).
2. POSTs the request as JSON to `{address}/oag/transfer/v1/fetch`
   (`:445-451`). A transport error or a non-success HTTP status is an `Internal` error
   carrying the status/body (`:452-458`).
3. Requires the `x-oag-transfer-receipt` header. A missing header or a non-UTF-8 header is
   an error (`:460-468`). It parses the header as a `TransferReceipt`
   (`:467-468`).
4. Reads the response body as bytes and recomputes `blake3_content_hash(content)`
   (`:469-475`). A mismatch with `receipt.unsigned.content_hash` is a
   `ReceiptMismatch` (`:475-478`).
5. Calls `verify_receipt(&receipt, cid, &client_nonce, now)` (`:481`) and compares the
   returned `PeerId` with `expected_server_peer_id` (`:481-484`). The comparison is the
   point at which the client binds the response to the peer it meant to contact.
6. Only after all of that calls `record_transfer(..., "client", ..., None)`
   (`:486-502`) and returns `VerifiedFetch` with the content, content hash, receipt hash,
   and verified server peer ID (`:504-509`).

The CLI prints `verified: true`, the content hash, receipt hash, server peer ID, and byte
count (`commands.rs:129-133`). The print is not the verification; the verification is the
`fetch_and_verify` call before the print. The CLI writes the bytes to `--out` only after
`fetch_and_verify` succeeds (`commands.rs:125-127`).

The important ordering is: content hash and full receipt verification happen before any
client graph write. A missing receipt, malformed receipt, content mismatch, bad receipt
signature, CID/nonce mismatch, clock-skew failure, mutual-hash failure, or unexpected
server peer ID returns `Err` before `record_transfer`. The client writes nothing on those
paths.

### Server: `POST /oag/transfer/v1/fetch`

The route is registered as
`.route("/oag/transfer/v1/fetch", post(transfer::fetch_with_receipt))`
(`crates/oag-api/src/lib.rs:121`). The handler is `fetch_with_receipt`, which delegates to
`fetch_with_receipt_inner` (`transfer.rs:553-560`). The inner function
(`transfer.rs:560-629`) does this:

1. `verify_request(&req, now)` (`:562`). That function (`:202-223`) parses the client peer
   ID and 32-byte public key, derives the peer ID from the key and requires it to equal the
   supplied `client_peer_id`, verifies the 64-byte signature under
   `OAG:TRANSFER_REQUEST:v1:` over the canonical unsigned request, rejects a timestamp more
   than 300 seconds from now (`MAX_CLOCK_SKEW_SECONDS`, `:35`), and decodes the 32-byte
   client nonce. A bad peer ID, key, signature, nonce, or timestamp is an error before any
   content is fetched or recorded.
2. Checks the per-client-peer-ID rate limiter
   (`:564-566`). A denied request is `RateLimited` before fetch/record.
3. Requires a pinning provider. With no provider, it returns `ProviderDisabled`
   (`:568-569`, `:119-120`).
4. Fetches the CID from the pinning provider (`:570-572`). On a local miss, if the request
   has `relay_hops_remaining > 0` and the server has configured relay peers, it calls
   `relay_fetch` (`:573-586`, `:512-551`). If relaying is not possible or every relay
   attempt fails, it returns the local IPFS error or `RelayFailed` (`:581-585`).
5. Computes the content hash from the fetched bytes, generates a fresh 32-byte server
   nonce, and builds/signs the receipt with `build_and_sign_receipt`
   (`:589-598`). The receipt's `receipt_hash` is
   `oag_crypto::mutual_receipt_hash(client_nonce, server_nonce, content_hash)`
   (`:236`, `spec/31-service-receipts.md:32-35`).
6. Calls `record_transfer` with `peer_role: "server"`, `ExtractionMethod::Direct`, and
   `relayed_via` set to the verified server peer ID when this hop itself relayed
   (`:600-616`). The record happens before the response is built/sent (`:618-628`).
7. Serializes the receipt, sets `content-type: application/octet-stream` and
   `x-oag-transfer-receipt: <receipt JSON>`, and returns the raw content bytes plus the
   header (`:618-628`).

The server therefore records its own side before the client has had a chance to verify.
If the client later fails verification, the server's `Direct` assertion and
`service_receipt` evidence remain in the server's graph. The server cannot know the client
will reject the receipt. If the server's `record_transfer` itself fails, the handler returns
an error before the response, so the client gets an error rather than a receipt.

`record_transfer` (`transfer.rs:311-395`) declares an `ActorType::Peer` actor with a
signing-key proof, asserts
`(peer:<server_peer_id>, sent_to, peer:<client_peer_id>)`, and adds
`EvidenceType::ServiceReceipt` evidence with `content_hash`, `observed_at`, `pinned_cid`,
and metadata containing `protocol: "oag-transfer-v1"`, `byte_size`, `peer_role`,
`counterparty_peer_id`, both nonces, the `receipt_hash`, and, only on a relaying server
hop, `relayed_via` (`:327-391`). The server and client each call this with their own
identity and write into their own separate graph/database; the spec's gossip path is what
could later let a third party see corroborating records (`spec/31-service-receipts.md:76-121`).

### The base `verify_receipt`: the full check

`verify_receipt(receipt, expected_cid, expected_client_nonce, now)`
(`transfer.rs:262-301`) checks, in order:

- the receipt's CID equals the requested CID (`:268-270`);
- the receipt's client nonce equals the caller's 32-byte nonce (`:271-273`);
- the receipt's `server_peer_id` parses and is derived from the receipt's
  `server_public_key` (`:275-280`);
- the receipt's signature is valid under
  `OAG:TRANSFER_RECEIPT:v1:` over the canonical unsigned receipt (`:282-287`);
- the receipt's `served_at` is within 300 seconds of `now` (`:289-291`);
- the receipt's `server_nonce` decodes to 32 bytes and the recomputed
  `mutual_receipt_hash(expected_client_nonce, server_nonce, receipt.content_hash)` equals
  the receipt's `receipt_hash` (`:293-298`).

It returns the verified server `PeerId` (`:300`). That return is what the client compares
with the expected peer ID (`transfer.rs:481-484`). The base client therefore checks four
different bindings: the content, the exchange nonce, the server identity/key, and the
mutual nonce hash. The local imagination verifier checks only the first two and a
signature under a key the caller supplies.

### Relay: a chain of independent pairwise exchanges

`relay_fetch` (`transfer.rs:512-551`) is the server-side relay. If
`relay_hops_remaining == 0` or no relays are configured, it returns `None`. Otherwise it
appends the current peer's ID to the path and tries each configured relay peer not already
in the path. For each candidate it calls `fetch_and_verify` with
`relay_hops_remaining - 1`, the updated path, and the relaying peer's own identity. That
call builds a fresh signed request as the relaying peer, so each hop is a separate
pairwise exchange with a fresh client nonce and receipt, not one multi-party signature.
The first successful relay wins; a failed candidate is logged and the next is tried
(`:527-549`). The server then records its own server-side assertion with
`relayed_via: Some(verified.server_peer_id)` (`:579-580`, `:600-616`).

The original client's view is narrower: its `fetch_and_verify` verifies and records the
immediate server it talked to, not every upstream hop. The client-side `record_transfer`
call passes `None` for `relayed_via` (`:486-502`). The relay chain is on the relaying
server's server-side record. Reconstructing the chain therefore needs the relay peer's
records or a sync that includes them; the base spec says the `relayed_via` field is for an
audit pass to follow records sharing a content hash (`transfer.rs:368-377`);
the spec's Phase 2 section describes the relay's two independent records and the client
never contacting the origin (`spec/31-service-receipts.md:153-193`). The base client's `VerifiedFetch.server_peer_id`
is the immediate verified server, not necessarily the original origin. The spec records a
live two-process end-to-end run (`spec/31-service-receipts.md:123-131`); this invocation
did not run it, so that is a Documented intent/recorded result, not an `Observed` label
here.

## Imagination: the local receipt half

### `PeerFetcher`, `HttpPeerFetcher`, and the dropped receipt

`PeerFetcher` (`target.rs:356-376`) has `fetch(peer, cid) -> Option<Vec<u8>>` and a default
`fetch_with_receipt(peer, cid) -> Option<(Vec<u8>, Option<Receipt>)>` that calls `fetch`
and returns `None` for the receipt. The default means a custom fetcher supports receipts
only by overriding the method.

`HttpPeerFetcher` (`target.rs:461-514`) implements the trait. `build_transfer_request`
(`target.rs:444-459`) builds the same unsigned fields as the base, but fixes
`relay_hops_remaining: 0` and `relay_path: vec![]`, signs with
`OAG:TRANSFER_REQUEST:v1:`, and sets `requested_at: now_unix()`. There is no relay path
parameter and no code path that increments the hop count. `HttpPeerFetcher::fetch_with_receipt`
POSTs the request to `{peer}/oag/transfer/v1/fetch`, returns `None` on a transport error or
non-success status, reads the `x-oag-transfer-receipt` header if present, parses it as a
`Receipt` if possible, and returns `(bytes, Option<Receipt>)` (`:493-513`). A missing or
malformed receipt header is not an error at this layer: it returns the bytes with
`receipt = None`. `HttpPeerFetcher::fetch` calls `fetch_with_receipt` and discards the
second element (`:481-491`).

`PeerResolver` (`target.rs:378-415`) handles only `Target::Peer`. It takes the CID from
`payload.as_str()?`, calls `self.fetcher.fetch(peer, cid)`, and returns
`{"peer", "cid", "length", "body"}` with a lossy UTF-8 body. It never calls
`fetch_with_receipt`, so even when the fetcher has a receipt, the resolver drops it. It also
has no expected server peer ID and no expected public key; the target is an address string.
Therefore the normal peer answer is unverified, and a successful HTTP response with a
missing or invalid receipt is still answered. The only case that routes onward is a
transport error or non-success HTTP status, which makes `fetch` return `None` and the
resolver return `None` (`target.rs:405-412`).

The crate's only occurrence of the base route is this client POST. The inspected imagination
tree has no server handler for `/oag/transfer/v1/fetch` and no use of the base
`fetch_and_verify`/`verify_receipt`; the grep for the route and for `oag-api` in the
imagination dependencies is empty. The base tree has no `Target::Store`, no imagination
dependency, and no call into the imagination resolver. This is a wire-level, one-way
client compatibility in the code's intent, not an integrated adapter.

### The local `verify_receipt`: what it does and does not check

The imagination receipt structs (`target.rs:288-306`) mirror the base fields: CID, server
peer ID, server public key, client nonce, server nonce, content hash, `receipt_hash`, and
`served_at`, plus `server_signature`. So the data for the stronger checks is present. The
local verifier (`target.rs:326-352`) does:

- require `receipt.unsigned.client_nonce` to equal the caller's 32-byte nonce (`:334-336`);
- require `receipt.unsigned.content_hash` to equal `blake3_content_hash(content)`
  (`:337-339`);
- canonicalize the unsigned receipt and require the signature to be 64 bytes
  (`:340-344`);
- verify the signature with `oag_crypto::verify_with_domain` under
  `OAG:TRANSFER_RECEIPT:v1:` using the caller-supplied `server_public_key`
  (`:345-351`).

It does not:

- take or check an expected CID. There is no `expected_cid` parameter, so the receipt's CID
  is not bound to the CID the resolver asked for; a receipt for a different CID with the
  same content bytes could pass the content-hash check.
- recompute or compare `receipt_hash` against
  `mutual_receipt_hash(client_nonce, server_nonce, content_hash)`. The field is parsed but
  ignored. This is the mutual-binding check that the base `verify_receipt` performs.
- check `served_at` or any clock skew. The field is parsed but ignored.
- compare `receipt.unsigned.server_peer_id` with `PeerId::from_public_key(
  server_public_key)`. It takes the public key as an argument and verifies the signature
  with it; it does not establish that the key belongs to the peer ID in the receipt, nor
  that the peer ID matches any intended peer. The resolver does not pass a key or expected
  peer ID at all.

The practical difference is the base client's four bindings (content, exchange nonce,
server identity/key, mutual nonce hash) versus the local verifier's two bindings plus a
signature under a caller-supplied key. The local verifier is a real signature check, but it
is a subset, not an equivalent of the base check. The `PeerFetcher` comment says the base
transfer protocol "adapts to this trait" and that `HttpPeerFetcher` "leaves receipt
verification to the caller" (`target.rs:356-358`, `:461-463`); that is a documented
interface seam, not a wired base adapter. The imagination crate deliberately reuses only
`oag-core`, `oag-crypto`, and `oag-storage`; it does not depend on `oag-api`
(`oag-imagination/Cargo.toml:7-17`, workspace `Cargo.toml:13-23`), so it cannot call the
base `fetch_and_verify` without adding a dependency and an adapter.

### The typed `Target::Store` path

The 0402 gap is confirmed, not widened. `Target::infer` (`target.rs:37-54`) has no
`Target::Store` arm; the engine calls `Target::infer(&request.target)` on a
`serde_json::Value` (`engine.rs:530`). The `Target` enum derives `Serialize`/`Deserialize`,
so a caller could deserialize a typed target directly, but no engine or request path does.
The only `Target::Store` occurrences in the inspected crate are resolver arms at
`:91` (the `LocalResolver` arm) and `:536` (the `StoreResolver` arm), plus direct
test/example constructions at `:568`, `:583`, `:589`, and `:630`.
A scoped search for `Target::Store` in the base tree is empty, and the base transfer path
uses `TransferRequest`, not `Target`. The answer to 0402's question is therefore: no
engine path constructs `Target::Store` from JSON; direct construction exists in unit tests
and example code, but it is not the request path. `StoreResolver` remains in-memory and
unreachable through `Target::infer`; a restart loses its writes. Whether a future caller is
intended to deserialize a typed target and bypass `infer` is Unknown, but no current source
does it.

## What is wired, what is not, and what is durable

Wired in the base:

- `oag-cli peer_fetch` -> `fetch_and_verify` -> `verify_receipt` -> `record_transfer` is a
  real call chain in the inspected source, with the CLI printing the verified result.
- The server route -> `fetch_with_receipt_inner` -> `verify_request` / rate limit / fetch or
  relay / build receipt / `record_transfer` / response is a real call chain.
- The client verifies the receipt before writing; the server records before responding.
- A relay is a chain of independent `fetch_and_verify` calls, each with its own nonce,
  signature, and receipt, with `relayed_via` on the relaying server's record.

Not wired in imagination:

- `PeerResolver` calls `fetch`, not `fetch_with_receipt`; the receipt is dropped.
- The local `verify_receipt` is not called by the resolver; even if it were, it lacks the
  CID binding, mutual `receipt_hash`, clock skew, and peer-ID/key-pairing checks.
- `HttpPeerFetcher` has no relay; its request is fixed at zero hops and an empty path.
- There is no imagination-side transfer record: the fetcher and resolver return bytes/JSON
  and write nothing to a graph. The base path writes on both sides; the imagination path
  writes on neither.
- The typed `Target::Store` path is not reachable through `Target::infer`; direct
  construction is a test/example convenience.

Durable in the base: the client-side `sent_to` assertion and `service_receipt` evidence
after a verified fetch; the server-side `sent_to` assertion and evidence before the
response; the relay chain's `relayed_via` on the relaying server's server-side record.
Rejected on the base client: missing/malformed receipt, content mismatch, bad signature,
CID/nonce mismatch, clock skew, receipt-hash mismatch, or expected-peer mismatch, all
before any client graph write. Rejected on the base server: bad request signature/peer ID/
key/nonce/timestamp, rate limit, disabled provider, local error with no relay, or relay
failure, before fetch/record. The server-side record can outlive a client that later fails
verification; the client-side record cannot be created without a verified response.

Durable in the inspected imagination code: none of the network or graph state. The resolvers
do not cache or persist; `StoreResolver` is in-memory only. A failed peer fetch routes
onward (`None`); a successful unverified fetch answers with the bytes and leaves no record.
A missing receipt is not an error in the normal resolver path.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0403a | Base transfer route, client/server handlers, request/receipt construction, full `verify_receipt`, relay, and `record_transfer` | `oag-api/src/lib.rs:121`, `oag-api/src/transfer.rs:174-197, 202-301, 311-395, 397-415, 425-551, 553-629` |
| B-0403b | The CLI's `peer_fetch` call to the wired client and its print/write ordering | `oag-cli/src/commands.rs:91-139` |
| B-0403c | The spec's protocol, graph record, relay/Phase 2, and live-run description | `spec/31-service-receipts.md:25-139, 142-193` |
| B-0403d | Imagination receipt structs, local verifier, `PeerFetcher`/`PeerResolver`, `HttpPeerFetcher`, `StoreResolver`, and the direct `Target::Store` constructions | `oag-imagination/target.rs:288-352, 356-415, 444-548` |
| B-0403e | The imagination dependency boundary and the base absence of `Target::Store`/imagination dependency | `oag-imagination/Cargo.toml:7-17`, `oag-imagination/Cargo.toml` workspace deps, base `Cargo.toml`, scoped `git grep` |

Verification: source inspection only via `git show origin/<branch>:<path>` and scoped
`git grep`. No resolver, network call, transfer, test, server, or client was run. The
spec's two-process live run is not this invocation's execution. The imagination head is
unchanged from 0402.

## Labels

- **Implemented:** the base request/receipt construction, full `verify_receipt`, relay,
  `record_transfer`, and the CLI/server handlers; the imagination receipt structs, local
  `verify_receipt`, `PeerFetcher`/`PeerResolver`/`HttpPeerFetcher`, `StoreResolver`, and
  the direct `Target::Store` test/example constructions; the absence of an imagination
  `oag-api` dependency and of a base `Target::Store`/imagination import.
- **Documented intent / recorded experiment result:** the spec's protocol, graph-record,
  relay, and live two-process description; the `PeerFetcher` comment that the base protocol
  "adapts to this trait"; the `HttpPeerFetcher` comment that it leaves receipt
  verification to the caller; the example's "store (reads and writes)" comment; the
  base spec's client-writes-only-after-checks statement.
- **Inferred:** that the imagination omissions are trust boundaries or seams rather than
  an integrated path; that the base's server-side record-before-response is intentional
  because the server cannot know the client will accept; that the base and imagination
  wire shapes are compatible enough for a direct non-relay exchange (same route, fields,
  domains, and receipt header), but this was not executed; and that the local verifier's
  omissions make it a weaker subset of the base check.
- **Unknown:** whether a future adapter is intended to make the imagination fetcher call
  the base `fetch_and_verify` or a full equivalent; whether the imagination omissions are
  deliberate trust boundaries; whether a future imagination server should implement the
  base route; whether the typed `Target` deserialization path is intended for any request
  other than `Target::infer`; whether the base relay records are synced in a way that makes
  the relaying server's `relayed_via` visible to the original client; and whether the base
  `fetch_and_verify` `relay_hops_remaining`/relay-path semantics are complete outside the
  tested relay cases. The finding does not propose a source change.

## Change since the previously explained commit

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and the other four heads are
unchanged from 0402. 0403 closes the 0402 next investigation: the typed `Store` answer is
no engine path, and the receipt wiring answer is that the base path is complete and wired
while the imagination path is a local, unwired, weaker clone. It does not supersede 0320-
0326, 0324, or 0402.

## Next investigation

Named next file/symbol: `Engine::dreams` and `DreamLog` in
`crates/oag-imagination/src/engine.rs`, the interaction between a dream/contribution and
the transfer receipt/record path. That is the next gap named by 0402 after the receipt
wiring is closed. If that is closed, the next candidate is a source-side test or a new
corpus/far-end sweep for the multi-probe recall frontier, not another transport carrier.