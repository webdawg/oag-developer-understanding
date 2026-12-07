# 0391 — The oag-collisions ranking and ordering examples

Claim `B-0391`: at collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`,
`crates/oag-collisions/examples/ranking_margin.rs` and
`ordering.rs` are example-only experiment binaries, not library API or
production paths. They measure two different properties of the collision
index: `ranking_margin.rs` compares the index's longest-shared-prefix
ranking against a full-hash Hamming ordering on a synthetic 800-token corpus
with window sampling and 20 variants per edit distance from 2 to 256 tokens;
`ordering.rs` measures whether unigram SimHash is exactly invariant to word
order while bigram tokenization detects order, and checks the reversed
document through the index. Both are run with `cargo run --example ...` and
print results to stdout. They do not write files, change the library, or have
a production caller. The library APIs they exercise are `CollisionIndex::collide`,
`collide_by_hamming`, `collide_text`, `Collision::hamming`,
`Collision::shared_bits`, and the tokenizer constructors.

The experiment records in `EXPERIMENTS.md` report prior results: EXP-008
records unigram Hamming distances of 0, 0, 0 for substitution, full reversal,
and adjacent swap, bigram distances of 1, 24, and 2, and a 64-shared-bit
collision for the reversed document; EXP-024 records 22.3% prefix-inversion
among 10,409 comparable pairs, 29.7% among the 62 candidates, and 98 of
160 variants excluded by the prefix filter (61%), and a top-1 that is a
4-token edit under prefix ranking versus a 2-token edit under Hamming
ranking. I did not
run either example, so those numbers are Recorded experiment results and
Documented intent, not `Observed` by this writer.

## What the examples do

### `ranking_margin.rs` — prefix versus Hamming

The example starts with an 800-token document of `w0..w799` and a
`Tokenizer::WordsWindowBudget { window: 3, target_units: 200 }`
(`ranking_margin.rs:56-61`). It generates variants by replacing runs of
`2, 4, 8, 16, 32, 64, 128, 256` consecutive tokens at pseudo-random positions
chosen by an LCG seeded `0x5EED`, 20 variants per distance (`:63-91`). It
inserts each variant into a `CollisionIndex::with_tokenizer(10_000, HASH_BITS,
tokenizer)` (`:73-91`) and records, for each variant, its Hamming distance
from the base hash and its longest shared prefix
(`simhash_weighted` and a local `shared_prefix`, `:46-54,69-91`).

It then prints four panels:

1. Per edit distance, the mean Hamming distance, the mean shared prefix, and
   the percentage with prefix zero (`:100-123`).
2. Pair-level inversions: the Hamming ordering and the prefix ordering agree
   except when the smaller Hamming distance has the smaller shared prefix.
   It also prints Spearman correlations of edit distance with Hamming and
   with shared prefix, and Hamming with shared prefix
   (`:125-179`).
3. The candidate set and re-rank: `index.collide(&base_refs)` gives the
   prefix-filtered candidates; `index.collide_by_hamming(&base_refs)` gives
   the same candidates ordered by full-hash Hamming. It counts candidate
   inversions and prints the candidate count per edit distance
   (`:181-236`).
4. The index's top-1 versus a Hamming scan's top-1 and the closest
   detectable variant, using `collide`, `collide_by_hamming`, and the minimum
   positive Hamming record (`:241-286`).

A final helper computes Spearman's rank correlation from two samples
(`ranking_margin.rs:290-321`). The example is deterministic: the corpus, the
LCG, and the tokenizer are fixed, so a run is reproducible. It does not
persist the records or write a result file.

The example's own comments state that the candidate set is unchanged by
re-ranking and that the prefix filter can exclude an item whose first
differing bit is above the threshold, however few bits moved
(`ranking_margin.rs:181-239`). The `lib.rs` doc for
`collide_by_hamming` says the same: it re-ranks the same candidates and does
not make the index a distance oracle over the whole corpus
(`lib.rs:620-636`). The doc also cites the 22.3% figure and the 61%
exclusion (`lib.rs:625,652`), and `ranking_margin.rs:221` says the
candidate-set inversion rate is "the 22.3% above." Those are source claims
about prior runs; the example computes its own values, but this writer did
not execute it.

### `ordering.rs` — unigram order invariance versus bigram order sensitivity

`ordering.rs:24-40` builds a 200-token document of `w0..w199` and three
variants: replace the first two tokens, reverse the whole document, and swap
tokens 10 and 11. It computes the Hamming distance between the base and each
variant under two tokenizers
(`ordering.rs:42-63`):

- `Tokenizer::Words { shingle: 1, unigram_weight: 1, bigram_weight: 0 }`
  (word unigrams), and
- `Tokenizer::Words { shingle: 2, unigram_weight: 1, bigram_weight: 1 }`
  (word unigrams plus bigrams, each weight 1).

It then inserts the base and reversed documents into a
`CollisionIndex::with_capacity_and_levels(1_000, HASH_BITS)` (the default
unigram tokenizer) and calls `collide_text(&base_text)`, looking for the
`reversed` id and printing its shared bits or whether it falls below the
threshold (`ordering.rs:65-82`).

The construction makes the unigram result structural: `Words` with
`shingle: 1, bigram_weight: 0` produces one unit per token, and
`simhash_weighted` sums each unit's per-bit vote. A permutation preserves
the multiset, so the unigram hash is identical; the Hamming distance must be
0. The code's printed reading says exactly that
(`ordering.rs:84-93`). Bigrams change because the units are overlapping
windows; a reversal or adjacent swap changes the multiset of windows, so the
bigram Hamming distance is nonzero in general. The source test
`lib.rs:904-922` asserts the exact equality for a full reversal and an
adjacent swap, and `lib.rs:864-902` asserts that a unigram index collides
with its reorder at full strength while a bigram index does not. Those tests
are source evidence, not executed results.

The example prints the actual unigram and bigram distances for all three
variants and the index result for the reversed document. The table includes
all three rows and both columns. The recorded EXP-008 table gives 0/1, 0/24,
and 0/2 for the three changes, and 64 shared bits for the reversed document;
those are the experiment record, not this writer's output.

## What the library actually provides

The examples are consumers of implemented library behavior, not a separate
ranking implementation:

- `Collision` carries both `shared_bits` and `hamming` (`lib.rs:385-399`).
- `collide` hashes the query, walks prefixes from `MIN_COLLISION_BITS` (8)
  through the indexed levels, collects the longest shared prefix per id, and
  sorts by that prefix (`lib.rs:583-623`). Items below the threshold are
  omitted; an item whose first differing bit is above the highest indexed
  level is never a candidate.
- `collide_by_hamming` calls `collide` and sorts the same candidate list by
  full-hash Hamming (`lib.rs:632-636`). It does not change the candidate
  set. `collide_by_hamming_text` tokenizes with the index's tokenizer and
  delegates (`lib.rs:641-645`).
- `collide_multi_probe` adds the length-8 buckets that differ from the query
  in up to `max_flips` high-order bits, merges them with the normal ladder,
  and returns Hamming-sorted results (`lib.rs:647-699`). It is not used by
  `ranking_margin.rs`; `recall.rs` is the example that measures it.
- The example `ranking_margin.rs` uses `collide` and `collide_by_hamming`;
  `ordering.rs` uses the default index and `collide_text`. Neither example
  calls `collide_multi_probe`.

The `EXPERIMENTS.md` record for EXP-024 says the re-rank is
`O(candidates)` with no extra asymptotic cost or memory, and that the
candidate set is unchanged (`EXPERIMENTS.md:1324-1330`). The code shows the
re-rank as a sort of the vector returned by `collide`, so the cost is
proportional to the candidate count, not the full index.

## What is durable, rejected, and left behind

Durable: the library behavior and the example source. The examples print to
stdout and exit; they do not persist measurements. The deterministic LCG
makes a run reproducible, but the examples do not write a CSV or a result
file, and the recorded tables in `EXPERIMENTS.md` are source documents, not
output produced in this repository's history.

Rejected by construction: the unigram index cannot distinguish a reordered
document with the same token multiset; no level count, capacity, or threshold
changes that. The prefix ranking cannot recover an item the prefix filter
excluded; `collide_by_hamming` reorders only the candidates it receives. The
Hamming ordering is a proxy for edit distance, not the edit distance itself
(the experiment record gives +0.916 Spearman for Hamming versus edit distance
on its corpus, not +1.0).

Left behind: the examples' numeric comments and the `EXPERIMENTS.md` tables
assert prior outputs. They are not `Observed` here. The examples do not
modify the library, do not become tests unless run as examples, and do not
prove that the recorded numbers still hold at the current source. The next
measurement is a separate execution, which this writer did not perform.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0391a | `ranking_margin` corpus, variants, index, records, panels, and Spearman helper | `examples/ranking_margin.rs:1-91,93-286,290-321` |
| B-0391b | `ordering` corpus, variants, unigram/bigram Hamming, index lookup, printed reading | `examples/ordering.rs:1-94` |
| B-0391c | `Collision` both signals; `collide` prefix ladder/filter/sort; `collide_by_hamming` re-rank; `collide_multi_probe` candidate expansion | `lib.rs:385-399,581-699` |
| B-0391d | Source tests for tokenizer self-collision, unigram order invariance, and Hamming re-rank candidate-set invariance | `lib.rs:864-922,1006-1080` |
| B-0391e | Recorded EXP-008 results (0/1, 0/24, 0/2; 64 shared bits) and EXP-024 results (22.3%, 29.7%, 61% exclusion / 62 of 160 candidates, top-1) | `EXPERIMENTS.md:323-370,1110-1348` |
| B-0391f | The examples are example-only; no production caller found | `git grep -n ranking_margin|ordering origin/master -- crates/oag-collisions/src` (only comments/references in lib; no `examples` module or runtime caller) |

Verification: source inspection via `git show origin/master:<path>` and
scoped `git grep`. No example, test, server, or client was run. The source
heads are unchanged from the 0390 fetch.

## Labels

- **Implemented:** the example code, its corpus/variant/index construction,
  the printed panels, the Spearman helper, the library methods it calls, and
  the absence of a production caller.
- **Documented intent / recorded experiment result:** the `EXPERIMENTS.md`
  result tables and the comments' 22.3%, 29.7%, 61% exclusion (62 of 160
  candidates), 0/1, 0/24, 0/2, and
  64-shared-bit claims. These are prior-run records in the source, not
  observations from this invocation.
- **Inferred:** the exact unigram invariance from the tokenizer/weighted
  vote construction; the candidate-set/recall boundary from the prefix
  ladder and the re-rank implementation; the deterministic reproducibility
  from the fixed LCG and corpus.
- **Unknown:** whether the recorded outputs still hold at the current source
  without rerunning the examples; whether the examples are intended to be
  the sole measurement of those properties; and whether the 22.3% figure is
  a stable property of the corpus or a property of the recorded LCG/corpus
  draw. The finding does not propose a change.

## Change since the previously explained commit

The collisions head did not move since 0390. Findings 0350 and 0195 document
the `CollisionIndex` and the aberration experiment; 0350 references
`ranking_margin.rs` in comments but does not record the experiment outputs.
This finding adds the example-only layer, the two measured properties, the
library methods they exercise, and the distinction between the recorded
experiment results and observations. It does not supersede 0350.

## Next investigation

The next gap is `crates/oag-collisions/examples/recall.rs` and
`CollisionIndex::collide_multi_probe` (`lib.rs:647-699`): the example's
multi-probe expansion, the recall/false-positive table, and the
`EXPERIMENTS.md` EXP-025 record. The ranking/ordering finding is 0391; the
evidence-FTS intended use remains the separate Unknown from 0383.