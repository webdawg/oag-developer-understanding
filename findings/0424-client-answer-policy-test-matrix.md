# 0424 — Proposed client-side `answer: None` policy and test matrix

## Claim

A typed refusal is only useful if a client can act on it. The current
engine client returns `Ok(Request)` even when `answer: None`, and the
reason (`NoRoute`, `TooManyHops`, a forward failure, a relayed
unanswered response, or a transport/protocol failure) is not on the
wire; the client must infer from the contributions. The 0422 design
proposed a typed `Outcome`/`RefusalReason` and an additive
`send_typed`/response envelope. This finding proposes the missing
client-policy layer: a pure `decide(outcome, context) -> Action` function
plus a test matrix, so a caller can retry another origin, fall back,
report, or abort without conflating an application refusal with a
transport failure. The source has no such policy or test. The base
transfer's `peer_fetch` is a partial model: it writes `--out` only after
`fetch_and_verify` succeeds, but it maps any error to anyhow, has no
typed refusal reason, and has no retry/fallback. The design is Proposed;
the source repo is not modified.

## Why it matters

Distinguishing a refusal is not the same as being able to act on it.
The 0414/0415/0417 findings show that the current wire gives the client
an unanswered request and contributions; the 0419/0422 findings show
what a typed refusal would carry. The remaining gap is the decision:
what should the client do when it sees `NoRoute` versus `TooManyHops`
versus `ForwardFailed` versus a transport error, and with which origin/
neighbor/budget? The engine client only has an origin address, so
fallback needs a higher-level origin/neighbor registry or router. A pure
policy function can be designed and tested without running the engine or
the network, using injected outcomes; that is the practical next step.
The base transfer's write-after-success rule is a useful boundary, but
its client collapses non-success to `Internal` and has no retry/fallback,
so it is not a complete engine policy.

## Current behavior

### Engine client

- `send_with` (`socket.rs:110-123`) sends `Message::Request` and returns
  `std::io::Result<Request>`; it returns `Ok` for any
  `Message::Request` response, including `answer: None`, and `Err` only
  for a non-`Message::Request` response or a transport/I-O/JSON/oversize
  error. It does not inspect `answer`.
- `handle` (`engine.rs:517-558`) returns an internal `HandleOutcome`
  (`Answered`/`RouteTo`/`NoRoute`/`TooManyHops`); the wire has no status.
  `forward_and_observe` (`socket.rs:617-654`) classifies the chosen hop
  as `Answered`/`Forwarded`/`Failed`, observes the pad, and relays. A
  server-side forward failure writes the local request back unanswered;
  the client sees `Ok` + `None`, not a transport error.
- A client with `Ok` + `None` sees the contributions but not the reason.
  The 0414/0415/0417 findings document the ambiguity; 0419/0422 propose
  the typed response; 0420/0421/0423 propose pad/route tests. No source
  implements a client policy or a typed outcome.

### Base transfer contrast

- `oag peer fetch` (`commands.rs:91-139`) calls
  `fetch_and_verify` (`transfer.rs:425-510`) and maps any `Err` to
  anyhow; it writes `--out` only after `fetch_and_verify` succeeds
  (`:125-127`), then prints the verified fields (`:129-136`). The write
  is a direct `std::fs::write`, not temp+rename. There is no retry,
  fallback, or typed refusal reason.
- `fetch_and_verify` returns `Result<VerifiedFetch, TransferError>`;
  transport/non-success HTTP becomes `TransferError::Internal` with the
  status/body (`:452-458`); missing/malformed receipt is `Internal`
  (`:460-468`); content mismatch is `ReceiptMismatch` (`:475-478`);
  receipt verification/expected-peer errors are typed client errors
  (`:481-484`); a client record failure propagates; success returns
  `VerifiedFetch` (`:504-509`). The server's `TransferError`/status
  taxonomy (`:101-157`) is not parsed into the client's variants on the
  non-success path. The receipt is a content/immediate-server proof, not
  an engine route refusal.
- The base write-after-success rule is the right boundary for not
  writing before success: no `--out`, no success print, no success
  interpretation unless `fetch_and_verify` returns. The direct
  `std::fs::write` is still not atomic, so a failure during the write
  can leave a partial file. But the base client cannot say *why* the
  fetch was refused in a typed way, and it cannot retry/fallback. A
  typed engine policy should keep the no-success/no-write boundary while
  adding the reason and an explicit action.

## Proposed client policy (not source behavior)

The design is a pure decision layer plus a thin transport adapter. The
exact names/shapes are illustrative. `RetryOrigin { next }` means the
next configured origin, not a retry of the same origin; `Fallback` is
the same transition under a different policy label.

```
pub enum Action {
    UseAnswer(serde_json::Value),
    RetryOrigin { next: Origin, delay: Option<Duration> },
    Fallback { next: Origin },
    Report(RefusalReason),
    Abort(TransportError),
    Escalate(RefusalReason, Vec<Origin>),
}

pub struct PolicyContext {
    pub origins: Vec<Origin>,
    pub attempts: usize,
    pub deadline: Option<Instant>,
    pub allow_fallback: bool,
    pub max_attempts: usize,
    pub backoff: Backoff,
}

pub fn decide(outcome: &Outcome, ctx: &PolicyContext) -> Action;
```

The key rules:

- `Outcome::Answered` -> `UseAnswer` (or return the outcome to the
  application); do not retry. The caller's write/commit/record happens
  only after this point, preserving the base write-after-success
  boundary.
- `Outcome::Refused(NoRoute)` -> if another origin/neighbor is
  configured and `allow_fallback` is true, `Fallback(next)` or
  `RetryOrigin(next)`; otherwise `Report(NoRoute)`. Do not retry the
  same origin/path by default: `NoRoute` means there was no route, so a
  same-path retry is unlikely to help unless the state is known to have
  changed.
- `Outcome::Refused(TooManyHops)` -> do not blindly retry the same path.
  If the policy explicitly allows a different budget/route/origin,
  `RetryOrigin`/`Fallback`; otherwise `Report(TooManyHops)`. This is a
  limit/resource outcome, not a transient network failure.
- `Outcome::Refused(ForwardFailed { hop, kind })` -> if another origin/
  neighbor is configured and the failure is plausibly transient, retry
  /fallback with backoff; otherwise `Report` with the hop/kind. Distinguish
  `Connect` (routing/availability) from `Write`/`Read`/`NotARequest`
  (write/protocol/server) in the policy; a retry may be appropriate for
  connect but less so for a malformed/protocol response. Do not retry
  the same dead hop indefinitely.
- `Outcome::Refused(Relayed { inner, via })` -> surface the inner
  reason (with the relay path), then apply the inner reason's rule. The
  intermediate's `Forwarded` pad observation is not the client reason.
- `Outcome::Refused(Timeout { hop })` -> retry/fallback only if the
  policy has a retry budget and the failure is transient; otherwise
  `Report`. The deadline scope (per hop/per request/client) is a design
  Unknown; the current source has per-connection/per-hop timeouts, not
  an overall request deadline.
- `Outcome::Refused(Internal)` -> report/abort by default; do not treat
  it as a transient network error unless the policy explicitly says so.
- `Err(TransportError)` -> the default retryable category (connect,
  timeout, transient I/O), with backoff/timeout and a maximum attempt
  count; but do not write/commit/record as success. Classify the
  transport error (connect vs DNS vs timeout vs JSON/oversize/non-
  request) because a malformed/protocol response may not be safely
  retried. The base client's `Internal` collapse makes this classification
  harder, which is a reason for a typed engine transport error.
- The policy should be pure and context-aware: the same
  `(outcome, context)` should produce the same action, so it can be unit
  tested without the engine/network. The context should carry the
  remaining origins, attempts, deadline, and policy options. A
  higher-level origin/neighbor registry is needed for fallback; the
  engine client only has one origin address.

## Test matrix (Proposed)

The primary matrix should be unit tests of the pure `decide` function
with injected `Outcome`/`PolicyContext`; no engine or network is
needed. Then a small integration matrix with a stub typed transport
that returns each outcome, to verify the policy calls the next
origin/fallback and does not treat a refusal as success.

| Input | Context | Proposed expected action |
| --- | --- | --- |
| `Answered` | any | `UseAnswer`; no retry; caller may write/commit |
| `Refused(NoRoute)` | no other origin | `Report(NoRoute)`; no write/commit |
| `Refused(NoRoute)` | another origin, fallback allowed | `Fallback(next)` or `RetryOrigin(next)`; no write/commit |
| `Refused(NoRoute)` | same origin only | `Report(NoRoute)`; no same-path retry by default |
| `Refused(TooManyHops)` | another origin/budget allowed | `RetryOrigin`/`Fallback` only if the policy explicitly allows; otherwise `Report` |
| `Refused(TooManyHops)` | same origin/path | `Report`; no automatic same-path retry |
| `Refused(ForwardFailed { Connect, .. })` | another origin, transient allowed | `Fallback(next)`/`RetryOrigin(next)` with backoff; no write/commit |
| `Refused(ForwardFailed { Write/Read/NotARequest, .. })` | another origin | policy-specific; often report/escalate rather than blind retry |
| `Refused(ForwardFailed { .. })` | no other origin | `Report` with hop/kind; no write/commit |
| `Refused(Relayed { inner, .. })` | other origin/inner rule | surface inner, then apply the inner rule; no write/commit |
| `Refused(Timeout { .. })` | retry budget/transient | `RetryOrigin(next)` with backoff if allowed; else `Report` |
| `Refused(Internal)` | any | `Report`/`Abort` by default; not a blind retry |
| `Err(TransportError)` | retries remain | retry/backoff up to `max_attempts`/deadline; no write/commit; classify the error |
| `Err(TransportError)` | attempts/deadline exhausted | `Abort`/`Escalate`; no write/commit |
| old `send_with` unanswered | current path | still returns `Ok(Request)` with `answer: None`; compatibility check |

The integration stub should simulate multiple origins and assert: the
policy does not write/commit/record on refusal; it falls back to the next
configured origin when allowed; it stops at the attempt/deadline limit;
and it distinguishes a refusal from a transport error. The pure unit
tests should cover the same matrix without a transport. A compatibility
test should keep the old `send_with`/wire path returning the current
`Request` shape for existing clients; the typed policy should be
additive. The 0414/0415/0417 tests currently assert
`answer: None`/contributions; a typed client/policy would add reason
assertions. The 0420/0421/0423 pad/route tests are server/pad tests and
do not exercise this policy; they could add a typed reason assertion, but
the policy matrix is orthogonal.

The base transfer contrast: a test for `peer_fetch` would assert that
`--out` is written only after `fetch_and_verify` succeeds and is not
created/overwritten on failure (use a fresh path; a pre-existing file
would remain). The current source has the write-only-after-success
boundary, but the direct `std::fs::write` is not atomic. It would not assert a typed reason/retry, because the current
client has none; a base typed-refusal client would need to parse the
server's error/status or add a typed response, and the current
non-success `Internal` makes that a separate design step. The finding
proposes the engine policy matrix; it does not implement or test either
repository.

## Durable, rejected, and failure leftovers

Current behavior:

- An unanswered engine request is returned as `Ok(Request)` with
  `answer: None` and the contributions; there is no refusal reason, no
  retry/fallback policy, and no refusal record. The `DreamLog` is
  answered-only. A transport/protocol error is `Err`; a server-side
  forward failure is `Ok` + `None` because the server writes the local
  request back. The client must infer, and any application write/commit
  must be guarded by `answer.is_some()` or equivalent.
- The base `peer_fetch` writes `--out` only after `fetch_and_verify`
  succeeds; a failure does not create/overwrite `--out` and does not
  print success (though the direct `std::fs::write` can be partial if
  it fails after the success boundary; a pre-existing `--out` would
  remain). The base client has no retry/fallback and no typed refusal
  reason; the server records before the response and the client records
  after verification (0403/0419).
- Proposed: the policy should not write/commit/record on a refusal or a
  transport error; only `Answered` (or an explicit caller-defined
  success) should trigger the success side effect. A fallback should use
  a different origin/neighbor, not the same dead path. A transport error
  may be retried with backoff/timeout and a maximum attempt count, but
  still with no success side effect until a verified `Answered`. The
  refusal reason and the relay path should be surfaced/reportable. The
  pad remains the learning state; a client policy does not replace pad
  learning.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| E-0424a | Engine `Request.answer`, internal `HandleOutcome`, `handle`, `forward_and_observe`, and `send_with` answer-agnostic behavior | `oag-imagination/src/engine.rs:31-45, 454-466, 517-558`; `oag-imagination/src/socket.rs:41-47, 110-123, 617-654` |
| E-0424b | Base `peer_fetch` call/write-only-after-success ordering, direct `std::fs::write`, and the absence of retry/fallback; `fetch_and_verify`/`TransferError`/status mapping and the `Internal` collapse | `crates/oag-cli/src/commands.rs:91-139`; `crates/oag-api/src/transfer.rs:101-157, 425-510` |
| E-0424c | Prior findings for the wire ambiguity, typed-refusal model/design, and pad/route tests: 0414/0415/0417/0419/0420/0421/0422/0423 | this repository's `findings/` |

Verification: source inspection only via `git show origin/<branch>:<path>`
and the cited lines. No resolver, network call, transfer, test, server,
or client was run. The policy/test matrix is Proposed; no source change
is made.

## Labels

- **Implemented:** the current `answer`/`send_with`/
  `forward_and_observe`/`handle` behavior; the internal
  `HandleOutcome`/carrier classifications; the base `peer_fetch`
  write-only-after-success ordering and direct `std::fs::write`; the
  base `TransferError`/status/`fetch_and_verify` behavior and the
  non-success `Internal` collapse; the answered-only `DreamLog`; and the
  absence of an engine client policy or typed outcome in the inspected
  source.
- **Documented intent:** the base spec's client-writes-after-checks
  statement; the code comments about the answer/outcome/forwarding;
  the 0422 typed-refusal design.
- **Inferred:** that a pure `decide`/context policy is testable without
  the engine/network; that fallback needs a higher-level
  origin/neighbor registry/router; that the write-after-success
  boundary should be preserved; that the base taxonomy is only a partial
  model because non-success becomes `Internal`; and that the pad/route
  tests and the client policy are orthogonal concerns.
- **Proposed:** the `Action`/`PolicyContext`/`decide` sketch, the
  reason-by-reason rules, the unit + stub-transport test matrix, the
  additive `send_typed`/policy wiring, the compatibility test, and the
  base contrast test. None of this is implemented in either source
  repository by this finding.
- **Unknown:** the exact action taxonomy and whether retry/fallback is
  desired; the origin/neighbor registry/router design; whether the
  policy belongs in the engine client or a higher-level router; the
  `Timeout`/deadline scope; how a base typed refusal would be surfaced
  from the current `Internal`/status path; durable refusal logging and
  its bounds; adoption by the source repo; and how the policy
  interops with old `send_with` clients. No source change is proposed or
  made.

## Change since 0423

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0424 documents the
client-side `answer: None` policy/test matrix named by 0423's next
investigation as Proposed and does not supersede 0414/0415/0417/0419/
0420/0421/0422/0423. The source repository is not modified; no
test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: a four-choice or longer multi-hop/multi-choice
pad/route test, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe`. The second mechanism is
a concrete client-policy implementation/test run for the proposed
`decide`/`Action` design, using `oag_api::transfer::fetch_and_verify`/
`TransferError`/`peer_fetch` for the base error/status contrast and the
engine's `Engine::handle`/`HandleOutcome`/`socket::send_with` for the
response envelope. The client-policy matrix is closed as documentation;
the next mechanism is a longer chain or a concrete client-policy
design/run.
