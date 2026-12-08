# 0430 — Proposed eighth-choice / origin-B forwarder-subtree pruning test

## Claim

0429 documented the seventh-choice chain with a middle-choice `Failed`
at B and a non-chosen forwarder subtree at C. The next gap is the
**origin and second-choice pruning**: an eighth-choice chain A chooses
B/X1, B chooses C/X2, C chooses D/X3, D chooses E/X4, E chooses F/X5,
F chooses G/X6, G chooses H/X7, and H chooses I/X8, with I the leaf.
The new cases are a non-chosen forwarder subtree at **A** (A's chosen
B is the live path, while A's non-chosen X1 is a forwarder to answerer
Z1) and at **B** (B's chosen C is the live path, while B's non-chosen
X2 is a forwarder to answerer Z2). The chosen path
A/B/C/D/E/F/G/H/I is active and I answers; X1/Z1 and X2/Z2 are viable
alternatives that must not be contacted. A full eighth-choice Answered
chain proves the chosen-slot updates at A–H. The source has no such
test; the design is Proposed and the source repo is not modified.

## Why it matters

0429 covered the non-chosen forwarder subtree at C, the third choice.
The next positions are A (the origin) and B (the second choice), where
pruning is even more consequential: A is the entry point and B is the
first hop. If A's non-chosen X1 is a forwarder to Z1 and Z1 answers,
X1/Z1 is a legitimate alternative entry; if B's non-chosen X2 is a
forwarder to Z2 and Z2 answers, X2/Z2 is a legitimate alternative at
the first hop. The test would prove the route choice at A and B
excludes entire forwarder subtrees, not just non-chosen leaves, and
that the chosen path is the one that reaches I.

The full eighth-choice Answered chain would prove the chosen-slot
updates at A–H and the non-chosen non-contact across eight choices, not
just seven or fewer. It would not prove a ninth-choice or longer chain,
convergence/recovery (0407), pad persistence, the client policy
(0417/0419/0422/0424/0426), or `Forwarded` propagation beyond the
tested hops.

## The eighth-choice path

Topology:

- A (origin) has neighbors B and X1; its pad favors B.
- B has neighbors C and X2; its pad favors C.
- C has neighbors D and X3; its pad favors D.
- D has neighbors E and X4; its pad favors E.
- E has neighbors F and X5; its pad favors F.
- F has neighbors G and X6; its pad favors G.
- G has neighbors H and X7; its pad favors H.
- H has neighbors I and X8; its pad favors I.
- I is the chosen leaf; X1–X8 are non-chosen answerers (or leaves)
  that must not appear in the response when the choices are correct.
  In the pruning case, X1 is a forwarder to Z1 and X2 is a forwarder
  to Z2; Z1 and Z2 answer.

The pads at A–H are independent 32-slot pads; only the first two slots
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
- G's seed is the chain value of G's own contribution (seventh).
- H's seed is the chain value of H's own contribution (eighth) for the
  cases that reach H.

Fixed `RandomSource` values make the seeds reproducible; the test can
also keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B, D at
C, E at D, F at E, G at F, H at G, and I at H. The test should not
assume the first neighbor is chosen; it should assert the computed
choice. In the pruning case, A's computed choice must be B, not X1,
and B's computed choice must be C, not X2. If `route` says X1 or X2,
the pad/fixed source is wrong and the case would not test the pruning.

### Base eight-choice scenarios (0429 pattern extended)

- **Answered:** A chooses B, B chooses C, C chooses D, D chooses E, E
  chooses F, F chooses G, G chooses H, H chooses I; I answers
  `"answer-from-i"`; X1–X8 answer but are not chosen. Response
  A/B/C/D/E/F/G/H/I with `answer == "answer-from-i"`. A observes B
  `Answered`, B observes C `Answered`, C observes D `Answered`, D
  observes E `Answered`, E observes F `Answered`, F observes G
  `Answered`, G observes H `Answered`, and H observes I `Answered`;
  A's B slot, B's C slot, C's D slot, D's E slot, E's F slot, F's G
  slot, G's H slot, and H's I slot each gain `exp(0.1)`. X1–X8 are not
  contacted. Chosen/other ratios at A–H are ~`exp(0.1)`; means ~1.0.
  X1–X8 slots are not multiplied, though normalization may rescale
  them.
- **Forwarded at the last choice:** A–H choose B/C/D/E/F/G/H/I; I has
  no neighbors and a `None` resolver, so I returns `NoRoute` with
  `answer: None`; X8 answers but is not chosen; X1–X7 are non-chosen.
  I relays unanswered to H; H observes I `Forwarded` (1.0, effectively
  unchanged on the already normalized/floored pad); H relays to G; G
  observes H `Forwarded` (1.0); G relays to F; F observes G
  `Forwarded` (1.0); F relays to E; E observes F `Forwarded` (1.0);
  E relays to D; D observes E `Forwarded` (1.0); D relays to C; C
  observes D `Forwarded` (1.0); C relays to B; B observes C
  `Forwarded` (1.0); B relays to A; A observes B `Forwarded` (1.0).
  Response A/B/C/D/E/F/G/H/I with `answer: None` (I's contribution is
  present because I refused). X1–X8 are not contacted. Chosen/other
  ratios at A–H are ~1.0; the pads are effectively unchanged on the
  already normalized/floored pad. The refusing I is in the response;
  every upstream hop is `Forwarded`.
- **Failed at the last choice:** A–H choose B/C/D/E/F/G/H/I; I is a
  dead address (bind-then-drop); X8 answers but is not chosen; X1–X7
  are non-chosen. H's connect to I fails, so H observes `Failed` on I
  and applies `exp(-0.1)` to I's slot; H writes the local
  A/B/C/D/E/F/G/H request back unanswered. G observes H `Forwarded`
  (1.0, not `Failed`); F/E/D/C/B/A observe `Forwarded` (1.0). Response
  A/B/C/D/E/F/G/H with `answer: None`; I is not in the contributions
  because the connection failed. X1–X8 are not contacted. H's
  chosen/other ratio is ~`exp(-0.1)`; G/F/E/D/C/B/A's chosen/other
  ratios are ~1.0. The last choice observes the failed connect; the
  upstream sees `Forwarded`; the Failed response stops at H, unlike the
  Forwarded scenario where I is present.

These base scenarios are the 0429 pattern extended by one choice. They
would prove the eight choices, the chosen-slot updates at A–H, the
non-chosen non-contact/non-multiplication, and the classification at
the last choice plus the upstream `Forwarded` no-ops. They do not close
the origin/B pruning of viable forwarder subtrees.

### Scenario 4 — eighth-choice origin/B non-chosen forwarder subtrees (the new pruning case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I; **I answers
  `"answer-from-i"`**. A's non-chosen **X1 is a forwarder to Z1**,
  and Z1 answers `"answer-from-z1"`; B's non-chosen **X2 is a
  forwarder to Z2**, and Z2 answers `"answer-from-z2"`. X3–X8 are
  non-chosen answerers/leaves as applicable.
- A's computed choice must be B, not X1. B's computed choice must be
  C, not X2. The chosen path is active: A/B/C/D/E/F/G/H/I.
- X1/Z1 and X2/Z2 are viable alternatives: if chosen, the request
  could have gone through X1/Z1 or X2/Z2. They must not appear in the
  contributions and must not be contacted. The response is
  A/B/C/D/E/F/G/H/I with `answer == "answer-from-i"`; X1/Z1 and
  X2/Z2 are absent.
- A's chosen/other ratio is ~`exp(0.1)` after B is `Answered`; B's is
  ~`exp(0.1)` after C is `Answered`; the upstream A/B chosen/other
  ratios are ~`exp(0.1)` as the chosen path is answered. The test
  proves the route choice prunes viable forwarder subtrees at the
  origin and at the second choice: A chose B over X1, B chose C over
  X2, the chosen path reached I, and X1/Z1/X2/Z2 were never contacted.
  It would not prove a ninth-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops.

## Assertion boundaries

- For the origin/B pruning case, keep the chosen-path engines A–I
  outside `serve_on`; X1/Z1 and X2/Z2 are served but not contacted.
  If their pads are asserted, keep their clones outside too, but the
  core assertion is the absence of X1/Z1 and X2/Z2 from the
  contributions and the presence of the chosen path. Snapshot the
  chosen-path pre-forward pads A–I; after `send` returns, read them;
  then abort. Do not abort before the reads.
- For the base eight-choice Answered/Forwarded/Failed scenarios, keep
  A–H clones outside for the Answered/Failed-last-choice cases and
  snapshot A–H; for the last-choice Forwarded, I is alive and its pad
  can be snapshotted too, but I's chosen slot is the `Forwarded` no-op;
  the key assertions are A–H.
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
  absence of X1–X8 and unreachable targets. For the Answered case, the
  sequence is A/B/C/D/E/F/G/H/I with answer I. For the last-choice
  Forwarded case, A/B/C/D/E/F/G/H/I with no answer. For the
  last-choice Failed case, A/B/C/D/E/F/G/H with no answer and no I.
  For the origin/B pruning case, A/B/C/D/E/F/G/H/I with answer I and
  no X1/Z1/X2/Z2. The non-chosen X1–X8 and the pruning subtrees must
  not appear.
- The existing 50ms sleep is not a readiness barrier. The proposed test
  can use the existing pattern but should not depend on the sleep as a
  guarantee; note the flakiness risk. The source has no readiness API in
  the inspected path.
- The test would prove the eight choices (base), the chosen-slot updates
  at A–H, the non-chosen non-contact/non-multiplication, the last-choice
  classification plus the upstream `Forwarded` no-ops, and the pruning
  of viable forwarder subtrees at A and B (X1/Z1 and X2/Z2 absent)
  while the chosen path is present. It would not prove a ninth-choice
  or longer chain, the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  `Forwarded` propagation beyond the tested hops. It would not replace
  0407's unit tests/convergence or 0420/0421/0423/0425/0427/0428/
  0429's one-/two-/three-/four-/five-/six-/seven-choice scenarios.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification, the one-neighbor current
  tests, and the absence of an eighth-choice or origin/B non-chosen
  forwarder-subtree multi-hop test. The one-/two-/three-/four-/five-/
  six-/seven-choice designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the eight-choice topology, the fixed-source/expected-route
  control, the eight-engine (or eight-plus-four-engine for the two
  pruning subtrees) snapshot/read-after-response pattern, the base
  scenarios, the origin/B pruning case, and the assertions. None of
  this is present in the source repository; the source repo is not
  modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the eight seeds reproducible; that the
  non-chosen slots are not multiplied by the outcome (normalization may
  rescale them); that the expected choices can be computed from the
  pre-forward pads and the contribution chain values; that A chooses B
  over X1 and B chooses C over X2; that the chosen path reaches I; that
  X1/Z1 and X2/Z2 are absent while the chosen path is present; and that
  the scenarios are deterministic with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to add a ninth choice or a longer chain; whether
  the `Forwarded` scenario should use `NoRoute` or `TooManyHops` (both
  produce an unanswered request; `NoRoute` is simpler); whether the
  pruning subtrees should use live answerers Z1/Z2 or dead leaves; and
  whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0429

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0430 documents the
eighth-choice/origin-B non-chosen forwarder-subtree multi-hop/multi-choice
pad/route test named by 0429's next investigation as a Proposed,
test-only design and does not supersede 0413/0416/0418/0420/0421/
0422/0423/0424/0425/0426/0427/0428/0429. The source repository is not
modified; no test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: a ninth-choice or longer chain with pruning at
another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
eighth-choice/origin-B forwarder-subtree design is closed as
documentation; the next mechanism is a longer chain, another pruning
position, or an adopted client-policy implementation.
