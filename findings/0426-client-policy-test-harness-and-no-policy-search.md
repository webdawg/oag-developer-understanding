# 0426 — Proposed concrete client-policy test harness and scoped no-policy search

## Claim

The 0424 policy is still a design. The next concrete step is a
standalone test-only harness (a new test-only crate/module, not a change
to the source repositories) that can implement and run the proposed
`decide`/`Action` policy against injected outcomes and a stub typed
transport, plus a compatibility check for the old `send_with` path and a
base `peer_fetch` write-boundary contrast. A scoped search of the base
transfer/CLI and the imagination engine/examples found no existing
client policy, retry/fallback loop, or `decide`/`Action` type in those
paths; the only matches are unrelated comments (the `relay_fetch`
"caller decides" seam, a semantic-search runtime-fallback comment, and
floor/fallback comments in the pad/randomness modules). The harness is
Proposed; the source repositories are not modified, and no test was run.

## Why it matters

0424 specified the policy rules and the test matrix, but not a concrete
test harness that could be built and run without touching the source
repositories. The gap is practical: a pure `decide` function is easy to
test, but the policy only matters when a loop consumes its actions, calls
the next origin, and decides whether to write/commit/record. A stub
transport can exercise that loop without the engine or a network, while
the old `send_with` compatibility test and the base `peer_fetch`
write-boundary test keep the current behavior visible. The scoped search
also matters because the claim "no client policy" should be scoped to
the transfer/engine client paths, not guessed from the absence of a
`decide` name; the search found only unrelated fallback/floor comments.

## Scoped search (source inspection, not a test)

Commands and results from the current heads:

- Base transfer/CLI:
  `git grep -n -i -E 'retry|backoff|fallback|max_attempts|attempts|decide' -- crates/oag-api/src/transfer.rs crates/oag-cli/src/commands.rs`
  returns only `crates/oag-api/src/transfer.rs:516`, the
  `relay_fetch` comment: "the caller decides what error that becomes
  (no relay configured vs. a genuinely failed relay are reported
  differently, see `fetch_with_receipt_inner`)." That is a server-side
  relay/Error-choice seam, not a client retry/fallback policy.
- Base CLI: `git grep -n -i -E 'retry|backoff|fallback' -- crates/oag-cli/src`
  returns only `crates/oag-cli/src/config.rs:71`, a comment about
  "runtime fallback" for semantic search (`semantic_enabled`), unrelated
  to the transfer client.
- Base `peer_fetch` call sites: `crates/oag-cli/src/commands.rs:91` and
  `crates/oag-cli/src/main.rs:722`; no retry/fallback loop.
- Imagination:
  `git grep -n -i -E 'retry|backoff|fallback|decide|policycontext|action' -- crates/oag-imagination/src crates/oag-imagination/examples`
  returns only comments: `engine.rs:237-249` about the pad floor/recovery
  "per decision"; `source.rs:73` (hardware label; "Not used by the
  fallback") and `:96` (device fallback documented, not a client
  policy). No `decide`/`Action`/`PolicyContext`/retry loop.
- Imagination `send`/`send_with` call sites (`integration.rs:62,125`,
  `socket.rs:705,786,826,963,984,1022,1077,1101,1132`) are tests/gather
  calls, not a policy loop. Within `socket.rs`, the production
  engine-message wrappers are `send`/`send_with` (`:106-123`), which
  return the request without inspecting `answer`; other carriers/
  transports exist in the crate (0401/0408), but none adds a client
  policy in the inspected paths.

This is a scoped source-inspection result. It does not prove the absence
of a policy in every possible external caller, only that the inspected
base transfer/CLI and imagination engine/example paths contain none.

## Proposed concrete harness (not source behavior)

A test-only harness, not a source change:

- `policy.rs`: the `Action`, `PolicyContext`, and `decide`
  implementation from the 0424 sketch, kept pure and dependency-free for
  the unit tests. The exact names/shapes remain illustrative. The
  function should have no I/O, clock, or global state; the context
  carries origins, attempts, deadline, allow_fallback, max_attempts, and
  backoff.
- `stub_transport.rs`: a fake typed transport that returns a queued
  sequence of `Outcome`/`TransportError` and records the origins/addresses
  it was asked to contact. It can simulate one origin, fallback to the
  next, a relayed inner reason, a transport error, and
  attempt/deadline exhaustion. No network or engine.
- `policy_loop.rs` (test-only): a small loop that consumes
  `decide(outcome, context)` actions, calls the next origin for
  `RetryOrigin`/`Fallback`, stops on `Report`/`Abort`/`Escalate`, and
  records whether the success side effect (write/commit/record) would
  run. The loop is test-only unless the source team adopts it; the
  harness should be able to run without the engine.
- `unit_matrix.rs`: table-driven tests of the pure `decide` with injected
  `Outcome`/`PolicyContext`; no network/engine. The 0424 table is the
  content; the harness adds concrete cases for zero/one/many origins,
  `max_attempts` 0/1/many, deadline exceeded, `allow_fallback` false,
  each refusal reason, the answered/transport split, and the
  same-origin vs next-origin distinction.
- `stub_integration.rs`: tests with the stub transport that assert the
  action sequence (which origin is tried, when it stops), that no
  success side effect runs on refusal or transport error, that a
  fallback uses a different origin, that a transport error retries with
  backoff/max attempts but never marks success, and that a refusal is
  not silently treated as a transport error. The stub can be reused for
  the compatibility case.
- `compat.rs`: a test that the old `send_with` still returns
  `Ok(Request)` with `answer: None` for an unanswered response, and that
  the typed policy path is additive. This test would use the engine/
  socket library as exposed by the source crate; the exact crate/module
  location is an implementation choice, not a source change.
- `base_contrast.rs`: a test for `peer_fetch` using a fresh `--out`
  path and a failing/missing server, asserting `--out` is not created
  and no success print occurs; and a success case asserting `--out` is
  written after `fetch_and_verify` succeeds. The base client maps
  non-success to `TransferError::Internal`, so the failure test asserts
  the error/exit and the absent/new `--out`, not a typed refusal reason.
  A pre-existing `--out` would remain; use a fresh path. The direct
  `std::fs::write` is not atomic, so the test should not assert atomic
  replacement, only the current write-only-after-success boundary.

The harness can be a separate test-only crate or a `#[cfg(test)]` module
in a new test-only crate; the source repositories remain read-only. The
finding does not choose the exact crate/module location; that is an
Unknown/implementation choice. The run plan is the project's test
runner (`cargo test` in the test-only crate/module); the pure tests are
deterministic, the stub tests avoid the network, and the base contrast
test would use the real base client/CLI or a test double for the
transport, depending on the harness design. None of this is run in this
documentation pass.

## Compact test matrix

| Harness test | Input | Proposed assertion |
| --- | --- | --- |
| Pure `decide` | `Answered` | `UseAnswer`; no retry |
| Pure `decide` | `NoRoute`, no other origin | `Report(NoRoute)`; no same-path retry |
| Pure `decide` | `NoRoute`, another origin, fallback allowed | `Fallback`/`RetryOrigin(next)` |
| Pure `decide` | `TooManyHops`, same origin/path | `Report`; no automatic same-path retry |
| Pure `decide` | `ForwardFailed { Connect, .. }`, another origin | fallback/retry with backoff if allowed |
| Pure `decide` | `ForwardFailed { Write/Read/NotARequest, .. }` | policy-specific; often report/escalate, not blind retry |
| Pure `decide` | `Relayed { inner, .. }` | surface inner, then apply the inner rule |
| Pure `decide` | `Timeout`, retry budget/transient | retry/fallback with backoff if allowed; else report |
| Pure `decide` | `Internal` | report/abort by default |
| Policy loop | `Err(TransportError)`, retries remain | retry/backoff up to max/deadline; no success |
| Policy loop | `Err(TransportError)`, exhausted | abort/escalate; no success |
| Stub loop | fallback scenario | next origin tried; no success side effect on refusal |
| Stub loop | transport error | retry/backoff; stop at limit; no success side effect |
| Stub loop | `Answered` | success side effect exactly once |
| Compatibility | old `send_with` unanswered | still `Ok(Request)` with `answer: None` |
| Base contrast | failing `peer_fetch`, fresh `--out` | `--out` not created; no success print |
| Base contrast | successful `peer_fetch` | `--out` written after verification |

The matrix is a proposal; it does not assert that any test exists or
passes. If `decide` takes only `Outcome`, the loop maps
`Err(TransportError)` to a transport action before calling it; the
transport-error rows use the loop/result boundary, not the pure
`Outcome` function. The pure tests are the primary deterministic layer;
the stub tests exercise the action loop; the compatibility/base-contrast
tests keep the current behavior visible. The 0414/0415/0417 tests
currently assert `answer: None`/contributions; a typed client/policy
would add reason assertions. The 0420/0421/0423/0425 pad/route tests
are server/pad tests and do not exercise this policy.

## Durable, rejected, and failure leftovers

Current behavior:

- The engine client returns `Ok(Request)` with `answer: None` and no
  refusal reason; there is no retry/fallback policy and no refusal
  record. The `DreamLog` is answered-only. A transport/protocol error is
  `Err`; a server-side forward failure is `Ok` + `None` because the
  server writes the local request back. The client must infer, and any
  application write/commit must be guarded by `answer.is_some()` or
  equivalent.
- The base `peer_fetch` writes `--out` only after `fetch_and_verify`
  succeeds; a failure does not create/overwrite `--out` and does not
  print success (though the direct `std::fs::write` can be partial if it
  fails after the success boundary; a pre-existing `--out` would
  remain). The base client has no retry/fallback and no typed refusal
  reason; the server records before the response and the client records
  after verification (0403/0419).
- A harness would not change source behavior. The pure tests are
  deterministic and do not exercise the real wire; the stub tests do not
  prove the real transport/envelope; the base contrast test documents
  the current write boundary but not a typed reason/retry. If a policy
  is adopted, the success side effect should be after `Answered`;
  refusals/transport errors should not write/commit/record; fallback
  should use a different origin; transport errors may retry with
  backoff/max attempts; a refusal should not be silently retried on the
  same path. A separate wire-level integration test would be needed to
  prove the real transport/envelope behavior beyond the stub.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| E-0426a | Scoped source search: no retry/fallback/decision loop in the base transfer/CLI or imagination engine/examples; only unrelated comments (relay_fetch "caller decides", semantic-search fallback, pad floor/device fallback) | `crates/oag-api/src/transfer.rs:512-517`; `crates/oag-cli/src/config.rs:71`; `crates/oag-cli/src/commands.rs:91, main.rs:722`; `crates/oag-imagination/src/engine.rs:237-249`; `crates/oag-imagination/src/source.rs:73,96`; `crates/oag-imagination/src/socket.rs:106-123` and the test/gather call sites |
| E-0426b | Current engine/base client behavior and the 0424 policy/test matrix | `oag-imagination/src/socket.rs:110-123, 617-654`; `crates/oag-cli/src/commands.rs:91-139`; `crates/oag-api/src/transfer.rs:101-157, 425-510`; findings 0424 |
| E-0426c | Prior findings for the wire ambiguity, typed-refusal design, and pad/route tests: 0414/0415/0417/0419/0420/0421/0422/0423/0425 | this repository's `findings/` |

Verification: source inspection only via `git show origin/<branch>:<path>`,
`git grep`, and the cited lines. No resolver, network call, transfer,
test, server, or client was run. The harness is Proposed; no source
change is made.

## Labels

- **Implemented:** the scoped search results (no retry/fallback/decision
  loop in the relevant base transfer/CLI or imagination engine/example
  paths; only unrelated comments); the current
  answer/`send_with`/`forward_and_observe`/`handle` behavior; the internal
  `HandleOutcome`/carrier classifications; the base `peer_fetch`
  write-only-after-success/direct `std::fs::write`/no retry/fallback; the
  base `TransferError`/status/`fetch_and_verify`/non-success `Internal`
  behavior; the answered-only `DreamLog`; and the absence of an engine
  client policy or typed outcome in the inspected source.
- **Documented intent:** the base spec/client-writes-after-checks
  statement; the `relay_fetch` "caller decides" comment; the 0422/0424
  designs.
- **Inferred:** that a pure `decide` is testable without the engine/
  network; that the action loop/stub transport is sufficient for the
  policy matrix; that fallback needs a higher-level origin/neighbor
  registry/router; that the write-after-success boundary should be
  preserved; that the base taxonomy is partial because non-success
  becomes `Internal`; and that the stub tests do not prove the real
  wire/envelope.
- **Proposed:** the harness layout (`policy.rs`, `stub_transport.rs`,
  `policy_loop.rs`, `unit_matrix.rs`, `stub_integration.rs`,
  `compat.rs`, `base_contrast.rs`), the compact matrix, the test-only
  crate/module choice, the run plan, and the additive
  `send_typed`/policy wiring. None of this is implemented in either
  source repository by this finding.
- **Unknown:** whether the harness/source should adopt the policy; the
  exact crate/module location; the exact action taxonomy and whether
  retry/fallback is desired; the origin/neighbor registry/router design;
  the policy's location (client vs higher-level router); the
  `Timeout`/deadline scope; how a base typed refusal would be surfaced
  from the current `Internal`/status path; durable refusal logging/bounds;
  adoption by the source repo; and interoperation with old `send_with`
  clients. No source change is proposed or made.

## Change since 0425

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0426 documents the
concrete client-policy test harness and scoped no-policy search named by
0425's next investigation as Proposed and does not supersede 0414/0415/
0417/0419/0420/0421/0422/0423/0424/0425. The source repository is not
modified; no test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: a fifth-choice or longer multi-hop/multi-choice
pad/route test, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe`. The second mechanism is
a concrete client-policy implementation if the source team adopts the
proposed harness, using the test-only `decide`/`Action`/stub transport
and the base `peer_fetch` contrast. The harness/no-policy search is
closed as documentation; the next mechanism is a longer chain or an
adopted client-policy implementation.
