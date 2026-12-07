# 0398 — `distribution.rs` and EXP-023: the detection outcome as a distribution, not a peak

**Claim.** `crates/oag-collisions/examples/distribution.rs` implements the
follow-up EXP-022 left: it measures the distribution of detection outcomes over
many (budget, position, seed) triples at a fixed 800-token size, with a fine
budget grid and a margin histogram. The recorded EXP-023 result changes the
guidance from the previous experiments: the detection rate is a step function of
the **window stride**, not a smooth function of the budget; there is no budget
to tune between strides. The window scheme's "no blind spot" is a statement only
at `stride <= window + 1`; below that, the gap residues are missed on every
seed. Most detections are 1-2 bits, and the margin grows with the edit length,
not the budget. A high detection rate is therefore not a confident detection.

## Why it matters

A deployment that budgets the tokenizer by a target unit count is choosing a
stride, and the stride determines which edits are reachable at all. The example
shows that the "optimal budget" is a plateau point, not a sharp setting, and
that a high rate can hide a one-bit signal. The next design question is not
"what budget maximizes the rate" but "what stride do I need for my edit model,
and what margin should I report alongside the rate."

## The measurement design

The example is 800 synthetic tokens `w0..w799`, a 2-token edit, and
`Tokenizer::WordsWindowBudget { window: 3, target_units: budget }`. The budget
grid is 10, 20, ..., 200 (`distribution.rs:152`), 100 pseudo-random edit
positions, and 5 seeds per position, so 500 trials per budget (`:153-157`,
`:181-185`). The base tokenization is computed once per budget (`:176-185`);
the changed text is tokenized per trial in `bits_moved_from` (`:84-94`).

`sample_positions` (`:50-62`) is a deterministic LCG that draws
`rng.next() % limit` until it has 100 distinct positions, then sorts them. The
record explains why this matters: a systematic step resonates with the window
stride, which is `ceil(798 / budget)`. The first version stepped by 16, the
stride at budget 50, and reported 99.8% detection because every tested
position was a sampled window start; a step of 7 fixed some budgets but shared
a factor with the strides at 60, 120, and 130. The current example avoids any
systematic step. The record's earlier attempts are history; the source contains
the pseudo-random version. The same positions are used at every budget, so the
budgets are compared on identical evidence.

`window_stride` (`:96-102`) computes `ceil((tokens - window + 1) / budget)`
with saturating subtraction and a minimum of 1. For 800 tokens and window 3,
the unit count is 798. This is the quantity the record says the rate depends
on. The example prints the stride next to every budget.

`bits_moved_from` (`:84-94`) copies the flat document, replaces `len` tokens
with LCG-derived strings, tokenizes the changed text with a new
`WordsWindowBudget` of the same budget, and returns the number of 1 bits in the
XOR of the base and changed SimHash. It does not reuse the base tokenizer, but
the changed and base texts have the same 800-token length, so the sampled window
positions are the same within a trial. The function assumes the edit stays
inside the document; panel 4 filters positions with `p + len < tokens`, and
panels 1 and 3 use positions sampled below `tokens - 2` for a 2-token edit.

`Histogram` (`:104-145`) buckets 0, 1-2, 3-5, 6-10, and 11+ differing bits.
Its `row` prints each bucket as a percentage of **all trials**, not of
detections. That distinction matters for the record's wording (see Panel 2).

## Panel 1: the fine budget grid and the stride grouping

The example prints one row per budget with the rate and a Wilson 95% interval
(`:167-203`), then groups by stride (`:209-237`). The record
(`EXPERIMENTS.md:1119-1172`) gives:

| budget | stride | detected | missed | rate | 95% CI |
|---|---|---|---|---|---|
| 10 | 80 | 30 | 470 | 6.0% | 4.2-8.4% |
| 20 | 40 | 75 | 425 | 15.0% | 12.1-18.4% |
| 30 | 27 | 90 | 410 | 18.0% | 14.9-21.6% |
| 40 | 20 | 143 | 357 | 28.6% | 24.8-32.7% |
| 50 | 16 | 103 | 397 | 20.6% | 17.3-24.4% |
| 60 | 14 | 165 | 335 | 33.0% | 29.0-37.2% |
| 70 | 12 | 190 | 310 | 38.0% | 33.9-42.3% |
| 80 | 10 | 185 | 315 | 37.0% | 32.9-41.3% |
| 90 | 9 | 237 | 263 | 47.4% | 43.1-51.8% |
| 100 | 8 | 205 | 295 | 41.0% | 36.8-45.4% |
| 110 | 8 | 205 | 295 | 41.0% | 36.8-45.4% |
| 120 | 7 | 241 | 259 | 48.2% | 43.9-52.6% |
| 130 | 7 | 241 | 259 | 48.2% | 43.9-52.6% |
| 140 | 6 | 329 | 171 | 65.8% | 61.5-69.8% |
| 150 | 6 | 329 | 171 | 65.8% | 61.5-69.8% |
| 160 | 5 | 375 | 125 | 75.0% | 71.0-78.6% |
| 170 | 5 | 375 | 125 | 75.0% | 71.0-78.6% |
| 180 | 5 | 375 | 125 | 75.0% | 71.0-78.6% |
| 190 | 5 | 375 | 125 | 75.0% | 71.0-78.6% |
| 200 | 4 | 421 | 79 | 84.2% | 80.7-87.1% |

**Finding 1: the rate is a function of the stride, not the budget.** Budgets
with the same stride give identical rates, with a spread of exactly 0.0:
stride 8 at 100/110 is 41.0%, stride 7 at 120/130 is 48.2%, stride 6 at
140/150 is 65.8%, stride 5 at 160/170/180/190 is 75.0%, and stride 4 at 200 is
84.2%. The record says 8 of the 19 adjacent budget pairs differ by more than
their combined Wilson half-widths, and every large step (130->140 is +17.6
points; 150->160 and 190->200 are +9.2) is a stride change. There is no budget
to tune between strides: 100 and 110 are the same measurement.

The example prints the adjacent-pair table and the count of jumps whose gap
exceeds the sum of the two Wilson half-widths (`:239-270`). The record's 8 of 19
is the measured result; the code only counts them. This is the direct
confirmation of the follow-up to EXP-022: the jaggedness was the step, not a
few outlier budgets.

## Panel 2: the margin distribution at three budgets

The example reuses panel 1's histograms for budgets 50, 100, and 200
(`:272-293`). The record (`EXPERIMENTS.md:1209-1248`) gives:

| budget | 0 bits | 1-2 bits | 3-5 bits | 6-10 bits | 11+ bits |
|---|---|---|---|---|---|
| 50 | 79.4% | 2.2% | 13.4% | 5.0% | 0.0% |
| 100 | 59.0% | 15.0% | 24.2% | 1.8% | 0.0% |
| 200 | 15.8% | 62.2% | 21.6% | 0.4% | 0.0% |

The columns are shares of all trials. The record's sentence "At budget 200,
62.2% of the detections move only 1-2 bits" is imprecise: 62.2% is of all
trials, and the detection rate is 84.2%, so the 1-2 bit share of detections is
62.2 / 84.2 = 73.9%. The example's `Histogram::row` prints the denominator as
all trials (`:133-143`), and the record's table is consistent with that
denominator. The corrected statement is: at budget 200, 62.2% of all trials are
1-2-bit detections, which is 73.9% of the 84.2% detections.

The 6-10 and 11+ columns are nearly empty at every budget. At budget 200, only
0.4% of trials move 6-10 bits and 0.0% move 11+. The mechanism is the majority
vote: an edit changes only the windows it overlaps, and a single changed unit
often leaves every bit's margin where it was. Sampling a window is necessary
but not sufficient.

The example's closing reading (`:290-293`) says a deployment that needs a
confident detection should read the 6-10 and 11+ columns, because those are the
edits the hash moved far enough that a second edit would not undo them. That is
the practical distinction the rate alone hides.

## Panel 3: the residue blind spot at budget 100

At budget 100 the stride is 8. The example recomputes the base tokenization and
groups the 100 positions by `offset % 8`, counting missed trials per residue
(`distribution.rs:302-339`). The record (`EXPERIMENTS.md:1174-1207`) gives:

| residue | miss rate |
|---|---|
| 0 | 2.0% |
| 1 | 0.0% |
| 2 | 0.0% |
| 3 | 100.0% |
| 4 | 100.0% |
| 5 | 100.0% |
| 6 | 100.0% |
| 7 | 4.7% |

Residues 0-2 are the window at 0, which covers tokens 0-2. Residue 7 is caught
by the window at 8: an edit at 7-8 changes tokens 7 and 8, and window 8 covers
8-10. Residues 3-6 are the gap between windows 0 and 8; every 2-token edit
landing entirely in the gap is missed on every seed. The blind-spot fraction is
`(stride - window - 1) / stride = (8 - 3 - 1) / 8 = 4/8 = 50%` for a 2-token
edit. The record generalizes the formula: for an edit of length `L`, the
general form is `(stride - window - (L - 1)) / stride` while positive, so a
1-token edit misses `(stride - window) / stride` and a 3-token edit misses
`(stride - window - 2) / stride`. The example only measures 2-token edits in
panel 3; panel 4 varies edit length for margin, not for the residue pattern.

This refines EXP-016's "no blind spot" claim. EXP-016 used budget 200, where
the stride is 4 and the gap is one token; no 2-token edit can land entirely
inside a one-token gap, so the blind spot is genuinely zero for that edit size.
The general condition for a 2-token edit to have no coverage blind spot is
`stride <= window + 1`, i.e. `budget >= (tokens - window + 1) / (window + 1)`.
For 800 tokens and window 3, that is `798 / 4 = 199.5`, so budget 200 is the
first tested budget with no 2-token blind spot. Below it, the gap residues are
missed on every seed. The record's EXP-016 "Honest limits" already says the
window scheme's own stride has a periodic structure; EXP-023 makes the
stride/gap arithmetic explicit.

The example's panel 3 does not print the overall 41.0% rate, but panel 1 does.
It also does not use all 798 positions; it uses the same 100 positions as the
rest of the run. With ~12-13 positions per residue and 5 seeds, the 100% rows
are exact for the sampled positions, not a proof over all 798 positions. The
record's table is consistent with the sampled positions.

## Panel 4: margin versus edit length at budget 200

The example reuses the 100 positions (filtered so the edit fits) and 5 seeds at
budget 200, varying edit length 1, 2, 4, 8, and 16 tokens
(`distribution.rs:348-395`). The record (`EXPERIMENTS.md:1224-1241`) gives:

| edit | detected | mean bits moved | 0 | 1-2 | 3-5 | 6-10 | 11+ |
|---|---|---|---|---|---|---|---|
| 1 token | 56.8% | 1.12 | 43.2% | 42.4% | 14.4% | 0.0% | 0.0% |
| 2 tokens | 84.2% | 1.68 | 15.8% | 62.2% | 21.6% | 0.4% | 0.0% |
| 4 tokens | 89.6% | 2.13 | 10.4% | 51.8% | 37.2% | 0.6% | 0.0% |
| 8 tokens | 96.4% | 3.12 | 3.6% | 35.2% | 52.6% | 8.6% | 0.0% |
| 16 tokens | 99.2% | 4.06 | 0.8% | 17.0% | 62.6% | 19.4% | 0.2% |

The margin grows with the number of changed units: about 1.12 bits for a
1-token edit, 1.68 for 2, 2.13 for 4, 3.12 for 8, and 4.06 for 16. The
detection rate saturates near 100% while the margin stays thin: even a 16-token
edit out of 800 moves about 4 bits on average. The 11+ bucket is 0.2% at
16 tokens and 0.0% below. The mechanism is the majority vote over the whole
unit budget: an edit crosses only the margins of the windows it overlaps, so a
small edit changes few bits, and a large edit changes more but still cannot
move the hash far without changing a large fraction of the document.

The example's filter `p + len < tokens` means panel 4's trial count is slightly
lower for the longer edits at the end of the document. The record does not
report the per-length trial counts; the code shows the filter. This is a
source-reading detail, not a reason to distrust the trend.

## What the record concludes and what remains open

The record's consequence (`EXPERIMENTS.md:1243-1264`) is plain: a high detection
rate does not mean a confident detection. At a 2-token edit, 84.2% of edits are
detected and the mean is 1.68 bits; at a 16-token edit, 99.2% are detected and
the mean is still 4.06 bits. The rate saturates long before the margin does. A
deployment should choose the budget from the blind-spot formula if it needs no
coverage gap, sweep the stride rather than the budget, and report the margin
alongside the rate. The record says the rate is a step function of the stride,
so there is no budget to tune between strides; the window scheme's "no blind
spot" holds only at `stride <= window + 1`; and most detections are 1-2 bits.

The remaining open question is the ranking consequence: if a detection is 1-2
bits, the longest-shared-prefix rank is 62-63 bits, and whether that is enough
to order two near-duplicates at different distances is the question EXP-004
raised and EXP-023 does not answer. EXP-024 answers it by distinguishing the
index's longest-shared-prefix rank from Hamming distance: the prefix rank has
Spearman -0.443 with edit distance, Hamming +0.916, and the prefix filter
admits only 62 of 160 variants; `collide_by_hamming` re-ranks the candidates
by Hamming and improves top-1 on the corpus, but the candidate set (and hence
the 61% recall limit) is unchanged. That is documented in finding 0391; this
finding does not re-run it.

## What is durable, rejected, and left behind

Durable:

- The example is deterministic: an LCG for edit values and positions, fixed
  seeds, a fixed budget grid, and a fixed position set. A rerun should produce
  the same numbers.
- The rate is a function of the stride; budgets with the same stride are the
  same measurement. The stride is `ceil(798 / budget)` for this 800-token,
  window-3 setup.
- The margin is a function of the edit length at a fixed budget, and the
  detection rate saturates before the margin.
- The window scheme has a periodic gap whose size is `stride - window` tokens;
  the 2-token blind-spot fraction is `(stride - window - 1) / stride` while
  positive.

Rejected:

- The "optimal budget fraction" idea from EXP-021/022. EXP-023 replaces a peak
  with a step function; there is no budget between strides to tune.
- The idea that a high rate means a confident detection. The 62.2% 1-2-bit
  column at budget 200 is mostly a thin-margin population.
- The idea that the window scheme has no blind spot in general. It has none at
  budget 200 for 2-token edits because the gap is one token; below that, the
  gap residues are missed.

Left behind:

- The example does not run the full 798 positions, does not measure real
  corpora, and does not join the margin distribution to the ranking. The
  record's remaining-open section names the ranking join; EXP-024/0391 answers
  the ranking-signal part but not a new measurement of the two together.
- The record's "62.2% of detections" is a denominator error relative to the
  example's all-trials histogram; the corrected share is 73.9% of detections.
- The example's earlier step-16 and step-7 versions are not in the source; only
  the pseudo-random version is. The record's account of those attempts is
  history, not current code.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0398a | `distribution.rs`: LCG, `sample_positions`, `window_stride`, `bits_moved_from`, `Histogram`, panels 1-4, the 100 positions x 5 seeds, the 10..200 grid | `examples/distribution.rs:1-397` |
| B-0398b | Recorded EXP-023 procedure, the earlier step-16/step-7 sampling history, the panel 1 table, the stride grouping, the 8-of-19 adjacent jumps, the margin histogram, the residue table, the general blind-spot formula, the edit-length table, and the remaining-open ranking question | `EXPERIMENTS.md:1110-1270` |

Verification: source inspection only via `git show origin/master:<path>` and scoped
`git grep`. No example, test, server, migration, or client was run. The source
head is unchanged from the 0397 fetch.

## Labels

- **Implemented:** the pseudo-random position sampler, the stride helper, the
  per-budget base tokenization, the changed-text tokenization, the histogram
  buckets, the Wilson interval, the stride grouping, the adjacent-jump count,
  the residue table, the edit-length panel, and the absence of a ranking join.
- **Documented intent / recorded experiment result:** the EXP-023 procedure,
  the earlier step-16/step-7 history, every table in the record, the 8-of-19
  count, the 62.2% figure, the 73.9% correction, the 50% blind-spot formula,
  the general edit-length formula, and the conclusion that the rate is a stride
  step function and the margin is edit-dependent. These are prior-run records,
  not observations from this invocation.
- **Inferred:** that the stride step function fully explains the panel 1 shape;
  that the 6-10/11+ emptiness is the majority-vote absorption rather than a
  measurement artifact; that the record's 73.9% is the correct share of
  detections; that the residue table's 100% rows hold for all seeds at the
  sampled positions. The code and record support these readings, but the example
  was not run here.
- **Unknown:** whether the recorded tables reproduce with the current source and
  corpus; whether the full 798-position residue pattern matches the 100-position
  sample; whether the general edit-length blind-spot formula holds at other
  budgets and window widths; and whether the margin distribution's thin
  detections change the ranking after EXP-024's re-rank. The finding does not
  propose a source change.

## Change since the previously explained commit

The collisions head did not move since 0397. Finding 0397 documented the
sampling tokenizers and the later EXP-016..022 panels and named
`distribution.rs`/EXP-023 as next. 0398 documents the distribution example and
EXP-023: the stride step function, the margin histogram, the residue blind spot,
the edit-length margin curve, the record's 62.2% denominator wording, and the
remaining ranking join. It does not supersede 0151, 0318, 0392, 0393, 0394,
0395, 0396, or 0397.

## Next investigation

Named next file/symbol: `EXPERIMENTS.md:1272+` (EXP-024) and
`crates/oag-collisions/examples/ranking_margin.rs`, specifically the join that
EXP-023 leaves open: whether a 1-2-bit detection with a long shared prefix is
ordered correctly by `CollisionIndex::collide` versus `collide_by_hamming`, and
whether the 61% prefix-filter recall limit is the binding constraint for the
far near-duplicates. Finding 0391 already documents EXP-024's inversion and
candidate-set results; the next finding should be a synthesis of 0398's margin
distribution with 0391's ranking inversion, not a re-read of either. If the
project needs a different gap after that, the next candidate is the
oag-listend/admission or oag-imagination surface not yet covered by a finding.