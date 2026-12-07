# 0395 — `sensitivity.rs`, the EXP-007 surface, and the unit-count constraint

Claim `B-0395`: at collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`,
`crates/oag-collisions/examples/sensitivity.rs` is an example-only
multi-panel harness, not a single experiment. Its primary panel is the
EXP-007 sensitivity surface: documents of 10..800 tokens, edits of 1..64
tokens (capped at half the document), unigram SimHash bits moved averaged
over 8 deterministic seeds. The same file also contains the e=2/e=4
ranking-gap panel, a fixed-50-unit-budget panel and budget sweep (EXP-014),
and a stride-versus-shuffle panel (EXP-015), plus earlier bigram-weight and
top-1 panels (EXP-010/011; the later margin metric is a separate
`ranking_tradeoff.rs` example). The EXP-007 record reports a
~19.5-bit unrelated-document plateau, sensitivity that falls with unit
count and does not recover (800 units: 0.5 bits for e=1, 7.8 for e=64),
and an e=2/e=4 ranking gap that collapses from 5.1 bits at 10 units to
0.1 bits at 800, even though detection degrades gracefully. The record
concludes the window is a ranking window, not a detection window, and that
the unit count must be chosen by the ranking requirement. The later records
show the unit-count constraint is real but bypassable by a fixed unit
budget (EXP-014), and that stride sampling is a structural step function
while shuffle sampling fails randomly (EXP-015). I did not run any panel,
so the tables are recorded experiment results, not `Observed`.

## What the example contains

The file is organized as a sequence of measurement panels, not one
experiment:

1. `bits_moved` (`sensitivity.rs:27-38`) builds a document of `units`
   tokens, replaces the first `edits` tokens with LCG values, and returns
   the Hamming distance between `simhash` of the base and variant. It is
   unigram SimHash with no budget and no index. `mean_bits_moved`
   (`:450-457`) repeats it over seeds and caps edits at `units / 2`.
2. The main EXP-007 surface (`:239-271`) loops `unit_counts =
   [10,20,50,100,200,400,800]` and `edit_distances =
   [1,2,4,8,16,32,64]`, caps each edit at `units / 2`, averages over 8
   seeds (`0x5EED + seed * 7919`), and prints the units x edits table.
3. The ranking-gap panel (`:273-284`) computes the mean bits moved for
   e=2 and e=4 at each unit count and prints the gap `e4 - e2`.
4. The fixed-unit-budget panel (`:285-306`) uses
   `budgeted_bits_moved` (`:46-72`), which builds a
   `Tokenizer::WordsBudget` with `target_units = 50`, caps edits at
   `tokens / 2`, and averages 8 seeds. It prints a surface with token rows
   10..800 and the same edit columns, then a budget sweep at a fixed
   800-token document and e=2 for budgets 20, 50, 100, 200, 400, and 800.
5. The stride-versus-shuffle panel (`:321-423`) uses an 800-token document,
   budget 200 (stride 4), offsets 0, `stride/2`, `stride`, and
   `stride + stride/2`, a two-token edit, and 8 distinct seeds. It compares
   `WordsBudget` stride sampling with `WordsShuffledBudget` and prints the
   stride's sampled indices as a diagnostic.
6. Earlier panels (`:74-238`) compare bigram weights 0/1/2/4, a fine
   unigram/bigram ratio sweep, and top-1 ranking at 200/60/8 tokens. These
   correspond to the EXP-010/011 material; the later margin metric is
   EXP-012 and is measured in the dedicated `ranking_tradeoff.rs` example,
   not in the panel shown here. The file reuses the same tokenizer and
   index helpers.

The file is example-only. It prints to stdout and writes no files; it has
no production caller.

## The EXP-007 surface

The main panel replaces the first `edits` tokens of the document, not a
random position; the record does not specify a position, so the
"first tokens" choice is a property of the example. The cap at
`units / 2` is why the small-unit rows plateau at the largest edit columns:
at 10 units, e=16/32/64 all become five replacements and land on the
~19.5-bit noise floor.

The recorded EXP-007 table (`EXPERIMENTS.md:275-286`) is:

| units | e=1 | e=2 | e=4 | e=8 | e=16 | e=32 | e=64 |
|---|---|---|---|---|---|---|---|
| 10 | 10.5 | 13.5 | 18.6 | 19.5 | 19.5 | 19.5 | 19.5 |
| 20 | 7.2 | 9.8 | 16.5 | 19.5 | 20.6 | 20.6 | 20.6 |
| 50 | 3.0 | 4.9 | 6.6 | 9.6 | 13.5 | 18.8 | 18.8 |
| 100 | 3.6 | 3.5 | 5.4 | 8.5 | 10.9 | 17.6 | 22.4 |
| 200 | 1.4 | 1.5 | 2.8 | 3.1 | 6.6 | 10.8 | 13.9 |
| 400 | 1.2 | 1.5 | 3.9 | 4.6 | 5.0 | 10.0 | 12.2 |
| 800 | 0.5 | 0.9 | 1.0 | 2.2 | 4.0 | 5.0 | 7.8 |

The record's three readings are:

- **~19.5-bit plateau:** once half the document is replaced, size stops
  mattering; that is the distance between unrelated documents and the
  noise floor.
- **Sensitivity falls with unit count and does not recover:** 800 units
  moves 0.5 bits for e=1 and 7.8 for e=64.
- **The ranking gap collapses before detection does:** the e=2/e=4 gap is
  5.1 bits at 10 units, 1.8 at 50, 1.3 at 200, and 0.1 at 800. At 800
  units two near-duplicates at different distances cannot be ordered,
  even though both remain far closer than an unrelated document.

The record concludes the window is a ranking window, not a detection
window: detection degrades gracefully, while ranking near-duplicates
against each other is what breaks. The e2/e4 gap is the number to watch,
not the absolute bits moved. It also notes that 60 tokens sits inside the
resolvable band (e=2 ~4 bits, e=4 ~6), so EXP-004's 60-token failure is
not explained by majority-vote sensitivity; EXP-006 had recorded it as
unexplained, and the surface narrows rather than closes it.

These are records of a prior run labeled `RUN, 3d70ffd+` in
`EXPERIMENTS.md:275`. The example's stdout was not executed here, and the
record does not include raw stdout.

## The fixed-budget and sampling panels

The same file's later panels test the unit-count claim rather than just
describing it:

- The fixed-50-budget panel (`sensitivity.rs:285-306`) uses
  `WordsBudget` with a stride sample of 50 units. The record EXP-014
  (`EXPERIMENTS.md:655-707`) says the budgeted surface flattens: at e=1/e=2,
  100/200/400/800 tokens land in a 2.4–4.9 bit band, versus 0.5/0.9 for
  the unbudgeted 800-token row. The budget sweep at 800 tokens, e=2,
  declines monotonically as the budget grows (20: 5.2, 50: 4.9, 100: 2.6,
  200: 1.2, 400: 1.0, 800: 0.9). The conclusion is that the unit-count
  constraint is bypassable: a stride-sampled budget decouples resolution
  from document length, at the cost of coverage. The record also notes the
  budgeted sensitivity is somewhat below an unbudgeted document of the
  same unit count (budget 20 on 800 tokens: 5.2 bits, versus 9.8 for a
  20-token document), so flattening is not the same as matching a short
  document.
- The stride-versus-shuffle panel (`:321-423`) uses budget 200 on 800
  tokens (stride 4) and offsets 0, 2, 4, 6. The record EXP-015
  (`EXPERIMENTS.md:712-760`) reports stride bits of 1.0/0.0/1.0/0.0 and
  shuffle bits of 0.9/0.9/0.6/1.5 at those positions: the stride is a
  structural step function, missing edits entirely between strides, while
  the shuffle is positive and smooth at every position. The record also
  notes the stride always samples index 0, a bias in its favour, and that
  the shuffle's random failure is the better failure mode for arbitrary
  crawler edits.

These are recorded results, not observations from this invocation. The
example's panels print the same tables but were not run here.

## What is durable, rejected, and left behind

Durable: the example's surface and helpers, the first-token replacement
rule, the `units / 2` cap, the 8-seed averaging, the fixed-budget stride
sample, the stride/shuffle offsets, and the absence of a production caller.
The examples print and exit; they do not persist measurements.

Rejected by the records: the idea that a single absolute bits-moved number
is the right acceptance criterion. The surface shows a ~19.5-bit noise
floor and a collapsing e2/e4 gap, so the ranking window is the binding
concern, not detection. The records also reject the idea that tokenizer
composition alone can rescue a large document: bigram settings roughly
double the unit count and land in the frozen band (EXP-013), and a fixed
budget can flatten the surface but at the cost of coverage (EXP-014).

Left behind: the example does not measure false positives, query cost, or
a real corpus. The 60-token failure remains unexplained by the sensitivity
surface. The stride/shuffle record does not report the shuffle's variance
directly, only its mean across positions. The fixed-budget record does not
compare stride against random or window sampling. The top-1 panels are
knife-edge and later records (EXP-011/012) say the ranking metric is too
brittle to tune against. The next measurement is an execution, which this
writer did not perform.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0395a | `bits_moved`, `mean_bits_moved`, `budgeted_bits_moved`, LCG, first-token replacement, 8-seed averaging, units/2 cap | `sensitivity.rs:13-72,450-457` |
| B-0395b | EXP-007 surface, ranking gap, fixed-50 panel, budget sweep, stride/shuffle panel, bigram/top-1 panels | `sensitivity.rs:74-448` |
| B-0395c | Recorded EXP-007 table and three readings; 60-token note | `EXPERIMENTS.md:263-318` |
| B-0395d | Recorded EXP-010/011/012/013/014/015 results and conclusions | `EXPERIMENTS.md:425-760` |

Verification: source inspection via `git show origin/master:<path>` and
scoped `git grep`. No example, test, server, or client was run. The source
head is unchanged from the 0394 fetch.

## Labels

- **Implemented:** the helper functions, the main surface loops, the
  ranking-gap panel, the fixed-budget panel, the budget sweep, the
  stride/shuffle panel, the earlier bigram/top-1 panels, and the absence
  of an index or false-positive measurement in the main surface.
- **Documented intent / recorded experiment result:** the EXP-007 table
  and three readings, the 60-token note, the EXP-010..015 tables and
  conclusions, and the "ranking window not detection window" framing.
  These are prior-run records in the source, not observations from this
  invocation.
- **Inferred:** that the first-token replacement and the `units / 2` cap
  explain the plateau columns; that the fixed-budget flattening is due to
  the unit count rather than some other difference; that the stride's
  zeros are structural rather than chance; that the e2/e4 gap is the
  right ranking metric. The records state these, but the example's own
  output was not run here.
- **Unknown:** whether the surface holds on real corpora, other edit
  models, or other token shapes; whether the 60-token failure has a
  cause outside sensitivity; whether the fixed budget should be stride,
  shuffle, or window sampling; whether the top-1 brittleness changes with
  more corpora; and whether the recorded tables still hold without
  rerunning. The finding does not propose a change.

## Change since the previously explained commit

The collisions head did not move since 0394. Finding 0394 documented the
base-document recall experiment and named `sensitivity.rs` as next. 0395
documents the multi-panel sensitivity example and the recorded EXP-007
surface and related EXP-010..015 results. It does not supersede 0151,
0318, 0392, 0393, or 0394.

## Next investigation

The next gap is `crates/oag-collisions/examples/ranking_tradeoff.rs` and the
prefix-level API (`with_capacity_and_levels`, `prefix_levels`,
`entries_per_item`): the memory cost of each extra level versus ranking
resolution, and whether the answer depends on document length. The
sensitivity-surface finding is 0395; the evidence-FTS intended use remains
the separate Unknown from 0383.