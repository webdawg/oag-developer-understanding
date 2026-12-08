# 0439 — Proposed dead non-chosen neighbor vs live chosen forwarder

## Claim

0415's unreachable test has A with one dead neighbor and a `None`
resolver: the dead neighbor is the chosen hop, so A observes
`Failed` and writes the local request back with one contribution.
0420–0438 documented chosen forwarders and non-chosen answerers, but
not a **dead non-chosen neighbor at the origin while a live chosen
forwarder carries the request**. The next gap is that distinction: A
neighbors B (live forwarder) and X1 (dead address), A's pad favors B,
and B forwards to C, which answers. The test would prove A chooses B
over dead X1, never contacts X1, so there is no `Failed` observation
for X1, and the response is A/B/C with the answer from C. The design
is Proposed; the source repo is not modified.

## Why it matters

0415 proves the other side: a dead **chosen** neighbor is contacted,
fails, and is penalized (`Failed` -> `exp(-HOP_STEP)`). It does not
prove what happens to a dead **non-chosen** neighbor. A dead
non-chosen neighbor is never contacted, so it should receive no
`Failed` observation; only the chosen live forwarder should be
observed `Answered`. The pad's chosen/other ratio should move on B
(and normalization may rescale X1), not on X1. This is a real gap in
the pad-learning and routing story: the route can avoid a dead
neighbor entirely, and the pad should not learn from a neighbor it
never tried.

It also distinguishes the classification from the 0415
`Failed`-only case and from the 0420–0438 chain/cycle cases, where
non-chosen neighbors were live answerers, forwarder subtrees, or dead
chosen hops. Here the non-chosen neighbor is dead, which is the
stronger form of avoidance.

## The path

Topology:

- A (origin) has neighbors B and X1; A's pad favors B.
- B is a live forwarder with one neighbor C and no resolver.
- C is a live leaf with a resolver returning `"answer-from-c"`.
- X1 is a dead address (bind-then-drop), not an engine; it is A's
  non-chosen neighbor.

The pads at A and B are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A/B/C
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A/B
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. C's pad can be snapshotted too, but C has no
neighbors and answers, so its pad is not routing-relevant. X1 is not
an engine; it is only a dead address in A's neighbor list.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is the chain
value of A's own contribution (first in the response), and B's seed is
the chain value of B's own contribution (second). Fixed `RandomSource`
values make the seeds reproducible; the test can also keep the real
source and compute the choices from the response's contribution chain
values. The pads/fixed sources should be chosen (or verified with
`route`) so the expected choices are B at A and C at B. The test
should not assume the first neighbor is chosen; it should assert the
computed choice. If `route` says X1 at A, the pad/fixed source is
wrong and the case would not be a dead non-chosen avoidance.

### Hop order

- A receives the request, appends A's contribution (1), resolves to
  `None`, checks `1 >= 64` (false), routes to B (computed), and
  returns `RouteTo(B)`. A's `forward_and_observe` writes the request
  to B, reads C's answer response, classifies it as `Answered` (it
  has `answer == "answer-from-c"`), calls `observe_hop(B, Answered)`,
  and relays the response to the client.
- B receives the request, appends B (2), resolves to `None`, checks
  `2 >= 64` (false), routes to C (computed), and returns `RouteTo(C)`.
  B's `forward_and_observe` writes to C, reads C's answer, classifies
  it as `Answered`, calls `observe_hop(C, Answered)`, and relays.
- C receives the request, appends C (3), resolves to
  `Some("answer-from-c")`, sets the answer, records the dream, and
  returns `Answered`. C does not call `observe_hop` for itself; its
  handle answered, and its zero pad has no routing slots to change.
- The response to the client is the original request with three
  contributions (A/B/C), `answer == "answer-from-c"`, and no X1
  contribution. A observed B `Answered`, so A's B slot gains
  `exp(HOP_STEP)`; B observed C `Answered`, so B's C slot gains
  `exp(HOP_STEP)`. A's X1 slot is not multiplied because X1 was never
  contacted; normalization can still rescale it. B's non-chosen
  padding is not multiplied; normalization can rescale it. The floor
  (0.01) should not bind in these one-hop-per-node cases; floor/recovery
  belongs to 0407.

The key contrast with 0415: 0415's dead neighbor is the chosen hop,
so the `Failed` observation is applied to it and the response has one
contribution and no answer. Here X1 is non-chosen and never contacted,
so there is no `Failed` observation for X1; the chosen B is observed
`Answered` and gains. The response has the full A/B/C chain and the
answer. The dead non-chosen neighbor's presence in the neighbor list
does not by itself produce a failure; only contacting it would.

## Assertions

- Keep the A/B/C `Arc<Mutex<Engine>>` clones outside `serve_on`.
  Snapshot the A/B pre-forward pads; after `send` returns, read A/B
  (and C if the test wants to assert C's unchanged pad); then abort.
  Do not abort before the reads. X1 is not an engine, so there is no
  X1 clone; X1 is a dead address in A's neighbor list.
- The first two slots at A and B are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A (B vs X1) and B (C vs padding), not the
  non-chosen slot's absolute pre-send value (normalization can
  rescale it). Use f32-relative tolerance; the code stores `f32` and
  0416's values are f64 derivations. The `Answered` ratios are
  `exp(0.1)`; the floor (0.01) should not bind; floor/recovery belongs
  to 0407.
- Assert the response's contribution sequence is A/B/C, the answer is
  `"answer-from-c"`, and X1 is absent. If the sequence includes X1 or
  the answer is absent, the pad/fixed source did not choose B or C and
  the case is invalid. If A's chosen/other ratio is not ~`exp(0.1)`,
  the dead X1 was contacted or the pad logic differs from the
  inspected source; stop and re-check the source, not the test's
  arithmetic.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path.
- The test would prove A chooses B over dead X1, X1 is not contacted
  and receives no `Failed` observation, B observes C `Answered`, the
  response is A/B/C with the C answer, and the chosen/other ratios
  move on the chosen live hops. It would not prove a multi-choice
  chain, convergence/recovery (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or a dead **chosen** neighbor
  (0415 covers that). It would not replace 0415's unreachable test or
  the 0420–0438 chain/cycle designs.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), and the absence of a dead non-chosen neighbor
  vs live chosen forwarder multi-choice test. The 0420–0438 chain and
  cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the topology, the fixed-source/expected-route control,
  the three-engine snapshot/read-after-response pattern, the dead
  non-chosen case, and the assertions. None of this is present in the
  source repository; the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A and B seeds reproducible; that the
  non-chosen X1 slot is not multiplied (normalization may rescale it);
    that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that A chooses B over X1 and B
  chooses C; that A observes B `Answered` and B observes C `Answered`;
  that the response is A/B/C with the C answer and X1 absent; and that
  the scenario is deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen neighbor at the origin
  only or at multiple positions; and whether the source repo should
  adopt the pattern. No test/engine/server/client/database was run.

## Change since 0438

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0439 documents the dead
non-chosen neighbor vs live chosen forwarder multi-choice pad/route
test, a different mechanism from the linear chain and the 2-cycle.
0438's next investigation named a longer chain, another cycle/budget
case, or an adopted client-policy implementation; this finding takes
the real-mechanism alternative: a dead non-chosen neighbor is still
undocumented and closes a gap in the 0415/0420 lineage. It does not
supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/
0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438. The source
repository is not modified; no test/engine/server/client/database was
run.

## Next investigation

Named next file/symbol: a sixteenth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
a dead non-chosen neighbor at another position, or a client-policy
implementation if the source team adopts the proposed 0426 harness,
using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and
`socket::forward_and_observe` for the chain/classification cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
dead non-chosen vs live chosen forwarder design is closed as
documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.
