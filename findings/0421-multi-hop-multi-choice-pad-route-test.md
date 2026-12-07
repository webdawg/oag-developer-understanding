# 0421 — Proposed multi-hop multi-choice TCP pad/route test

## Claim

0420 proposed a single origin with two neighbors, proving the route
choice and the chosen-slot update. The same gap exists one hop further:
with A choosing between B/D and B choosing between C/E, no current test
asserts the chosen path at both choices. The 3-node integration
(`integration.rs:70-139`) has a chain A -> B -> C, but each node has one
neighbor, so it cannot distinguish "the pad chose C" from "C was the only
option." A 2x2 test would prove the route choice and the chosen-slot
update at two nodes in one request, and would distinguish the
`Answered`/`Forwarded`/`Failed` classification at each hop.

## Why it matters

The pad is learned per node, and the route is chosen per node from that
node's pad and the last chain value. A one-origin test proves the origin's
choice; a chain test with one neighbor per node proves the chain but not
the choice at the intermediate node. A 2x2 test is the smallest case
where two independent pad choices occur in one request. It would show
that the non-chosen neighbors at A and B are not contacted or reinforced,
that the chosen slots gain/penalty at the correct nodes, and that the
response's contribution order matches the two choices. It would also show
that a failure or `Forwarded` at the second hop is observed by B (the node
that attempted the forward), while A observes the resulting unanswered
response as `Forwarded`, not `Failed`.

## The two-choice path

A is the origin with neighbors B and D; B is a forwarder with neighbors C
and E; C and E are leaves that either answer or refuse; D is a non-chosen
neighbor at A. The pads at A and B are independent 32-slot pads; only the
first two slots are routing slots at each node. The pre-forward pads are
snapshotted before the request; the expected choices are computed with
`route` from the pre-forward pad and the relevant contribution's chain
value:

- A's seed is the chain value of A's own contribution (the first
  contribution in the response), because `Engine::handle` appends its own
  contribution and computes the seed from the last one after appending.
- B's seed is the chain value of B's own contribution (the second
  contribution in the response), for the same reason at B.

The test can use fixed `RandomSource` values so both seeds are
reproducible, or keep the real source and compute the expected choices
from the response's contribution chain values. As in 0420, choose the
pads/fixed sources so the expected choices are B at A and C at B (or
compute them with `route` before sending); do not assume the first
neighbor is chosen. The point is that the test can state which neighbor
each node should choose before asserting it.

The existing 0420 scenarios cover one choice at the origin. The new 2x2
scenarios add a second choice at B:

1. **2x2 Answered.** A's pad favors B; B's pad favors C. C answers
   `"answer-from-c"`; E answers `"answer-from-e"` (not chosen); D is a
   non-chosen neighbor at A. The response is A/B/C with
   `answer == "answer-from-c"`. A observes B as `Answered`; B observes C
   as `Answered`. A's B slot gains `exp(0.1)`; B's C slot gains
   `exp(0.1)`; D and E are not contacted. A's D slot and B's E slot are
   not multiplied by the outcome, though normalization can rescale them.
   The test asserts the A/B/C contribution order, the answer, the expected
   A choice (B, not D) and B choice (C, not E), the chosen/other ratios
   at A and B (~`exp(0.1)`), and the means (~1.0).
2. **2x2 Forwarded at the second hop.** A's pad favors B; B's pad favors
   C. C has no neighbors and a `None` resolver, so C returns `NoRoute`
   with `answer: None`; E answers (not chosen); D is not chosen. B
   observes C as `Forwarded` (1.0, effectively unchanged on the already
   normalized/floored pad); B relays the unanswered response to A as
   `Forwarded`; A observes B as `Forwarded` (1.0, effectively unchanged).
   The response is A/B with `answer: None`. D and E are not contacted.
   The test asserts the A/B contribution order, the absent answer, the
   expected A choice (B) and B choice (C), the chosen/other ratios at A
   and B (~1.0), and that D/E are absent. This proves the second hop's
   `Forwarded` no-op and the first hop's `Forwarded` no-op, with the
   non-chosen leaves not contacted.
3. **2x2 Failed at the second hop.** A's pad favors B; B's pad favors C.
   C is a dead address (bind-then-drop); E answers (not chosen); D is not
   chosen. B observes `Failed` on C and applies the `exp(-0.1)` penalty
   to C's slot; B writes the local B request back unanswered. A reads a
   `Message::Request` with `answer: None` and classifies B as `Forwarded`
   (1.0, effectively unchanged), not `Failed`. The response is A/B with
   `answer: None`. The test asserts the A/B order, the absent answer, the
   expected A choice (B) and B choice (C), B's chosen/other ratio
   (~`exp(-0.1)`), A's chosen/other ratio (~1.0), and that D/E are
   absent. This is the important asymmetry: the failure is observed by B,
   not by A, because A never attempted the failed connect.

## Assertion boundaries

- Keep the `Arc<Mutex<Engine>>` clones for A and B outside `serve_on`;
  snapshot both pre-send pads; after `send` returns, read both pads; then
  abort the servers. The observations happen before the responses are
  relayed, so both are visible after `send` returns in the normal path.
- The first `neighbors.len()` slots at A and B are routing slots; the
  rest are normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at each node, not the non-chosen slot's absolute
  pre-send value (normalization can rescale it). Use f32-relative
  tolerance; the 0416 values are f64 derivations and the code stores
  `f32`.
- The `Answered`/`Failed` ratios are `exp(0.1)`/`exp(-0.1)`; the
  `Forwarded` case is ~1.0 on an already normalized/floored pad. The
  floor (0.01) should not bind in these one-hop-per-node cases; floor/
  recovery belongs to 0407.
- Assert the response answer, the contribution node sequence, and the
  absence of the non-chosen leaves (D/E). For the `Forwarded` scenarios,
  the response should have only the origin and the chosen forwarder(s)
  with no answer; for the second-hop `Failed` scenario, the response
  should have A/B with no answer, even though the failure was B's
  attempt to reach C.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the two choices, the chosen-slot updates at both
  nodes, the non-chosen non-contact/non-multiplication, and the
  `Answered`/`Forwarded`/`Failed` classification at each hop. It would
  not prove a longer chain with choices at every node, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419), or `Forwarded` propagation beyond the hops in the
  test. It would not replace 0407's unit tests/convergence or 0420's
  one-choice scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order, the
  `forward_and_observe` classification, the one-neighbor current tests,
  and the absence of a two-choice multi-hop test.
- **Documented intent:** the `route`/`observe_hop`/`forward_and_observe`
  comments about weighted preference, the floor/exploration guarantee,
  and the carrier being the only learning signal.
- **Proposed:** the 2x2 scenarios, the fixed-source/expected-route
  control, the two-engine snapshot/read-after-response pattern, and the
  assertions. None of this is present in the source repository; the
  source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make both seeds reproducible; that the non-chosen
  slots are not multiplied by the outcome (normalization may rescale
  them); that the expected choices can be computed from the pre-forward
  pads and the contribution chain values; that the second-hop failure is
  observed by B and appears to A as `Forwarded`; and that the scenarios
  are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the exact
  pads/fixed sources; whether to assert only the first two slots or all
  32; whether to add a third choice or a longer chain; whether the
  `Forwarded` scenario should use `NoRoute` or `TooManyHops` (both
  produce an unanswered request; `NoRoute` is simpler); and whether the
  source repo should adopt the pattern. No test/engine/server/client/
  database was run.

## Change since 0420

No source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0421 documents the
multi-hop multi-choice pad/route test named by 0420's next investigation
as a Proposed, test-only design and does not supersede 0413/0416/0418/
0420. The source repository is not modified; no test/engine/server/
client/database was run.

## Next investigation

Named next file/symbol: the concrete typed-refusal client design from
0419, using `oag_api::transfer::fetch_and_verify`/`TransferError`/
`peer_fetch` for the base error/status surface and the engine's
`Engine::handle`/`HandleOutcome`/`socket::send_with` for the refusal
envelope. The second mechanism is a longer multi-hop/multi-choice pad/route
test (three multi-choice nodes, or a chain that exercises choices at every
node), using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and
`socket::forward_and_observe`. The 2x2 design is closed as documentation;
the next mechanism is the typed-refusal client design or a longer
multi-hop/multi-choice test.
