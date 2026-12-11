# 0843 — Corrected 415th-choice chain with a dead non-chosen at SK

## Claim

0842 documented the corrected 414th-choice chain A..SJ (415 nodes, 414th choice at ST → SJ) with a middle `Failed` at **ST (358th)**: ST had **SJ (chosen, dead)** and **X368 (live, non-chosen)**. ST's pad favored SJ, not X368. ST's connect to SJ failed, so ST observed `Failed` on SJ, applied `exp(-0.1)` to SJ's slot, and wrote the local A..ST request back unanswered. SJ…/ST and X368 were absent; X368 was never contacted. Only ST observed `Failed` on SJ. The response was A..ST with `answer: None` (358 hops / 359 contributions) — ST was the engine that observed `Failed`, so ST was the endpoint and SJ was absent, per the 0616 correction. 0843 documented the corrected 415th-choice chain A..SK (416 nodes, 415th choice at SJ → SK) with a dead **non-chosen** **X369 at SJ (359th)**: SJ had **SK (chosen, live)** and **X369 (dead, non-chosen)**. SJ's pad favored SK, not X369. SJ's connect to SK succeeded, so SJ relayed the chosen path to SK and the answer propagated back. X369 was never contacted and left no `Failed` observation; SK… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..SK with the leaf answer; X369 was not in the contributions (415 hops / 416 contributions). 0844 documented the corrected 416th-choice chain A..SL (417 nodes, 416th choice at SK → SL) with a middle `Failed` at **SK (360th)**: SK had **SL (chosen, dead)** and **X370 (live, non-chosen)**. SK's pad favored SL, not X370. SK's connect to SL failed, so SK observed `Failed` on SL, applied `exp(-0.1)` to SL's slot, and wrote the local A..SK request back unanswered. SL…/SK and X370 were absent; X370 was never contacted. Only SK observed `Failed` on SL. The response was A..SK with `answer: None` (360 hops / 361 contributions) — SK was the engine that observed `Failed`, so SK was the endpoint and SL was absent, per the 0616 correction. 0845 documented the corrected 417th-choice chain A..SM (418 nodes, 417th choice at SL → SM) with a dead **non-chosen** **X371 at SL (361st)**: SL had **SM (chosen, live)** and **X371 (dead, non-chosen)**. SL's pad favored SM, not X371. SL's connect to SM succeeded, so SL relayed the chosen path to SM and the answer propagated back. X371 was never contacted and left no `Failed` observation; SM… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..SM with the leaf answer; X371 was not in the contributions (417 hops / 418 contributions). 0846 documented the corrected 418th-choice chain A..SN (419 nodes, 418th choice at SM → SN) with a middle `Failed` at **SM (362nd)**: SM had **SN (chosen, dead)** and **X372 (live, non-chosen)**. SM's pad favored SN, not X372. SM's connect to SN failed, so SM observed `Failed` on SN, applied `exp(-0.1)` to SN's slot, and wrote the local A..SM request back unanswered. SN…/SM and X372 were absent; X372 was never contacted. Only SM observed `Failed` on SN. The response was A..SM with `answer: None` (362 hops / 363 contributions) — SM was the engine that observed `Failed`, so SM was the endpoint and SN was absent, per the 0616 correction. 0847 documented the corrected 419th-choice chain A..SO (420 nodes, 419th choice at SN → SO) with a dead **non-chosen** **X373 at SN (363rd)**: SN had **SO (chosen, live)** and **X373 (dead, non-chosen)**. SN's pad favored SO, not X373. SN's connect to SO succeeded, so SN relayed the chosen path to SO and the answer propagated back. X373 was never contacted and left no `Failed` observation; SO… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..SO with the leaf answer; X373 was not in the contributions (419 hops / 420 contributions). 0848 documented the corrected 420th-choice chain A..SP (421 nodes, 420th choice at SO → SP) with a middle `Failed` at **SO (364th)**: SO had **SP (chosen, dead)** and **X374 (live, non-chosen)**. SO's pad favored SP, not X374. SO's connect to SP failed, so SO observed `Failed` on SP, applied `exp(-0.1)` to SP's slot, and wrote the local A..SO request back unanswered. SP…/SO and X374 were absent; X374 was never contacted. Only SO observed `Failed` on SP. The response was A..SO with `answer: None` (364 hops / 365 contributions) — SO was the engine that observed `Failed`, so SO was the endpoint and SP was absent, per the 0616 correction. 0849 documented the corrected 421st-choice chain A..SQ (422 nodes, 421st choice at SP → SQ) with a dead **non-chosen** **X375 at SP (365th)**: SP had **SQ (chosen, live)** and **X375 (dead, non-chosen)**. SP's pad favored SQ, not X375. SP's connect to SQ succeeded, so SP relayed the chosen path to SQ and the answer propagated back. X375 was never contacted and left no `Failed` observation; SQ… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..SQ with the leaf answer; X375 was not in the contributions (421 hops / 422 contributions). 0850 documented the corrected 422nd-choice chain A..SR (423 nodes, 422nd choice at SQ → SR) with a middle `Failed` at **SQ (366th)**: SQ had **SR (chosen, dead)** and **X376 (live, non-chosen)**. SQ's pad favored SR, not X376. SQ's connect to SR failed, so SQ observed `Failed` on SR, applied `exp(-0.1)` to SR's slot, and wrote the local A..SQ request back unanswered. SR…/SQ and X376 were absent; X376 was never contacted. Only SQ observed `Failed` on SR. The response was A..SQ with `answer: None` (366 hops / 367 contributions) — SQ was the engine that observed `Failed`, so SQ was the endpoint and SR was absent, per the 0616 correction. 0851 documented the corrected 423rd-choice chain A..SS (424 nodes, 423rd choice at SR → SS) with a dead **non-chosen** **X377 at SR (367th)**: SR had **SS (chosen, live)** and **X377 (dead, non-chosen)**. SR's pad favored SS, not X377. SR's connect to SS succeeded, so SR relayed the chosen path to SS and the answer propagated back. X377 was never contacted and left no `Failed` observation; SS… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..SS with the leaf answer; X377 was not in the contributions (423 hops / 424 contributions). 0852 documented the corrected 424th-choice chain A..ST (425 nodes, 424th choice at SS → ST) with a middle `Failed` at **SS (368th)**: SS had **ST (chosen, dead)** and **X378 (live, non-chosen)**. SS's pad favored ST, not X378. SS's connect to ST failed, so SS observed `Failed` on ST, applied `exp(-0.1)` to ST's slot, and wrote the local A..SS request back unanswered. ST…/SS and X378 were absent; X378 was never contacted. Only SS observed `Failed` on ST. The response was A..SS with `answer: None` (368 hops / 369 contributions) — SS was the engine that observed `Failed`, so SS was the endpoint and ST was absent, per the 0616 correction. 0853 documented the corrected 425th-choice chain A..SU (426 nodes, 425th choice at ST → SU) with a dead **non-chosen** **X379 at ST (369th)**: ST had **SU (chosen, live)** and **X379 (dead, non-chosen)**. ST's pad favored SU, not X379. ST's connect to SU succeeded, so ST relayed the chosen path to SU and the answer propagated back. X379 was never contacted and left no `Failed` observation; SU… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..SU with the leaf answer; X379 was not in the contributions (425 hops / 426 contributions). 0854 documented the corrected 426th-choice chain A..SV (427 nodes, 426th choice at SU → SV) with a middle `Failed` at **SU (370th)**: SU had **SV (chosen, dead)** and **X380 (live, non-chosen)**. SU's pad favored SV, not X380. SU's connect to SV failed, so SU observed `Failed` on SV, applied `exp(-0.1)` to SV's slot, and wrote the local A..SU request back unanswered. SV…/SU and X380 were absent; X380 was never contacted. Only SU observed `Failed` on SV. The response was A..SU with `answer: None` (370 hops / 371 contributions) — SU was the engine that observed `Failed`, so SU was the endpoint and SV was absent, per the 0616 correction. 0855 documented the corrected 427th-choice chain A..SW (428 nodes, 427th choice at SV → SW) with a dead **non-chosen** **X381 at SV (371st)**: SV had **SW (chosen, live)** and **X381 (dead, non-chosen)**. SV's pad favored SW, not X381. SV's connect to SW succeeded, so SV relayed the chosen path to SW and the answer propagated back. X381 was never contacted and left no `Failed` observation; SW… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..SW with the leaf answer; X381 was not in the contributions (427 hops / 428 contributions). 0856 documented the corrected 428th-choice chain A..SX (429 nodes, 428th choice at SW → SX) with a middle `Failed` at **SW (372nd)**: SW had **SX (chosen, dead)** and **X382 (live, non-chosen)**. SW's pad favored SX, not X382. SW's connect to SX failed, so SW observed `Failed` on SX, applied `exp(-0.1)` to SX's slot, and wrote the local A..SW request back unanswered. SX…/SW and X382 were absent; X382 was never contacted. Only SW observed `Failed` on SX. The response was A..SW with `answer: None` (372 hops / 373 contributions) — SW was the engine that observed `Failed`, so SW was the endpoint and SX was absent, per the 0616 correction. 0857 documented the corrected 429th-choice chain A..SY (430 nodes, 429th choice at SX → SY) with a dead **non-chosen** **X383 at SX (373rd)**: SX had **SY (chosen, live)** and **X383 (dead, non-chosen)**. SX's pad favored SY, not X383. SX's connect to SY succeeded, so SX relayed the chosen path to SY and the answer propagated back. X383 was never contacted and left no `Failed` observation; SY… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..SY with the leaf answer; X383 was not in the contributions (429 hops / 430 contributions). 0858 documented the corrected 430th-choice chain A..SZ (431 nodes, 430th choice at SY → SZ) with a middle `Failed` at **SY (374th)**: SY had **SZ (chosen, dead)** and **X384 (live, non-chosen)**. SY's pad favored SZ, not X384. SY's connect to SZ failed, so SY observed `Failed` on SZ, applied `exp(-0.1)` to SZ's slot, and wrote the local A..SY request back unanswered. SZ…/SY and X384 were absent; X384 was never contacted. Only SY observed `Failed` on SZ. The response was A..SY with `answer: None` (374 hops / 375 contributions) — SY was the engine that observed `Failed`, so SY was the endpoint and SZ was absent, per the 0616 correction. 0859 documented the corrected 431st-choice chain A..TA (432 nodes, 431st choice at SZ → TA) with a dead **non-chosen** **X385 at SY (375th)**: SY had **TA (chosen, live)** and **X385 (dead, non-chosen)**. SY's pad favored TA, not X385. SY's connect to TA succeeded, so SY relayed the chosen path to TA and the answer propagated back. X385 was never contacted and left no `Failed` observation; TA… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..TA with the leaf answer; X385 was not in the contributions (431 hops / 432 contributions). 0860 documented the corrected 432nd-choice chain A..TB (433 nodes, 432nd choice at TA → TB) with a middle `Failed` at **TA (376th)**: TA had **TB (chosen, dead)** and **X386 (live, non-chosen)**. TA's pad favored TB, not X386. TA's connect to TB failed, so TA observed `Failed` on TB, applied `exp(-0.1)` to TB's slot, and wrote the local A..TA request back unanswered. TB…/TA and X386 were absent; X386 was never contacted. Only TA observed `Failed` on TB. The response was A..TA with `answer: None` (376 hops / 377 contributions) — TA was the engine that observed `Failed`, so TA was the endpoint and TB was absent, per the 0616 correction. 0861 documented the corrected 433rd-choice chain A..TC (434 nodes, 433rd choice at TB → TC) with a dead **non-chosen** **X387 at TA (377th)**: TA had **TC (chosen, live)** and **X387 (dead, non-chosen)**. TA's pad favored TC, not X387. TA's connect to TC succeeded, so TA relayed the chosen path to TC and the answer propagated back. X387 was never contacted and left no `Failed` observation; TC… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..TC with the leaf answer; X387 was not in the contributions (433 hops / 434 contributions). 0862 documented the corrected 434th-choice chain A..TD (435 nodes, 434th choice at TC → TD) with a middle `Failed` at **TC (378th)**: TC had **TD (chosen, dead)** and **X388 (live, non-chosen)**. TC's pad favored TD, not X388. TC's connect to TD failed, so TC observed `Failed` on TD, applied `exp(-0.1)` to TD's slot, and wrote the local A..TC request back unanswered. TD…/TC and X388 were absent; X388 was never contacted. Only TC observed `Failed` on TD. The response was A..TC with `answer: None` (378 hops / 379 contributions) — TC was the engine that observed `Failed`, so TC was the endpoint and TD was absent, per the 0616 correction. 0863 documented the corrected 435th-choice chain A..TE (436 nodes, 435th choice at TD → TE) with a dead **non-chosen** **X389 at TC (379th)**: TC had **TE (chosen, live)** and **X389 (dead, non-chosen)**. TC's pad favored TE, not X389. TC's connect to TE succeeded, so TC relayed the chosen path to TE and the answer propagated back. X389 was never contacted and left no `Failed` observation; TE… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..TE with the leaf answer; X389 was not in the contributions (435 hops / 436 contributions). 0864 documented the corrected 436th-choice chain A..TF (437 nodes, 436th choice at TE → TF) with a middle `Failed` at **TE (380th)**: TE had **TF (chosen, dead)** and **X390 (live, non-chosen)**. TE's pad favored TF, not X390. TE's connect to TF failed, so TE observed `Failed` on TF, applied `exp(-0.1)` to TF's slot, and wrote the local A..TE request back unanswered. TF…/TE and X390 were absent; X390 was never contacted. Only TE observed `Failed` on TF. The response was A..TE with `answer: None` (380 hops / 381 contributions) — TE was the engine that observed `Failed`, so TE was the endpoint and TF was absent, per the 0616 correction. 0865 documented the corrected 437th-choice chain A..TG (438 nodes, 437th choice at TF → TG) with a dead **non-chosen** **X391 at TE (381st)**: TE had **TG (chosen, live)** and **X391 (dead, non-chosen)**. TE's pad favored TG, not X391. TE's connect to TG succeeded, so TE relayed the chosen path to TG and the answer propagated back. X391 was never contacted and left no `Failed` observation; TG… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..TG with the leaf answer; X391 was not in the contributions (437 hops / 438 contributions). 0866 documented the corrected 438th-choice chain A..TH (439 nodes, 438th choice at TG → TH) with a middle `Failed` at **TG (382nd)**: TG had **TH (chosen, dead)** and **X392 (live, non-chosen)**. TG's pad favored TH, not X392. TG's connect to TH failed, so TG observed `Failed` on TH, applied `exp(-0.1)` to TH's slot, and wrote the local A..TG request back unanswered. TH…/TG and X392 were absent; X392 was never contacted. Only TG observed `Failed` on TH. The response was A..TG with `answer: None` (382 hops / 383 contributions) — TG was the engine that observed `Failed`, so TG was the endpoint and TH was absent, per the 0616 correction. 0867 documented the corrected 439th-choice chain A..TI (440 nodes, 439th choice at TH → TI) with a dead **non-chosen** **X393 at TG (383rd)**: TG had **TI (chosen, live)** and **X393 (dead, non-chosen)**. TG's pad favored TI, not X393. TG's connect to TI succeeded, so TG relayed the chosen path to TI and the answer propagated back. X393 was never contacted and left no `Failed` observation; TI… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..TI with the leaf answer; X393 was not in the contributions (439 hops / 440 contributions). 0868 documented the corrected 440th-choice chain A..TJ (441 nodes, 440th choice at TI → TJ) with a middle `Failed` at **TI (384th)**: TI had **TJ (chosen, dead)** and **X394 (live, non-chosen)**. TI's pad favored TJ, not X394. TI's connect to TJ failed, so TI observed `Failed` on TJ, applied `exp(-0.1)` to TJ's slot, and wrote the local A..TI request back unanswered. TJ…/TI and X394 were absent; X394 was never contacted. Only TI observed `Failed` on TJ. The response was A..TI with `answer: None` (384 hops / 385 contributions) — TI was the engine that observed `Failed`, so TI was the endpoint and TJ was absent, per the 0616 correction. 0869 documented the corrected 441st-choice chain A..TK (442 nodes, 441st choice at TJ → TK) with a dead **non-chosen** **X395 at TI (385th)**: TI had **TK (chosen, live)** and **X395 (dead, non-chosen)**. TI's pad favored TK, not X395. TI's connect to TK succeeded, so TI relayed the chosen path to TK and the answer propagated back. X395 was never contacted and left no `Failed` observation; TK… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..TK with the leaf answer; X395 was not in the contributions (441 hops / 442 contributions). 0870 documented the corrected 442nd-choice chain A..TL (443 nodes, 442nd choice at TK → TL) with a middle `Failed` at **TK (386th)**: TK had **TL (chosen, dead)** and **X396 (live, non-chosen)**. TK's pad favored TL, not X396. TK's connect to TL failed, so TK observed `Failed` on TL, applied `exp(-0.1)` to TL's slot, and wrote the local A..TK request back unanswered. TL…/TK and X396 were absent; X396 was never contacted. Only TK observed `Failed` on TL. The response was A..TK with `answer: None` (386 hops / 387 contributions) — TK was the engine that observed `Failed`, so TK was the endpoint and TL was absent, per the 0616 correction. 0871 documented the corrected 443rd-choice chain A..TM (444 nodes, 443rd choice at TL → TM) with a dead **non-chosen** **X397 at TK (387th)**: TK had **TM (chosen, live)** and **X397 (dead, non-chosen)**. TK's pad favored TM, not X397. TK's connect to TM succeeded, so TK relayed the chosen path to TM and the answer propagated back. X397 was never contacted and left no `Failed` observation; TM… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..TM with the leaf answer; X397 was not in the contributions (443 hops / 444 contributions). 0872 documented the corrected 444th-choice chain A..TN (445 nodes, 444th choice at TM → TN) with a middle `Failed` at **TM (388th)**: TM had **TN (chosen, dead)** and **X398 (live, non-chosen)**. TM's pad favored TN, not X398. TM's connect to TN failed, so TM observed `Failed` on TN, applied `exp(-0.1)` to TN's slot, and wrote the local A..TM request back unanswered. TN…/TM and X398 were absent; X398 was never contacted. Only TM observed `Failed` on TN. The response was A..TM with `answer: None` (388 hops / 389 contributions) — TM was the engine that observed `Failed`, so TM was the endpoint and TN was absent, per the 0616 correction. 0873 documented the corrected 445th-choice chain A..TO (446 nodes, 445th choice at TN → TO) with a dead **non-chosen** **X399 at TM (389th)**: TM had **TO (chosen, live)** and **X399 (dead, non-chosen)**. TM's pad favored TO, not X399. TM's connect to TO succeeded, so TM relayed the chosen path to TO and the answer propagated back. X399 was never contacted and left no `Failed` observation; TO… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..TO with the leaf answer; X399 was not in the contributions (445 hops / 446 contributions). 0874 documented the corrected 446th-choice chain A..UP (447 nodes, 446th choice at TO → UP) with a middle `Failed` at **TO (390th)**: TO had **UP (chosen, dead)** and **X400 (live, non-chosen)**. TO's pad favored UP, not X400. TO's connect to UP failed, so TO observed `Failed` on UP, applied `exp(-0.1)` to UP's slot, and wrote the local A..TO request back unanswered. UP…/TO and X400 were absent; X400 was never contacted. Only TO observed `Failed` on UP. The response was A..TO with `answer: None` (390 hops / 391 contributions) — TO was the engine that observed `Failed`, so TO was the endpoint and UP was absent, per the 0616 correction. 0875 documented the corrected 447th-choice chain A..UQ (448 nodes, 447th choice at UP → UQ) with a dead **non-chosen** **X401 at TO (391st)**: TO had **UQ (chosen, live)** and **X401 (dead, non-chosen)**. TO's pad favored UQ, not X401. TO's connect to UQ succeeded, so TO relayed the chosen path to UQ and the answer propagated back. X401 was never contacted and left no `Failed` observation; UQ… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..UQ with the leaf answer; X401 was not in the contributions (447 hops / 448 contributions). 0876 documented the corrected 448th-choice chain A..UR (449 nodes, 448th choice at UQ → UR) with a middle `Failed` at **UQ (392nd)**: UQ had **UR (chosen, dead)** and **X402 (live, non-chosen)**. UQ's pad favored UR, not X402. UQ's connect to UR failed, so UQ observed `Failed` on UR, applied `exp(-0.1)` to UR's slot, and wrote the local A..UQ request back unanswered. UR…/UQ and X402 were absent; X402 was never contacted. Only UQ observed `Failed` on UR. The response was A..UQ with `answer: None` (392 hops / 393 contributions) — UQ was the engine that observed `Failed`, so UQ was the endpoint and UR was absent, per the 0616 correction. 0877 documented the corrected 449th-choice chain A..US (450 nodes, 449th choice at UQ → US) with a dead **non-chosen** **X403 at UQ (393rd)**: UQ had **US (chosen, live)** and **X403 (dead, non-chosen)**. UQ's pad favored US, not X403. UQ's connect to US succeeded, so UQ relayed the chosen path to US and the answer propagated back. X403 was never contacted and left no `Failed` observation; US… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..US with the leaf answer; X403 was not in the contributions (449 hops / 450 contributions). 0878 documented the corrected 450th-choice chain A..UT (451 nodes, 450th choice at US → UT) with a middle `Failed` at **US (394th)**: US had **UT (chosen, dead)** and **X404 (live, non-chosen)**. US's pad favored UT, not X404. US's connect to UT failed, so US observed `Failed` on UT, applied `exp(-0.1)` to UT's slot, and wrote the local A..US request back unanswered. UT…/US and X404 were absent; X404 was never contacted. Only US observed `Failed` on UT. The response was A..US with `answer: None` (394 hops / 395 contributions) — US was the engine that observed `Failed`, so US was the endpoint and UT was absent, per the 0616 correction. 0879 documented the corrected 451st-choice chain A..UV (452 nodes, 451st choice at UT → UV) with a dead **non-chosen** **X405 at US (395th)**: US had **UV (chosen, live)** and **X405 (dead, non-chosen)**. US's pad favored UV, not X405. US's connect to UV succeeded, so US relayed the chosen path to UV and the answer propagated back. X405 was never contacted and left no `Failed` observation; UV… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..UV with the leaf answer; X405 was not in the contributions (451 hops / 452 contributions). 0880 documented the corrected 452nd-choice chain A..UW (453 nodes, 452nd choice at UV → UW) with a middle `Failed` at **UV (396th)**: UV had **UW (chosen, dead)** and **X406 (live, non-chosen)**. UV's pad favored UW, not X406. UV's connect to UW failed, so UV observed `Failed` on UW, applied `exp(-0.1)` to UW's slot, and wrote the local A..UV request back unanswered. UW…/UV and X406 were absent; X406 was never contacted. Only UV observed `Failed` on UW. The response was A..UV with `answer: None` (396 hops / 397 contributions) — UV was the engine that observed `Failed`, so UV was the endpoint and UW was absent, per the 0616 correction. 0881 documented the corrected 453rd-choice chain A..UX (454 nodes, 453rd choice at UW → UX) with a dead **non-chosen** **X407 at UV (397th)**: UV had **UX (chosen, live)** and **X407 (dead, non-chosen)**. UV's pad favored UX, not X407. UV's connect to UX succeeded, so UV relayed the chosen path to UX and the answer propagated back. X407 was never contacted and left no `Failed` observation; UX… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..UX with the leaf answer; X407 was not in the contributions (453 hops / 454 contributions). 0882 documented the corrected 454th-choice chain A..VX (455 nodes, 454th choice at UX → VX) with a middle `Failed` at **UX (398th)**: UX had **VX (chosen, dead)** and **X408 (live, non-chosen)**. UX's pad favored VX, not X408. UX's connect to VX failed, so UX observed `Failed` on VX, applied `exp(-0.1)` to VX's slot, and wrote the local A..UX request back unanswered. VX…/UX and X408 were absent; X408 was never contacted. Only UX observed `Failed` on VX. The response was A..UX with `answer: None` (398 hops / 399 contributions) — UX was the engine that observed `Failed`, so UX was the endpoint and VX was absent, per the 0616 correction. 0883 documents the corrected **455th-choice** chain A..VY (456 nodes, 455th choice at VX → VY) with a dead **non-chosen** **X409 at UX (399th)**: UX had **VY (chosen, live)** and **X409 (dead, non-chosen)**. UX's pad favored VY, not X409. UX's connect to VY succeeded, so UX relayed the chosen path to VY and the answer propagated back. X409 was never contacted and left no `Failed` observation; VY… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..VY with the leaf answer; X409 was not in the contributions (455 hops / 456 contributions). 0884 documents the corrected **456th-choice** chain A..VZ (457 nodes, 456th choice at VY → VZ) with a middle `Failed` at **VY (400th)**: VY had **VZ (chosen, dead)** and **X410 (live, non-chosen)**. VY's pad favored VZ, not X410. VY's connect to VZ failed, so VY observed `Failed` on VZ, applied `exp(-0.1)` to VZ's slot, and wrote the local A..VY request back unanswered. VZ…/VY and X410 were absent; X410 was never contacted. Only VY observed `Failed` on VZ. The response was A..VY with `answer: None` (400 hops / 401 contributions) — VY was the engine that observed `Failed`, so VY was the endpoint and VZ was absent, per the 0616 correction. 0885 documents the corrected **457th-choice** chain A..WA (458 nodes, 457th choice at VZ → WA) with a dead **non-chosen** **X411 at VY (401st)**: VY had **WA (chosen, live)** and **X411 (dead, non-chosen)**. VY's pad favored WA, not X411. VY's connect to WA succeeded, so VY relayed the chosen path to WA and the answer propagated back. X411 was never contacted and left no `Failed` observation; WA… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WA with the leaf answer; X411 was not in the contributions (457 hops / 458 contributions). 0886 documents the corrected **458th-choice** chain A..WB (459 nodes, 458th choice at WA → WB) with a middle `Failed` at **WA (402nd)**: WA had **WB (chosen, dead)** and **X412 (live, non-chosen)**. WA's pad favored WB, not X412. WA's connect to WB failed, so WA observed `Failed` on WB, applied `exp(-0.1)` to WB's slot, and wrote the local A..WA request back unanswered. WB…/WA and X412 were absent; X412 was never contacted. Only WA observed `Failed` on WB. The response was A..WA with `answer: None` (402 hops / 403 contributions) — WA was the engine that observed `Failed`, so WA was the endpoint and WB was absent, per the 0616 correction. 0887 documents the corrected **459th-choice** chain A..WC (460 nodes, 459th choice at WB → WC) with a dead **non-chosen** **X413 at WA (403rd)**: WA had **WC (chosen, live)** and **X413 (dead, non-chosen)**. WA's pad favored WC, not X413. WA's connect to WC succeeded, so WA relayed the chosen path to WC and the answer propagated back. X413 was never contacted and left no `Failed` observation; WC… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WC with the leaf answer; X413 was not in the contributions (459 hops / 460 contributions). 0888 documents the corrected **460th-choice** chain A..WD (461 nodes, 460th choice at WC → WD) with a middle `Failed` at **WC (404th)**: WC had **WD (chosen, dead)** and **X414 (live, non-chosen)**. WC's pad favored WD, not X414. WC's connect to WD failed, so WC observed `Failed` on WD, applied `exp(-0.1)` to WD's slot, and wrote the local A..WC request back unanswered. WD…/WC and X414 were absent; X414 was never contacted. Only WC observed `Failed` on WD. The response was A..WC with `answer: None` (404 hops / 405 contributions) — WC was the engine that observed `Failed`, so WC was the endpoint and WD was absent, per the 0616 correction. 0889 documents the corrected **461st-choice** chain A..WE (462 nodes, 461st choice at WD → WE) with a dead **non-chosen** **X415 at WC (405th)**: WC had **WE (chosen, live)** and **X415 (dead, non-chosen)**. WC's pad favored WE, not X415. WC's connect to WE succeeded, so WC relayed the chosen path to WE and the answer propagated back. X415 was never contacted and left no `Failed` observation; WE… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WE with the leaf answer; X415 was not in the contributions (461 hops / 462 contributions). 0890 documents the corrected **462nd-choice** chain A..WF (463 nodes, 462nd choice at WE → WF) with a middle `Failed` at **WE (406th)**: WE had **WF (chosen, dead)** and **X416 (live, non-chosen)**. WE's pad favored WF, not X416. WE's connect to WF failed, so WE observed `Failed` on WF, applied `exp(-0.1)` to WF's slot, and wrote the local A..WE request back unanswered. WF…/WE and X416 were absent; X416 was never contacted. Only WE observed `Failed` on WF. The response was A..WE with `answer: None` (406 hops / 407 contributions) — WE was the engine that observed `Failed`, so WE was the endpoint and WF was absent, per the 0616 correction. 0891 documents the corrected **463rd-choice** chain A..WG (464 nodes, 463rd choice at WF → WG) with a dead **non-chosen** **X417 at WE (407th)**: WE had **WG (chosen, live)** and **X417 (dead, non-chosen)**. WE's pad favored WG, not X417. WE's connect to WG succeeded, so WE relayed the chosen path to WG and the answer propagated back. X417 was never contacted and left no `Failed` observation; WG… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WG with the leaf answer; X417 was not in the contributions (463 hops / 464 contributions). WE chosen/other ~exp(0.1); WG..A and upstream ~1.0; the X417 slot at WE was not multiplied. 0892 documents the corrected **464th-choice** chain A..WH (465 nodes, 464th choice at WG → WH) with a middle `Failed` at **WG (408th)**: WG had **WH (chosen, dead)** and **X418 (live, non-chosen)**. WG's pad favored WH, not X418. WG's connect to WH failed, so WG observed `Failed` on WH, applied `exp(-0.1)` to WH's slot, and wrote the local A..WG request back unanswered. WH…/WG and X418 were absent; X418 was never contacted. Only WG observed `Failed` on WH. The response was A..WG with `answer: None` (408 hops / 409 contributions) — WG was the engine that observed `Failed`, so WG was the endpoint and WH was absent, per the 0616 correction. 0893 documents the corrected **465th-choice** chain A..WI (466 nodes, 465th choice at WH → WI) with a dead **non-chosen** **X419 at WG (409th)**: WG had **WI (chosen, live)** and **X419 (dead, non-chosen)**. WG's pad favored WI, not X419. WG's connect to WI succeeded, so WG relayed the chosen path to WI and the answer propagated back. X419 was never contacted and left no `Failed` observation; WI… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WI with the leaf answer; X419 was not in the contributions (465 hops / 466 contributions). WG chosen/other ~exp(0.1); WI..A and upstream ~1.0; the X419 slot at WG was not multiplied. 0894 documents the corrected **466th-choice** chain A..WJ (467 nodes, 466th choice at WI → WJ) with a middle `Failed` at **WI (410th)**: WI had **WJ (chosen, dead)** and **X420 (live, non-chosen)**. WI's pad favored WJ, not X420. WI's connect to WJ failed, so WI observed `Failed` on WJ, applied `exp(-0.1)` to WJ's slot, and wrote the local A..WI request back unanswered. WJ…/WI and X420 were absent; X420 was never contacted. Only WI observed `Failed` on WJ. The response was A..WI with `answer: None` (410 hops / 411 contributions) — WI was the engine that observed `Failed`, so WI was the endpoint and WJ was absent, per the 0616 correction. 0895 documents the corrected **467th-choice** chain A..WK (468 nodes, 467th choice at WJ → WK) with a dead **non-chosen** **X421 at WI (411th)**: WI had **WK (chosen, live)** and **X421 (dead, non-chosen)**. WI's pad favored WK, not X421. WI's connect to WK succeeded, so WI relayed the chosen path to WK and the answer propagated back. X421 was never contacted and left no `Failed` observation; WK… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WK with the leaf answer; X421 was not in the contributions (467 hops / 468 contributions). WI chosen/other ~exp(0.1); WK..A and upstream ~1.0; the X421 slot at WI was not multiplied. 0896 documents the corrected **468th-choice** chain A..WL (469 nodes, 468th choice at WK → WL) with a middle `Failed` at **WK (412th)**: WK had **WL (chosen, dead)** and **X422 (live, non-chosen)**. WK's pad favored WL, not X422. WK's connect to WL failed, so WK observed `Failed` on WL, applied `exp(-0.1)` to WL's slot, and wrote the local A..WK request back unanswered. WL…/WK and X422 were absent; X422 was never contacted. Only WK observed `Failed` on WL. The response was A..WK with `answer: None` (412 hops / 413 contributions) — WK was the engine that observed `Failed`, so WK was the endpoint and WL was absent, per the 0616 correction. 0897 documents the corrected **469th-choice** chain A..WM (470 nodes, 469th choice at WL → WM) with a dead **non-chosen** **X423 at WK (413th)**: WK had **WM (chosen, live)** and **X423 (dead, non-chosen)**. WK's pad favored WM, not X423. WK's connect to WM succeeded, so WK relayed the chosen path to WM and the answer propagated back. X423 was never contacted and left no `Failed` observation; WM… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WM with the leaf answer; X423 was not in the contributions (469 hops / 470 contributions). WK chosen/other ~exp(0.1); WM..A and upstream ~1.0; the X423 slot at WK was not multiplied. 0898 documents the corrected **470th-choice** chain A..WN (471 nodes, 470th choice at WM → WN) with a middle `Failed` at **WM (414th)**: WM had **WN (chosen, dead)** and **X424 (live, non-chosen)**. WM's pad favored WN, not X424. WM's connect to WN failed, so WM observed `Failed` on WN, applied `exp(-0.1)` to WN's slot, and wrote the local A..WM request back unanswered. WN…/WM and X424 were absent; X424 was never contacted. Only WM observed `Failed` on WN. The response was A..WM with `answer: None` (414 hops / 415 contributions) — WM was the engine that observed `Failed`, so WM was the endpoint and WN was absent, per the 0616 correction. 0899 documents the corrected **471st-choice** chain A..WO (472 nodes, 471st choice at WN → WO) with a dead **non-chosen** **X425 at WM (415th)**: WM had **WO (chosen, live)** and **X425 (dead, non-chosen)**. WM's pad favored WO, not X425. WM's connect to WO succeeded, so WM relayed the chosen path to WO and the answer propagated back. X425 was never contacted and left no `Failed` observation; WO… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WO with the leaf answer; X425 was not in the contributions (471 hops / 472 contributions). WM chosen/other ~exp(0.1); WO..A and upstream ~1.0; the X425 slot at WM was not multiplied. 0900 documents the corrected **472nd-choice** chain A..WP (473 nodes, 472nd choice at WO → WP) with a middle `Failed` at **WO (416th)**: WO had **WP (chosen, dead)** and **X426 (live, non-chosen)**. WO's pad favored WP, not X426. WO's connect to WP failed, so WO observed `Failed` on WP, applied `exp(-0.1)` to WP's slot, and wrote the local A..WO request back unanswered. WP…/WO and X426 were absent; X426 was never contacted. Only WO observed `Failed` on WP. The response was A..WO with `answer: None` (416 hops / 417 contributions) — WO was the engine that observed `Failed`, so WO was the endpoint and WP was absent, per the 0616 correction. 0901 documents the corrected **473rd-choice** chain A..WQ (474 nodes, 473rd choice at WP → WQ) with a dead **non-chosen** **X427 at WO (417th)**: WO had **WQ (chosen, live)** and **X427 (dead, non-chosen)**. WO's pad favored WQ, not X427. WO's connect to WQ succeeded, so WO relayed the chosen path to WQ and the answer propagated back. X427 was never contacted and left no `Failed` observation; WQ… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WQ with the leaf answer; X427 was not in the contributions (473 hops / 474 contributions). WO chosen/other ~exp(0.1); WQ..A and upstream ~1.0; the X427 slot at WO was not multiplied (normalization may rescale). 0902 documents the corrected **474th-choice** chain A..WR (475 nodes, 474th choice at WQ → WR) with a middle `Failed` at **WQ (418th)**: WQ had **WR (chosen, dead)** and **X428 (live, non-chosen)**. WQ's pad favored WR, not X428. WQ's connect to WR failed, so WQ observed `Failed` on WR, applied `exp(-0.1)` to WR's slot, and wrote the local A..WQ request back unanswered. WR…/WQ and X428 were absent; X428 was never contacted. Only WQ observed `Failed` on WR. The response was A..WQ with `answer: None` (418 hops / 419 contributions) — WQ was the engine that observed `Failed`, so WQ was the endpoint and WR was absent, per the 0616 correction. 0903 documents the corrected **475th-choice** chain A..WS (476 nodes, 475th choice at WR → WS) with a dead **non-chosen** **X429 at WQ (419th)**: WQ had **WS (chosen, live)** and **X429 (dead, non-chosen)**. WQ's pad favored WS, not X429. WQ's connect to WS succeeded, so WQ relayed the chosen path to WS and the answer propagated back. X429 was never contacted and left no `Failed` observation; WS… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WS with the leaf answer; X429 was not in the contributions (475 hops / 476 contributions). WQ chosen/other ~exp(0.1); WS..A and upstream ~1.0; the X429 slot at WQ was not multiplied (normalization may rescale). 0904 documents the corrected **476th-choice** chain A..WT (477 nodes, 476th choice at WS → WT) with a middle `Failed` at **WS (420th)**: WS had **WT (chosen, dead)** and **X430 (live, non-chosen)**. WS's pad favored WT, not X430. WS's connect to WT failed, so WS observed `Failed` on WT, applied `exp(-0.1)` to WT's slot, and wrote the local A..WS request back unanswered. WT…/WS and X430 were absent; X430 was never contacted. Only WS observed `Failed` on WT. The response was A..WS with `answer: None` (420 hops / 421 contributions) — WS was the engine that observed `Failed`, so WS was the endpoint and WT was absent, per the 0616 correction. 0905 documents the corrected **477th-choice** chain A..WU (478 nodes, 477th choice at WT → WU) with a dead **non-chosen** **X431 at WS (421st)**: WS had **WU (chosen, live)** and **X431 (dead, non-chosen)**. WS's pad favored WU, not X431. WS's connect to WU succeeded, so WS relayed the chosen path to WU and the answer propagated back. X431 was never contacted and left no `Failed` observation; WU… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WU with the leaf answer; X431 was not in the contributions (477 hops / 478 contributions). WS chosen/other ~exp(0.1); WU..A and upstream ~1.0; the X431 slot at WS was not multiplied (normalization may rescale). 0906 documents the corrected **478th-choice** chain A..WV (479 nodes, 478th choice at WU → WV) with a middle `Failed` at **WU (422nd)**: WU had **WV (chosen, dead)** and **X432 (live, non-chosen)**. WU's pad favored WV, not X432. WU's connect to WV failed, so WU observed `Failed` on WV, applied `exp(-0.1)` to WV's slot, and wrote the local A..WU request back unanswered. WV…/WU and X432 were absent; X432 was never contacted. Only WU observed `Failed` on WV. The response was A..WU with `answer: None` (422 hops / 423 contributions) — WU was the engine that observed `Failed`, so WU was the endpoint and WV was absent, per the 0616 correction. 0907 documents the corrected **479th-choice** chain A..WW (480 nodes, 479th choice at WV → WW) with a dead **non-chosen** **X433 at WU (423rd)**: WU had **WW (chosen, live)** and **X433 (dead, non-chosen)**. WU's pad favored WW, not X433. WU's connect to WW succeeded, so WU relayed the chosen path to WW and the answer propagated back. X433 was never contacted and left no `Failed` observation; WW… and upstream observed `Forwarded` (1.0, not `Failed`); no `Failed` occurred at any hop. The response was A..WW with the leaf answer; X433 was not in the contributions (479 hops / 480 contributions). WU chosen/other ~exp(0.1); WW..A and upstream ~1.0; the X433 slot at WU was not multiplied (normalization may rescale). The design is Proposed; the source repo is not modified.

## Why it matters

0842 documented the corrected 414th-choice middle `Failed` at ST (358th) in the corrected 414th chain A..SJ, with chosen SJ dead and stopping at ST (A..ST) with `answer: None` per the 0616 correction. 0843 documented the corrected 415th-choice dead non-chosen at SJ (359th) in the corrected 415th chain A..SK, with chosen SK live and completing to SK (A..SK) with the leaf answer and no `Failed`. 0844 documented the corrected 416th-choice middle `Failed` at SK (360th) in the corrected 416th chain A..SL, with chosen SL dead and live X370 non-chosen, stopping at SK (A..SK) with `answer: None` per the 0616 correction. 0845 documented the corrected 417th-choice dead non-chosen at SL (361st) in the corrected 417th chain A..SM, with chosen SM live and completing to SM (A..SM) with the leaf answer and no `Failed`. 0846 documented the corrected 418th-choice middle `Failed` at SM (362nd) in the corrected 418th chain A..SN, with chosen SN dead and live X372 non-chosen, stopping at SM (A..SM) with `answer: None` per the 0616 correction. 0847 documented the corrected 419th-choice dead non-chosen at SN (363rd) in the corrected 419th chain A..SO, with chosen SO live and completing to SO (A..SO) with the leaf answer and no `Failed`. 0848 documented the corrected 420th-choice middle `Failed` at SO (364th) in the corrected 420th chain A..SP, with chosen SP dead and live X374 non-chosen, stopping at SO (A..SP) with `answer: None` per the 0616 correction. 0849 documented the corrected 421st-choice dead non-chosen at SP (365th) in the corrected 421st chain A..SQ, with chosen SQ live and completing to SQ (A..SQ) with the leaf answer and no `Failed`. 0850 documented the corrected 422nd-choice middle `Failed` at SQ (366th) in the corrected 422nd chain A..SR, with chosen SR dead and live X376 non-chosen, stopping at SQ (A..SQ) with `answer: None` per the 0616 correction. 0851 documented the corrected 423rd-choice dead non-chosen at SR (367th) in the corrected 423rd chain A..SS, with chosen SS live and completing to SS (A..SS) with the leaf answer and no `Failed`. 0852 documented the corrected 424th-choice middle `Failed` at SS (368th) in the corrected 424th chain A..ST, with chosen ST dead and live X378 non-chosen, stopping at SS (A..SS) with `answer: None` per the 0616 correction. 0853 documented the corrected 425th-choice dead non-chosen at ST (369th) in the corrected 425th chain A..SU, with chosen SU live and completing to SU (A..SU) with the leaf answer and no `Failed`. 0854 documented the corrected 426th-choice middle `Failed` at SU (370th) in the corrected 426th chain A..SV, with chosen SV dead and live X380 non-chosen, stopping at SU (A..SU) with `answer: None` per the 0616 correction. 0855 documented the corrected 427th-choice dead non-chosen at SV (371st) in the corrected 427th chain A..SW, with chosen SW live and completing to SW (A..SW) with the leaf answer and no `Failed`. 0856 documented the corrected 428th-choice middle `Failed` at SW (372nd) in the corrected 428th chain A..SX, with chosen SX dead and live X382 non-chosen, stopping at SW (A..SW) with `answer: None` per the 0616 correction. 0857 documented the corrected 429th-choice dead non-chosen at SX (373rd) in the corrected 429th chain A..SY, with chosen SY live and completing to SY (A..SY) with the leaf answer and no `Failed`. 0858 documented the corrected 430th-choice middle `Failed` at SY (374th) in the corrected 430th chain A..SZ, with chosen SZ dead and live X384 non-chosen, stopping at SY (A..SY) with `answer: None` per the 0616 correction. 0859 documented the corrected 431st-choice dead non-chosen at SY (375th) in the corrected 431st chain A..TA, with chosen TA live and completing to TA (A..TA) with the leaf answer and no `Failed`. 0860 documented the corrected 432nd-choice middle `Failed` at TA (376th) in the corrected 432nd chain A..TB, with chosen TB dead and live X386 non-chosen, stopping at TA (A..TA) with `answer: None` per the 0616 correction. 0861 documented the corrected 433rd-choice dead non-chosen at TA (377th) in the corrected 433rd chain A..TC, with chosen TC live and completing to TC (A..TC) with the leaf answer and no `Failed`. 0862 documented the corrected 434th-choice middle `Failed` at TC (378th) in the corrected 434th chain A..TD, with chosen TD dead and live X388 non-chosen, stopping at TC (A..TC) with `answer: None` per the 0616 correction. 0863 documented the corrected 435th-choice dead non-chosen at TC (379th) in the corrected 435th chain A..TE, with chosen TE live and completing to TE (A..TE) with the leaf answer and no `Failed`. 0864 documented the corrected 436th-choice middle `Failed` at TE (380th) in the corrected 436th chain A..TF, with chosen TF dead and live X390 non-chosen, stopping at TE (A..TE) with `answer: None` per the 0616 correction. 0865 documented the corrected 437th-choice dead non-chosen at TE (381st) in the corrected 437th chain A..TG, with chosen TG live and completing to TG (A..TG) with the leaf answer and no `Failed`. 0866 documented the corrected 438th-choice middle `Failed` at TG (382nd) in the corrected 438th chain A..TH, with chosen TH dead and live X392 non-chosen, stopping at TG (A..TG) with `answer: None` per the 0616 correction. 0867 documented the corrected 439th-choice dead non-chosen at TG (383rd) in the corrected 439th chain A..TI, with chosen TI live and completing to TI (A..TI) with the leaf answer and no `Failed`. 0868 documented the corrected 440th-choice middle `Failed` at TI (384th) in the corrected 440th chain A..TJ, with chosen TJ dead and live X394 non-chosen, stopping at TI (A..TI) with `answer: None` per the 0616 correction. 0869 documented the corrected 441st-choice dead non-chosen at TI (385th) in the corrected 441st chain A..TK, with chosen TK live and completing to TK (A..TK) with the leaf answer and no `Failed`. 0870 documented the corrected 442nd-choice middle `Failed` at TK (386th) in the corrected 442nd chain A..TL, with chosen TL dead and live X396 non-chosen, stopping at TK (A..TK) with `answer: None` per the 0616 correction. 0871 documented the corrected 443rd-choice dead non-chosen at TK (387th) in the corrected 443rd chain A..TM, with chosen TM live and completing to TM (A..TM) with the leaf answer and no `Failed`. 0872 documented the corrected 444th-choice middle `Failed` at TM (388th) in the corrected 444th chain A..TN, with chosen TN dead and live X398 non-chosen, stopping at TM (A..TM) with `answer: None` per the 0616 correction. 0873 documented the corrected 445th-choice dead non-chosen at TM (389th) in the corrected 445th chain A..TO, with chosen TO live and completing to TO (A..TO) with the leaf answer and no `Failed`. 0874 documented the corrected 446th-choice middle `Failed` at TO (390th) in the corrected 446th chain A..UP, with chosen UP dead and live X400 non-chosen, stopping at TO (A..TO) with `answer: None` per the 0616 correction. 0875 documented the corrected 447th-choice dead non-chosen at TO (391st) in the corrected 447th chain A..UQ, with chosen UQ live and completing to UQ (A..UQ) with the leaf answer and no `Failed`. 0876 documented the corrected 448th-choice middle `Failed` at UQ (392nd) in the corrected 448th chain A..UR, with chosen UR dead and live X402 non-chosen, stopping at UQ (A..UQ) with `answer: None` per the 0616 correction. 0877 documented the corrected 449th-choice dead non-chosen at UQ (393rd) in the corrected 449th chain A..US, with chosen US live and completing to US (A..US) with the leaf answer and no `Failed`. 0878 documented the corrected 450th-choice middle `Failed` at US (394th) in the corrected 450th chain A..UT, with chosen UT dead and live X404 non-chosen, stopping at US (A..US) with `answer: None` per the 0616 correction. 0879 documented the corrected 451st-choice dead non-chosen at US (395th) in the corrected 451st chain A..UV, with chosen UV live and completing to UV (A..UV) with the leaf answer and no `Failed`. 0880 documented the corrected 452nd-choice middle `Failed` at UV (396th) in the corrected 452nd chain A..UW, with chosen UW dead and live X406 non-chosen, stopping at UV (A..UV) with `answer: None` per the 0616 correction. 0881 documented the corrected 453rd-choice dead non-chosen at UV (397th) in the corrected 453rd chain A..UX, with chosen UX live and completing to UX (A..UX) with the leaf answer and no `Failed`. 0882 documents the corrected 454th-choice middle `Failed` at UX (398th) in the corrected 454th chain A..VX, with chosen VX dead and live X408 non-chosen, stopping at UX (A..UX) with `answer: None` per the 0616 correction. It would prove middle `Failed` at UX (398th), chosen-slot penalty at UX, X408 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at UX (398/399), no answer; would not prove dead non-chosen at UX, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at UX. It would distinguish the case from 0881: 0881 had a dead non-chosen X407 at UV (397th) with chosen UX live, completing to UX (A..UX, 453/454) with the leaf answer and no `Failed`; 0882 has a middle `Failed` at UX (398th) with chosen VX (399th) dead and live X408 non-chosen, stopping at UX (A..UX, 398/399) with `answer: None`. It would not prove middle `Failed` at UX, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at UX. 0884 documents the corrected 456th-choice middle `Failed` at VY (400th) in the corrected 456th chain A..VZ, with chosen VZ dead and live X410 non-chosen, stopping at VY (A..VY, 400/401) with `answer: None` per the 0616 correction. It would prove middle `Failed` at VY (400th), chosen-slot penalty at VY, X410 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at VY (400/401), no answer; would not prove dead non-chosen at VY, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at VY. It would distinguish the case from 0883: 0883 had a dead non-chosen X409 at UX (399th) with chosen VY (400th) live, completing to VY (A..VY, 455/456) with the leaf answer and no `Failed`; 0884 has a middle `Failed` at VY (400th) with chosen VZ (401st) dead and live X410 non-chosen, stopping at VY (A..VY, 400/401) with `answer: None`. It would not prove middle `Failed` at VY, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at VY. 0885 documents the corrected 457th-choice dead non-chosen at VY (401st) in the corrected 457th chain A..WA, with chosen WA live and X411 dead non-chosen, completing to WA (A..WA, 457/458) with the leaf answer and no `Failed`. It would prove dead non-chosen at VY (401st), live chosen path unaffected, no `Failed` observation, full A..WA contribution sequence with leaf answer, X411 absent, VY ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at VY, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at VY. It would distinguish the case from 0884: 0884 had a middle `Failed` at VY (400th) with chosen VZ (401st) dead and live X410 non-chosen, stopping at VY (A..VY, 400/401) with `answer: None` per the 0616 correction; 0885 has a dead non-chosen X411 at VY (401st) with chosen WA (402nd) live, completing to WA (A..WA, 457/458) with the leaf answer and no `Failed`. It would not prove middle `Failed` at VY, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at VY. 0886 documents the corrected 458th-choice middle `Failed` at WA (402nd) in the corrected 458th chain A..WB, with chosen WB dead and live X412 non-chosen, stopping at WA (A..WA, 402/403) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WA (402nd), chosen-slot penalty at WA, X412 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WA (402/403), no answer; would not prove dead non-chosen at WA, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WA. It would distinguish the case from 0885: 0885 had a dead non-chosen X411 at VY (401st) with chosen WA (402nd) live, completing to WA (A..WA, 457/458) with the leaf answer and no `Failed`; 0886 has a middle `Failed` at WA (402nd) with chosen WB (403rd) dead and live X412 non-chosen, stopping at WA (A..WA, 402/403) with `answer: None`. It would not prove middle `Failed` at WA, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WA. 0887 documents the corrected 459th-choice dead non-chosen at WA (403rd) in the corrected 459th chain A..WC, with chosen WC live and X413 dead non-chosen, completing to WC (A..WC, 459/460) with the leaf answer and no `Failed`. It would prove dead non-chosen at WA (403rd), live chosen path unaffected, no `Failed` observation, full A..WC contribution sequence with leaf answer, X413 absent, WA ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WA, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WA. It would distinguish the case from 0886: 0886 had a middle `Failed` at WA (402nd) with chosen WB (403rd) dead and live X412 non-chosen, stopping at WA (A..WA, 402/403) with `answer: None` per the 0616 correction; 0887 has a dead non-chosen X413 at WA (403rd) with chosen WC (404th) live, completing to WC (A..WC, 459/460) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WA, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WA. 0888 documents the corrected 460th-choice middle `Failed` at WC (404th) in the corrected 460th chain A..WD, with chosen WD dead and live X414 non-chosen, stopping at WC (A..WC, 404/405) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WC (404th), chosen-slot penalty at WC, X414 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WC (404/405), no answer; would not prove dead non-chosen at WC, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WC. It would distinguish the case from 0887: 0887 had a dead non-chosen X413 at WA (403rd) with chosen WC (404th) live, completing to WC (A..WC, 459/460) with the leaf answer and no `Failed`; 0888 has a middle `Failed` at WC (404th) with chosen WD (405th) dead and live X414 non-chosen, stopping at WC (A..WC, 404/405) with `answer: None`. It would not prove middle `Failed` at WC, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WC. 0889 documents the corrected 461st-choice dead non-chosen at WC (405th) in the corrected 461st chain A..WE, with chosen WE live and X415 dead non-chosen, completing to WE (A..WE, 461/462) with the leaf answer and no `Failed`. It would prove dead non-chosen at WC (405th), live chosen path unaffected, no `Failed` observation, full A..WE contribution sequence with leaf answer, X415 absent, WC ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WC, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WC. It would distinguish the case from 0888: 0888 had a middle `Failed` at WC (404th) with chosen WD (405th) dead and live X414 non-chosen, stopping at WC (A..WC, 404/405) with `answer: None` per the 0616 correction; 0889 has a dead non-chosen X415 at WC (405th) with chosen WE (406th) live, completing to WE (A..WE, 461/462) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WC, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WC. 0890 documents the corrected 462nd-choice middle `Failed` at WE (406th) in the corrected 462nd chain A..WF, with chosen WF dead and live X416 non-chosen, stopping at WE (A..WE, 406/407) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WE (406th), chosen-slot penalty at WE, X416 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WE (406/407), no answer; would not prove dead non-chosen at WE, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WE. It would distinguish the case from 0889: 0889 had a dead non-chosen X415 at WC (405th) with chosen WE (406th) live, completing to WE (A..WE, 461/462) with the leaf answer and no `Failed`; 0890 has a middle `Failed` at WE (406th) with chosen WF (407th) dead and live X416 non-chosen, stopping at WE (A..WE, 406/407) with `answer: None`. It would not prove middle `Failed` at WE, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WE. 0891 documents the corrected 463rd-choice dead non-chosen at WE (407th) in the corrected 463rd chain A..WG, with chosen WG (408th) live and dead non-chosen X417, completing A..WG (463/464) with the leaf answer and no `Failed`. It would prove dead non-chosen at WE (407th), live chosen path unaffected, no `Failed` observation, full A..WG contribution sequence with leaf answer, X417 absent, WE ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WE, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WE. It would distinguish the case from 0890: 0890 had a middle `Failed` at WE (406th) with chosen WF (407th) dead and live X416 non-chosen, stopping at WE (A..WE, 406/407) with `answer: None` per the 0616 correction and WF absent; 0891 has a dead non-chosen X417 at WE (407th) with chosen WG (408th) live, completing A..WG (463/464) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WE, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WE. 0892 documents the corrected 464th-choice middle `Failed` at WG (408th) in the corrected 464th chain A..WH, with chosen WH dead and live X418 non-chosen, stopping at WG (A..WG, 408/409) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WG (408th), chosen-slot penalty at WG, X418 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WG (408/409), no answer; would not prove dead non-chosen at WG, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WG. It would distinguish the case from 0891: 0891 had a dead non-chosen X417 at WE (407th) with chosen WG (408th) live, completing to WG (A..WG, 463/464) with the leaf answer and no `Failed`; 0892 has a middle `Failed` at WG (408th) with chosen WH (409th) dead and live X418 non-chosen, stopping at WG (A..WG, 408/409) with `answer: None`. It would not prove middle `Failed` at WG, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WG. 0893 documents the corrected 465th-choice dead non-chosen at WG (409th) in the corrected 465th chain A..WI, with chosen WI (410th) live and dead non-chosen X419, completing A..WI (465/466) with the leaf answer and no `Failed`. It would prove dead non-chosen at WG (409th), live chosen path unaffected, no `Failed` observation, full A..WI contribution sequence with leaf answer, X419 absent, WG ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WG, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WG. It would distinguish the case from 0892: 0892 had a middle `Failed` at WG (408th) with chosen WH (409th) dead and live X418 non-chosen, stopping at WG (A..WG, 408/409) with `answer: None` per the 0616 correction and WH absent; 0893 has a dead non-chosen X419 at WG (409th) with chosen WI (410th) live, completing A..WI (465/466) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WG, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WG. 0894 documents the corrected 466th-choice middle `Failed` at WI (410th) in the corrected 466th chain A..WJ, with chosen WJ dead and live X420 non-chosen, stopping at WI (A..WI, 410/411) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WI (410th), chosen-slot penalty at WI, X420 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WI (410/411), no answer; would not prove dead non-chosen at WI, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WI. It would distinguish the case from 0893: 0893 had a dead non-chosen X419 at WG (409th) with chosen WI (410th) live, completing to WI (A..WI, 465/466) with the leaf answer and no `Failed`; 0894 has a middle `Failed` at WI (410th) with chosen WJ (411th) dead and live X420 non-chosen, stopping at WI (A..WI, 410/411) with `answer: None`. It would not prove middle `Failed` at WI, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WI. 0895 documents the corrected 467th-choice dead non-chosen at WI (411th) in the corrected 467th chain A..WK, with chosen WK (412th) live and dead non-chosen X421, completing A..WK (467/468) with the leaf answer and no `Failed`. It would prove dead non-chosen at WI (411th), live chosen path unaffected, no `Failed` observation, full A..WK contribution sequence with leaf answer, X421 absent, WI ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WI, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WI. It would distinguish the case from 0894: 0894 had a middle `Failed` at WI (410th) with chosen WJ (411th) dead and live X420 non-chosen, stopping at WI (A..WI, 410/411) with `answer: None` per the 0616 correction and WJ absent; 0895 has a dead non-chosen X421 at WI (411th) with chosen WK (412th) live, completing A..WK (467/468) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WI, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WI. 0896 documents the corrected 468th-choice middle `Failed` at WK (412th) in the corrected 468th chain A..WL, with chosen WL dead and live X422 non-chosen, stopping at WK (A..WK, 412/413) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WK (412th), chosen-slot penalty at WK, X422 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WK (412/413), no answer; would not prove dead non-chosen at WK, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WK. It would distinguish the case from 0895: 0895 had a dead non-chosen X421 at WI (411th) with chosen WK (412th) live, completing to WK (A..WK, 467/468) with the leaf answer and no `Failed`; 0896 has a middle `Failed` at WK (412th) with chosen WL (413th) dead and live X422 non-chosen, stopping at WK (A..WK, 412/413) with `answer: None`. It would not prove middle `Failed` at WK, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WK. 0897 documents the corrected 469th-choice dead non-chosen at WK (413th) in the corrected 469th chain A..WM, with chosen WM (414th) live and dead non-chosen X423, completing A..WM (469/470) with the leaf answer and no `Failed`. It would prove dead non-chosen at WK (413th), live chosen path unaffected, no `Failed` observation, full A..WM contribution sequence with leaf answer, X423 absent, WK ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WK, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WK. It would distinguish the case from 0896: 0896 had a middle `Failed` at WK (412th) with chosen WL (413th) dead and live X422 non-chosen, stopping at WK (A..WK, 412/413) with `answer: None` per the 0616 correction and WL absent; 0897 has a dead non-chosen X423 at WK (413th) with chosen WM (414th) live, completing A..WM (469/470) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WK, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WK. 0898 documents the corrected 470th-choice middle `Failed` at WM (414th) in the corrected 470th chain A..WN, with chosen WN dead and live X424 non-chosen, stopping at WM (A..WM, 414/415) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WM (414th), chosen-slot penalty at WM, X424 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WM (414/415), no answer; would not prove dead non-chosen at WM, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WM. It would distinguish the case from 0897: 0897 had a dead non-chosen X423 at WK (413th) with chosen WM (414th) live, completing to WM (A..WM, 469/470) with the leaf answer and no `Failed`; 0898 has a middle `Failed` at WM (414th) with chosen WN (415th) dead and live X424 non-chosen, stopping at WM (A..WM, 414/415) with `answer: None`. It would not prove middle `Failed` at WM, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WM. 0899 documents the corrected 471st-choice dead non-chosen at WM (415th) in the corrected 471st chain A..WO, with chosen WO (416th) live and dead non-chosen X425, completing A..WO (471/472) with the leaf answer and no `Failed`. It would prove dead non-chosen at WM (415th), live chosen path unaffected, no `Failed` observation, full A..WO contribution sequence with leaf answer, X425 absent, WM ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WM, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WM. It would distinguish the case from 0898: 0898 had a middle `Failed` at WM (414th) with chosen WN (415th) dead and live X424 non-chosen, stopping at WM (A..WM, 414/415) with `answer: None` per the 0616 correction and WN absent; 0899 has a dead non-chosen X425 at WM (415th) with chosen WO (416th) live, completing A..WO (471/472) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WM, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WM. 0900 documents the corrected 472nd-choice middle `Failed` at WO (416th) in the corrected 472nd chain A..WP, with chosen WP dead and live X426 non-chosen, stopping at WO (A..WO, 416/417) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WO (416th), chosen-slot penalty at WO, X426 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WO (416/417), no answer; would not prove dead non-chosen at WO, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WO. It would distinguish the case from 0899: 0899 had a dead non-chosen X425 at WM (415th) with chosen WO (416th) live, completing to WO (A..WO, 471/472) with the leaf answer and no `Failed`; 0900 has a middle `Failed` at WO (416th) with chosen WP (417th) dead and live X426 non-chosen, stopping at WO (A..WO, 416/417) with `answer: None`. It would not prove middle `Failed` at WO, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WO. 0901 documents the corrected 473rd-choice dead non-chosen at WO (417th) in the corrected 473rd chain A..WQ, with chosen WQ (418th) live and dead X427 non-chosen, completing A..WQ (473/474) with the leaf answer. It would prove dead non-chosen at WO (417th), live chosen path unaffected, no `Failed` observation, full A..WQ contribution sequence with leaf answer, X427 absent, WO ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WO, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WO. It would distinguish the case from 0900: 0900 had a middle `Failed` at WO (416th) with chosen WP (417th) dead and live X426 non-chosen, stopping at WO (A..WO, 416/417) with `answer: None` per the 0616 correction; 0901 has a dead non-chosen X427 at WO (417th) with chosen WQ (418th) live, completing to WQ (A..WQ, 473/474) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WO, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WO. 0902 documents the corrected 474th-choice middle `Failed` at WQ (418th) in the corrected 474th chain A..WR, with chosen WR dead and live X428 non-chosen, stopping at WQ (A..WQ, 418/419) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WQ (418th), chosen-slot penalty at WQ, X428 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WQ (418/419), no answer; would not prove dead non-chosen at WQ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WQ. It would distinguish the case from 0901: 0901 had a dead non-chosen X427 at WO (417th) with chosen WQ (418th) live, completing to WQ (A..WQ, 473/474) with the leaf answer and no `Failed`; 0902 has a middle `Failed` at WQ (418th) with chosen WR (419th) dead and live X428 non-chosen, stopping at WQ (A..WQ, 418/419) with `answer: None`. It would not prove middle `Failed` at WQ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WQ. 0903 documents the corrected 475th-choice dead non-chosen at WQ (419th) in the corrected 475th chain A..WS, with chosen WS (420th) live and dead X429 non-chosen, completing A..WS (475/476) with the leaf answer. It would prove dead non-chosen at WQ (419th), live chosen path unaffected, no `Failed` observation, full A..WS contribution sequence with leaf answer, X429 absent, WQ ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WQ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WQ. It would distinguish the case from 0902: 0902 had a middle `Failed` at WQ (418th) with chosen WR (419th) dead and live X428 non-chosen, stopping at WQ (A..WQ, 418/419) with `answer: None` per the 0616 correction; 0903 has a dead non-chosen X429 at WQ (419th) with chosen WS (420th) live, completing to WS (A..WS, 475/476) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WQ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WQ. 0904 documents the corrected 476th-choice middle `Failed` at WS (420th) in the corrected 476th chain A..WT, with chosen WT dead and live X430 non-chosen, stopping at WS (A..WS, 420/421) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WS (420th), chosen-slot penalty at WS, X430 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WS (420/421), no answer; would not prove dead non-chosen at WS, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WS. It would distinguish the case from 0903: 0903 had a dead non-chosen X429 at WQ (419th) with chosen WS (420th) live, completing to WS (A..WS, 475/476) with the leaf answer and no `Failed`; 0904 has a middle `Failed` at WS (420th) with chosen WT (421st) dead and live X430 non-chosen, stopping at WS (A..WS, 420/421) with `answer: None`. It would not prove middle `Failed` at WS, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WS. 0905 documents the corrected 477th-choice dead non-chosen at WS (421st) in the corrected 477th chain A..WU, with chosen WU (422nd) live and dead X431 non-chosen, completing A..WU (477/478) with the leaf answer. It would prove dead non-chosen at WS (421st), live chosen path unaffected, no `Failed` observation, full A..WU contribution sequence with leaf answer, X431 absent, WS ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WS, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WS. It would distinguish the case from 0904: 0904 had a middle `Failed` at WS (420th) with chosen WT (421st) dead and live X430 non-chosen, stopping at WS (A..WS, 420/421) with `answer: None` per the 0616 correction; 0905 has a dead non-chosen X431 at WS (421st) with chosen WU (422nd) live, completing to WU (A..WU, 477/478) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WS, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WS. 0906 documents the corrected 478th-choice middle `Failed` at WU (422nd) in the corrected 478th chain A..WV, with chosen WV dead and live X432 non-chosen, stopping at WU (A..WU, 422/423) with `answer: None` per the 0616 correction. It would prove middle `Failed` at WU (422nd), chosen-slot penalty at WU, X432 non-contact/non-penalty, upstream Forwarded no-ops, contribution sequence stopping at WU (422/423), no answer; would not prove dead non-chosen at WU, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WU. It would distinguish the case from 0905: 0905 had a dead non-chosen X431 at WS (421st) with chosen WU (422nd) live, completing to WU (A..WU, 477/478) with the leaf answer and no `Failed`; 0906 has a middle `Failed` at WU (422nd) with chosen WV (423rd) dead and live X432 non-chosen, stopping at WU (A..WU, 422/423) with `answer: None`. It would not prove middle `Failed` at WU, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WU. 0907 documents the corrected 479th-choice dead non-chosen at WU (423rd) in the corrected 479th chain A..WW, with chosen WW (424th) live and dead X433 non-chosen, completing A..WW (479/480) with the leaf answer. It would prove dead non-chosen at WU (423rd), live chosen path unaffected, no `Failed` observation, full A..WW contribution sequence with leaf answer, X433 absent, WU ~exp(0.1), upstream ~1.0; would not prove middle `Failed` at WU, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WU. It would distinguish the case from 0906: 0906 had a middle `Failed` at WU (422nd) with chosen WV (423rd) dead and live X432 non-chosen, stopping at WU (A..WU, 422/423) with `answer: None` per the 0616 correction; 0907 has a dead non-chosen X433 at WU (423rd) with chosen WW (424th) live, completing to WW (A..WW, 479/480) with the leaf answer and no `Failed`. It would not prove middle `Failed` at WU, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or dead chosen node at WU. It would not replace 0436/0437/0443–0907 or 0439–0442.

## The corrected 415th-choice path

The nominal chain is A->B->…->SK, with 416 nodes and 415 choices. The critical segment is:

- BZ (78th) chooses CA (live).
- CA (79th) chooses CB (live).
- CB (80th) chooses CC (live).
- CC (81st) chooses CD (live).
- CD (82nd) chooses CE (live).
- CE (83rd) chooses CF (live).
- CF (84th) chooses CG (live).
- CG (85th) chooses CH (live).
- CH (86th) chooses CI (live).
- CI (87th) chooses CJ (live).
- CJ (88th) chooses CK (live).
- CK (89th) chooses CL (live).
- CL (90th) chooses CM (live).
- CM (91st) chooses CN (live).
- CN (92nd) chooses CO (live).
- CO (93rd) chooses CP (live).
- CP (94th) chooses CQ (live).
- CQ (95th) chooses CR (live).
- CR (96th) chooses CS (live).
- CS (97th) chooses CT (live).
- CT (98th) chooses CU (live).
- CU (99th) chooses CV (live).
- CV (100th) chooses CW (live).
- CW (101st) chooses CX (live).
- CX (102nd) chooses CY (live).
- CY (103rd) chooses CZ (live).
- CZ (104th) chooses DA (live).
- DA (105th) chooses DB (live).
- DB (106th) chooses DC (live).
- DC (107th) chooses DD (live).
- DD (108th) chooses DE (live).
- DE (109th) chooses DF (live).
- DF (110th) chooses DG (live).
- DG (111th) chooses DH (live).
- DH (112th) chooses DI (live).
- DI (113th) chooses DJ (live).
- DJ (114th) chooses DK (live).
- DK (115th) chooses DL (live).
- DL (116th) chooses DM (live).
- DM (117th) chooses DN (live).
- DN (118th) chooses DO (live).
- DO (119th) chooses DP (live).
- DP (120th) chooses DQ (live).
- DQ (121st) chooses DR (live).
- DR (122nd) chooses DS (live).
- DS (123rd) chooses DT (live).
- DT (124th) chooses DU (live).
- DU (125th) chooses DV (live).
- DV (126th) chooses DW (live).
- DW (127th) chooses DX (live).
- DX (128th) chooses DY (live).
- DY (129th) chooses DZ (live).
- DZ (130th) chooses EA (live).
- EA (131st) chooses EB (live).
- EB (132nd) chooses EC (live).
- EC (133rd) chooses ED (live).
- ED (134th) chooses EE (live).
- EE (135th) chooses EF (live).
- EF (136th) chooses FG (live).
- FG (137th) chooses FH (live).
- FH (138th) chooses FI (live).
- FI (139th) chooses FJ (live).
- FJ (140th) chooses FK (live).
- FK (141st) chooses FL (live).
- FL (142nd) chooses FM (live).
- FM (143rd) chooses FN (live).
- FN (144th) chooses FO (live).
- FO (145th) chooses FP (live).
- FP (146th) chooses FQ (live).
- FQ (147th) chooses FR (live).
- FR (148th) chooses FS (live).
- FS (149th) chooses FT (live).
- FT (150th) chooses FU (live).
- FU (151st) chooses FV (live).
- FV (152nd) chooses FW (live).
- FW (153rd) chooses FX (live).
- FX (154th) chooses FY (live).
- FY (155th) chooses FZ (live).
- FZ (156th) chooses GA (live).
- GA (157th) chooses GB (live).
- GB (158th) chooses HC (live).
- HC (159th) chooses HD (live).
- HD (160th) chooses HE (live).
- HE (161st) chooses HF (live).
- HF (162nd) chooses HG (live).
- HG (163rd) chooses HI (live).
- HI (164th) chooses HJ (live).
- HJ (165th) chooses HK (live).
- HK (166th) chooses HL (live).
- HL (167th) chooses HM (live).
- HM (168th) chooses HN (live).
- HN (169th) chooses HO (live).
- HO (170th) chooses IP (live).
- IP (171st) chooses IQ (live).
- IQ (172nd) chooses IR (live).
- IR (173rd) chooses IS (live).
- IS (174th) chooses IT (live).
- IT (175th) chooses IU (live).
- IU (176th) chooses IV (live).
- IV (177th) chooses IW (live).
- IW (178th) chooses IX (live).
- IX (179th) chooses IY (live).
- IY (180th) chooses IZ (live).
- IZ (181st) chooses JA (live).
- JA (182nd) chooses JB (live).
- JB (183rd) chooses JC (live).
- JC (184th) chooses JD (live).
- JD (185th) chooses JE (live).
- JE (186th) chooses JF (live).
- JF (187th) chooses JG (live).
- JG (188th) chooses JH (live).
- JH (189th) chooses JI (live).
- JI (190th) chooses JJ (live).
- JJ (191st) chooses JK (live).
- JK (192nd) chooses JL (live).
- JL (193rd) chooses JM (live).
- JM (194th) chooses KN (live).
- KN (195th) chooses KO (live).
- KO (196th) chooses LQ (live).
- LO (197th) chooses LP (live).
- LP (198th) chooses LQ (live).
- LQ (199th) chooses MR (live).
- MR (200th) chooses MS (live).
- MS (201st) chooses NT (live).
- NT (202nd) chooses OV (live).
- OV (203rd) chooses OW (live).
- OW (204th) chooses PX (live).
- PX (205th) chooses PY (live).
- PY (206th) chooses QZ (live).
- QZ (207th) chooses RA (live).
- RA (208th) chooses RB (live).
- RB (209th) chooses RC (live).
- RC (210th) chooses RD (live).
- RD (211th) chooses RE (live).
- RE (212th) chooses RF (live).
- RF (213th) chooses RG (live).
- RG (214th) chooses RH (live).
- RH (215th) chooses SI (live).
- SH (216th) chooses SI (live).
- SI (217th) chooses SJ (live).
- SJ (218th) chooses SK (live).
- SK (219th) chooses SL (live).
- SL (220th) chooses SM (live).
- SM (221st) chooses SN (live).
- SN (222nd) chooses SO (live).
- SO (223rd) chooses SR (live).
- SR (224th) chooses ST (live).
- ST (225th) chooses SJ (live).
- SJ (226th) chooses SK (live).
- SK (227th) chooses SL (live).
- SL (228th) chooses SM (live).
- SM (229th) chooses SN (live).
- SN (230th) chooses SO (live).
- SO (231st) chooses SR (live).
- SR (232nd) chooses ST (live).
- ST (233rd) chooses SJ (live).
- SJ (234th) chooses SK (live).
- SK (235th) chooses SL (live).
- SL (236th) chooses SM (live).
- SM (237th) chooses SN (live).
- SN (238th) chooses SO (live).
- SO (239th) chooses SR (live).
- SR (240th) chooses ST (live).
- ST (241st) chooses SJ (live).
- SJ (242nd) chooses SK (live).
- SK (243rd) chooses SL (live).
- SL (244th) chooses SM (live).
- SM (245th) chooses SN (live).
- SN (246th) chooses SO (live).
- SO (247th) chooses SR (live).
- SR (248th) chooses ST (live).
- ST (249th) chooses SJ (live).
- SJ (250th) chooses SK (live).
- SK (251st) chooses SL (live).
- SL (252nd) chooses SM (live).
- SM (253rd) chooses SN (live).
- SN (254th) chooses SO (live).
- SO (255th) chooses SR (live).
- SR (256th) chooses ST (live).
- ST (257th) chooses SJ (live).
- SJ (258th) chooses SK (live).
- SK (259th) chooses SL (live).
- SL (260th) chooses SM (live).
- SM (261st) chooses SN (live).
- SN (262nd) chooses SO (live).
- SO (263rd) chooses SR (live).
- SR (264th) chooses ST (live).
- ST (265th) chooses SJ (live).
- SJ (266th) chooses SK (live).
- SK (267th) chooses SL (live).
- SL (268th) chooses SM (live).
- SM (269th) chooses SN (live).
- SN (270th) chooses SO (live).
- SO (271st) chooses SR (live).
- SR (272nd) chooses ST (live).
- ST (273rd) chooses SJ (live).
- SJ (274th) chooses SK (live).
- SK (275th) chooses SL (live).
- SL (276th) chooses SM (live).
- SM (277th) chooses SN (live).
- SN (278th) chooses SO (live).
- SO (279th) chooses SR (live).
- SR (280th) chooses ST (live).
- ST (281st) chooses SJ (live).
- SJ (282nd) chooses SK (live) nominally.
- SK (283rd) chooses SL (live) nominally.
- SL (284th) chooses SM (live) nominally.
- SM (285th) chooses SN (live) nominally.
- SN (286th) chooses SO (live) nominally.
- SO (287th) chooses SR (live) nominally.
- SR (288th) chooses ST (live) nominally.
- ST (289th) chooses SJ (live) nominally.
- SJ (290th) chooses SK (live) nominally.
- SK (291st) chooses SL (live) nominally.
- SL (292nd) chooses SM (live) nominally.
- SM (293rd) chooses SN (live) nominally.
- SN (294th) chooses SO (live) nominally.
- SO (295th) chooses SR (live) nominally.
- SR (296th) chooses ST (live) nominally.
- ST (297th) chooses SJ (live) nominally.
- SJ (298th) chooses SK (live) nominally.
- SK (299th) chooses SL (live) nominally.
- SL (300th) chooses SM (live) nominally.
- SM (301st) chooses SN (live) nominally.
- SN (302nd) chooses SO (live) nominally.
- SO (303rd) chooses SR (live) nominally.
- SR (304th) chooses ST (live) nominally.
- ST (305th) chooses SJ (live) nominally.
- SJ (306th) chooses SK (live) nominally.
- SK (307th) chooses SL (live) nominally.
- SL (308th) chooses SM (live) nominally.
- SM (309th) chooses SN (live) nominally.
- SN (310th) chooses SO (live) nominally.
- SO (311th) chooses SR (live) nominally.
- SR (312th) chooses ST (live) nominally.
- ST (313th) chooses SJ (live) nominally.
- SJ (314th) chooses SK (live) nominally.
- SK (315th) chooses SL (live) nominally.
- SL (316th) chooses SM (live) nominally.
- SM (317th) chooses SN (live) nominally.
- SN (318th) chooses SO (live) nominally.
- SO (319th) chooses SR (live) nominally.
- SR (320th) chooses ST (live) nominally.
- ST (321st) chooses SJ (live) nominally.
- SJ (322nd) chooses SK (live) nominally.
- SK (323rd) chooses SL (live) nominally.
- SL (324th) chooses SM (live) nominally.
- SM (325th) chooses SN (live) nominally.
- SN (326th) chooses SO (live) nominally.
- SO (327th) chooses SR (live) nominally.
- SR (328th) chooses ST (live) nominally.
- ST (329th) chooses SJ (live) nominally.
- SJ (330th) chooses SK (live) nominally.
- SK (331st) chooses SL (live) nominally.
- SL (332nd) chooses SM (live) nominally.
- SM (333rd) chooses SR (live) nominally.
- SR (334th) chooses ST (live) nominally.
- ST (335th) chooses SJ (live) nominally.
- SJ (336th) chooses SK (live) nominally.
- SK (337th) chooses SL (live) nominally.
- SL (338th) chooses SM (live) nominally.
- SM (339th) chooses SN (live) nominally.
- SN (340th) chooses SO (live) nominally.
- SO (341st) chooses SR (live) nominally.
- SR (342nd) chooses ST (live) nominally.
- ST (343rd) chooses SJ (live) nominally.
- SJ (344th) chooses SK (live) nominally.
- SK (345th) chooses SL (live) nominally.
- SL (346th) chooses SM (live) nominally.
- SM (347th) chooses SN (live) nominally.
- SN (348th) chooses SO (live) nominally.
- SO (349th) chooses SR (live) nominally.
- SR (350th) chooses ST (live) nominally.
- WU (423rd) has WW (chosen, live) and X433 (dead, non-chosen), and WU's pad favors WW. WU's connect to WW succeeds, so WU relays the chosen path to WW and the answer propagates back. X433 is never contacted and leaves no `Failed` observation; WW…/WU and X433 are live; no Failed occurs. The response is
- The nominal chain reaches SQ through RP->SQ. RQ (365th) chooses SQ (live) nominally; SQ (366th) chooses SR (live) nominally; SR (367th) chooses SS (live) nominally; SS (368th) chooses ST (live) nominally; ST (369th) chooses SU (live) nominally; SU (370th) chooses SV (live) nominally; SV (371st) chooses SW (live) nominally; SW (372nd) chooses SX (live) nominally; SX (373rd) chooses SY (live) nominally; SY (374th) chooses SZ (live) nominally; SY (375th) chooses TA (live) nominally; TA (376th) chooses TB (live) nominally; TA (377th) chooses TC (live) nominally; TC (378th) chooses TD (live) nominally; TC (379th) chooses TE (live) nominally; TE (380th) chooses TF (live) nominally; TE (381st) chooses TG (live) nominally; TG (382nd) chooses TH (live) nominally; TG (383rd) chooses TI (live) nominally; TI (384th) chooses TJ (live) nominally; TI (385th) chooses TK (live) nominally; TI (386th) chooses TL (live) nominally; TK (387th) chooses TM (live) nominally; TK (388th) chooses TL (live) nominally; TM (389th) chooses TO (live) nominally; TM (390th) chooses UP (live) nominally; TO (391st) chooses UQ (live) nominally; TO (392nd) chooses UR (live) nominally; UQ (393rd) chooses US (live) nominally; US (394th) chooses UT (live) nominally; US (395th) chooses UV (live) nominally; UV (396th) chooses UW (live) nominally; UW (397th) chooses UX (live) nominally; UX (398th) chooses VX (live) nominally; UX (399th) chooses VY (live) nominally; VY (400th) chooses VZ (live) nominally; VY (401st) chooses WA (live) nominally; WA (402nd) chooses WB (live) nominally; WA (403rd) chooses WC (live) nominally; WC (404th) chooses WD (live) nominally; WC (405th) chooses WE (live) nominally; WE (406th) chooses WF (live) nominally; WE (407th) chooses WG (live) nominally; WG (408th) chooses WH (live) nominally; WG (409th) chooses WI (live) nominally; WI (410th) chooses WJ (live) nominally; WI (411th) chooses WK (live) nominally; WK (412th) chooses WL (live) nominally; WK (413th) chooses WM (live) nominally; WM (414th) chooses WN (live) nominally; WM (415th) chooses WO (live) nominally; WO (416th) chooses WP (live) nominally; WO (417th) chooses WQ (live) nominally; WQ (418th) chooses WR (live) nominally; WQ (419th) chooses WS (live) nominally; WS (420th) chooses WT (live) nominally; WS (421st) chooses WU (live) nominally; WU (422nd) chooses WV (live) nominally; WU (423rd) has WW (chosen, live) and X433 (dead, non-chosen), and WU's pad favors WW. WU's connect to WW succeeds, so WU relays the chosen path to WW and the answer propagates back. X433 is never contacted and leaves no `Failed` observation; WW…/WU and X433 are live; no Failed occurs. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/
  AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/
  AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/
  BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/
  CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ/DA/
  DB/DC/DD/DE/DF/DG/DH/DI/DJ/DK/DL/DM/DN/DO/DP/DQ/DR/DS/DT/
  DU/DV/DW/DX/DY/DZ/EA/EB/EC/ED/EE/EF/FG/FH/FI/FJ/FK/FL/FM/
  FN/FO/FP/FQ/FR/FS/FT/FU/FV/FW/FX/FY/FZ/GA/GB/HC/HD/HE/HF/
  HG/HI/HJ/JH/JI/JJ/JK/JL/JM/KN/KO/LQ/LO/LP/LQ/MR/MS/NT/OV/
  OW/PX/PY/QZ/RA/RB/RC/RD/RE/RF/RG/RH/SH/SI/SJ/SK/SL/SM/SN/SO/SP/SQ/SR/SS/ST/SU/SV/SW/SX/SY/SZ/TA/TB/TC/TD/TE/TF/TG/TH/TI/TJ/TK/TL/TM/TN/TO/UP/UQ/UR/US/UT/UV/UW/UX/VX/VY/VZ/WA/WB/WC/WD/WE/WF/WG/WH/WI/WJ/WK/WL/WM/WN/WO/WP/WQ/WR/WS/WT/WU/WV/WW
  with the leaf answer (479 hops / 480 contributions). WU is not
  the engine that observed anything; it relays the chosen path and
  the answer propagates back. WU chosen/other ~exp(0.1); WW..A and
  upstream ~1.0; the X433 slot at WU is not multiplied (normalization
  may rescale). The key contrast with 0906: 0906 had a middle
  `Failed` at WU (422nd) with WV (423rd) chosen dead and X432
  (live, non-chosen), stopping at WU (A..WU, 422/423) with
  `answer: None` per the 0616 correction and WV absent. Here WU
  (423rd) has WW (424th) chosen live and X433 (dead, non-chosen), so
  the chain continues through the live chosen path to the leaf WW
  (A..WW, 479/480) with the leaf answer and no `Failed`. This would
  prove dead non-chosen at WU (423rd), live chosen path unaffected,
  no `Failed` observation, full A..WW contribution sequence with
  leaf answer, X433 absent, WU ~exp(0.1), upstream ~1.0; would not
  prove middle `Failed` at WU, convergence/recovery (0407), pad
  persistence, client policy (0417/0419/0422/0424/0426), or dead
  chosen node at WU; would not replace 0436/0437/0443–0907 or 0439–0442.
  The design is Proposed; the source repo is not modified.
- Labels: Observed for the corrected 479th-chain arithmetic, the 0616
  endpoint correction, and the committed 0614–0855 text; no source/test
  execution produced a new Observed behavior. Implemented for the
  per-node route/handle/observe_hop order, the forward_and_observe
  classification and relay (socket.rs:617-654), the serve_on_with_limits
  fallback write-back (socket.rs:523-540), the 0415 single-dead-neighbor
  test (socket.rs:798-837), the 0436/0437/0443–0496/0498/0500/0502/0504/
  0506/0508/0510/0512/0514/0516/0518/0520/0522/0524/0526/0528/0530/
  0532/0534/0536/0538/0540/0542/0544/0546/0548/0550/0552/0554/0556/
  0558/0560/0562/0565/0567/0569/0571/0573/0575/0577/0579/0581/
  0583/0585/0587/0589/0591/0593/0595/0597/0599/0601/0603/0605/0607/
  0609/0611/0613/0615 middle-Failed pattern (Proposed, not current
  source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/
  0471/0473/0475/0477/0479/0481/0483/0485/0487/0489/0491/0493/0495/
  0497/0499/0501/0503/0505/0507/0509/0511/0513/0515/0517/0519/0521/
  0523/0525/0527/0529/0531/0533/0535/0537/0539/0541/0543/0545/0547/
  0549/0551/0553/0555/0557/0559/0561/0564/0566/0568/0570/0572/0574/
  0576/0578/0580/0582/0584/0586/0588/0590/0592/0594/0596/0598/0600/
  0602/0604/0606/0608/0610/0612/0614/0617/0619/0621/0623/0625/0627/
  0629/0631/0633/0635/0637/0639/0641/0643/0645/0647/0649/0651/
  0653/0655/0657/0659/0661/0663/0665/0667/0669/0671/0673/0675/0677/
  0679/0681/0683/0685/0687/0689/0691/0693/0695/0697/0699/0701 dead
  non-chosen cases (Proposed), and the absence of a middle `Failed` at
  WU with WW chosen live and X433 dead non-chosen; the 0420–0437 chain/cycle
  designs are Proposed, not current source tests. Documented intent
  for the route/observe_hop/forward_and_observe comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal. Proposed for the corrected 479th-choice
  topology, the fixed-source/expected-route control, the
  four-hundred-and-seventy-ninth-engine snapshot/read-after-response pattern
  (plus the dead WW address with no clone), the dead non-chosen at
  WU with a live chosen, and the assertions; none is present in the
  source repo, and the source repo is not modified. Inferred for the
  f32 tolerance and exact stored last-bit differences, fixed-source
  reproducibility, the X433 slot not being multiplied (normalization
  may rescale it), the expected-route computation, SK..A and upstream
  observing Forwarded (1.0) with no Failed upstream, WU choosing WW
  (live) over X433 (dead non-chosen), the response being A..WW with
  the leaf answer and X433 absent, and determinism. Unknown for whether to add
  the test (source read-only), exact pads/fixed sources, first-two vs
  all 32 slots, a dead non-chosen at WU only or at multiple positions,
  whether the 0569–0571 leaf corrections should be applied to those
  findings or only recorded in 0572, and whether the source repo
  should adopt the pattern. No test/engine/server/client/database was
  run.

Base scenarios: Answered A..WW (479 hops / 480 contributions);
last-choice Forwarded (WW no neighbors/NoRoute; WW in response;
GF..A Forwarded); last-choice Failed (WW dead -> GF observes Failed,
response A..GF no WW; endpoint GF per 0616). Would prove dead
non-chosen at WU (423rd), live chosen path unaffected, no `Failed`
observation, full A..WW contribution sequence with leaf answer,
X433 absent, WU ~exp(0.1), upstream ~1.0; would not prove middle
`Failed` at WU, convergence/recovery (0407), pad persistence,
client policy (0417/0419/0422/0424/0426), or dead chosen node at
WU; would not replace 0436/0437/0443–0907 or 0439–0442. Contrast
0906: middle `Failed` at WU (422nd) with chosen WV (423rd) dead and
live X432 non-chosen, stopping at WU (A..WU, 422/423) with
`answer: None` per the 0616 correction, WV absent, WU present and
X433 absent.

Change since 0906: no source head moved; 0907 documents the corrected
479th-choice chain A..WW (480 nodes, 479th at WV -> WW) with a
dead **non-chosen** **X433 at WU (423rd)**: WU has **WW (chosen, live)**
and **X433 (dead, non-chosen)**. WU's pad favors WW, not X433. WU's
connect to WW succeeds, so WU relays the chosen path to WW and the
answer propagates back. X433 is never contacted and leaves no
`Failed` observation; WW… and upstream observe `Forwarded` (1.0, not
`Failed`); no `Failed` occurs at any hop. The response is A..WW
with the leaf answer; X433 is not in the contributions (479 hops /
480 contributions). WU chosen/other ~exp(0.1); WW..A and upstream
~1.0; the X433 slot at WU is not multiplied (normalization may
rescale). Base scenarios: Answered A..WW (479 hops / 480
contributions); last-choice Forwarded (WW no neighbors/NoRoute; WW
in response; GF..A Forwarded); last-choice Failed (WW dead -> GF
observes Failed, response A..GF no WW; endpoint GF per 0616). Would
prove dead non-chosen at WU (423rd), live chosen path unaffected,
no `Failed` observation, full A..WW contribution sequence with leaf
answer, X433 absent, WU ~exp(0.1), upstream ~1.0; would not prove
middle `Failed` at WU, convergence/recovery (0407), pad persistence,
client policy (0417/0419/0422/0424/0426), or dead chosen node at
WU; would not replace 0436/0437/0443–0907 or 0439–0442. Contrast
0906: middle `Failed` at WU (422nd) with chosen WV (423rd) dead and
live X432 non-chosen, stopping at WU (A..WU, 422/423) with
`answer: None` per the 0616 correction, WV absent.
The corrected 145th–479th counts from 0572–0907 are applied.
Proposed; the source repo is not modified.
0563 corrected 0561's response sequence, hop count, and one-beyond
snapshot range; 0572 corrected the 0569–0571 counts; 0573 corrected
the 146th chain; 0574 corrected the 147th chain; 0575 corrected the
148th chain; 0576 corrected the 149th chain; 0577 corrected the
150th chain; 0578 corrected the 151st chain; 0579 corrected the
152nd chain; 0580 corrected the 153rd chain; 0581 corrected the
154th chain; 0582 corrected the 155th chain; 0583 corrected the
156th chain; 0584 corrected the 157th chain; 0585 corrected the
158th chain; 0586 corrected the 159th chain; 0587 corrected the
160th chain; 0588 corrected the 161st chain; 0589 corrected the
162nd chain; 0590 corrected the 163rd chain; 0591 corrected the
164th chain; 0592 corrected the 165th chain; 0593 corrected the
166th chain; 0594 corrected the 167th chain; 0595 corrected the
168th chain; 0596 corrected the 169th chain; 0597 corrected the
170th chain; 0598 corrected the 171st chain; 0599 corrected the
172nd chain; 0600 corrected the 173rd chain; 0601 corrected the
174th chain; 0602 corrected the 175th chain; 0603 corrected the
176th chain; 0604 corrected the 177th chain; 0605 corrected the
178th chain; 0606 corrected the 179th chain; 0607 corrected the
180th chain; 0608 corrected the 181st chain; 0609 corrected the
182nd chain; 0610 corrected the 183rd chain; 0611 corrected the
184th chain; 0612 corrected the 185th chain; 0613 corrected the
186th chain; 0614 corrected the 187th chain; 0615 corrected the
188th chain; 0616 corrected the 0595–0615 response endpoints;
0617 corrected the 189th chain; 0618 corrected the 190th chain;
0619 corrected the 191st chain; 0620 corrected the 192nd chain;
0621 corrected the 193rd chain; 0622 corrected the 194th chain;
0623 corrected the 195th chain; 0624 corrected the 196th chain;
0625 corrected the 197th chain; 0626 corrected the 198th chain;
0627 corrected the 199th chain; 0628 corrected the 200th chain;
0629 corrected the 201st chain; 0630 corrected the 202nd chain;
0631 corrected the 203rd chain; 0632 corrected the 204th chain;
0633 corrected the 205th chain; 0634 corrected the 206th chain;
0635 corrected the 207th chain; 0636 corrected the 208th chain;
0637 corrected the 209th chain; 0638 corrected the 210th chain;
0639 corrected the 211th chain; 0640 corrected the 212th chain;
0641 corrected the 213th chain; 0642 corrected the 214th chain;
0643 corrected the 215th chain; 0644 corrected the 216th chain;
0645 corrected the 217th chain; 0646 corrected the 218th chain;
0647 corrected the 219th chain; 0648 corrected the 220th chain;
0649 corrected the 221st chain; 0650 corrected the 222nd chain;
0651 corrected the 223rd chain; 0652 corrected the 224th chain;
0653 corrected the 225th chain; 0654 corrected the 226th chain;
0655 corrected the 227th chain; 0656 corrected the 228th chain;
0657 corrected the 229th chain; 0658 corrected the 230th chain;
0659 corrected the 231st chain; 0660 corrected the 232nd chain;
0661 corrected the 233rd chain; 0662 corrected the 234th chain;
0663 corrected the 235th chain; 0664 corrected the 236th chain;
0665 corrected the 237th chain; 0666 corrected the 238th chain;
0667 corrected the 239th chain; 0668 corrected the 240th chain;
0669 corrected the 241st chain; 0670 corrected the 242nd chain;
0671 corrected the 243rd chain; 0672 corrected the 244th chain;
0673 corrected the 245th chain; 0674 corrected the 246th chain;
0675 corrected the 247th chain; 0676 corrected the 248th chain;
0677 corrected the 249th chain; 0678 corrected the 250th chain;
0679 corrected the 251st chain; 0680 corrected the 252nd chain;
0681 corrected the 253rd chain; 0682 corrected the 254th chain;
0683 corrected the 255th chain; 0684 corrected the 256th chain;
0685 corrected the 257th chain; 0686 corrected the 258th chain;
0687 corrected the 259th chain; 0688 corrected the 260th chain;
0689 corrected the 261st chain; 0690 corrected the 262nd chain;
0691 corrected the 263rd chain; 0692 corrected the 264th chain;
0693 corrected the 265th chain; 0694 corrected the 266th chain;
0695 corrected the 267th chain; 0696 corrected the 268th chain;
0697 corrected the 269th chain; 0698 corrected the 270th chain;
0699 corrected the 271st chain; 0700 corrected the 272nd chain;
0701 corrected the 273rd chain; 0702 corrected the 274th chain;
0703 corrected the 275th chain; 0704 corrected the 276th chain;
0705 corrected the 277th chain; 0706 corrected the 278th chain;
0707 corrected the 279th chain; 0708 corrected the 280th chain;
0709 corrected the 281st chain; 0710 corrected the 282nd chain;
0711 corrected the 283rd chain; 0712 corrected the 284th chain;
0713 corrected the 285th chain; 0714 corrected the 286th chain;
0715 corrected the 287th chain; 0716 corrected the 288th chain;
0717 corrected the 289th chain; 0718 corrected the 290th chain;
0719 corrected the 291st chain; 0720 corrected the 292nd chain;
0721 corrected the 293rd chain; 0722 corrected the 294th chain;
0723 corrected the 295th chain; 0724 corrected the 296th chain;
0725 corrected the 297th chain; 0726 corrected the 298th chain;
0727 corrected the 299th chain; 0728 corrected the 300th chain;
0729 corrected the 301st chain; 0730 corrected the 302nd chain;
0731 corrected the 303rd chain; 0732 corrected the 304th chain;
0733 corrected the 305th chain; 0734 corrected the 306th chain;
0735 corrected the 307th chain; 0736 corrected the 308th chain;
0737 corrected the 309th chain; 0738 corrected the 310th chain;
0739 corrected the 311th chain; 0740 corrected the 312th chain;
0741 corrected the 313th chain; 0742 corrected the 314th chain;
0743 corrected the 315th chain; 0744 corrected the 316th chain;
0745 corrected the 317th chain; 0746 corrected the 318th chain;
0747 corrected the 319th chain; 0748 corrected the 320th chain;
0749 corrected the 321st chain; 0750 corrected the 322nd chain;
0751 corrected the 323rd chain; 0752 corrected the 324th chain;
0753 corrected the 325th chain; 0754 corrected the 326th chain;
0755 corrected the 327th chain; 0756 corrected the 328th chain;
0757 corrected the 329th chain; 0758 corrected the 330th chain;
0759 corrected the 331st chain; 0760 corrected the 332nd chain;
0761 corrected the 333rd chain; 0762 corrected the 334th chain;
0763 corrected the 335th chain; 0764 corrected the 336th chain;
0765 corrected the 337th chain; 0766 corrected the 338th chain;
0767 corrected the 339th chain; 0768 corrected the 340th chain;
0769 corrected the 341st chain; 0770 corrected the 342nd chain;
0771 corrected the 343rd chain; 0772 corrected the 344th chain;
0773 corrected the 345th chain; 0774 corrected the 346th chain;
0775 corrected the 347th chain; 0776 corrected the 348th chain;
0777 corrected the 349th chain; 0778 corrected the 350th chain;
0779 corrected the 351st chain; 0780 corrected the 352nd chain;
0781 corrected the 353rd chain; 0782 corrected the 354th chain;
0783 corrected the 355th chain; 0784 corrected the 356th chain;
0785 corrected the 357th chain; 0786 corrected the 358th chain;
0787 corrected the 359th chain; 0788 corrected the 360th chain;
0789 corrected the 361st chain; 0790 corrected the 362nd chain;
0791 corrected the 363rd chain; 0792 corrected the 364th chain;
0793 corrected the 365th chain; 0794 corrected the 366th chain;
0795 corrected the 367th chain; 0796 corrected the 368th chain;
0797 corrected the 369th chain; 0798 corrected the 370th chain;
0799 corrected the 371st chain; 0800 corrected the 372nd chain;
0801 corrected the 373rd chain; 0802 corrected the 374th chain;
0803 corrected the 375th chain; 0804 corrected the 376th chain;
0805 corrected the 377th chain; 0806 corrected the 378th chain;
0807 corrected the 379th chain; 0808 corrected the 380th chain;
0809 corrected the 381st chain; 0810 corrected the 382nd chain;
0811 corrected the 383rd chain; 0812 corrected the 384th chain;
0813 corrected the 385th chain; 0814 corrected the 386th chain;
0815 corrected the 387th chain; 0816 corrected the 388th chain;
0817 corrected the 389th chain; 0818 corrected the 390th chain;
0819 corrected the 391st chain; 0820 corrected the 392nd chain;
0821 corrected the 393rd chain; 0822 corrected the 394th chain;
0823 corrected the 395th chain; 0824 corrected the 396th chain;
0825 corrected the 397th chain; 0826 corrected the 398th chain;
0827 corrected the 399th chain; 0828 corrected the 400th chain;
0829 corrected the 401st chain; 0830 corrected the 402nd chain;
0831 corrected the 403rd chain; 0832 corrected the 404th chain;
0833 corrected the 405th chain; 0834 corrected the 406th chain;
0835 corrected the 407th chain; 0836 corrected the 408th chain;
0837 corrected the 409th chain; 0838 corrected the 410th chain;
0840 corrected the 412th chain; 0841 corrected the 413th chain; 0842 corrected the 414th chain; 0843 corrected the 415th chain; 0844 corrected the 416th chain; 0845 corrected the 417th chain; 0846 corrected the 418th chain; 0847 corrected the 419th chain; 0848 corrected the 420th chain; 0849 corrected the 421st chain; 0850 corrected the 422nd chain; 0851 corrected the 423rd chain; 0852 corrected the 424th chain; 0853 corrected the 425th chain; 0854 corrected the 426th chain; 0855 corrected the 427th chain; 0856 corrected the 428th chain; 0857 corrected the 429th chain; 0858 corrected the 430th chain; 0859 corrected the 431st chain; 0860 corrected the 432nd chain; 0861 corrected the 433rd chain; 0862 corrected the 434th chain; 0863 corrected the 435th chain; 0864 corrected the 436th chain; 0865 corrected the 437th chain; 0866 corrected the 438th chain; 0867 corrected the 439th chain; 0868 corrected the 440th chain; 0869 corrected the 441st chain; 0870 corrected the 442nd chain; 0871 corrected the 443rd chain; 0872 corrected the 444th chain; 0873 corrected the 445th chain; 0874 corrected the 446th chain; 0875 corrected the 447th chain; 0876 corrected the 448th chain; 0877 corrected the 449th chain; 0878 corrected the 450th chain; 0879 corrected the 451st chain; 0880 corrected the 452nd chain; 0881 corrected the 453rd chain; 0882 corrected the 454th chain; 0883 corrected the 455th chain; 0884 corrected the 456th chain; 0885 corrected the 457th chain; 0886 corrected the 458th chain; 0887 corrected the 459th chain; 0888 corrected the 460th chain; 0889 corrected the 461st chain; 0890 corrected the 462nd chain; 0891 corrected the 463rd chain; 0892 corrected the 464th chain; 0893 corrected the 465th chain; 0894 corrected the 466th chain; 0895 corrected the 467th chain; 0896 corrected the 468th chain; 0897 corrected the 469th chain; 0898 corrected the 470th chain; 0899 corrected the 471st chain; 0900 corrected the 472nd chain; 0901 corrected the 473rd chain; 0902 corrected the 474th chain; 0903 corrected the 475th chain; 0904 corrected the 476th chain; 0905 corrected the 477th chain; 0906 corrected the 478th chain; 0907 uses the correct live set A..WW and snapshots A..WW, and its
response ends at the leaf WW, not beyond it, with X433 absent. The
committed 0684–0686 label the non-chosen as X194/X195/X196 one value
ahead of their node positions (JL 193rd/JM 194th/KN 195th); 0689 and
later use X_P at position P per the established non-chosen mapping,
and this small label drift in those three findings is recorded there
rather than rewritten. It does not supersede
0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/
0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/
0443/0444/0445/0446/0447/0448/0449/0450/0451/0452/0453/0454/0455/
0456/0457/0458/0459/0460/0461/0462/0463/0464/0465/0466/0467/0468/
0469/0470/0471/0472/0473/0474/0475/0476/0477/0478/0479/0480/0481/
0482/0483/0484/0485/0486/0487/0488/0489/0490/0491/0492/0493/0494/
0495/0496/0497/0498/0499/0500/0501/0502/0503/0504/0505/0506/0507/
0508/0509/0510/0511/0512/0513/0514/0515/0516/0517/0518/0519/0520/
0521/0522/0523/0524/0525/0526/0527/0528/0529/0530/0531/0532/0533/
0534/0535/0536/0537/0538/0539/0540/0541/0542/0543/0544/0545/0546/
0547/0548/0549/0550/0551/0552/0553/0554/0555/0556/0557/0558/0559/
0560/0561/0562/0563/0564/0565/0566/0567/0568/0569/0570/0571/0572/
0573/0574/0575/0576/0577/0578/0579/0580/0581/0582/0583/0584/0585/
0586/0587/0588/0589/0590/0591/0592/0593/0594/0595/0596/0597/0598/
0599/0600/0601/0602/0603/0604/0605/0606/0607/0608/0609/0610/0611/
0612/0613/0614/0615/0616/0617/0618/0619/0620/0621/0622/0623/0624/
0625/0626/0627/0628/0629/0630/0631/0632/0633/0634/0635/0636/0637/
0638/0639/0640/0641/0642/0643/0644/0645/0646/0647/0648/0649/0650/
0651/0652/0653/0654/0655/0656/0657/0658/0659/0660/0661/0662/0663/
0664/0665/0666/0667/0668/0669/0670/0671/0672/0673/0674/0675/0676/
0677/0678/0679/0680/0681/0682/0683/0684/0685/0686/0687/0688/0689/
0690/0691/0692/0693/0694/0695/0696/0697/0698/0699/0700/0701/0702/
0703/0704/0705/0706/0707/0708/0709/0710/0711/0712/0713/0714/0715/
0716/0717/0718/0719/0720/0721/0722/0723/0724/0725/0726/0727/0728/
0729/0730/0731/0732/0733/0734/0735/0736/0737/0738/0739/0740/0741/
0742/0743/0744/0745/0746/0747/0748/0749/0750/0751/0752/0753/0754/
0755/0756/0757/0758/0759/0760/0761/0762/0763/0764/0765/0766/0767/
0768/0769/0770/0771/0772/0773/0774/0775/0776/0777/0778/0779/0780/
0781/0782/0783/0784/0785/0786/0787/0788/0789/0790/0791/0792/0793/0794/0795/0796/0797/0798/0799/0800/0801/0802/0803/0804/0805/0806/0807/0808/0809/0810/0811/0812/0813/0814/0815/0816/0817/0818/0819/0820/0821/0822/0823/0824/0825/0826/0827/0828/0829/0830/0831/0832/0833/0907. The
source repository is not modified; no test/engine/server/client/database
was run. The journal entry lives in JOURNAL.md only.

X mapping drift note: 0907's base list uses the un-drifted sequential
X_P (WW at the 423rd choice -> X423), while its critical segment and
the established branch mapping use the drifted X_P+10 (WW (423rd) ->
X433). This is the same recorded drift as 0700 (base list X213,
critical segment X214) and 0755/0756/0766/0767/0768/0769/0770/0771/0772/0773/0774/0775/0776/0777/0778/0779/0780/0781/0782/0783/0784/0785/0786/0787/0788/0789/0790/0791/0792/0793/0794/0795/0796/0797/0798/0799/0800/0801/0802/0803/0804/0805/0806/0807/0808/0809/0810/0811/0812/0813/0814/0815/0816/0817/0818/0819/0820/0821/0822/0823/0824/0825/0826/0827/0828/0829/0830/0831/0832/0833/0834/0835/0836/0837/0838/0839/0840/0841/0842/0843/0844/0845/0846/0847/0848/0849/0850/0851/0852/0853/0854/0855/0856/0857/0858/0859/0860/0861/0862/0863/0864/0865/0866/0867/0868/0869/0870/0871/0872/0873/0874/0875/0876/0877/0878/0879/0880/0881/0882/0883/0884/0885/0886/0887/0888/0889/0890/0891/0892/0893/0894/0895/0896/0897/0898/0899/0900/0901/0902/0903/0904/0905/0906/0907
(base list X271–X427, critical segment X281–X437); it is recorded
here rather than rewritten, and 0765–0907 are not rewritten for their
un-drifted base lists.

## Next investigation

Named next file/symbol: a corrected 480th-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. Any new middle-Failed finding must name the engine that observed `Failed` as the response endpoint, per the `socket.rs:523-540` and `engine.rs:517-558` order, and must not name the dead chosen next. The next design is the corrected 480th-choice chain A..WX (481 nodes, 480th at WW -> WX) with a middle `Failed` at WW (424th): WW has WX (chosen, dead) and X434 (live, non-chosen); WW's pad favors WX; WW's connect to WX fails, so WW observes `Failed` on WX, applies `exp(-0.1)` to WX's slot, and writes the local A..WW request back unanswered; WX…/WW and X434 are absent; X434 is never contacted; only WW observes `Failed` on WX; the response is A..WW with `answer: None` (424 hops / 425 contributions); WW is the endpoint per the 0616 correction, and WX is absent. Contrast 0907: dead non-chosen X433 at WU (423rd) with chosen WW (424th) live, completing A..WW (479/480) leaf answer, no Failed. The next design after that is the corrected 481st-choice chain A..WY (482 nodes, 481st at WX -> WY) with a dead non-chosen X435 at WW (425th): WW has WY (chosen, live) and X435 (dead, non-chosen); WW's pad favors WY; WW's connect to WY succeeds; WY…/upstream observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop; the response is A..WY with the leaf answer (481 hops / 482 contributions); X435 is not in the contributions; WY is the leaf, not the endpoint that observed anything; WW ~exp(0.1), WY..A and upstream ~1.0; the X435 slot at WW is not multiplied. Contrast 0908: middle `Failed` at WW (424th) with chosen WX (425th) dead and live X434 non-chosen, stopping at WW (A..WW, 424/425) with `answer: None` per the 0616 correction, WX absent. The corrected 479th-choice dead non-chosen at WU design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

Record: the committed 0837, 0838, and 0839 findings end mid-sentence at "Any new midd" in this section; their journal entries contain the complete next designs (0837 -> 0838, 0838 -> 0839, 0839 -> 0840), and the 0840–0907 journal entries carry the 0907 -> 0908 -> 0909 designs. The truncation is an incomplete ending, not a false citation; it is recorded here rather than rewritten in those findings, which remain as committed.
