# 0922 — Correction: stale 415th-choice path section in 0914–0920

## Claim

The committed findings **0914, 0915, 0916, 0917, 0918, 0919, and 0920** each carry a stale path section: the heading `## The corrected 415th-choice path`, the intro line `The nominal chain is A->B->…->SK, with 416 nodes and 415 choices. The critical segment is:`, and the 272-line list from `- BZ (78th) chooses CA (live).` through `- SR (350th) chooses ST (live) nominally.` That section is inherited from the 0913 template by the copy-and-replace workflow used to create 0914 onward. The substantive blocks in each file — the critical-sentence bullet, the nominal-chain listing, the compressed node list, and the summary — are correct for that file's own chain (485th through 491st). So the files document the right chain in their blocks while their path section still describes the 415th chain A..SK (416 nodes, 415 choices).

The 415th chain itself is real: 0843 is the corrected 415th-choice chain A..SK, and its path section is the source of the copied text. The defect is in the later files, not in 0843. 0921's draft had the same stale section and was corrected in the draft before commit (header to 492nd, intro to 493/492, list to 137–436), so 0921 is not affected; it is committed clean.

## What each file actually documents

- 0914 documents the corrected 485th-choice chain A..WE (462 nodes, 485th at WD -> WE) with a dead non-chosen X415 at WC (405th): WC has WE (chosen, live) and X415 (dead, non-chosen); WC's pad favors WE; WC's connect to WE succeeds; the response is A..WE with the leaf answer (461 hops / 462 contributions); no `Failed`. Its block is correct; its path section is the stale 415th text.
- 0915 documents the corrected 486th-choice chain A..VD (487 nodes, 486th at VB -> VD) with a middle `Failed` at VB (430th): VB has VD (chosen, dead) and X440 (live, non-chosen); VB observes `Failed` on VD, applies `exp(-0.1)`, and writes A..VB back unanswered; the response is A..VB with `answer: None` (430/431); VB is the endpoint per the 0616 correction and VD is absent. Its block is correct; its path section is stale.
- 0916 documents the corrected 487th-choice chain A..VE (488 nodes, 487th at VD -> VE) with a dead non-chosen X441 at VB (431st): VE (chosen, live) and X441 (dead, non-chosen) at VB; VB relays; the response is A..VE with the leaf answer (487/488); no `Failed`. Block correct; path section stale.
- 0917 documents the corrected 488th-choice chain A..VF (489 nodes, 488th at VE -> VF) with a middle `Failed` at VE (432nd): VE has VF (chosen, dead) and X442 (live, non-chosen); VE observes `Failed` on VF; response A..VE with `answer: None` (432/433); VE is the endpoint per 0616 and VF is absent. Block correct; path section stale.
- 0918 documents the corrected 489th-choice chain A..VG (490 nodes, 489th at VF -> VG) with a dead non-chosen X443 at VE (433rd): VG (chosen, live) and X443 (dead, non-chosen) at VE; VE relays; response A..VG leaf answer (489/490); no `Failed`. Block correct; path section stale.
- 0919 documents the corrected 490th-choice chain A..VH (491 nodes, 490th at VG -> VH) with a middle `Failed` at VG (434th): VG has VH (chosen, dead) and X444 (live, non-chosen); VG observes `Failed` on VH; response A..VG with `answer: None` (434/435); VG is the endpoint per 0616 and VH is absent. Block correct; path section stale.
- 0920 documents the corrected 491st-choice chain A..VI (492 nodes, 491st at VH -> VI) with a dead non-chosen X445 at VG (435th): VI (chosen, live) and X445 (dead, non-chosen) at VG; VG relays; response A..VI leaf answer (491/492); no `Failed`. Block correct; path section stale.

Each of the seven files contains exactly one occurrence of `## The corrected 415th-choice path`, exactly one occurrence of the intro line, and the BZ 78th…SR 350th list (272 list lines), while the substantive block at the end of the file names the file's own chain, node, X value, and hop counts.

## Why it matters

A developer reading only the path section of 0914–0920 would conclude that the finding is about the 415th chain A..SK and stop there, missing the actual 485th–491st chain documented in the block. The defect is structural: the file's section heading and list disagree with the file's own critical-sentence bullet, node list, and hop counts. It does not change any substantive behavior claim: the blocks, labels, base scenarios, and 0616 endpoint handling are correct for their chains. It is a false citation in the section heading and path list, so it is documented here rather than silently rewritten.

The same carry-over did not affect 0843 (the 415th finding, whose path section is correct for the 415th chain) or 0921 (whose draft was corrected before commit). It is confined to the committed range 0914–0920.

## What would prove it

Reading each of the seven files' first path heading, intro line, and list bounds (BZ 78th through SR 350th) and comparing them with the file's own critical-sentence bullet and hop counts shows the mismatch: the path section says 416/415 and A..SK, while the block says 462–492 nodes and the file's own chain. 0921's file shows the corrected form (header 492nd, intro 493/492, list 137–436), which is the pattern the later findings should use. No source execution is involved; this is a reading of the committed documents.

## Labels

Observed for the presence of the stale header, intro line, and list in 0914–0920, and for the correctness of each file's own block (read from the committed files). Inferred for the cause: the copy-and-replace workflow carried 0913's path section into each later file and replaced only the tail block. Documented intent for the prospective fix: 0921's draft corrected the section before commit, and 0923 onward should use the correct path header, intro, and list for their own chains. Unknown whether the source team would prefer a bulk rewrite of 0914–0920; that rewrite is not performed here and would be a separate decision.

## Next investigation

The next finding after this correction is the corrected 493rd-choice chain A..VK (494 nodes, 493rd at VJ -> VK) with a dead non-chosen X447 at VI (437th): VI has VK (chosen, live) and X447 (dead, non-chosen); VI's pad favors VK; VI's connect to VK succeeds; VK…/upstream observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop; the response is A..VK with the leaf answer (493 hops / 494 contributions); X447 is not in the contributions; VK is the leaf, not the endpoint that observed anything; VI ~exp(0.1), VK..A and upstream ~1.0; the X447 slot at VI is not multiplied. Contrast 0921: middle `Failed` at VI (436th) with chosen VJ (437th) dead and live X446 non-chosen, stopping at VI (A..VI, 436/437) with `answer: None` per the 0616 correction, VJ absent. That finding (0923) will use the corrected path header/intro/list (493rd, 494/493, list 138–437). The committed 0914–0920 are not rewritten; if a bulk replacement of their stale path sections is ever wanted, it should be a separate, explicitly authorized rewrite, not an implicit part of a chain finding.

Record truncation note.
