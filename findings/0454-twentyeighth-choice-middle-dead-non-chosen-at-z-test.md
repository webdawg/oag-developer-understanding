# 0454 — Proposed twenty-eighth-choice chain with a middle dead non-chosen at Z

## Claim

0451 proved a middle dead non-chosen at W (the twenty-third choice) in
a twenty-fifth-choice chain; 0452 proved one at X (the twenty-fourth
choice) in a twenty-sixth-choice chain. The next gap is the same
distinction at a later position in a longer chain: a **twenty-eighth-
choice chain** A->B->...->AB->AC, with AC the leaf and X1–X28
non-chosen answerers, where **Z (the twenty-sixth choice)** neighbors
AA (the chosen live forwarder to AB) and X26 (a dead non-chosen). Z's
pad favors AA; Z never contacts X26; the chosen path
A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC is active
and AC answers. The response is A..AC with AC's answer and no X26. The
design is Proposed; the source repo is not modified.

## Why it matters

0439/0440 proved the dead non-chosen avoidance at the origin and at a
middle position in a short chain; 0441 proved it at M (the thirteenth
choice) in a sixteen-choice chain; 0442 proved it at O (the fifteenth
choice) in a seventeen-choice chain; 0451 proved it at W (the
twenty-third choice) in a twenty-fifth-choice chain; 0452 proved it at
X (the twenty-fourth choice) in a twenty-sixth-choice chain. They did
not show the avoidance at the twenty-sixth choice in a twenty-eighth-
choice chain. A twenty-eighth-choice chain with a dead non-chosen at
Z would prove the avoidance is stable as the chain lengthens and as
the dead non-chosen moves deeper: the origin and every
upstream/downstream node observe the chosen `Answered` hops, Z observes
AA `Answered` and does not contact X26, and the response includes the
full A..AC chain and AC's answer.

It also distinguishes the case from 0415's dead **chosen** neighbor
and from the 0429–0453 middle-`Failed` scenarios, where the chosen
dead forwarder stops the chain. Here X26 is non-chosen and dead, so
the chain does not stop; it continues through AA/AB/AC. The 0420–0437
chain designs used live non-chosen answerers or forwarder subtrees;
0441 used a dead non-chosen at M in a sixteen-choice chain; 0442 used
one at O in a seventeen-choice chain; 0451 used one at W in a
twenty-fifth-choice chain; 0452 used one at X in a twenty-sixth-choice
chain; this is the later-position dead non-chosen in a twenty-eighth-
choice chain.

## The twenty-eighth-choice path

Topology:

- A (origin) has neighbors B and X1; A's pad favors B.
- B has neighbors C and X2; B's pad favors C.
- C has neighbors D and X3; C's pad favors D.
- D has neighbors E and X4; D's pad favors E.
- E has neighbors F and X5; E's pad favors F.
- F has neighbors G and X6; F's pad favors G.
- G has neighbors H and X7; G's pad favors H.
- H has neighbors I and X8; H's pad favors I.
- I has neighbors J and X9; I's pad favors J.
- J has neighbors K and X10; J's pad favors K.
- K has neighbors L and X11; K's pad favors L.
- L has neighbors M and X12; L's pad favors M.
- M has neighbors N and X13; M's pad favors N.
- N has neighbors O and X14; N's pad favors O.
- O has neighbors P and X15; O's pad favors P.
- P has neighbors Q and X16; P's pad favors Q.
- Q has neighbors R and X17; Q's pad favors R.
- R has neighbors S and X18; R's pad favors S.
- S has neighbors T and X19; S's pad favors T.
- T has neighbors U and X20; T's pad favors U.
- U has neighbors V and X21; U's pad favors V.
- V has neighbors W and X22; V's pad favors W.
- W has neighbors X and X23; W's pad favors X.
- X has neighbors Y and X24; X's pad favors Y.
- Y has neighbors Z and X25; Y's pad favors Z.
- Z has neighbors **AA (live)** and **X26 (dead)**; Z's pad favors AA.
- AA has neighbors AB and X27; AA's pad favors AB.
- AB has neighbors AC and X28; AB's pad favors AC.
- AC is the live leaf and answers `"answer-from-ac"`.
- X1–X25 and X27–X28 are non-chosen live answerers/leaves as
  applicable; X26 is a dead address, not an engine.

The pads at A..AB are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..AC
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..Z
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. AC's pad can be snapshotted too, but AC has no
neighbors and answers, so its pad is not routing-relevant. X26 is not
an engine; it is only a dead address in Z's neighbor list.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ...,
Z's is Z's own (twenty-sixth), AA's is AA's own (twenty-seventh), and
AB's is AB's own (twenty-eighth); AC has no forwarding choice. Fixed
`RandomSource` values make the seeds reproducible; the test can also
keep the real source and compute the choices from the response's
contribution chain values. The pads/fixed sources should be chosen (or
verified with `route`) so the expected choices are B at A, C at B,
D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J,
L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R,
T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, and
AB at AA. The test should not assume the first neighbor is chosen; it
should assert the computed choice. If `route` says X26 at Z, the
pad/fixed source is wrong and the case would not be a dead non-chosen
avoidance.

### Base twenty-eighth-choice scenarios (0452 pattern extended)

The base cases are the 0452 twenty-sixth-choice pattern extended by
AA->AB->AC: the Answered chain A->...->AC with AC answering and
X1–X28 not chosen; the last-choice Forwarded chain with AC having no
neighbors/`None` resolver and returning `NoRoute`, so AC is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with AC dead, so AB observes `Failed` on AC, penalizes
AC's slot, writes the local A..AB request back, and the response
stops at AB with no AC. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X28 and unreachable targets. These base scenarios would prove the
twenty-eight nominal choices, the chosen-slot updates at A..AB, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the middle dead non-chosen at Z.

### Scenario 4 — twenty-eighth-choice middle dead non-chosen at Z (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z;
  **Z chooses AA, not X26**; AA chooses AB, AB chooses AC; AC answers.
  X1–X25 and X27–X28 are non-chosen live answerers/leaves; X26 is
  dead and is not contacted.
- The expected choices are ... Y chooses Z, and Z chooses AA. Z's
  computed choice must be AA, not X26.
- Z's `forward_and_observe` to AA reads AA's response, which after
  AA/AB/AC carries `answer == "answer-from-ac"`; it classifies AA as
  `Answered`, calls `observe_hop(AA, Answered)`, and relays. Z's X26
  slot is not multiplied because X26 was never contacted; normalization
  may rescale it. AA's X27 slot is not multiplied (not chosen); AB's
  X28 slot is not multiplied (not chosen). The chosen/other ratios at
  A..AB are ~exp(0.1) for their chosen slots; the non-chosen slots are
  not multiplied, though normalization can rescale them.
- The response to the client is the original request with twenty-nine
  contributions (A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC),
  `answer == "answer-from-ac"`, and no X26. The observed hops are the
  chosen path only; Z's X26 slot is not multiplied and no X26
  contribution appears. No `Failed` is observed at any hop, because
  the dead X26 was never contacted. The response is the full chain,
  so the chain did not stop at the dead non-chosen.
- The key contrast with 0452: 0452 had a dead non-chosen at X (the
  twenty-fourth choice) in a twenty-sixth-choice chain. Here the dead
  non-chosen is at Z (the twenty-sixth choice) in a twenty-eighth-
  choice chain. The response is the full A..AC chain with AC's answer;
  X26 is absent; there is no `Failed`. This would prove the dead
  non-chosen avoidance at a later position in a longer chain, the
  chosen path's completion, the absence of a `Failed` at any hop, and
  the X26 non-contact/non-multiplication. It would not prove a dead
  non-chosen at another position, a middle `Failed`, a twenty-ninth-
  choice or longer chain, convergence/recovery (0407), pad persistence,
  or the client policy (0417/0419/0422/0424/0426). It would not
  replace 0441/0442/0451/0452/0453 or 0443–0450.

## Assertions

- Keep the A..AC `Arc<Mutex<Engine>>` clones outside `serve_on`. X26 is a
  dead address, not an engine; there is no X26 clone. Snapshot the
  A..Z pre-forward pads (and optionally AC's pad); after `send` returns,
  read the A..Z pads; then abort. Do not abort before the reads. If the
  test wants to assert non-contact, it can keep an X26 clone outside
  only if the dead address is actually an engine; otherwise X26 is
  just an address and the response absence is the main check.
- The first two slots at A..AB are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..AB (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Answered`
  chosen/other ratios are ~exp(0.1); the upstream ratios are ~1.0
  (the chosen path is `Answered` at every hop); the floor (0.01)
  should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC, the answer is
  `"answer-from-ac"`, and X26 is absent. If the sequence includes X26,
  the pad/fixed source did not choose the intended live AA or the test
  did not isolate the intended non-chosen; the case is invalid. If
  Z's chosen/other ratio is not ~exp(0.1), the live AA was not the
  chosen neighbor or the pad logic differs from the inspected source;
  stop and re-check the source, not the test's arithmetic. If any
  upstream ratio is not ~1.0, an upstream observed `Failed` or a
  different classification instead of the expected `Answered`, which
  would mean the dead X26 was contacted or the path differs from the
  inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response is a 28-hop answered path,
  so a client timeout should comfortably exceed 28 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove Z chooses live AA over dead X26, X26 is not
  contacted and receives no `Failed` observation, the chosen path
  A..AC answers, the response is A..AC with AC's answer and no X26,
  Z's chosen/other is ~exp(0.1) with the X26 slot not multiplied
  (normalization may rescale it), and the upstream ~1.0. It would not
  prove a dead non-chosen at another position, a middle `Failed`, a
  twenty-ninth-choice or longer chain, convergence/recovery (0407),
  pad persistence, the client policy (0417/0419/0422/0424/0426), or a
  dead **chosen** neighbor (0415 covers the origin; the 0429–0453
  middle-`Failed` designs cover chosen dead forwarders at later
  positions). It would not replace 0441/0442/0451/0452/0453 or
  0443–0450.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0441/0442/0451/0452 dead non-chosen
  cases (Proposed, not current source tests), and the absence of a
  twenty-eighth-choice middle dead non-chosen at Z. The 0420–0437
  chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the twenty-eighth-choice topology, the
  fixed-source/expected-route control, the twenty-eight-engine
  snapshot/read-after-response pattern (the A..AC clones outside; X26
  is a dead address, not an engine), the dead non-chosen at Z, and
  the assertions. None of this is present in the source repository;
  the source repo is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..AC seeds reproducible; that the
  non-chosen X26 slot is not multiplied (normalization may rescale it);
  that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that Y..AB choose the chosen path and
  Z chooses AA (live) over X26 (dead); that Z observes `Answered` on
  AA and every upstream observes `Answered`; that the response is A..AC
  with AC's answer and no X26; and that the scenario is deterministic
  with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a dead non-chosen at Z only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0453

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0454 documents the
twenty-eighth-choice chain with a middle dead non-chosen at Z (X26
dead; the chosen path AA/AB/AC live). It extends 0453 from a middle
`Failed` at Y (the twenty-fifth choice) in a twenty-seventh-choice
chain to a dead non-chosen at Z (the twenty-sixth choice) in a
twenty-eighth-choice chain, the later-position dead non-chosen branch
named by 0453's next investigation. It does not supersede 0413/0416/
0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/
0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/
0445/0446/0447/0448/0449/0450/0451/0452/0453. The source repository
is not modified; no test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: a twenty-ninth-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, a dead non-chosen neighbor at another position, or a
client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain/
classification cases and the test-only `decide`/`Action`/stub transport
for the policy case. The twenty-eighth-choice dead non-chosen design
is closed as documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.
