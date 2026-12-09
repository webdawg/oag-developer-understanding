# 0563 — Correction: 0561 response sequence, hop count, and one-beyond snapshot ranges

## Claim

0561 contains documentation errors in its response description and one
snapshot-range inconsistency. The response sequence at
`findings/0561-135th-choice-dead-non-chosen-at-ci-test.md` lines 438
and 473 (and the same sequence in the 0561 journal entry at
`JOURNAL.md` line 14273) appends `DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY` after `DF`, then repeats `DA/DB/DC/DD/DE/DF`. 0561's chain ends at `DF` (the leaf, reached by the 135th choice at `DE`), so the correct response sequence is `A..DF` with 136 contributions and no `DG`..`DY` entries. The hop count in 0561 line 478 says "A..DF (134 hops)"; the correct count is 135 hops (136 contributions) for a 135-choice chain ending at `DF`. 0561 also says the A..DF `Arc<Mutex<Engine>>` clones are kept outside `serve_on` (line 459) but then says to snapshot/read `A..DG` (line 460), while `DG` is unstarted; the correct snapshot/read range is `A..DF` unless the intended test deliberately starts `DG` as an unstarted/decoy engine, which the finding does not say. The substantive 0561 mechanism is unchanged: the 135th-choice chain has a dead non-chosen X87 at CI (the eighty-seventh choice), a live chosen CJ, CI relays to DF, the response is A..DF with the leaf answer, X87 is absent, no `Failed` occurs, CI's chosen/other is ~`exp(0.1)`, and upstream is ~1.0. 0562 does not contain the extra `DG`..`DY` tail; its response ends at CI. 0562 uses the same one-beyond snapshot phrasing (live `A..CI`, snapshot `A..CJ`), as does 0560 (live `A..CH`, snapshot `A..CI`); if that phrase is intended as a convention, it should be stated once, and if it is not, the same correction applies to those findings. This is a correction finding, not a rewrite of 0561: 0561 stays, and future entries should use the corrected text.

## What is wrong

- 0561's chain: 135th-choice chain; `DE` (135th choice) chooses `DF`; `DF` is the leaf. Contributions `A` through `DF` inclusive = 136. Hops = 135. The finding's own "A..DF (134 hops)" undercounts by one.
- Finding line 438: the response sequence reads
  `.../DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/DU/DV/DW/DX/DY/DZ/DA/DB/DC/DD/DE/DF`.
  The `DG`..`DY` block is not in the 135-choice chain; the repeated `DA..DF` tail is a duplicate of the earlier 79th–84th positions. Correct: end at `DF`.
- Finding line 473: the assertion sequence has the same extra `DG`..`DY` block and repeated `DA..DF` tail. Correct: end at `DF`.
- Finding line 478: "The response is A..DF (134 hops), so a client timeout should comfortably exceed 134 hops". Correct: 135 hops, 136 contributions.
- Finding line 460: "Snapshot the A..DG pre-forward pads" while line 459 says only the A..DF `Arc<Mutex<Engine>>` clones exist and `DG` is not an engine. Correct: snapshot/read `A..DF`; or explicitly start and keep `DG` and explain why.
- Journal 0561 line 14273 repeats the extra `DG`..`DY` tail in the bullet. `JOURNAL.md` is append-only; this correction finding records the error rather than editing the old entry.

## What is unaffected

0561's substantive mechanism remains: 135th-choice chain; dead non-chosen X87 at CI (the eighty-seventh choice); live chosen CJ; CI's pad favors CJ; CI relays the chosen path to DF; response A..DF with the leaf answer; X87 absent; no `Failed` at any hop; CI chosen/other ~`exp(0.1)`; upstream ~1.0. The test design (A..DF clones outside `serve_on`, snapshot before send, read after `send`, then abort; f32-relative tolerance; `exp(-0.1)`/`exp(0.1)`/`1.0` ratios; no readiness API; 50 ms sleep not a barrier; 30s per-hop upstream timeout; no overall deadline) is otherwise unchanged. 0562 was checked for the extra tail and is clean; its response ends at CI. 0560 uses the same one-beyond snapshot phrase; if the convention is intentional, document it once in the series.

## Why this is a correction, not a rewrite

0561 is committed and stays; the correction is 0563. No source repository was modified; no test, engine, server, client, or database was run. This finding is an observation of the committed file text and the arithmetic of the chain, not execution evidence. The correction does not supersede 0561's mechanism finding; it corrects two response-description errors and one snapshot-range inconsistency, and it records that 0562 is clean on the extra tail.

## Labels

- **Observed:** the file text at `findings/0561...md` lines 438, 460, 473, and 478–479; the journal entry at `JOURNAL.md` line 14273; the 0562 file's response ending at CI and its `A..CJ` snapshot phrase.
- **Inferred:** 135 hops and 136 contributions for the 135-choice chain ending at `DF`; that `DG` is unstarted from the 0561 text; that the extra `DG`..`DY` block is a drafting artifact rather than a second response path.
- **Unknown:** whether the intended test starts `DG` (or `CI` in 0562) as an unstarted/decoy engine; whether to apply the same correction to 0560 and any other long-chain finding that uses the one-beyond snapshot phrase; whether any other long-chain finding has a repeated tail or wrong hop count. No source/test run.

## Next investigation

Named next file/symbol: 0564, the 137th-choice chain with a dead non-chosen X88 at CJ (the eighty-eighth choice), a live chosen CK, and a `DH` leaf: `A->B->...->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH`, with `DH` the leaf and X1–X137 non-chosen slots; `CJ` (88th) has `CK` (chosen, live) and `X88` (dead, non-chosen); `CH` (86th) chooses `CI` (live); `CI` (87th) chooses `CJ` (live); `CJ` chooses `CK`, not X88. Alternatively, audit the one-beyond snapshot phrase across 0436–0562 and decide whether it is a convention or an error before writing the next long-chain finding. The 0561 response-sequence and hop-count errors are corrected here; 0562 remains clean on the extra tail.
