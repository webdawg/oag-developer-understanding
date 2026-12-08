# 0457 — Proposed thirty-first-choice chain with a middle Failed at AC

## Claim

0456 put a middle-choice `Failed` at AB (the twenty-eighth choice) in a
thirtieth-choice nominal chain A->B->...->AD->AE, with AE the leaf.
The next gap is a **middle-choice `Failed` at AC (the twenty-ninth
choice) in a thirty-first-choice nominal chain** A->B->...->AE->AF,
with AF the leaf and X1–X31 non-chosen answerers, where AC's chosen
AD is a dead forwarder and AC's non-chosen X29 is a live answerer.
AC's pad favors AD (the chosen dead), not X29; AC's connect to AD
fails, so AC observes `Failed` on AD, penalizes AD's slot, and writes
the local A..AC request back. AB observes AC `Forwarded` (1.0, not
`Failed`), and the upstream nodes observe `Forwarded`. The response is
A..AC with no answer; AD/AF are not in the contributions; X29 is not
contacted. The design is Proposed; the source repo is not modified.

## Why it matters

0436/0437/0443/0444/0445/0446/0447/0448/0449/0450/0453/0455/0456
documented middle-choice `Failed` classifications at M (the eleventh
choice), N (the twelfth choice), O (the fifteenth choice), Q (the
seventeenth choice), S (the nineteenth choice), T (the twentieth
choice), U (the twenty-first choice), V (the twenty-second choice),
W (the twenty-third choice), X (the twenty-fourth choice), Y (the
twenty-fifth choice), AA (the twenty-seventh choice), and AB (the
twenty-eighth choice) in fourteen/fifteen/eighteen/nineteenth/
twentieth/twenty-first/twenty-second/twenty-third/twenty-fourth/
twenty-fifth/twenty-seventh/twenty-ninth/thirtieth-choice nominal chains. They did not
show the classification at the twenty-ninth choice in a thirty-first-
choice nominal chain. A thirty-first-choice chain with a middle
`Failed` at AC would prove the `Failed` classification at a later
position in a longer chain, with the response stopping at AC, the
chosen dead AD absent, the live non-chosen X29 never contacted and not
penalized, and the upstream nodes seeing only `Forwarded`. It would
show the classification is stable as the chain lengthens and as the
failure moves deeper, not just at M/N/O/Q/S/T/U/V/W/X/Y/AA/AB.

It also distinguishes the case from 0415's dead **chosen** neighbor at
the origin, from 0429–0457's middle-`Failed` scenarios (where the
chosen dead stops the chain), and from 0439–0442/0451/0452/0454's dead
**non-chosen** cases (where the chain does not stop). Here the chosen AD
is dead and stops the chain at AC, while X29 is live and non-chosen; the
chain stops because of the chosen failure, not because of the
non-chosen neighbor.

## The thirty-first-choice path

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
- Z has neighbors AA and X26; Z's pad favors AA.
- AA has neighbors AB and X27; AA's pad favors AB.
- AB has neighbors AC and X28; AB's pad favors AC.
- AC has neighbors **AD (dead)** and **X29 (live)**; AC's pad favors AD.
- AD would have neighbors AE and X30; AD is a dead forwarder, and
  AE/AF are not started.
- AE would have neighbors AF and X31; AE is nominal on AD, which is
  not started.
- AF is the leaf. These are nominal only because AD is dead.
- X1–X28 and X30–X31 are non-chosen live answerers/leaves as
  applicable; X29 is AC's live non-chosen, not contacted; AD is a
  dead address, not an engine; X30–X31 are nominal on AD, which is
  not started.

The pads at A..AC are independent 32-slot pads; only the first two
slots are routing slots at each node. The test keeps the A..AC
`Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A..AC
pre-forward pads, sends one request, reads the pads after `send`
returns, then aborts. AD is a dead address, not an engine. X29 is a live
non-chosen answerer; if the test wants to assert non-contact, it can
keep an X29 clone outside and assert no contribution, but the response
absence is the main check. AE/AF are not started because AD is dead.

The expected choices are computed with `route` from the pre-forward
pads and the relevant contribution chain values: A's seed is A's own
contribution (first in the response), B's is B's own (second), ...,
AB's is AB's own (twenty-seventh), and AC's is AC's own
(twenty-ninth). Fixed `RandomSource` values make the seeds
reproducible; the test can also keep the real source and compute the
choices from the response's contribution chain values. The
pads/fixed sources should be chosen (or verified with `route`) so the
expected choices are B at A, C at B, D at C, E at D, F at E, G at F,
H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N,
P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V,
X at W, Y at X, Z at Y, AA at Z, AB at AA, and AC at AB. AC's computed
choice must be AD, the chosen dead forwarder, not X29. The test should
not assume the first neighbor is chosen; it should assert the computed
choice. If `route` says X29 at AC, the pad/fixed source is wrong and
the case would not be a middle `Failed` on the chosen AD.

### Base thirty-first-choice scenarios (0456 pattern extended)

The base cases are the 0456 thirtieth-choice pattern extended by
AE->AF: the Answered chain A->...->AF with AF answering and X1–X31
not chosen; the last-choice Forwarded chain with AF having no
neighbors/`None` resolver and returning `NoRoute`, so AF is in the
response and every upstream hop is `Forwarded`; and the last-choice
Failed chain with AF dead, so AE observes `Failed` on AF, penalizes
AF's slot, writes the local A..AE request back, and the response
stops at AE with no AF. The base chosen/other ratios are ~exp(0.1)
for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice
for Failed with the upstream ~1.0. The base assertions are the
response answer, the contribution sequence, and the absence of
X1–X31 and unreachable targets. These base scenarios would prove the
thirty-first nominal choices, the chosen-slot updates at A..AE, and
the last-choice classification plus the upstream `Forwarded` no-ops;
they do not close the middle `Failed` at AC.

### Scenario 4 — thirty-first-choice middle Failed at AC (the new case)

- A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F
  chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K
  chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P
  chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U,
  U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z,
  Z chooses AA, AA chooses AB, AB chooses AC; **AC chooses AD (dead),
  not X29**; AD's intended AE is not started; AE/AF are not reached.
  X1–X28 and X30–X31 are non-chosen live answerers/leaves as
  applicable; X29 is a live answerer but is not chosen and is not
  contacted. AD is a dead address, not an engine; X30–X31 are nominal
  on AD, which is not started.
- The expected choices are ... AB chooses AC, and AC chooses AD. AC's
  computed choice must be AD, not X29.
- AC's connect to AD fails, so AC observes `Failed` on AD and applies
  `exp(-0.1)` to AD's slot; AC writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC
  request back unanswered. AB observes AC `Forwarded` (1.0, not
  `Failed`); AB observes AC `Forwarded` (1.0, not `Failed`); AA
  observes AB `Forwarded`; Z observes AA `Forwarded`; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0). (The chosen path's AB is a live forwarder
  to AC; it observes `Forwarded`, not `Failed`.)
- The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC with `answer: None`;
  AD/AE/AF are not in the contributions because AC's connect to AD failed.
  X29 is not contacted. AC's chosen/other ratio is ~`exp(-0.1)`;
  AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0.
- The key contrast with 0456: 0456 had the `Failed` at AB (the
  twenty-eighth choice) in a thirtieth-choice nominal chain. Here
  the `Failed` is at AC (the twenty-ninth choice) in a thirty-first-
  choice nominal chain. The response stops at AC, before AD; the live
  non-chosen X29 is not contacted and not penalized. The failure is
  observed by AC, the twenty-ninth choice, while AB..A only see
  `Forwarded`; the `Failed` response stops at AC. This would prove the
  `Failed` classification at a later non-final choice, the chosen-slot
  penalty at AC, the upstream `Forwarded` no-ops, the contribution
  sequence stopping at AC, and the non-chosen live X29
  non-contact/non-multiplication. It would not prove a
  thirty-two-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond the
  tested hops.

## Assertions

- Keep the A..AC `Arc<Mutex<Engine>>` clones outside `serve_on`. AD is a
  dead address, not an engine; there is no AD clone. Snapshot the A..AC
  pre-forward pads; after `send` returns, read A..AC; then abort. Do not
  abort before the reads. X29 is a live non-chosen answerer; if the
  test keeps an X29 clone outside, it can assert no X29 contribution
  and no `Failed` observation for X29, but the response absence is the
  main check. AE/AF are not started because AD is dead.
- The first two slots at A..AC are routing slots; the rest are
  normalization padding. Assert the chosen/other ratio and the
  whole-pad mean at A..AC (each chosen slot vs its non-chosen slot or
  padding), not the non-chosen slot's absolute pre-send value
  (normalization can rescale it). Use f32-relative tolerance; the code
  stores `f32` and 0416's values are f64 derivations. The `Failed` ratio
  at AC is `exp(-0.1)`; the `Forwarded` upstream ratios are ~1.0; the
  floor (0.01) should not bind; floor/recovery belongs to 0407.
- Assert the response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC, the answer is `None`, and
  AD/AE/AF and X29 are absent. If the sequence includes AD or X29, the
  pad/fixed source did not choose the intended dead AD or the test did
  not isolate the intended non-chosen; the case is invalid. If AC's
  chosen/other ratio is not ~`exp(-0.1)`, the dead AD was not the chosen
  neighbor or the pad logic differs from the inspected source; stop and
  re-check the source, not the test's arithmetic. The upstream ~1.0
  ratios should hold; if an upstream ratio is not ~1.0, the upstream
  observed `Failed` instead of `Forwarded`, which would mean the
  failure path differs from the inspected source.
- The existing 50ms sleep is not a readiness barrier. The proposed
  test can use the existing pattern but should not depend on the sleep
  as a guarantee; note the flakiness risk. The source has no readiness
  API in the inspected path. The response stops at AC (29 hops), so a
  client timeout should comfortably exceed 29 hops; the current
  `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall request
  deadline. The source has no overall request deadline in the inspected
  path.
- The test would prove AC chooses dead AD over live X29, AD is not
  contacted successfully and receives a `Failed` observation, X29 is
  not contacted and receives no `Failed` observation, AB..A observe
  `Forwarded` (1.0), the response is A..AC with no answer, AD/AE/AF and
  X29 are absent, and AC's chosen/other ratio is ~`exp(-0.1)` with the
  upstream ~1.0. It would not prove a thirty-two-choice or longer
  chain, convergence/recovery (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or a dead **non-chosen** at AC
  (0442 covers dead non-chosen at O; a dead non-chosen at AC would be
  a different case). It would not replace 0436/0437/0443–0456 or
  0439–0442.

## Labels

- **Implemented:** the per-node `route`/`handle`/`observe_hop` order,
  the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), the 0436/0437/0443–0456 middle-`Failed`
  pattern (Proposed, not current source tests), the 0451/0452/0454 dead
  non-chosen cases (Proposed), and the absence of a thirty-first-choice
  middle `Failed` at AC with a live non-chosen. The 0420–0437
  chain/cycle designs are Proposed, not current source tests.
- **Documented intent:** the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal.
- **Proposed:** the thirty-first-choice topology, the
  fixed-source/expected-route control, the twenty-nine-engine
  snapshot/read-after-response pattern (plus an optional X29 clone to
  assert non-contact), the middle `Failed` at AC, and the assertions.
  None of this is present in the source repository; the source repo
  is not modified.
- **Inferred:** the f32 tolerance and exact stored last-bit differences;
  that fixed sources make the A..AC seeds reproducible; that the
  non-chosen X29 slot is not multiplied (normalization may rescale it);
  that the expected choices can be computed from the pre-forward pads
  and contribution chain values; that AB..AC choose the chosen path and
  AC chooses AD (dead) over X29; that AC observes `Failed` on AD and
  AB..A observe `Forwarded`; that the response is A..AC with no answer
  and AD/AE/AF and X29 absent; and that the scenario is deterministic
  with fixed sources.
- **Unknown:** whether to add the test (source read-only here); the
  exact pads/fixed sources; whether to assert only the first two slots
  or all 32; whether to use a middle `Failed` at AC only or at multiple
  positions; and whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

## Change since 0456

No source head moved: open-agent-graph
`fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. 0457 documents the
thirty-first-choice chain with a middle `Failed` at AC and a live
non-chosen X29, extending 0456 from a middle `Failed` at AB (the
twenty-eighth choice) in a thirtieth-choice chain to a middle `Failed`
at AC (the twenty-ninth choice) in a thirty-first-choice chain, the
middle-classification branch named by 0456's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/
0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/
0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/
0453/0454/0455/0456. The source repository is not modified; no
test/engine/server/client/database was run.

## Next investigation

Named next file/symbol: a thirty-two-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, a dead non-chosen neighbor at another position, or a
client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain/
classification cases and the test-only `decide`/`Action`/stub transport
for the policy case. The thirty-first-choice middle `Failed` design is
closed as documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.
