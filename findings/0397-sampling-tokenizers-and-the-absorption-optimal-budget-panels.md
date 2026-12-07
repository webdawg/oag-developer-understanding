# 0397 — Sampling tokenizers and the later `ranking_tradeoff` panels: stride, shuffle, window, absorption, and the grid-dependent peak

**Claim.** `crates/oag-collisions/examples/ranking_tradeoff.rs` is an example-only,
multi-panel harness. Its later panels are only as meaningful as the three budgeted
tokenizers in `crates/oag-collisions/src/lib.rs:177-243`, and those tokenizers are all
the same shape: build the complete unit vector, then keep a deterministic subset of it.
The subsets differ in **unit definition** and **selection order**:

- `WordsBudget` samples word/shingle units by a stride. It is deterministic, starts at
  index 0, and has a periodic blind spot.
- `WordsShuffledBudget` samples the same word/shingle units by a seeded Fisher-Yates
  permutation, then restores document order. It has no periodic blind spot, but it
  clusters, so a fixed-size sample can miss a whole region by chance.
- `WordsWindowBudget` samples overlapping token windows by a stride. It has coarser
  units: a 2-token edit touches about `window + 1` windows rather than 2 tokens, and
  its stride is over window starts, not tokens.

The budget is a cap on **returned units**, not on transient allocation. Each budgeted
branch builds the full unit vector before sampling, and the budget does not reduce the
index's `items * levels` bucket storage. The later panels measure the consequences:
stride-versus-window (EXP-016), false-negative rates and window widths (EXP-017/018),
the absorption floor (labeled EXP-019 in the example but recorded as EXP-020), and the
optimal-budget fraction (EXP-021/022). The record's peak at budget 200 and its
withdrawal by EXP-022 are documented; the later record shows the rate is a step
function of the stride, not a smooth budget curve.

## Why it matters

A developer choosing a budgeted tokenizer needs to know that the budget is not a memory
or index-storage dial, that stride, shuffle, and window have different failure modes, and
that the record's "optimal budget" is a point on a stride step function rather than a
sharp optimum. The panels are near-duplicate detection measurements, not a production
ranking recommendation; the margin and ranking questions belong to the other panels and
findings.

## The three tokenizers

`Tokenizer::tokenize` is a pure function of the text, the tokenizer variant, and the
seed. It returns `Vec<(String, i32)>`; it does no I/O and does not persist a sample.
`CollisionIndex` stores the tokenizer (`lib.rs:425`, `:468-477`), and
`insert_text`/`collide_text` both use it (`:557-560`). Therefore a budgeted tokenizer
is reproducible inside one index: the same text, same parameters, same seed, and same
unit count produce the same sample. Two indexes built with different tokenizer
configurations compute different hashes; the index documentation says hashes from
different unit schemes are not comparable (`lib.rs:422-425`).

### 1. `WordsBudget`: stride sample

`lib.rs:177-192` first builds the ordinary `Tokenizer::Words` units with the same
`shingle`, `unigram_weight`, and `bigram_weight`. It clamps the target to at least 1
(`:184`). If the unit count is greater than the target, it computes

```
stride = ceil(units.len() / target)
units = units.into_iter().step_by(stride).take(target)
```

(`:188-189`). If the count is at or below the target, it returns all units.

This is a spread sample over unit indices, not a truncation: the sample starts at index
0 and takes every `stride`-th unit. It always includes index 0. It is deterministic and
has no seed. The period is `stride` units. For 800 word tokens and target 200, `stride`
is 4, so the sampled positions are 0, 4, 8, ..., 796. A 2-token edit at positions
2-3 changes units 2 and 3, neither of which is sampled, so the hash need not move.
That is the 0.0 entry in EXP-016 at offset 2-3.

The doc comment at `lib.rs:92-104` describes this as holding the budget fixed and
spreading the sample rather than truncating it. The code matches the "every `k`-th unit
with `k = ceil(len / target)`" description. It does not randomise the sample, so it
cannot avoid the periodic gap; it only avoids losing the tail of a long document.

### 2. `WordsShuffledBudget`: seeded shuffle

`lib.rs:211-241` builds the same full word/shingle unit vector. It clamps the target to
at least 1 (`:224`). If the count exceeds the target, it runs a Fisher-Yates permutation
from an LCG seeded by the caller's `seed` (`:228-239`), truncates to the target, and then
`sort_unstable()`s the indices before mapping back to units (`:237-239`). The result is
in document order, not shuffled order. The sample is deterministic for a given
`(text length, target, seed)`, and different seeds give different subsets.

The final sort is important for comparing with the stride variant: the sample is a
subset of positions, not a reordering. For a fixed length and seed, the sampled positions
are fixed. The example uses the same seed for the base and changed text, so the sample
positions are the same within a trial; the edit changes the units at those positions or
misses them, rather than changing which positions are sampled. That is what makes the
shuffle's 40.6% comparable to the stride's 35.4%: both sample 200 positions of the same
800-unit document, one periodically and one by a fixed random subset.

The doc comment at `lib.rs:111-119` says the shuffle has no periodic blind spot but
clusters. The code supports that: a random subset of 200 of 800 positions can leave a
contiguous region unsampled, while the stride's gap is regular and easy to reason about.
The record's EXP-017 shows the clustering is real but small at this budget: 40.6% versus
35.4%, a 5.2-point gap.

One code detail: the example binds a `shuffle` tokenizer with `seed: 0` at
`ranking_tradeoff.rs:644`, but that local is not read by the measurement. The loop builds
`shuffle_tokenizer` at `:675` with `seed: 0x5EED + seed * 7919` for each trial. The
recorded 8-seed result is therefore an average over the loop's seeds, not the seed-0
sample. The unused seed-0 value is a source-reading wart, not an effect on the recorded
numbers.

### 3. `WordsWindowBudget`: overlapping windows

`lib.rs:193-209` tokenizes the text into words, clamps `window` to at least 1
(`:195`), and builds every overlapping `window`-token slice, joining each slice with a
space (`:197-199`). If the text has fewer tokens than the window, it pushes the whole
token string as one unit (`:201-203`). It then applies the same stride sampling as the
word budget: if the window count exceeds the target, `stride = ceil(window_count / target)`
and `step_by(stride).take(target)` (`:204-207`). It has no `shingle` and no weights; every
window has weight 1.

The unit count is `tokens - window + 1` for a long text. For 800 tokens and window 3,
that is 798 windows. At target 200, `stride = ceil(798 / 200) = 4`, so the sampled
windows start at 0, 4, 8, .... Each sampled window covers 3 consecutive tokens, but the
sampled windows themselves are separated by 4 starts. The union of sampled windows is
therefore not `200 * 3 = 600` continuous positions; it is 200 windows of 3 tokens with
gaps between them. At stride 4 and width 3, the windows at starts 0, 4, 8 cover tokens
0-2, 4-6, 8-10, so token 3 is uncovered. A 2-token edit at 2-3 touches windows 0 and 1,
so it is still caught by the sampled window 0. A 1-token edit at 3 touches windows 2
and 3, neither sampled, so it would be missed. This is the stride/overlap interaction
that the width sweep exposes.

The doc comment at `lib.rs:127-136` says a 2-token edit touches about `window + 1`
windows and that the affected units are spread rather than adjacent. The code matches:
for an interior edit, the window starts range from `i - window + 1` to `i + 1`, which
is `window + 1` starts for a 2-token edit. The cost is that the hash records which
window changed, not which token inside it changed.

### What the budget bounds, and what it does not

The budget bounds:

- the number of units returned by `Tokenizer::tokenize`;
- the work the index does to hash a text and query, through the number of units fed to
  `simhash_weighted`;
- the sample's coverage of the document for that text.

The budget does not bound:

- the transient allocation inside `Tokenizer::tokenize`. The `WordsBudget` and
  `WordsShuffledBudget` branches build every word/shingle unit first; the
  `WordsWindowBudget` branch builds every overlapping window first. The sample is
  selected after the full vector exists.
- the index's bucket count. `CollisionIndex::insert_units` inserts one bucket per prefix
  level per item (`lib.rs:519-531`), independent of how many units the tokenizer
  returned. The index stores the tokenizer and the full hash per item (`:407-425`),
  and its capacity is `max_items`, not `target_units` (`:443-453`, `:519-531`).
- the hash quality. Sampling fewer units changes the vote; it does not make the index
  store fewer prefix buckets.

The distinction matters for the record's "memory dial" language. The budget is a
sensitivity/hashing dial and a cap on the tokenizer's returned work. It is not an
index-storage dial. The index's storage is governed by `max_items` and `prefix_levels`,
not by the tokenizer budget.

## The later panels

All of the following are example code. The tables are recorded experiment results, not
executed by this writer. The example prints them when run; the records are the prior
runs. No example, test, server, migration, or client was run for this finding.

### EXP-016: stride versus windows

`ranking_tradeoff.rs:397-448` builds an 800-token flat document, targets 200 units,
and tests offsets 0-1, 2-3, 4-5, and 6-7. It measures the number of differing bits
between the base and changed hashes, not a false-negative rate. The record
(`EXPERIMENTS.md:765-817`) gives:

| edit at | stride (token) | windows (3-wide) |
|---|---|---|
| 0-1 | 1.0 | 1.0 |
| 2-3 | 0.0 | 1.0 |
| 4-5 | 1.0 | 2.0 |
| 6-7 | 0.0 | 1.0 |

The stride's zeros are the periodic blind spot: at offsets 2-3 and 6-7, the changed
tokens are not among the sampled positions 0, 4, 8, .... The window scheme's values are
not zeros because the edit touches a sampled window: at offset 2-3, window 0 covers
tokens 0-2; at offset 6-7, window 4 covers tokens 4-6. The window's 2.0 at offset 4-5
means two bits moved, not two windows. The record's "no blind spot" reading is true for
these hand-picked offsets and this 2-token edit at stride 4; it is not a general proof.
The later EXP-017/018 and EXP-023 measure the rate and find stride-dependent gaps.

### EXP-017/018: false-negative rates and window widths

`ranking_tradeoff.rs:632-756` measures the rate of any bit difference over every second
position of an 800-token document, 8 seeds per position, 3192 trials per scheme, with
Wilson intervals. The shuffle is rebuilt per trial with a different seed; the stride and
window tokenizers are position-independent. The record (`EXPERIMENTS.md:821-871`) gives:

| scheme | detected | missed | rate | 95% CI |
|---|---|---|---|---|
| stride | 1130 | 2062 | 35.4% | 33.8-37.1% |
| shuffle | 1296 | 1896 | 40.6% | 38.9-42.3% |
| windows | 2762 | 430 | 86.5% | 85.3-87.7% |

The intervals do not overlap. The stride-versus-shuffle gap is 5.2 points, small but
real at this sample size. The shuffle has no periodic blind spot, but with 200 of 800
units sampled it can still leave a region unsampled; the record's explanation is
clustering, and the code's Fisher-Yates subset supports that mechanism. The window
scheme's advantage is wider units plus the overlap, not merely the absence of a period.

The width panel at `:712-756` uses the same positions and seeds but window widths 2, 3,
5, and 8. The record (`EXPERIMENTS.md:874-918`) gives:

| window | detected | missed | rate |
|---|---|---|---|
| 2 | 1300 | 1892 | 40.7% |
| 3 | 2762 | 430 | 86.5% |
| 5 | 3102 | 90 | 97.2% |
| 8 | 3045 | 147 | 95.4% |

The record's first-order prediction is `window * budget / tokens`, which gives 50%,
75%, saturation, and saturation. The absolutes do not match. A better read from the
code is the stride/overlap gap:

- For widths 2, 3, 5, and 8, the window count is 799, 798, 796, and 793, so the stride
  is 4 in every case (`ceil(units.len() / 200)`).
- Width 2 at stride 4 leaves 2-token gaps between sampled windows. A 2-token edit in
  such a gap touches no sampled window. That is consistent with the 40.7% result, close
  to the token stride's 35.4%.
- Width 3 at stride 4 leaves 1-token gaps, but every 2-token edit touches at least one
  sampled window. That is consistent with the jump to 86.5%.
- Widths 5 and 8 at stride 4 have overlapping sampled windows, so there is no positional
  gap; their 97.2% and 95.4% are limited by vote absorption, not by coverage.

This is an inference from the code's stride formula and the record's numbers, not a new
run. It refines the record's "coverage is necessary but not sufficient" conclusion: the
width sweep is better read as "does the window width close the stride gap?" than as a
linear `window * budget / tokens` coverage. The non-monotonicity at width 8 (slightly
below width 5) is consistent with saturation and absorption; the record does not claim
more.

### EXP-019/020: the absorption floor

The example labels the budget sweep "EXP-019" at `ranking_tradeoff.rs:450-500`. The
record has no `## EXP-019` heading: it jumps from EXP-018 at `EXPERIMENTS.md:874` to
EXP-020 at `:921`. The procedure and table are under EXP-020, and its text says "EXP-019
set out to measure the floor directly" (`:921-930`). The example's panel is the same
procedure: 800 tokens, window 3, 8 seeds, every second offset, budgets 1, 5, 10, 20, 50,
100, 200, 400, and 800, with random replacement strings for the two edited tokens and
any-bit-difference as the detector. The record (`EXPERIMENTS.md:921-975`) gives:

| budget | detected | missed | rate |
|---|---|---|---|
| 1 | 16 | 3176 | 0.5% |
| 5 | 80 | 3112 | 2.5% |
| 10 | 160 | 3032 | 5.0% |
| 20 | 320 | 2872 | 10.0% |
| 50 | 797 | 2395 | 25.0% |
| 100 | 1561 | 1631 | 48.9% |
| 200 | 2762 | 430 | 86.5% |
| 400 | 1794 | 1398 | 56.2% |
| 800 | 1433 | 1759 | 44.9% |

The example's 800-token document has 798 windows. The stride is therefore 800 at budget
1, 160 at 5, 80 at 10, 40 at 20, 16 at 50, 8 at 100, 4 at 200, 2 at 400, and 1 at 800.
The rate is a step function of that stride: low at large strides, 86.5% at stride 4, then
lower at stride 2 and stride 1. The record's explanation is that the low end is
coverage-limited (too few windows sampled) and the high end is absorption-limited (a
changed window is a smaller fraction of a larger vote, so the majority vote absorbs it).
The record concludes that hashing everything (budget 800, 44.9%) is worse than sampling
25% (budget 200, 86.5%).

The example's comment says "the budget at which the rate stops rising is where the vote
stops absorbing"; the table shows a peak at 200, not a monotone rise followed by a
plateau. The record's "absorption-limited" reading of the decline is a mechanism, not a
direct measurement: no run here varies the vote size independently of the stride. The
later EXP-023 distribution isolates the stride as the controlling variable, which is the
next step after this finding.

The "optimal budget 200" is also not a sharp optimum in the code. With 798 windows, the
stride-4 plateau is budgets 200 through 265 (`ceil(798 / 265) = 4`,
`ceil(798 / 266) = 3`). The record's table has only 200 in that plateau, so "the optimum
at 200" is the value on the tested grid, not the first or last budget that works. This
is an arithmetic inference from the code's stride formula and the record's stride values;
it is not a separate experiment.

### EXP-021/022: the optimal budget fraction

`ranking_tradeoff.rs:502-564` is the EXP-021 panel: documents of 400, 800, and 1600
tokens, window 3, 4 seeds, an 8-token position step, and budgets from 1 to `tokens/2` in
steps of `tokens/20`. It reports the peak rate, the peak budget, and the peak fraction.
The record (`EXPERIMENTS.md:979-1024`) gives:

| tokens | peak rate | peak budget | peak fraction |
|---|---|---|---|
| 400 | 94.5% | 141 | 35.2% |
| 800 | 88.2% | 281 | 35.1% |
| 1600 | 68.0% | 401 | 25.1% |

The example's comment predicts the `sqrt(N)` vote-margin mechanism keeps the optimal
fraction roughly constant. The 400-to-800 pair does (35.2% versus 35.1%, with the peak
budget doubling), but the 1600 point falls to 25.1%.

`ranking_tradeoff.rs:566-621` is the EXP-022 panel: the same scheme, but sizes 800,
1600, and 3200, 2 seeds, a 16-token position step, and budgets in 12 values. The record
(`EXPERIMENTS.md:1028-1073`) gives:

| tokens | peak rate | peak budget | peak fraction |
|---|---|---|---|
| 800 | 87.0% | 265 | 33.1% |
| 1600 | 95.0% | 799 | 49.9% |
| 3200 | 76.0% | 1331 | 41.6% |

The 1600 peak moves from 25.1% to 49.9% when the budget grid, position step, and seed
count change. The record withdraws EXP-021's constant-fraction conclusion and the
"drifting toward hashing everything" conclusion. It says the peak is a property of the
measurement grid, not the document, and that the defensible practical range is 25-50%,
not a specific fraction. The example's two panels are not independent confirmations: they
use different grids, position steps, seeds, and sizes, so the 1600 movement is expected
under a grid artifact as well as under a real change. The record's withdrawal is the
correct reading.

The example's own closing comments at `:562-564` and `:623-625` state the two hypotheses
the panels test. They are design intentions, not results. The record's tables are the
results.

## What is durable, what is rejected, and what a failure leaves behind

Durable:

- The tokenizer semantics are pure and deterministic. The stride sample is a function of
  the unit count and target; the shuffle is a function of the unit count, target, and
  seed; the window sampler is a function of the token count, window, and target. The
  index stores the tokenizer, so the sample is reproducible inside one index.
- The stride sample includes index 0 and is periodic. The shuffle restores document
  order and is a subset, not a reordering. The window sample builds overlapping windows
  and then strides over window starts.
- The budget does not reduce index bucket storage. The index's `items * levels` cost is
  governed by `prefix_levels` and `max_items`, not by `target_units`.

Rejected or not supported:

- The record's first-order width prediction (`window * budget / tokens`) is not the
  right predictor for the stride-4 sweep. The stride/overlap gap explains the jump from
  width 2 to 3 and the saturation of widths 5 and 8 better.
- The constant-optimal-budget-fraction model is withdrawn by EXP-022. The 1600 point
  moves 24.8 points when the grid changes, and the record says the peak is a grid
  artifact. The example's EXP-021/022 pair is not a confirmation experiment.
- "Hashing everything is worse" is a recorded result for this 800-token, window-3,
  2-token-edit generator, not a universal law. The record's own honest limits say the
  peak moves with document length, window width, edit size, and corpus generator.

Failure state:

- These are pure tokenizer and example functions. There is no persistence, no network,
  no index write, and no error path. A different seed, target, window, or tokenizer
  produces a different sample and therefore a different hash. If the sample misses an
  edit, the detector reports no difference; that is a false negative, not a panic.
- If the text is shorter than the window, `WordsWindowBudget` returns one joined unit
  rather than zero. If the target is zero, the code clamps it to 1. If the unit count is
  at or below the target, it returns all units. There is no budget validation error.
- The example's unused `shuffle` seed-0 local at `:644` is dead code; it does not affect
  the recorded loop, which uses the per-trial seed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0397a | `Tokenizer::tokenize` budgeted branches: `WordsBudget`, `WordsShuffledBudget`, `WordsWindowBudget`; target clamps; stride formula; Fisher-Yates LCG; window construction and fallback | `lib.rs:90-141,155-243` |
| B-0397b | `CollisionIndex` stores the tokenizer; `insert_text`/`collide_text` use it; per-prefix bucket insertion independent of unit count | `lib.rs:407-425,468-477,519-531,557-560` |
| B-0397c | `ranking_tradeoff.rs` EXP-016, example's EXP-019, EXP-021, EXP-022, EXP-017/018 panels, and the example's closing reading | `examples/ranking_tradeoff.rs:397-832` |
| B-0397d | Recorded EXP-016/017/018/020/021/022 tables, the missing EXP-019 heading, the stride step-function discussion, and the EXP-023 follow-up | `EXPERIMENTS.md:765-1110+` |

Verification: source inspection only via `git show origin/master:<path>` and scoped
`git grep`. No example, test, server, migration, or client was run. The source head is
unchanged from the 0396 fetch.

- `crates/oag-collisions/src/lib.rs:90-141` (variant docs), `:155-243` (budgeted
  tokenizers), `:407-425` (index tokenizer field), `:468-477` (`with_tokenizer`),
  `:519-531` (`insert_units` per-prefix buckets), `:557-560` (`insert_text`).
- `crates/oag-collisions/examples/ranking_tradeoff.rs:397-448` (EXP-016),
  `:450-500` (example's EXP-019 absorption panel), `:502-564` (EXP-021),
  `:566-621` (EXP-022), `:632-756` (EXP-017/018 false-negative and width panels),
  `:758-767` (the example's closing reading), `:769-832` (the later margin/resolvable-band
  panels and closing).
- `EXPERIMENTS.md:765-817` (EXP-016), `:821-871` (EXP-017), `:874-918` (EXP-018),
  `:921-975` (EXP-020; the record has no EXP-019 heading), `:979-1024` (EXP-021),
  `:1028-1073` (EXP-022), `:1110+` (EXP-023, the next entry).

## Next investigation

The next entry should be `crates/oag-collisions/examples/distribution.rs` and
`EXPERIMENTS.md:1110+` (EXP-023). That entry measures the distribution over many
(budget, position, seed) triples and reports that the rate is a step function of the
stride. The open questions for 0397 are:

1. Does the stride step function fully explain the EXP-020 budget sweep, including the
   apparent absorption-limited decline above budget 200? The record's decline coincides
   with the move to stride 2 and stride 1, and EXP-023's stride groups are the direct
   test.
2. Is the width-3 jump a pure stride-gap closure, or does it also reflect the different
   number of windows (798 versus 799) and the vote absorption? The arithmetic predicts
   a gap closure, but no run here holds the stride and varies only the width.
3. Does the window scheme's stride-4 gap closure hold for 1-token edits, for larger
   edits, and for other windows? The EXP-016 panel uses 2-token edits at offsets
   0/2/4/6; it does not sweep residues.
4. Are the recorded tables reproducible with the current source and the corpus generator?
   No run was made for this finding, so they remain recorded, not observed.

None of these is a source change. They are measurement gaps in the example and the
record, and the next finding should resolve them by reading `distribution.rs` and its
EXP-023 output rather than by reinterpreting this one.