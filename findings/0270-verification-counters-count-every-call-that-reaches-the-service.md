# 0270 — Verification counters count every call that reaches the service

Claim `B-0270`: at core `fb54e431332a030a566099c76fb2558084765422`,
`GraphService::verify_assertion` wraps permission and commit work in one
`Result`, then calls `record_verification(outcome.is_ok())`. That increments
`verification_jobs` once for every call reaching the method and
`verification_failures` only when the result is `Err`—including a missing
`graph:verify` permission.

## Order of behavior

1. The caller passes a typed `VerifyResult` and observed-at timestamp. Result
   vocabulary validation is expected at the trust boundary before this layer.
2. An inner async block requires `Permission::GraphVerify`, builds a
   `VerifyAssertion` event with the assertion ID, observer actor ID, result
   string, and observed time, then commits it with `self.now()`.
3. The block's `Result` is awaited and stored as `outcome`.
4. `record_verification` increments the jobs atomic unconditionally; if the
   outcome was `Err`, it also increments the failures atomic. Both loads in
   `/metrics` use relaxed ordering.
5. The original `outcome` is returned to the caller, so success and failure
   behavior outside the counters is unchanged.

## What is durable, rejected, and left behind

Durable on success: a signed verification event and its projected observation.
Durable on failure: only the two process-lifetime counters; rejected attempts
do not become events. Both counters are held in shared `Arc<AtomicU64>` values,
and `verification_counters()` lets a metrics layer hold the same arcs.

Rejected attempts that reach this method include missing `graph:verify` and
any commit error. The source comments describe bad assertion IDs and bad result
strings as typical failures; a result string that fails API-level parsing
before `verify_assertion` is called would not enter these counters. This
finding does not claim otherwise.

A failed permission check is now intentionally counted as a failed job. That
distinguishes these metrics from `COUNT(*)` over observations, which would omit
every rejected attempt. No verification call was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0270a | Implemented wrapped verification outcome | `crates/oag-graph/src/assert.rs:250-282` |
| B-0270b | Implemented counter increments | `crates/oag-graph/src/service.rs:141-148` |
| B-0270c | Implemented shared counter fields and accessors | `crates/oag-graph/src/service.rs:100-106`, `119-133` |
| B-0270d | Implemented snapshot reads | `crates/oag-graph/src/metrics.rs:62-63`, `30-38` |
| B-0270e | Added since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/assert.rs crates/oag-graph/src/service.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No event or
counter update was executed.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, `verify_assertion` used `?`
directly and had no counters. At
`fb54e431332a030a566099c76fb2558084765422`, the whole call is captured as an
outcome, and jobs/failures atomics were added to `GraphService`. Finding 0169
recorded the new metric semantics; this finding records the exact counting
site and boundary.

## Next investigation

Trace REST and MCP verification request parsing at the current head: which
invalid result strings or IDs are rejected before `GraphService::verify_assertion`
and therefore never reach `verification_jobs`.
