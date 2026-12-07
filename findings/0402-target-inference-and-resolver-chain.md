# 0402 — Imagination's target inference and resolver chain: an unreachable Store and an unwired receipt

**Claim.** `crates/oag-imagination/src/target.rs` turns a request's JSON target
into a `Target` with `Target::infer`, then a `CompositeResolver` tries a fixed
list of resolvers in order. The inference is prefix-based and lossy: a string
starting with `http://`/`https://` is a `Url`, `Qm`/`bafy`/`bafk` is a `Cid`,
`oagp_` is a `Peer`, everything else is a `Query`, and any non-string JSON is
`Other`. It never produces `Target::Store`, even though the enum and
`StoreResolver` support it. The example composes `LocalResolver`, `StoreResolver`,
`UrlResolver`, `CidResolver`, and `PeerResolver`, but the store arm is not
reachable through the engine's `Target::infer` path. The resolvers are
in-memory or network lookups; `UrlResolver` answers HTTP errors as a status JSON
object, `CidResolver` trusts the gateway's bytes without checking the CID, and
`PeerResolver` calls `PeerFetcher::fetch`, which drops the transfer receipt
even though `HttpPeerFetcher` can return it and `verify_receipt` can check it.
The receipt and CID verification paths exist but are not wired into the normal
resolver chain.

## Why it matters

A developer configuring the imagination node needs to know which targets the
resolvers can actually answer from a JSON request, and which parts of the
transfer protocol are available but not used. The store is the clearest gap:
the example says it is there, but the engine's inference cannot produce the
variant the store resolver requires. The CID and peer paths also have integrity
limits: the CID resolver does not verify the CID, and the peer resolver does
not verify the receipt, so a lying gateway or peer can return any bytes. The
`verify_receipt` function is real and tested, but the normal resolver path does
not call it.

## The inference

`Target::infer` (`target.rs:37-54`) is a prefix match on a JSON string, with a
fallback for non-strings:

| input | result |
|---|---|
| string starting `http://` or `https://` | `Target::Url(String)` |
| string starting `Qm`, `bafy`, or `bafk` | `Target::Cid(String)` |
| string starting `oagp_` | `Target::Peer(String)` |
| any other string | `Target::Query(String)` |
| any non-string JSON (object, array, number, bool, null) | `Target::Other(Value)` |

The order is URL, then CID, then peer, then query. The match is a prefix, not a
validator: `"Qmnot-a-cid"` is a `Cid`, `"oagp_"` alone is a `Peer`, and a
leading-space URL is a `Query`. A JSON object such as `{"Store": "key"}` becomes
`Other`, not `Target::Store`. There is no `Target::Store` arm in `infer`.

The `Target` enum has a `Store(String)` variant (`target.rs:22-35`), and the
enum derives `Serialize`/`Deserialize`, so a caller could deserialize a typed
`Target` directly. But the engine does not do that: `Engine::handle` calls
`Target::infer(&request.target)` (`engine.rs:530`), and `Request.target` is a
`serde_json::Value`. No code in the crate constructs `Target::Store` from the
request JSON; a scoped search finds only the resolver arms and tests that
construct `Target::Store` directly. The `StoreResolver` and the `Target::Store`
arm of `LocalResolver` are therefore not reachable through the normal
`socket::serve` -> `Engine::handle` -> `Target::infer` path.

The example `examples/node.rs:38-46` composes `LocalResolver`, `StoreResolver`,
`UrlResolver`, `CidResolver`, and `PeerResolver`, and its comment says the
composite includes "a store (reads and writes)." The composition is real, but
the store arm is not reachable from the JSON target the engine infers. A store
can be approximated as a `Query` string with a key, which `LocalResolver` can
answer, but that is not the `Target::Store` write path.

## The resolver trait and the concrete resolvers

`Resolver` (`target.rs:57-64`) is async, `Send + Sync`, and returns
`Option<Value>`: `Some` is an answer, `None` means "I do not answer; route
onward." There is no error channel. `CompositeResolver` (`:99-136`) tries its
resolvers in insertion order and returns the first `Some`; it does not run them
in parallel, does not time out individually, and passes the same target and
payload to each. The example's order is Local, Store, Url, Cid, Peer
(`examples/node.rs:39-46`).

`LocalResolver` (`:66-97`) is a `HashMap<String, Value>` behind
`&self`; it answers `Target::Store(k)` and `Target::Query(k)` by exact key and
ignores the payload. It returns `None` for URL/CID/peer/other. Its `Store` arm
is unreachable through `infer`; its `Query` arm is reachable for a plain string
key. The example does not insert entries; it is an empty local map in the
example.

`UrlResolver` (`:138-180`) handles only `Target::Url`. It sends a GET with a
default `reqwest::Client`. A transport error or a body-read error returns
`None` (route onward). A successful HTTP status returns
`{"status": code, "body": text}`; a non-success status also returns
`Some({"status": code, "body": null})`, so an HTTP 404/500 is an **answer**, not
a `None` that lets the request route elsewhere. The body is read with
`response.text()`, so a non-UTF-8 body returns `None`. The resolver ignores the
payload, sets no explicit timeout, and does not inspect headers or content
type. It is the resolver most directly exposed to the 0401 timeout gap: a
hung URL is not bounded by `UrlResolver`, and the engine handle/resolver path
in `serve_on_with_limits` has no per-request deadline.

`FnResolver` (`:182-203`) adapts a synchronous,
`Fn(&Target, &Value) -> Option<Value> + Send + Sync` closure to the trait. It
is a test/simple seam; the closure is `Fn`, not `FnMut`, so it cannot mutate
captured state.

`CidFetcher` (`:205-213`) is a seam returning `Option<Vec<u8>>` for a CID.
`CidResolver` (`:215-250`) handles only `Target::Cid`, calls the fetcher, and
returns `{"cid", "length", "body"}` with `String::from_utf8_lossy(&bytes)`.
It does not check that the bytes hash to the CID, does not use the payload, and
returns `None` if the fetcher returns `None` (route onward). A fetcher that
returns an error page or an arbitrary 200 body is treated as content.

`HttpGatewayFetcher` (`:252-286`) builds
`<gateway>/ipfs/<cid>`, GETs it, returns `None` on a non-success status or a
transport error, and otherwise returns the bytes. It does not verify the CID,
does not pin, and does not set a timeout. The example uses
`https://ipfs.io` (`examples/node.rs:43`), a public gateway with no
deployment-specific pinning or authentication.

`PeerFetcher` (`:356-376`) has `fetch(peer, cid) -> Option<Vec<u8>>` and a
default `fetch_with_receipt(peer, cid) -> Option<(Vec<u8>, Option<Receipt>)>`
that calls `fetch` and returns `None` for the receipt. The default means a
custom fetcher can support receipts only by overriding the method.

`PeerResolver` (`:378-415`) handles only `Target::Peer`; it takes the CID from
`payload.as_str()?`, calls `fetcher.fetch(peer, cid)`, and returns
`{"peer", "cid", "length", "body"}` with a lossy UTF-8 body. It does not call
`fetch_with_receipt`, so it drops the receipt even when the fetcher can
provide one. It does not verify the CID or the receipt.

`HttpPeerFetcher` (`:461-514`) implements `PeerFetcher`. It generates a random
32-byte nonce, builds a signed transfer request with
`build_transfer_request` (`:444-459`): the CID, the node's peer ID and public
key, the nonce, the current Unix time, `relay_hops_remaining: 0`, and an empty
`relay_path`. It signs the canonical unsigned request with the
`OAG:TRANSFER_REQUEST:v1:` domain and POSTs it to
`<peer>/oag/transfer/v1/fetch`. A non-success status or transport error returns
`None`; otherwise it parses the `x-oag-transfer-receipt` header as a `Receipt`
if present and returns `(bytes, Option<Receipt>)`. It does not set a timeout,
does not implement relay forwarding (the fields are fixed at zero/empty), and
does not verify the receipt. `PeerResolver` calls `fetch`, which calls
`fetch_with_receipt` and discards the receipt.

`verify_receipt` (`:326-352`) is the real check: it requires the receipt's
client nonce to equal the caller's 32-byte nonce, the receipt's content hash to
equal `oag_crypto::blake3_content_hash(content)`, the canonical unsigned JSON
to serialize, the signature to be 64 bytes, and
`oag_crypto::verify_with_domain` with the `OAG:TRANSFER_RECEIPT:v1:` domain to
succeed. The 0324 finding documents this function and its tests. The resolver
chain does not call it. A peer can return any bytes and a missing or invalid
receipt, and `PeerResolver` will still answer with the bytes.

`StoreResolver` (`:516-548`) handles only `Target::Store`, locks an
`Arc<Mutex<HashMap<String, Value>>>`, treats a `null` payload as a read and any
other payload as a write, returns the stored value on read, returns
`{"stored": key}` on write, and returns `None` for a missing read key. It is
in-memory, shared per resolver, and not persistent. It is unreachable through
`Target::infer` for the same reason as the `LocalResolver` store arm.

## What is wired and what is not

Wired:

- `Target::infer` is wired in `Engine::handle`; the composite is wired in
  `examples/node.rs`; the engine calls the composite before routing.
- `LocalResolver` answers `Query` strings by exact key; `UrlResolver` answers
  URL targets; `CidResolver` answers CID targets through a `CidFetcher`;
  `PeerResolver` answers peer targets through a `PeerFetcher`.
- `CompositeResolver` is the first-`Some` dispatcher; `None` lets the engine
  route the request onward.
- `verify_receipt` and the receipt parser in `HttpPeerFetcher` are implemented
  and tested; the receipt is available from the peer fetcher.

Not wired:

- `Target::Store` is not produced by `Target::infer`, so `StoreResolver` and
  the `LocalResolver` store arm are not reachable from a JSON request through
  the engine. The example's "store (reads and writes)" comment is not
  demonstrated by the inference path.
- `PeerResolver` does not use `fetch_with_receipt`, so the receipt is dropped
  and `verify_receipt` is not called. The normal peer answer is unverified.
- `CidResolver`/`HttpGatewayFetcher` do not verify the CID. The gateway's bytes
  are trusted; a 200 error page or an arbitrary body is returned as content.
- `UrlResolver` has no explicit timeout and returns HTTP error statuses as
  answers, so an HTTP error is not a routing signal and a hung URL is bounded
  only by whatever the engine path (which has no per-request deadline) or the
  OS/client does.
- The `Target` enum is deserializable, but the engine does not deserialize the
  request target into it; it uses the lossy prefix inference. A typed
  `Target::Store` or a typed CID/peer would require a caller that bypasses
  `Target::infer`; no engine path does.

## What is durable, rejected, and left behind

Durable in this module: none of the network state. `LocalResolver` and
`StoreResolver` are in-memory maps; the URL/CID/peer resolvers perform
requests and return answers, but they do not cache or persist responses. The
`StoreResolver` map is per-node and per-process; a restart loses writes. The
`CompositeResolver` order is fixed at construction and has no removal.

Rejected or failed:

- A resolver returning `None` lets the engine route the request onward; it is
  not an error. A resolver returning `Some` is an answer, including
  `UrlResolver`'s HTTP error JSON and a lossy CID/peer body.
- A malformed target prefix is accepted as a `Cid`/`Peer`/`Url` and then fails
  inside the fetcher or returns `None`; the inference does not validate.
- A non-string JSON target is `Other`; none of the concrete resolvers answer
  `Other`, so an object target routes onward unless a future resolver handles
  it.
- The store write path is not reachable through the engine; a store request
  sent as a string is inferred as `Query` (or `Url`/`Cid`/`Peer` by prefix) and
  is handled by the local map if the key matches, not by `StoreResolver`.
- A missing receipt is not an error in `PeerResolver`; the bytes are returned.
  A bad signature is not checked. A gateway that returns the wrong bytes for a
  CID is not detected.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0402a | `Target::infer` prefix mapping and the absent `Store` arm; the `Target` enum; the `Resolver` trait; `LocalResolver`, `CompositeResolver`, `UrlResolver`, `FnResolver`, `CidFetcher`/`CidResolver`/`HttpGatewayFetcher`, `PeerFetcher`/`PeerResolver`/`HttpPeerFetcher`, `StoreResolver`, and `verify_receipt` | `target.rs:8-548` |
| B-0402b | The example's composite order and the store/URL/CID/peer wiring; the engine's `Target::infer` call | `examples/node.rs:38-53`, `engine.rs:530` |
| B-0402c | The `verify_receipt` implementation, signature/content-hash/nonce checks, and its tests; the 0324 finding | `target.rs:288-352,550-730`, finding 0324 |
| B-0402d | The `HttpPeerFetcher` signed request, receipt header, relay fields, and the `PeerResolver` use of `fetch` | `target.rs:356-514` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No resolver, network call, test, server, or client was run.
The imagination head is unchanged from the 0401 fetch.

## Labels

- **Implemented:** the `Target` enum and inference; the resolver trait;
  `LocalResolver`, `CompositeResolver`, `UrlResolver`, `FnResolver`,
  `CidFetcher`/`CidResolver`/`HttpGatewayFetcher`, `PeerFetcher`/
  `PeerResolver`/`HttpPeerFetcher`, `StoreResolver`, and `verify_receipt`;
  the example composite; the engine's infer call; the receipt parser and signed
  request builder.
- **Documented intent / recorded experiment result:** the example's "store
  (reads and writes)" comment, the `Target::infer` doc's list of kinds, the
  `verify_receipt` doc and tests, and the 0324 receipt finding. These are
  source comments/tests, not observations from this invocation.
- **Inferred:** that the `Store` arm is unreachable through the engine's
  normal path because `Target::infer` has no `Store` arm and the engine does not
  deserialize a typed target; that the peer resolver's dropped receipt is
  intentional or a seam; that the CID resolver's lack of verification is a
  trust boundary rather than an oversight; and that the HTTP error JSON is an
  answer rather than a routing signal.
- **Unknown:** whether a caller outside the engine can and should construct a
  typed `Target::Store` or use `serde_json::from_value::<Target>`; whether the
  receipt is expected to be verified by a different layer; whether the CID
  resolver is meant to trust the gateway; whether the `UrlResolver` should
  return `None` for HTTP errors instead of a status object; and whether the
  relay fields are used by a carrier outside this crate. The finding does not
  propose a source change.

## Change since the previously explained commit

The imagination head did not move since 0401. Findings 0320-0326 document the
dream log, contributions/source, targets/receipt, TCP/UDP, and data pads;
0324 specifically documents `verify_receipt`. 0402 adds the target inference
and resolver chain, the unreachable `Target::Store` arm, the composite order,
the URL/CID/peer resolver behaviors, and the unwired receipt/CID verification.
It does not supersede 0320-0326.

## Next investigation

Named next file/symbol: the typed `Target` path and the receipt wiring:
whether any caller can construct `Target::Store` from JSON (or whether a typed
`Target` deserialization path exists outside `Target::infer`), and whether
`PeerResolver` should call `fetch_with_receipt` and `verify_receipt` instead
of `fetch`. The 0323/0324 findings cover the receipt verifier; the next finding
should close the "is it wired?" question by tracing the transfer-protocol
adapter and the `PeerFetcher` implementations outside `target.rs`. If that is
closed, the next gap is the `Engine::handle` dream log and receipt interaction
(`Engine::dreams`, `DreamLog`) rather than another resolver.