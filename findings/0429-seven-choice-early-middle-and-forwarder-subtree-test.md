# 0429 — Proposed seven-choice / early-middle-choice and non-chosen forwarder-subtree pad/route test

## Claim

0428 documents the six-choice chain and proposed a middle-choice
`Failed` at C (the third of six) and a `Forwarded` at E (the fifth of
six). The next gap is a **seven-choice chain with an earlier
middle-choice failure and a non-chosen forwarder subtree**. A chooses B/X1, B chooses C/X2, C
chooses D/X3, D chooses E/X4, E chooses F/X5, F chooses G/X6, and G
chooses H/X7, with H the leaf. The new cases are a **middle-choice
`Failed` at B** (B's chosen C is a dead forwarder, so B observes
`Failed` and the response stops at B: A/B, no answer, no C/H) and a
**non-chosen forwarder subtree at C** (C's chosen D is the live path,
while its non-chosen X3 is a forwarder to an answerer Z, so the route
choice must prune the entire X3/Z subtree). A full seven-choice
Answered chain proves the longer chain. The source has no such test;
the design is Proposed and the source repo is not modified.

## Why it matters

0428 documents a proposed middle-choice `Failed` at C, the third of
six choices, and a proposed `Forwarded` at E, the fifth of six. The
next gap is earlier:
a `Failed` at B, the second choice, where the response stops after only
A/B and the upstream A sees `Forwarded` while B observes `Failed` on the
dead forwarder C. That would prove the classification at the second
choice, not just the third or later, and would show the contribution
sequence can stop almost immediately when the chosen forwarder is dead.

The non-chosen forwarder subtree is a separate gap. 0420–0428 use
non-chosen neighbors that are answerers or leaves; not contacting them
is easy to observe, but it does not test whether the route choice prunes
a **viable multi-hop branch**. If C's non-chosen X3 is a forwarder to
Z and Z answers, X3/Z is a legitimate alternative path. The test would
prove C chooses D over X3, the response contains the chosen path
A/B/C/D/E/F/G/H and not X3/Z, and the non-chosen forwarder's subtree is
not contacted at all. That is a stronger route-choice assertion than a
non-chosen leaf, because the alternative could have answered if chosen.

The full seven-choice Answered chain would prove the chosen-slot updates
at A–G and the non-chosen non-contact across seven choices, not just six
or fewer. It would not prove an eighth-choice or longer chain,
convergence/recovery (0407), pad persistence, the client policy
(0417/0419/0422/0424/0426), or `Forwarded` propagation beyond the
tested hops.

## The seven-choice path

Topology:

- A (origin) has neighbors B and X1; its pad favors B.
- B has neighbors C and X2; its pad favors C.
- C has neighbors D and X3; its pad favors D.
- D has neighbors E and X4; its pad favors E.
- E has neighbors F and X5; its pad favors F.
- F has neighbors G and X6; its pad favors G.
- G has neighbors H and X7; its pad favors H.
- H is the chosen leaf; X1–X7 are non-chosen answerers (or leaves)
  that must not appear in the response when the choices are correct.

The pads at A–G are independent 32-slot pads; only the first two slots
are routing slots at each node. The test keeps the relevant
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts the servers. The observations happen before the
responses are relayed, so all relevant pads are visible after the final
response in the normal path.

The expected choices are computed with `route` from the pre-forward pads
and the relevant contribution chain values:

- A's seed is the chain value of A's own contribution (first in the
  response).
- B's seed is the chain value of B's own contribution (second).
- C's seed is the chain value of C's own contribution (third).
- D's seed is the chain value of D's own contribution (fourth).
- E's seed is the chain value of E's own contribution (fifth).
- F's seed is the chain value of F's own contribution (sixth).
- G's seed is the chain value of G's own contribution (seventh) for the
  cases that reach G.

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, D at
C, E at D, F at E, G at F, and H at G. The test should not assume the
first neighbor is chosen; it should assert the computed choice. In the
middle-choice Failed at B, B's computed choice must be C, not X2. In the
non-chosen forwarder subtree at C, C's computed choice must be D, not
X3. If `route` says X2 or X3, the pad/fixed source is wrong and the
case would not test the chosen-path classification or the subtree
pruning.

### Base seven-choice scenarios (0428 pattern extended)

- **Answered:** A chooses B, B chooses C, C chooses D, D chooses E, E
  chooses F, F chooses G, G chooses H; H answers `"answer-from-h"`;
  X1–X7 answer but are not chosen. Response A/B/C/D/E/F/G/H with
  `answer == "answer-from-h"`. A observes B `Answered`, B observes C
  `Answered`, C observes D `Answered`, D observes E `Answered`, E
  observes F `Answered`, F observes G `Answered`, and G observes H
  `Answered`; A's B slot, B's C slot, C's D slot, D's E slot, E's F
  slot, F's G slot, and G's H slot each gain `exp(0.1)`. X1–X7 are not
  contacted. Chosen/other ratios at A–G are ~`exp(0.1)`; means ~1.0.
  X1–X7 slots are not multiplied, though normalization may rescale
  them.
- **Forwarded at the last choice:** A–G choose B/C/D/E/F/G/H; H has no
  neighbors and a `None` resolver, so H returns `NoRoute` with
  `answer: None`; X7 answers but is not chosen; X1–X6 are non-chosen.
  H relays unanswered to G; G observes H `Forwarded` (1.0, effectively
  unchanged on the already normalized/floored pad); G relays to F; F
  observes G `Forwarded` (1.0); F relays to E; E observes F
  `Forwarded` (1.0); E relays to D; D observes E `Forwarded` (1.0);
  D relays to C; C observes D `Forwarded` (1.0); C relays to B; B
  observes C `Forwarded` (1.0); B relays to A; A observes B `Forwarded`
  (1.0). Response A/B/C/D/E/F/G/H with `answer: None` (H's
  contribution is present because H refused). X1–X7 are not contacted.
  Chosen/other ratios at A–G are ~1.0; the pads are effectively
  unchanged on the already normalized/floored pad. The refusing H is in
  the response; every upstream hop is `Forwarded`.
- **Failed at the last choice:** A–G choose B/C/D/E/F/G/H; H is a dead
  address (bind-then-drop); X7 answers but is not chosen; X1–X6 are
  non-chosen. G's connect to H fails, so G observes `Failed` on H and
  applies `exp(-0.1)` to H's slot; G writes the local
  A/B/C/D/E/F/G request back unanswered. F observes G `Forwarded`
  (1.0, not `Failed`); E/D/C/B/A observe `Forwarded` (1.0). Response
  A/B/C/D/E/F/G with `answer: None`; H is not in the contributions
  because the connection failed. X1–X7 are not contacted. G's
  chosen/other ratio is ~`exp(-0.1)`; F/E/D/C/B/A's chosen/other
  ratios are ~1.0. The last choice observes the failed connect; the
  upstream sees `Forwarded`; the Failed response stops at G, unlike the
  Forwarded scenario where H is present.

These base scenarios are the 0428 pattern extended by one choice. They
would prove the seven choices, the chosen-slot updates at A–G, the
non-chosen non-contact/non-multiplication, and the classification at
the last choice plus the upstream `Forwarded` no-ops. They do not close
the early middle-choice `Failed` at B or the non-chosen forwarder
subtree at C.

### Scenario 4 — seven-choice middle-choice Failed at B (the new early case)

- A chooses B, B chooses C; **C is a dead forwarder** (bind-then-drop),
  and C's intended D is not started. D/E/F/G/H are not reached.
  X1 is non-chosen; X2 is B's non-chosen neighbor and is not contacted;
  X3–X7 are not contacted because C/D/E/F/G/H are not reached.
- The expected choices are B at A and C at B. B's computed choice must
  be C, not X2.
- B's connect to C fails, so B observes `Failed` on C and applies
  `exp(-0.1)` to C's slot; B writes the local A/B request back
  unanswered.
- A observes B `Forwarded` (1.0, not `Failed`).
- The response is A/B with `answer: None`; C/D/E/F/G/H are not in the
  contributions because B's connect to C failed. X1 is not contacted.
  B's chosen/other ratio is ~`exp(-0.1)`; A's chosen/other ratio is
  ~1.0.
- The asymmetry is the point: the failure is observed by B, the second
  choice, while A only sees a forwarded unanswered response; the Failed
  response stops at B, before C. This is the seven-choice counterpart
  of 0428's middle-choice Failed at C and of 0415's
  unreachable-next-hop test. It would prove the `Failed` classification
  at the second choice, the chosen-slot penalty at B, the upstream
  `Forwarded` no-op, the contribution sequence stopping at B, and the
  non-chosen non-contact/non-multiplication. It would not prove an
  eighth-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops.

### Scenario 5 — seven-choice non-chosen forwarder subtree at C (the new pruning case)

- A chooses B, B chooses C, C chooses D; **D is the live forwarder**
  along the chosen path to E/F/G/H. C's non-chosen **X3 is a forwarder
  to an answerer Z**: X3 has neighbors Z (and perhaps another leaf),
  and Z answers `"answer-from-z"`. C's computed choice must be D, not
  X3. X1–X2 are non-chosen answerers; X4–X7 are non-chosen along the
  chosen path or not started as applicable.
- The chosen path is active: A/B/C/D/E/F/G/H, with H answering
  `"answer-from-h"`. X3/Z are viable alternatives but are not chosen;
  they must not appear in the contributions or be contacted.
- C's chosen/other ratio is ~`exp(0.1)` after D is `Answered` (D is on
  the chosen path); the upstream A/B chosen/other ratios are
  ~`exp(0.1)` as the chosen path is answered. The response is
  A/B/C/D/E/F/G/H with `answer == "answer-from-h"`. X3/Z are not in
  the contributions and are not contacted.
- This proves the route choice prunes a viable forwarder subtree, not
  just a non-chosen leaf: C chose D over X3, the chosen path reached
  H, and the alternative X3/Z was never contacted. It would not prove
  an eighth-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops.

## Assertion boundaries

- For the middle-choice Failed at B, keep the A/B
  `Arc<Mutex<Engine>>` clones outside `serve_on` (C is dead, so there
  is no C engine); snapshot the two pre-forward pads; after `send`
  returns, read both; then abort the servers. Do not abort before the
  reads.
- For the non-chosen forwarder subtree at C, keep the chosen-path
  engines A–H outside `serve_on`; X3/Z are served but not contacted.
  If their pads are asserted, keep their clones outside too, but the
  core assertion is the absence of X3/Z from the contributions and the
  presence of the chosen path. Snapshot the chosen-path pre-forward
  pads A–H; after `send` returns, read them; then abort. Do not abort
  before the reads.
- For the base seven-choice Answered/Forwarded/Failed scenarios, keep
  A–G clones outside for the Answered/Failed-last-choice cases and
  snapshot A–G; for the last-choice Forwarded, H is alive and its pad
  can be snapshotted too, but H's chosen slot is the `Forwarded` no-op;
  the key assertions are A–G.
- Each pad is 32 slots; the first two are routing slots and the rest
  are normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at each choosing node, not the non-chosen slot's
  absolute pre-send value (normalization can rescale it). Use
  f32-relative tolerance; the 0416 values are f64 derivations and the
  code stores `f32`.
- The `Answered`/`Failed` ratios are `exp(0.1)`/`exp(-0.1)`; the
  `Forwarded` case is ~1.0 on an already normalized/floored pad. The
  floor (0.01) should not bind in these one-hop-per-node cases;
  floor/recovery belongs to 0407.
- Assert the response answer, the contribution node sequence, and the
  absence of X1–X7 and unreachable targets. For the Answered case, the
  sequence is A/B/C/D/E/F/G/H with answer H. For the last-choice
  Forwarded case, A/B/C/D/E/F/G/H with no answer. For the last-choice
  Failed case, A/B/C/D/E/F/G with no answer and no H. For the
  middle-choice Failed at B, A/B with no answer and no C/D/E/F/G/H.
  For the non-chosen forwarder subtree, A/B/C/D/E/F/G/H with answer H
  and no X3/Z. The non-chosen X1–X7 and the unreachable X3/Z must not
  appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the seven choices (base), the chosen-slot updates
  at A–G, the non-chosen non-contact/non-multiplication, the last-choice
  classification plus the upstream `Forwarded` no-ops, the early
  middle-choice `Failed` at B with the response stopping at B, and the
  pruning of a viable non-chosen forwarder subtree X3/Z. It would not
  prove an eighth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/0422/
  0424/0426), or `Forwarded` propagation beyond the tested hops. It
  would not replace 0407's unit tests/convergence or 0420/0421/0423/
  0425/0427/0428's one-/two-/three-/four-/five-/six-choice scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification, the one-neighbor current
  tests, and the absence of a seventh-choice, early-middle-choice (B),
  or non-chosen forwarder-subtree multi-hop test. The one-/two-/
  three-/four-/five-/six-choice designs are Proposed, not current
  source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the seven-choice topology, the fixed-source/expected-route
  control, the seven-engine (or two-engine for the middle-choice Failed
  at B, or seven-plus-two-engine for the non-chosen forwarder subtree)
  snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed at B, the non-chosen forwarder subtree, and the
  assertions. None of this is present in the source repository; the
  source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the seven seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that the
  middle-choice failure is observed by B while A sees `Forwarded`; that
  the Failed response stops at B (no C/D/E/F/G/H); that the non-chosen
  forwarder X3/Z is absent while the chosen path is present; and that
  the scenarios are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to add an eighth choice or a longer chain; whether
  the `Forwarded` scenario should use `NoRoute` or `TooManyHops` (both
  produce an unanswered request; `NoRoute` is simpler); whether the
  non-chosen forwarder subtree should use a live answerer Z or a dead
  leaf; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0428

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0429 documents the
seventh-choice/early-middle-choice and non-chosen forwarder-subtree
multi-hop/multi-choice pad/route test named by 0428's next investigation
as a Proposed, test-only design and does not supersede 0413/0416/0418/
0420/0421/0422/0423/0424/0425/0426/0427/0428. The source repository
is not modified; no test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: an eighth-choice or longer chain with an even
earlier middle-choice classification, a non-chosen forwarder subtree at
another position, or a client-policy implementation if the source team
adopts the proposed 0426 harness, using `Engine::route`/`Engine::
handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the
chain cases and the test-only `decide`/`Action`/stub transport for the
policy case. The seventh-choice/early-middle-choice and non-chosen
forwarder-subtree design is closed as documentation; the next mechanism
is a longer chain, another pruning position, or an adopted client-policy
implementation.
