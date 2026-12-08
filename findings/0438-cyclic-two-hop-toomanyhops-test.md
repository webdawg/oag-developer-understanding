# 0438 — Proposed cyclic two-hop TooManyHops test

## Claim

0420–0437 documented linear multi-choice chains with pruning and late
middle-choice `Failed`/classification positions. The next real gap is
a **cyclic choice that hits the 64-contribution budget**: A's pad
favors B and B's pad favors A, so A->B->A->B... until the engine's
`MAX_ROUTE_HOPS` (64) budget is exhausted. The source has no
cycle/TooManyHops multi-choice test; 0414 documented the 64-contribution
budget and `TooManyHops` at a linear chain, but not the interaction
with a chosen cycle. The design is Proposed; the source repo is not
modified.

## Why it matters

The pad/route mechanism chooses one neighbor per node; a cycle is a
valid outcome of that choice. The 64-contribution budget is checked
after the resolver attempt and before routing, and the hop observation
is `Forwarded` for every unanswered relay. A cyclic chain would prove
that the budget is enforced under a chosen cycle, that the response is
`TooManyHops` rather than `NoRoute`, and that the `Forwarded` no-op
holds at every hop instead of changing the pad. It would also show the
contribution sequence alternating A/B for exactly 64 entries, with the
non-chosen neighbors never contacted.

0414's TooManyHops tests used a linear chain and a long incoming
contribution list; they did not show a pad-chosen cycle. The cycle
test is the missing interaction between the weighted route and the
budget.

## The cyclic path

Topology:

- A (origin) has neighbors B and X1; its pad favors B.
- B has neighbors A and X2; its pad favors A.
- X1 and X2 are non-chosen answerers (or leaves) and must not appear in
  the contributions.

The pads at A and B are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps A and B
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts the servers. The observations happen before the
responses are relayed, so the pads are visible after the final response
in the normal path.

The expected choices are computed with `route` from the pre-forward pads
and the relevant contribution chain values: A's seed is the chain value
of A's own contribution (the first in the response), and B's seed is
the chain value of B's own contribution (the second). Fixed
`RandomSource` values make the seeds reproducible; the test can also
keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A and A at B.
The test should not assume the first neighbor is chosen; it should
assert the computed choice. If `route` says X1 or X2 at either node,
the pad/fixed source is wrong and the test would not be a cycle.

### Hop order and the budget

- A receives the request, appends A's contribution (1), resolves to
  `None`, checks `1 >= 64` (false), routes to B, and returns
  `RouteTo(B)`.
- A's `forward_and_observe` writes the request to B, reads B's
  response, classifies B's `answer: None` response as `Forwarded`,
  calls `observe_hop(B, Forwarded)`, and relays the response to the
  client. The pad observation at A is a `Forwarded` no-op.
- B receives the request, appends B (2), resolves to `None`, checks
  `2 >= 64` (false), routes to A, and returns `RouteTo(A)`. B's
  forward observes A as `Forwarded` and relays.
- The cycle repeats. The response grows A, B, A, B, ... by two
  contributions per cycle.
- When B receives a request already carrying 63 contributions, it
  appends B (64), resolves to `None`, checks `64 >= 64` (true), and
  returns `TooManyHops` without routing. The response from that B
  carries 64 contributions, alternating A/B and ending with B. The
  response is relayed back through A and B; each observes the next hop
  as `Forwarded` (the response has `answer: None`) and relays it. The
  client receives the 64-contribution request with `answer: None`.

The budget is checked after the resolver attempt, so a node that could
answer would answer regardless of the chain length. In this design
neither A nor B has a resolver that answers, so the budget is the
deciding factor. The `Forwarded` classification is the answer-absent
case, not a failure; the pad is not multiplied. The non-chosen X1/X2
are never contacted, so the request cannot terminate there.

## Response and pad assertions

The response is a `Request` with:

- `answer: None`.
- Exactly 64 contributions, alternating A/B: A, B, A, B, ..., B
  (64 contributions; B is the node that reaches the budget). The
  contribution sequence is the observable proof of the cycle.
- No X1/X2 contributions; they were never chosen.
- The final response's last contribution is B (the node that returned
  `TooManyHops`).

The pads at A and B are updated by `Forwarded` no-ops at every relay.
On an already normalized/floored pad, a `Forwarded` no-op leaves the
pad unchanged; the test should assert the chosen/other ratio and the
whole-pad mean at A and B are ~1.0, not exact f64 equality. The floor
(0.01) should not bind in these one-hop-per-cycle cases; floor/recovery
belongs to 0407. The non-chosen X1/X2 slots are not multiplied by the
outcome; normalization can rescale them, so assert the chosen/other
ratio and mean, not the non-chosen slot's absolute pre-send value.
Use f32-relative tolerance (the code stores `f32`; 0416's values are
f64 derivations).

The test would prove:

- the 64-contribution budget is reached and returns `TooManyHops`
  under a pad-chosen cycle;
- the response alternates A/B for exactly 64 contributions and ends
  with B;
- the non-chosen X1/X2 are not contacted and do not appear;
- every forward is classified `Forwarded`, so the A/B pads are
  effectively unchanged on the already normalized/floored pad;
- the `TooManyHops` classification is distinct from a `NoRoute` or a
  `Failed` forward (the connections succeed, so it is not a failure).

It would not prove a linear 64-hop chain (0414 covers the budget in
that shape), convergence/recovery (0407), pad persistence, the client
policy (0417/0419/0422/0424/0426), or a cycle that terminates by a
different mechanism. It would not replace 0414's TooManyHops tests or
the 0420–0437 chain designs.

## Assertion boundaries

- Keep the A/B `Arc<Mutex<Engine>>` clones outside `serve_on`
  (there are only two engines; both are live). Snapshot the A/B
  pre-forward pads; after `send` returns, read both; then abort. Do
  not abort before the reads.
- The first two slots at A and B are routing slots; the rest are
  normalization padding. Do not treat slots past the first two as
  routing slots. Assert the chosen/other ratio and the whole-pad mean
  at A and B, not the non-chosen slot's absolute pre-send value
  (normalization can rescale it).
- The response's contribution sequence must be exactly 64 entries and
  alternate A/B; the answer must be `None`; X1/X2 must be absent. If
  the sequence is not 64 or does not alternate, the pad/fixed source
  did not produce the intended cycle and the case is invalid.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The cycle is 64 contributions deep, so a
  test timeout should be generous; the current `UPSTREAM_TIMEOUT` is
  30s per connection/hop, not an overall request deadline. The source
  has no overall request deadline in the inspected path; the test
  should use a client timeout that comfortably exceeds 64 hops.
- The test would prove the cycle and the budget boundary, not a
  longer cycle or a different budget. The 64 is `MAX_ROUTE_HOPS`; a
  test that changes the budget would test a different constant.

## Labels

- **Implemented:** the 64-contribution budget (`engine.rs:544-546`),
  the `TooManyHops`/`NoRoute`/`RouteTo` classification
  (`engine.rs:454-466`, `548-557`), the `Forwarded` no-op
  (`engine.rs:571-584`), the `forward_and_observe` classification and
  relay (`socket.rs:617-654`), and the absence of a cycle/TooManyHops
  multi-choice test. The 0420–0437 chain designs are Proposed, not
  current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the cyclic topology, the fixed-source/expected-route
  control, the two-engine snapshot/read-after-response pattern, the
  TooManyHops scenario, and the assertions. None of this is present in
  the source repository; the source repo is not modified.
- **Inferred:** that a pad-chosen cycle alternates A/B for 64
  contributions and ends with B; that every forward is `Forwarded`
  and the pads are unchanged on the already normalized/floored pad;
  that the non-chosen X1/X2 are not contacted; that the response is
  `TooManyHops`, not `NoRoute` or `Failed`; that the 64 is
  `MAX_ROUTE_HOPS`; and that the test is deterministic with fixed
  sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a 64-contribution cycle or a different
  budget; whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0437

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0438 documents the
cyclic two-hop TooManyHops multi-choice pad/route test, a different
mechanism from the linear chain series, named by 0437's next
investigation as the alternative longer-cycle/pruning direction. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437. The
source repository is not modified; no test/engine/server/client/
database was run.

## Next investigation

Named next file/symbol: a sixteenth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
cyclic two-hop TooManyHops design is closed as documentation; the next
mechanism is a longer chain, another cycle/budget case, or an adopted
client-policy implementation.
