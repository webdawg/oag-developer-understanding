# 0419 — The typed-refusal model: what the base transfer receipt proves and what the engine's `answer: None` does not

## Claim

The base transfer (`oag peer fetch`) has a typed success/failure boundary
built around a signed receipt: the client returns `VerifiedFetch` only after
it has recomputed the content hash, parsed the receipt header, verified the
receipt's CID/nonce/peer-identity/signature/clock-skew/mutual-hash checks,
compared the verified server ID with the expected one, and recorded its own
side; the server records its side before building the response; and the CLI
writes `--out` only after `fetch_and_verify` returns. That is a real
verify-before-write and two-sided-record model.

It is **not** a general route-refusal taxonomy. The base transfer's
`TransferError` enum and HTTP status mapping are server-side (and
client-side verification) categories, but the base client collapses a
non-success HTTP response into `TransferError::Internal` with the status and
body; it does not parse that body into the server's variants. The receipt
itself is success-shaped: it binds a CID, a server peer ID/public key, the
client nonce, a server nonce, a content hash, a mutual receipt hash, a
served time, and a signature. It has no `status`, `reason`, or route field.
The engine has a different, implicit contract: `Request.answer` is
`Option<Value>` with no status or reason; `HandleOutcome` (`Answered`,
`RouteTo`, `NoRoute`, `TooManyHops`) is internal and not serialized; and
`send_with` returns the `Message::Request` response even when `answer` is
`None`. A typed-refusal model can borrow the base's verify-before-write and
two-sided-record discipline, but it needs a separate response/reason type
(or an extended response envelope) and a transport/client contract; the
base receipt cannot directly encode the engine's `NoRoute`/`TooManyHops`/
forward-failure/relayed-dead-end distinction.

## Why it matters

The engine's real client gap is not "no answer"; it is that `Ok` and
`answer: None` are the same transport success. A caller cannot tell whether
the origin had no route, whether the request hit the 64-contribution
budget, whether a forward failed at the origin or after upstream hops, or
whether an unanswered response was a relayed `NoRoute`/`TooManyHops` rather
than a `Failed` forward. The contributions show the chain up to the point
where the response stopped, but they are participation data, not an outcome
code. The base transfer's receipt model is often cited as the typed-success
counterpart; this finding keeps the two distinct: the base proves a
verified content fetch from an expected immediate server, while the engine
carries a value answer or an unanswered request with no proof of why.

## The base transfer's typed success contract

### Client order: `oag peer fetch` -> `fetch_and_verify`

The CLI (`crates/oag-cli/src/commands.rs:91-139`) parses the expected server
peer ID, opens the graph, builds a reqwest client with the API
connect/request timeouts, and calls
`fetch_and_verify(..., expected_server_peer_id, cid, max_hops, &[])`
(`:99-123`). The empty slice is the initial relay path; `max_hops` is the
initial remaining-hop count. The CLI maps any `Err` to an anyhow error
(`:122-123`); it does not retry or fall back.

`fetch_and_verify` (`crates/oag-api/src/transfer.rs:425-510`) then does, in
order:

1. Generates a fresh 32-byte client nonce and builds/signs a request with
   `requested_at: now_unix()`, the caller's `relay_hops_remaining`, and the
   caller's `relay_path` (`:435-443`; construction at `:174-197`). The
   signature is over the canonical unsigned request under
   `OAG:TRANSFER_REQUEST:v1:`.
2. POSTs the JSON request to `{address}/oag/transfer/v1/fetch`
   (`:445-451`). A transport error, or any non-success HTTP status, becomes
   `TransferError::Internal` carrying the status and body (`:452-458`). This
   is the key client-side limitation: the server's
   `RateLimited`/`RelayFailed`/`ProviderDisabled`/IPFS statuses are not
   parsed into those variants here; they arrive as `Internal`.
3. Requires the `x-oag-transfer-receipt` header; a missing, non-UTF-8, or
   unparseable header is `Internal` (`:460-468`). The header is parsed as a
   `TransferReceipt` (`:467-468`).
4. Reads the body as bytes and recomputes
   `blake3_content_hash(content)` (`:469-475`). A mismatch with
   `receipt.unsigned.content_hash` is `ReceiptMismatch` (`:475-478`).
5. Calls `verify_receipt(&receipt, cid, &client_nonce, now)`
   (`:481`) and compares the returned server `PeerId` with
   `expected_server_peer_id` (`:481-484`); a mismatch is
   `PeerIdKeyMismatch`. `verify_receipt` (`:262-301`) checks, in order:
   the receipt CID equals the requested CID; the receipt client nonce equals
   the caller's nonce; the receipt server peer ID parses and is derived from
   the receipt server public key; the receipt signature is valid under
   `OAG:TRANSFER_RECEIPT:v1:`; the receipt `served_at` is within 300 seconds;
   and the recomputed `mutual_receipt_hash(expected_client_nonce,
   server_nonce, content_hash)` equals the receipt's `receipt_hash`. It
   returns the verified server `PeerId`.
6. Only after all of that calls `record_transfer(..., "client", ...,
   relayed_via: None)` (`:486-502`) with
   `ExtractionMethod::Verification`; a graph/actor/evidence failure returns
   `Err` and no `VerifiedFetch`.
7. Returns `VerifiedFetch { content, content_hash, receipt_hash,
   server_peer_id }` (`:504-509`).

The CLI writes the bytes to `--out` only after `fetch_and_verify` returns
(`commands.rs:125-127`), then prints `verified: true`, the content hash,
receipt hash, server peer ID, byte count, and the output path
(`:129-136`). The print is not the verification; the verification is the
`fetch_and_verify` call. The write is a direct `std::fs::write`, not a
temp-file-plus-rename in the inspected code: the typed success boundary is
before the write, but the write itself can fail and leave a partial or
absent file. The receipt proves the server content and the client's
verification; it does not prove the local filesystem write.

### Server order: `fetch_with_receipt` -> `fetch_with_receipt_inner`

The route is `POST /oag/transfer/v1/fetch`
(`crates/oag-api/src/lib.rs:121`), handled by `fetch_with_receipt`, which
delegates to `fetch_with_receipt_inner` (`transfer.rs:553-560`). The inner
function (`:560-629`) does:

1. `verify_request(&req, now)` (`:562`). That function (`:202-223`) parses
   the client peer ID and 32-byte public key, requires the peer ID to be
   derived from the key, verifies the 64-byte signature under
   `OAG:TRANSFER_REQUEST:v1:` over the canonical unsigned request, rejects a
   timestamp more than 300 seconds from now (`MAX_CLOCK_SKEW_SECONDS`, `:35`),
   and decodes the 32-byte client nonce. A bad peer ID, key, signature,
   nonce, or timestamp is an error before any fetch or record.
2. Checks the per-client-peer-ID rate limiter (`:564-566`); a denied request
   is `RateLimited` before fetch/record.
3. Requires a pinning provider (`:568-569`); no provider is
   `ProviderDisabled`.
4. Fetches the CID from the provider (`:570-572`). On a local miss, if
   `relay_hops_remaining > 0` and the server has configured relay peers, it
   calls `relay_fetch` (`:573-587`, `:512-551`). `relay_fetch` returns
   `None` when hops are exhausted or no relays are configured; otherwise it
   appends the current peer ID to the path and tries each configured relay
   peer not already in the path, calling `fetch_and_verify` with
   `relay_hops_remaining - 1`, the updated path, and the relaying peer's own
   identity (`:523-541`). The first success wins; a failed candidate is
   logged and the next is tried (`:542-549`). If all fail or relaying is not
   possible, the server returns the local IPFS error or `RelayFailed`
   (`:581-585`).
5. Computes the content hash, generates a fresh 32-byte server nonce, and
   builds/signs the receipt with the requested CID, the client nonce, the
   server nonce, the content hash, and `served_at` (`:589-598`). The
   receipt's `receipt_hash` is
   `mutual_receipt_hash(client_nonce, server_nonce, content_hash)`
   (`:236`).
6. Calls `record_transfer` with `peer_role: "server"`,
   `ExtractionMethod::Direct`, and `relayed_via` set to the verified relay
   server when this hop itself relayed (`:600-616`). The record happens
   before the response is built/sent.
7. Serializes the receipt, sets `content-type: application/octet-stream`
   and `x-oag-transfer-receipt: <receipt JSON>`, and returns the raw
   content plus the header (`:618-628`). If that final
   serialization/header construction fails, the handler returns an error
   after the record has already happened; the server has no content/receipt
   to send.

`TransferError::into_response` (`:136-157`) maps the server-side variants to
HTTP statuses: the peer-ID/public-key/signature/nonce/clock-skew/receipt
mismatch family to `401`, `ProviderDisabled` to `503`, IPFS errors to
`404`, `RelayFailed` to `502`, `RateLimited` to `429`, and graph/internal
errors to `500`, returning a JSON `{"error": <message>}` body. The client
does not parse that body into a typed variant; its non-success path is
`Internal` with the status and body.

### What the receipt proves, and what it does not

The receipt is a mutual, signed content-exchange proof: it binds the
requested CID, the server's identity/key, the client nonce, the server
nonce, the content hash, the mutual hash, and the served time; it is
signed by the server. The client's verification additionally binds the
response to the expected immediate server peer ID. The receipt does not
contain a status, reason, route, or origin identity. `relayed_via` is in
the server-side record metadata (`record_transfer`, `:368-377`), not in the
receipt; the original client's `VerifiedFetch.server_peer_id` is the
immediate verified server, not necessarily the origin. The request's
`relay_path` is client-supplied and is not the full actual chain; the
relay chain is reconstructed from the relaying servers' records if those
are available. So the base transfer is a strong immediate-server/content
proof, not a route/origin proof.

The base transfer also has a two-sided record: the server calls
`record_transfer` before the response, and the client calls it only after
verification. Both write into their own separate local graph/database. If
the client later fails verification, the server-side
`sent_to`/`service_receipt` records remain; the client wrote nothing. If
the server's `record_transfer` fails, the handler returns an error before
the response, so the client gets no receipt/content. If the client's
`record_transfer` fails after verification, the CLI gets an error and does
not print/write; the server record remains. The base transfer's client-side
record is therefore conditional on a verified response; the server-side
record is conditional on having content and a successful record call, and
it can outlive a client rejection. This asymmetry is deliberate from the
server's perspective: it cannot know the client will reject.

## The engine's current contract

### Request and internal outcome

The engine's request (`oag-imagination/src/engine.rs:31-45`) has `id`,
`target`, `payload`, `contributions`, and `answer: Option<Value>`; the
comment says the answer is "filled in by the node that can serve the
target" (`:42-44`). There is no status, refusal code, or error field. The
internal `HandleOutcome` (`:454-466`) has `Answered`, `RouteTo(String)`,
`NoRoute`, and `TooManyHops`, with comments for the last two; it is not
serialized, and the wire `Message` (`socket.rs:41-47`) only has
`Request`, `PadRequest`, and `PadResponse`. The server writes the mutated
request back on `NoRoute`/`TooManyHops` (and on a failed forward, the local
request), so the client can see the contributions, but not the internal
outcome.

`Engine::handle` (`:517-558`) appends the node's contribution, tries the
resolver, and on `Some(answer)` sets `answer`, records the request in the
`DreamLog`, and returns `Answered`. On `None` it checks the 64-contribution
budget **after** the resolver (`:544-546`), then routes with the last
chain-value seed or returns `NoRoute` (`:548-557`). It deliberately does
not change the pad (`:510-516`, `:548-554`); `observe_hop` (`:571-584`)
is the only pad mutation, applying the answered gain, the failed penalty,
or no change for `Forwarded`, then normalizing and flooring. The
`DreamLog` is recorded only on the answered path (`:530-533`), so there is
no existing refusal record in the engine.

### Wire and client behavior

`send_with` (`socket.rs:110-123`) sends `Message::Request(request.clone())`,
returns `Ok(Message::Request(response))` for any request response,
and returns `Err` only for a non-`Message::Request` response or a
transport/I-O/JSON/oversize error. It does not inspect `answer`. So the
client can receive `Ok` with `answer: None`. `forward_and_observe`
(`:617-654`) classifies the upstream response as `Answered` when
`answer.is_some()`, otherwise `Forwarded` (`:646-650`), and observes that
outcome (`:651`); a connect/write/read/non-`Message::Request` failure is
`Failed` and returns `None`, causing the local request to be written back
unanswered. A relayed `NoRoute`/`TooManyHops` is therefore an unanswered
`Message::Request` that the upstream relays as `Forwarded`; the client
cannot distinguish that from a failed forward after upstream hops by the
wire shape alone. The client-relay write result is ignored (`:652`), so a
client write failure can drop the connection after the pad observation.

A client with `Ok` and `answer: None` can inspect the contributions and
the chain length, but the wire has no status/reason. The possible
client-visible situations include: origin `NoRoute` (one contribution,
no answer); origin forward failure (one contribution, no answer, same wire
as origin `NoRoute`); relayed `NoRoute`/`TooManyHops` (more
contributions, no answer); a failed forward after upstream hops (more
contributions, no answer, same wire as a relayed dead end); and a
`TooManyHops` at 64 contributions (whose wire shape is the same as any
other unanswered request at that length, including the terminal node of a
64-hop chain; the budget check is the reason, but the wire does not say
so). The contributions are participation
data, not a proof of why the request stopped.

## The typed-refusal model (Proposed, not source behavior)

The following is a model for understanding the gap, not a description of
current code and not a proposal to modify either repository in this pass.

What the base transfer already provides:

- A typed success result (`VerifiedFetch`) with content, content hash,
  receipt hash, and the verified immediate server peer ID.
- A receipt that binds the CID, the server identity/key, the client nonce,
  the server nonce, the content hash, the mutual hash, the served time,
  and a signature.
- A client that verifies the content and identity before recording and
  before writing output; a server that records before responding; and a
  two-sided graph record with `relayed_via` on a relaying hop's server-side
  record.
- A server-side error enum with an HTTP status mapping, including
  auth/provider/IPFS/relay/rate-limit/graph categories.

What a typed refusal for the engine would need:

- A response/enum or response envelope that is distinct from
  `answer: None`, e.g. `Answered(value)` versus `Refused { reason,
  contributions, ... }` (or a status plus a reason and enough metadata to
  correlate the request). The reason taxonomy would need at least the
  engine's `NoRoute`, `TooManyHops`, `Answered` (already the success
  case), and the carrier's `Forwarded` versus `Failed`, plus the
  transfer-style `RelayFailed`/provider/rate-limit cases if the same
  surface is used. The current `HandleOutcome` has the engine-side three;
  the carrier has the `Forwarded`/`Failed` distinction; the wire has
  neither.
- A transport/client contract that returns that outcome instead of a bare
  `Request`; the current `send_with` returns the request and leaves the
  answer check to the application. A typed response would move the check
  into the API.
- A decision about durable or observable refusals. The base transfer
  writes a graph assertion/evidence on both sides; the engine's
  `DreamLog` is an in-memory queue and records only answered requests.
  A refusal could be logged in the dream log or a separate record, or left
  ephemeral; that is a design choice the source does not make.
- A binding for the answer or response. The base receipt binds a CID and
  content hash; the engine's answer is a JSON `Value`, not necessarily
  content-addressed. If a receipt-like proof is used, it would need a
  response identity or answer hash in addition to the request id/target;
  otherwise the typed response itself is the carrier.

Where the base transfer is only a partial model:

- Its success receipt is content-specific. It proves the immediate server
  returned the requested CID's content, not that the engine's value answer
  is correct or that a particular route was taken. The engine's
  `answer` is a value, not a fetched content hash, and the base receipt
  has no route/origin field.
- Its server-side `TransferError` taxonomy is not fully surfaced by the
  current client: a non-success HTTP response becomes `Internal` with the
  status/body, and the receipt is absent. A typed-refusal model could
  parse the base error body/status into typed variants for the transfer
  path, or add a structured response for the engine, but the current
  source does neither.
- Its two-sided record is a graph assertion/evidence, while the engine's
  only existing dream log is the in-memory `DreamLog` of answered requests. The
  base transfer does not show a typed refusal record; it shows a success
  record and a rejection before success.
- Its relay model is independent pairwise exchanges with
  `relayed_via` on the relaying server's record; the engine's relay is a
  TCP hop chain with contributions and pad observations. The base transfer
  does not model the engine's forward-failure/forwarded distinction.

## Durable, rejected, and failure leftovers

For the base transfer:

- Rejected before fetch/record: bad request peer ID/key/signature/nonce/
  timestamp, rate limit, disabled provider, local IPFS error with no
  relay, or relay failure. The server returns a typed error/status and
  writes nothing for that request.
- Server records before the response: after a successful local/relay fetch
  and a successful `record_transfer`, the server-side
  `sent_to`/`service_receipt` records exist. A later client verification
  failure does not remove them; the client wrote nothing. If the server's
  `record_transfer` fails, the handler returns an error before the
  response, so there is no receipt/content; if the final receipt
  serialization/header construction fails, the record may exist without a
  response (the code order is record, then serialize/headers).
- Client records only after verification and writes the output only after
  the successful client `record_transfer`; if the client record fails, the
  CLI errors and does not print/write. If the local write fails or is
  partial, the receipt/records are already done; the typed success does
  not cover the filesystem write. The inspected `peer_fetch` uses a direct
  `std::fs::write`, not temp+rename.
- Relay attempts that fail are logged and the next candidate is tried; a
  fully failed relay returns the local IPFS error or `RelayFailed` and
  writes no receipt/response for that hop. The relaying server's record
  has `relayed_via` only when it actually served/relayed a response; a
  failed candidate does not produce a relay record for that attempt.

For the engine:

- `NoRoute`/`TooManyHops` are written back as a `Request` with
  `answer: None` and the contributions so far; a failed forward writes the
  local request back. The client sees the chain but no reason. The pad
  learns `Forwarded` (no-op) for a relayed unanswered response and
  `Failed` for a connect/write/read/non-`Message::Request` failure; the
  client-visible unanswered request does not say which. The
  `DreamLog` records only answered requests, so a refusal is not in the
  existing log. There is no receipt or graph record for the engine's
  unanswered requests in the inspected path.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| E-0419a | Base transfer typed error enum/status mapping, request/receipt/record construction, client/server order, `VerifiedFetch`, relay, and response construction | `crates/oag-api/src/transfer.rs:101-157, 174-253, 262-395, 410-510, 512-629` |
| E-0419b | The CLI's `peer_fetch` call, the write-only-after-success ordering, and the direct `std::fs::write` | `crates/oag-cli/src/commands.rs:91-139` |
| E-0419c | The engine `Request`/`answer` field, the internal `HandleOutcome`, `handle`'s answered/None/budget/routing order, and `observe_hop` | `oag-imagination/src/engine.rs:31-45, 454-466, 517-558, 571-584` |
| E-0419d | The engine `Message` wire, `send_with`'s answer-agnostic return, and `forward_and_observe`'s `Answered`/`Forwarded`/`Failed` classification and relay write | `oag-imagination/src/socket.rs:41-47, 110-123, 617-654` |
| E-0419e | Prior findings for the durable/refusal/client-policy facts: 0403 (base receipt wiring), 0404 (dream log), 0414/0415 (refusal paths/unreachable test), 0417 (client API/absent policy), 0418 (proposed pad inspection) | this repository's `findings/` |

Verification: source inspection only via `git show origin/<branch>:<path>`
and the cited line ranges. No resolver, network call, transfer, test,
server, or client was run. The base transfer's two-process behavior is
documented intent/recorded source order, not an executed run.

## Labels

- **Implemented:** the base request/receipt/record/client/server order,
  the `TransferError` status mapping, the receipt fields, the CLI
  write-only-after-success ordering and direct `std::fs::write`, the
  engine's `answer: Option<Value>`, the internal `HandleOutcome`, the
  `handle`/`observe_hop` order, the wire `Message` variants,
  `send_with`'s answer-agnostic return, and `forward_and_observe`'s
  classification; the absence of a wire engine status/reason and of an
  engine refusal receipt/record.
- **Documented intent / recorded source order:** the spec's receipt,
  relay, and two-process description; the comments in `Request.answer`,
  `HandleOutcome`, `handle`, `observe_hop`, and
  `forward_and_observe`; the base spec's client-writes-after-checks
  statement; the base code's order of record-before-response and
  verify-before-record.
- **Inferred:** that the base's server-side `TransferError` taxonomy is
  not fully surfaced by the current client because non-success is
  `Internal`; that the base receipt is an immediate-server/content proof,
  not a route/origin proof; that the engine's `answer: None` conflates
  `NoRoute`, `TooManyHops`, forward failure, and relayed dead end on the
  wire; that a typed engine refusal would need a new response/reason type
  and transport/client contract; that the base write-after-success is an
  orchestration boundary, not atomic filesystem atomicity; and that the
  base two-sided records can outlive a client rejection or a failed
  client record.
- **Proposed:** the typed-refusal model described above — a distinct
  response/enum or response envelope with a reason taxonomy (at least
  `NoRoute`, `TooManyHops`, forward failure, and relayed/dead-end
  outcomes, plus the transfer-style cases if shared), a transport/client
  contract that returns it, and a separate decision on durable/observable
  refusal logging. The base receipt is modeled as a success-only proof;
  extending it or adding a refusal type is a design choice. None of this
  is implemented in either source repository by this finding.
- **Unknown:** whether the engine intends a status/reason or a separate
  response type; whether the base's error body/status should be parsed
  into typed client variants; whether the base receipt should be extended
  or a separate refusal proof should be used; whether refusals should be
  durable/logged; what the engine's desired retry/fallback/client policy
  is; whether the base relay chain or `relayed_via` should be exposed to
  the original client; and whether the engine's answer can be treated as
  content-addressed for a receipt-like proof. No source change is proposed
  or made.

## Change since 0418

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0419 documents the
typed-refusal model named by 0417/0418's next investigation and does not
supersede 0403 (base transfer wiring), 0414/0415/0417 (engine refusal and
client contract), or 0418 (proposed pad-inspection test). The source
repository is not modified; no test/engine/server/client/database was
run. 0419 is a model/finding; it does not implement a typed refusal or a
client policy.

## Next investigation

Named next file/symbol: the multi-neighbor TCP pad/route test
(`Engine::handle`/`Engine::observe_hop` plus
`socket::forward_and_observe` with two neighbors and a pad that must choose
between them), which is the second branch of the next investigation and
extends the pad-inspection design beyond the one-neighbor cases. The other
branch is a concrete typed-refusal client design if the team wants to move
from this model to a client contract; the relevant symbols are
`oag_api::transfer::fetch_and_verify`/`TransferError`/`peer_fetch` for
surfacing the base error/status and the engine's
`Engine::handle`/`HandleOutcome`/`socket::send_with` for the refusal
envelope. The model finding is closed; the next mechanism is the
multi-neighbor TCP test or a concrete client-side typed-refusal design.
