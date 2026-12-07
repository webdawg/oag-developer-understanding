# 0422 — A concrete typed-refusal client design for the engine

## Claim

The engine's current client contract is `Result<Request, io::Error>` with
`Request.answer: Option<Value>`. `send_with` returns `Ok` for any
`Message::Request` response, including one with `answer: None`; the
internal `HandleOutcome` (`Answered`/`RouteTo`/`NoRoute`/`TooManyHops`)
and the carrier's `Forwarded`/`Failed` are not on the wire. A client
therefore cannot distinguish an origin `NoRoute`, a 64-contribution
`TooManyHops`, a failed forward, a relayed unanswered response, or a
transport/protocol failure except by inferring from the contributions
and the absence of an answer (0414/0415/0417/0419). The base transfer
has a typed server-side `TransferError`/HTTP-status mapping and a typed
`VerifiedFetch`, but its client collapses non-success into
`TransferError::Internal`, and its receipt is a content/immediate-server
proof, not a route/refusal taxonomy.

A concrete typed-refusal design would add a first-class client outcome
that separates **success**, **application refusal** (with a reason and
the chain), and **transport/protocol failure**, and that preserves the
pad's hop observation (`Answered`/`Forwarded`/`Failed`) separately from
the client-facing reason. The source has no such outcome, response
envelope, or client policy. The design below is Proposed and is not
source behavior; it is a way to understand what a typed refusal would
require, not a recommendation to modify either repository in this pass.

## Why it matters

The current `Ok` + `answer: None` is the same transport success as an
answered request. A caller that wants retry, fallback, logging, or a
user-facing reason has to infer the cause from the contribution chain,
which is participation data, not an outcome code. The base transfer
shows the value of a typed success/error boundary and a
write-after-success rule, but it also shows a trap: its server-side
`TransferError` taxonomy is not fully surfaced by its current client
(non-success becomes `Internal`), and its receipt is content-specific.
The engine's answer is a JSON value, not fetched content, so a receipt
like the base one is not required for a useful refusal; the design needs
a reason/chain envelope and a clear transport-error distinction. The
pad learning must not be conflated with the client reason: a relayed
`NoRoute` is still a `Forwarded` hop at the intermediate (no pad change),
while a failed connect is `Failed` (penalty) at the node that attempted
it. A typed client reason can carry the inner refusal without changing
that pad semantics.

## Current behavior, in order

### Engine

- `Request` (`engine.rs:31-45`) has `id`, `target`, `payload`,
  `contributions`, and `answer: Option<Value>`; the comment says the
  answer is filled in by the node that can serve the target. There is no
  status/refusal field.
- `HandleOutcome` (`engine.rs:454-466`) has `Answered`, `RouteTo(String)`,
  `NoRoute`, and `TooManyHops`; it is internal, not serialized. The wire
  `Message` (`socket.rs:41-47`) has only `Request`, `PadRequest`, and
  `PadResponse`.
- `Engine::handle` (`:517-558`) appends the node's contribution, computes
  the seed from that contribution, tries the resolver, and on `Some`
  sets `answer`, records the request in the `DreamLog`, and returns
  `Answered`. On `None` it checks the 64-contribution budget after the
  resolver (`:544-546`), then routes or returns `NoRoute` (`:548-557`).
  It does not change the pad. `observe_hop` (`:571-584`) is the only pad
  mutation: `Answered` gains, `Forwarded` is a no-op, `Failed` penalizes,
  then normalize/floor. `route` (`:259-294`) is the deterministic
  weighted choice from the pre-forward pad/neighbors/seed.
- The `DreamLog` is recorded only on the answered path (`:530-533`);
  there is no refusal record in the inspected engine path (0404).

### Wire and client

- `send_with` (`socket.rs:110-123`) sends `Message::Request`, returns
  `Ok(Message::Request(response))` for any request response, and returns
  `Err` only for a non-`Message::Request` response or a
  transport/I-O/JSON/oversize error. It does not inspect `answer`.
- `forward_and_observe` (`:617-654`) classifies the upstream
  `Message::Request` as `Answered` if it has an answer, `Forwarded` if it
  does not, and `Failed` on connect/write/read/non-`Message::Request`; it
  observes the chosen next hop and relays. A `Failed` returns `None`, and
  the caller writes the local request back unanswered. The client sees
  the mutated request with contributions and `answer: None`; the pad
  observation is not transmitted.
- A client with `Ok` + `answer: None` sees the chain but not whether the
  origin had no route, whether a 64-contribution budget stopped it,
  whether a forward failed at the origin or after upstream hops, or
  whether an unanswered response was a relayed `NoRoute`/`TooManyHops`.
  The 0414/0415/0417 findings document this; the 0419 finding documents
  the typed-refusal model; 0420/0421 document the pad/route test designs.
  No source implements a typed engine response or client policy.

### Base transfer contrast

- `TransferError` (`transfer.rs:101-134`) is a server-side enum with
  variants such as peer-ID/key/signature/nonce/receipt/clock-skew,
  `ProviderDisabled`, `Ipfs`, `RateLimited`, `Graph`, `Internal`, and
  `RelayFailed`. `IntoResponse` (`:136-157`) maps those to 401/503/404/
  502/429/500 with a JSON `{"error": ...}` body.
- `fetch_and_verify` (`:425-510`) returns `Result<VerifiedFetch,
  TransferError>`. A transport error or non-success HTTP status becomes
  `Internal` with the status/body (`:452-458`); a missing/malformed
  receipt header is `Internal` (`:460-468`); a content-hash mismatch is
  `ReceiptMismatch` (`:475-478`); receipt verification errors and the
  expected-peer mismatch are typed client errors (`:481-484`); a client
  `record_transfer` failure propagates; success returns `VerifiedFetch`
  (`:504-509`).
- `peer_fetch` (`commands.rs:91-139`) maps any `Err` to anyhow and writes
  `--out` only after `fetch_and_verify` succeeds; the write is a direct
  `std::fs::write`, not temp+rename. The base server's typed error
  taxonomy is not parsed into the client's variants on the non-success
  path; the client's typed errors are its own receipt-verification and
  record errors.
- The base receipt is a content/immediate-server proof: CID, server
  peer ID/public key, client/server nonces, content hash, mutual hash,
  served time, signature. It has no status/reason/route field, and
  `relayed_via` is on the server-side record, not the receipt. The base
  transfer is therefore a partial model: it proves a verified content
  fetch and has a server-side error taxonomy, but it does not encode an
  engine route refusal or surface the server's taxonomy to its client.

### Test evidence

A scoped `git grep` over `crates/oag-imagination/src` and `examples`
found only `HopOutcome` (`engine.rs:308`) and `HandleOutcome`
(`engine.rs:456`) as outcome enums; there is no engine `Response`/
`Status`/`Refused`/refusal type or `send_typed` in the inspected source.
The base transfer has `TransferError` (`transfer.rs:102`) and
`VerifiedFetch` (`:410`). The current engine tests assert
`answer: None`/contributions or the answer, not a refusal reason (0414/
0415/0417); the 0419/0420/0421 designs are Proposed. This is source
inspection only, not an executed test.

## The concrete design (Proposed, illustrative)

The names/shapes below are illustrative, not source API. The goal is a
first-class client outcome that keeps the existing pad semantics and
adds an explicit refusal reason.

### 1. Outcome and reason types

```
pub enum Outcome {
    Answered {
        request_id: String,
        answer: serde_json::Value,
        contributions: Vec<Contribution>,
    },
    Refused {
        request_id: String,
        reason: RefusalReason,
        contributions: Vec<Contribution>,
        origin: Option<String>,
    },
}

pub enum RefusalReason {
    NoRoute,
    TooManyHops,
    ForwardFailed {
        hop: String,
        kind: ForwardFailureKind,
    },
    Relayed {
        inner: Box<RefusalReason>,
        via: Vec<String>,
    },
    Timeout { hop: String },
    Internal(String),
}

pub enum ForwardFailureKind {
    Connect,
    Write,
    Read,
    NotARequest,
}
```

The exact taxonomy is a design choice. The essential distinctions are:
`NoRoute`/`TooManyHops` are origin/refusal outcomes; `ForwardFailed` is a
hop failure observed by the node that attempted the forward;
`Relayed` preserves an inner reason and the path; `Timeout` is a possible
reason but its deadline scope is not defined by the current engine (the
current code has per-connection/per-hop timeouts, not an overall request
deadline); `Internal`/transport errors remain separate from application
refusals.

### 2. Transport/client contract

An additive `send_typed(&transport, address, request) ->
Result<Outcome, TransportError>` (or a single `Result<Outcome,
EngineError>` if the design prefers one enum) would leave the existing
`send_with`/wire path intact. `TransportError` would cover I/O,
connect, JSON/oversize, non-`Message::Request`, and protocol errors;
`Outcome::Refused` would cover application-level refusals. The caller
can then tell "the network/protocol failed" from "the engine refused
with a reason" without inspecting `answer`.

This is the key difference from the base transfer's client: the base
`fetch_and_verify` uses `Result<VerifiedFetch, TransferError>` and
collapses non-success HTTP into `Internal`, so the server's taxonomy is
not surfaced. A typed engine design should make the refusal a first-class
`Oucome::Refused` and reserve `Err` for transport/protocol failure (or
use a single error enum with a clear `Refused` variant), rather than
letting an unanswered engine response look like a generic success.

### 3. Server-side construction and the hop/reason split

- The origin knows its own `HandleOutcome`: `Answered`, `NoRoute`, or
  `TooManyHops`. It can produce `Outcome::Answered` or
  `Outcome::Refused(NoRoute/TooManyHops)`.
- An intermediate that forwards and receives a typed `Refused` should
  relay the inner reason (optionally wrapped as `Relayed` with the
  intermediate in `via`), not replace it with a generic "forwarded
  unanswered." The pad observation at the intermediate remains
  `Forwarded` (no pad change) because the hop was forwarded, not answered
  or failed. The client-facing reason is the inner reason plus the relay
  path.
- An intermediate whose forward fails (connect/write/read/non-request)
  can return a typed `Refused(ForwardFailed { hop, kind })` to its
  client, while its pad observation is `Failed` (penalize the hop). The
  current code returns `None` and writes the local request back; a typed
  design would attach the failure reason instead of losing it. The
  distinction is important: the failure is observed by the node that
  attempted the forward, and the client should see that hop/kind.
- The pad observation and the client reason must remain separate. A
  relayed `NoRoute` is still `Forwarded` at the intermediate; a
  `ForwardFailed` is `Failed` at the node that attempted it. The typed
  response should carry the client reason and the chain, while the
  `observe_hop` call continues to use the hop outcome. Changing the pad
  classification to match the final client reason would corrupt the
  learning signal.
- A `Timeout` reason would require defining the deadline scope (per hop,
  per request, or client-side); the current source has
  `INBOUND_READ_TIMEOUT`/`UPSTREAM_TIMEOUT` per connection/hop, not an
  overall request deadline. This is a design/Unknown point, not current
  behavior.

### 4. Wire/response envelope

A minimal additive design would add a new message/response type, e.g.
`Message::Response(TypedResponse)`, with `request_id`, `outcome`
(`Answered`/`Refused`), `reason` (if refused), `contributions` (the
chain), and optional `origin`/`hop`/`relayed_via` detail. The server
would serialize the final outcome; `send_typed` would deserialize it and
return `Outcome`. The existing `Message::Request(Request)` response
shape remains for the current `send_with`/tests. This is a protocol
change, so the design should use a new message type/version or an
additive, versioned envelope rather than silently reinterpreting the
existing response; the compatibility choice is an Unknown. A separate
`send_typed`/protocol can be introduced without breaking the current
path, but old clients/servers would not understand the new response.

The response should include enough to correlate the request
(`request_id`) and the chain (`contributions`); the answer can be the
existing JSON value. A receipt/content hash is not required for a typed
engine refusal unless the application wants a proof; the base transfer's
content receipt does not directly apply to a JSON answer. If a proof is
desired, the design would need an answer/response binding, which the
base receipt does not provide (0419).

### 5. Client policy

The typed outcome enables an explicit policy: on `Answered`, use the
answer; on `NoRoute`, try another origin/fallback if the caller has
alternatives; on `TooManyHops`, do not blindly retry the same path (or
deliberately change the budget); on `ForwardFailed`, retry another
neighbor/origin or report the hop/kind; on `Relayed`, follow or report
the chain; on transport error, retry/backoff/timeout if the caller
chooses. The source has no client policy. The engine client only has an
origin address, so fallback requires a higher-level origin/neighbor
registry or router; that is outside this finding. The base transfer
client also has no retry/fallback (0403/0417), so a typed engine refusal
would enable policy without providing it.

### 6. Durability/observability

The current `DreamLog` is answered-only and in-memory
(`engine.rs:530-533`; 0404). A typed refusal could be logged in the
dream log (if extended) or a separate record, or left ephemeral; the
source has none. The base transfer writes graph records on both sides,
but the engine has no equivalent refusal record. The design should make
durability/observability an explicit choice: the client can act on a
typed refusal without persisting it; if observability is desired, a new
log/record is needed, and its bounds/retention are design choices. The
pad learning remains separate and is not a refusal log.

### 7. Test matrix (Proposed)

A typed design would need tests for each reason/path, in addition to the
existing answer/chain/pad tests:

- origin `NoRoute` (no neighbors/route) -> `Outcome::Refused(NoRoute)`;
- `TooManyHops` at the budget -> `Outcome::Refused(TooManyHops)`;
- `ForwardFailed` at the origin (refused connect) ->
  `Outcome::Refused(ForwardFailed { hop, kind: Connect })`, with the
  origin's chosen slot penalized;
- a relayed `NoRoute`/`TooManyHops` -> the client gets the inner reason
  (possibly `Relayed`), while the intermediate's pad stays `Forwarded`
  (no change);
- a second-hop forward failure -> the intermediate that attempted the
  forward gets `ForwardFailed` and penalizes its hop; the origin sees a
  forwarded unanswered response and (in the typed design) relays the
  inner reason rather than a generic `Forwarded`;
- transport/protocol failure (non-`Message::Request`, oversize, I/O) ->
  `Err(TransportError)`, not `Outcome::Refused`;
- a compatibility check that the old `send_with`/wire path still returns
  the current `Request` shape for existing clients.

The 0414/0415/0417 tests currently assert `answer: None`/contributions;
a typed design would add reason assertions. The 0420/0421 pad tests would
keep the contribution/pad assertions and add the typed reason where
relevant. None of these tests exist in the source.

## Durable, rejected, and failure leftovers

Current behavior:

- An unanswered request is written back as a `Request` with
  `answer: None` and the contributions so far; the client gets `Ok` and
  must infer the reason. The pad learns `Forwarded` (no-op) for a
  relayed unanswered response and `Failed` (penalty) for a
  connect/write/read/non-request failure. The `DreamLog` records only
  answered requests. There is no refusal reason or refusal record.
- A transport/protocol error (I/O/JSON/oversize/non-Request) is `Err` at
  the client boundary; a server-side forward failure is not a client
  transport error in the current design, because the server writes the
  local request back and the client sees `Ok` + `answer: None`. A typed
  design must decide whether a server-side `ForwardFailed` is an
  application refusal (`Outcome::Refused`) or a client transport error;
  the former is more useful for the current request/response model, but
  it is a design choice.
- The base transfer's server-side `TransferError`/status taxonomy is
  implemented, but its client collapses non-success into `Internal`, so
  the taxonomy is not fully surfaced. The base receipt is a success-only
  content proof. A typed engine design should not copy that collapse; it
  should make the refusal a first-class outcome and keep transport/protocol
  errors distinct.
- If a typed refusal is logged, it would be a new log/record, not the
  existing answered-only `DreamLog`; if it is not logged, the client can
  still act on it but the refusal is ephemeral. The pad remains the
  learning state; a typed refusal does not replace pad learning.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| E-0422a | Engine request/answer, internal `HandleOutcome`, `route`, `handle`, and `observe_hop` order | `oag-imagination/src/engine.rs:31-45, 259-294, 454-466, 517-558, 571-584` |
| E-0422b | Engine wire `Message`, `send_with` answer-agnostic return, and `forward_and_observe` classification/relay | `oag-imagination/src/socket.rs:41-47, 110-123, 617-654` |
| E-0422c | Base transfer `TransferError`/status mapping, client/server receipt/record order, `VerifiedFetch`, and the CLI write-only-after-success | `crates/oag-api/src/transfer.rs:101-157, 174-301, 311-510`; `crates/oag-cli/src/commands.rs:91-139` |
| E-0422d | Scoped `git grep`: the engine has only `HopOutcome`/`HandleOutcome`; no engine response/status/refusal type or `send_typed`; the base has `TransferError`/`VerifiedFetch` | source inspection in the two repositories |
| E-0422e | Prior findings for the wire ambiguity, base transfer wiring, dream log, pad/route designs, and the typed-refusal model: 0403/0404/0414/0415/0417/0419/0420/0421 | this repository's `findings/` |

Verification: source inspection only via `git show origin/<branch>:<path>`,
`git grep`, and the cited lines. No resolver, network call, transfer,
test, server, or client was run. The design is Proposed; no source change
is made.

## Labels

- **Implemented:** the current `answer: Option<Value>`/`send_with`/
  `forward_and_observe`/`observe_hop`/`route` behavior; the internal
  `HandleOutcome`; the base `TransferError`/status mapping/
  `VerifiedFetch`/client `Internal` behavior; the answered-only
  `DreamLog`; and the absence of an engine response/status/refusal type
  or client policy in the inspected source.
- **Documented intent:** the spec/comments for the transfer/receipt and
  the engine's answer/outcome; the base spec's client-writes-after-checks
  statement; the code comments about the pad/forwarding/learning signal.
- **Inferred:** that a typed engine outcome would require a new response
  envelope/version and server-side final-outcome attachment; that the pad
  observation and client reason should be separate; that the base
  `TransferError`/status mapping is only a partial model; that the current
  client cannot distinguish the refusal classes; and that a typed refusal
  would make the existing pad/route tests richer without changing the pad
  semantics.
- **Proposed:** the `Outcome`/`RefusalReason`/`ForwardFailureKind` sketch,
  `send_typed`, the `Message::Response`/versioned envelope, the
  hop-vs-reason separation, the client-policy options, the durability
  choice, and the test matrix. None of this is implemented in either
  source repository by this finding.
- **Unknown:** the exact reason taxonomy/names; whether to use one error
  enum or `Result<Outcome, TransportError>`; whether to add a wire
  variant/version or an additive field; whether refusals should be
  durable/logged and with what bounds; whether a `Timeout` reason is in
  scope and what its deadline scope is; whether the client needs
  alternative-origin/fallback support; whether the source repo should
  adopt the design; and how a response envelope would interoperate with
  old `Message::Request` clients. No source change is proposed or made.

## Change since 0421

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0422 documents the
concrete typed-refusal client design named by 0421's next investigation
as Proposed and does not supersede 0403/0414/0415/0417/0419/0420/0421.
The source repository is not modified; no test/engine/server/client/
database was run.

## Next investigation

Named next file/symbol: the longer multi-hop/multi-choice pad/route test
(three multi-choice nodes, or a chain with a choice at every node), using
`Engine::route`/`Engine::handle`/`Engine::observe_hop` and
`socket::forward_and_observe`. The second mechanism is a client-side
`answer: None` policy/test matrix for the typed-refusal design, using
`oag_api::transfer::fetch_and_verify`/`TransferError`/`peer_fetch` for
the base error/status contrast and the engine's
`Engine::handle`/`HandleOutcome`/`socket::send_with` for the response
envelope. The 2x2 design is closed as documentation; the next mechanism
is the longer multi-hop/multi-choice test or a concrete client-policy
test matrix.
