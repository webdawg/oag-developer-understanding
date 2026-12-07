# 0396 — `ranking_tradeoff.rs`, prefix levels, and the EXP-004 crossover

Claim `B-0396`: at collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`,
`crates/oag-collisions/examples/ranking_tradeoff.rs` is an example-only,
multi-panel harness. Its primary panel is the EXP-004 prefix-level
trade-off: a 200-token base with graded variants, an index at 64/32/16/8
prefix levels, top-1 correctness, top ties, distinct bucket keys, and an
entry ratio relative to 64 levels. The record EXP-004 reports that 32
levels is the fewest that keeps top-1 correct without a tie (16 and 8 are
tied), while 200 tokens work but 60/20/8 do not work at any level count;
the short-document failure is a hash-vote problem, not a level-count
problem. The prefix API clamps levels to 1..=64, `entries_per_item` is
the level count, and `bucket_entries()` is the number of distinct
`(length, prefix)` buckets, not `items * levels`.

The example also contains later panels for the margin metric (EXP-012),
stride-versus-window sampling (EXP-016), false-negative rates (EXP-017),
the absorption floor (EXP-019), and the optimal-budget sweep (EXP-020..022).
Those are separate experiments in the same file; this finding documents the
prefix-level panel and the API, cross-references the later records, and
notes a real record/source mismatch: the example requests 60 documents and
prints 0..118 replacements, but `corpus_with_seed` caps the corpus at
`words / 4 + 1` = 51 documents (50 near-duplicates, up to 100 replacements)
at 200 tokens. The record says 59 variants and 2..118; the current example
builds 51 documents and 0..100. I did not run the example, so the tables
are recorded experiment results, not `Observed`.

## The prefix API

The relevant API (`lib.rs:407-560,722-735`) is:

- `CollisionIndex` stores `buckets: HashMap<(u32, u64), Vec<String>>`,
  `hashes`, insertion `order`, `max_items`, `prefix_levels`, and one
  `tokenizer` (`:407-426`).
- `with_capacity(max_items)` uses 64 levels; `with_capacity_and_levels`
  clamps the level count to `[1, HASH_BITS]` (`:443-453`).
- `with_tokenizer` stores the tokenizer and clamps levels; `with_capacity_levels_and_shingle`
  builds a two-gram `Tokenizer::Words { shingle, unigram_weight: 1,
  bigram_weight: 1 }` (`:455-477`).
- `prefix_levels()` returns the clamped level count and `entries_per_item()`
  returns that same count (`:484-493`). The doc at `:416-420` says fewer
  levels mean proportionally less memory and coarser ranking, because items
  sharing more than `levels` bits tie.
- `insert_units` removes any old id, computes the full SimHash, pushes the
  id to `order`, and inserts it under every prefix length `1..=prefix_levels`
  (`:519-532`). `insert` is the raw-token path at weight 1; `insert_text`
  uses the index tokenizer (`:508-511,549-560`).
- `bucket_entries()` returns `self.buckets.len()` (`:722-735`), the number
  of distinct bucket keys. It is not `items * levels`; shared prefixes
  collapse. The example prints this as “bucket entries” and uses it for
  the entry ratio.

The example's first table (`ranking_tradeoff.rs:143-171`) loops levels
`[64, 32, 16, 8]`, builds a `CollisionIndex::with_capacity_and_levels(10_000,
levels)`, inserts the graded variants with `insert` (raw unigram tokens),
queries the base with `collide`, finds the rank of `variant-1`, detects a
top tie by counting results with the top `shared_bits`, and records
`index.bucket_entries()`. The entry ratio is relative to the 64-level run
(`baseline_entries`).

The example's corpus (`:24-44`) requests `requested_variants` documents,
then caps at `words / 4 + 1`; variant `v` replaces `v * 2` tokens. At
200 tokens the cap is 51 documents (50 near-duplicates, up to 100
replacements), even though the example prints “60 variants” and
“0..=118 tokens replaced” (`:146-150`). The record EXP-004 says 59
variants and 2..118 replacements. That is a source/record mismatch, not
just a header nuance.

## The recorded EXP-004 result

The record (`EXPERIMENTS.md:70-142`) reports:

| prefix levels | top-1 correct | top tied | bucket entries | entry ratio |
|---|---|---|---|---|
| 64 | yes | - | 2570 | 1.00x |
| 32 | yes | - | 995 | 0.39x |
| 16 | yes | TIE | 269 | 0.10x |
| 8 | yes | TIE | 42 | 0.02x |

The important column is the tie: at 16 and 8 levels the correct variant is
still in the top set, but it is tied with other variants, so the “first”
answer is arbitrary. The record concludes 32 levels is the fewest that
gets top-1 right without a tie at 200 tokens; 32 is the measured sweet
spot for long documents, not a universal default.

The second sweep varies document length at the same requested variant
count: 200 tokens is top-1 correct with 32 levels; 60, 20, and 8 tokens
have no level count that works. The diagnostic says the correct variant
wins on 51 shared bits at 200 tokens; at 60 tokens the best hit is an
unrelated variant on 11 bits (chance level); at 20 and 8 tokens nothing
crosses the 8-bit threshold at all. The record concludes the short-document
failure is the majority-vote signal being decided by noise, not a level
knob; the level trades away resolution that does not exist. It keeps the
default at 64 and recommends measuring a deployment's own corpus.

Those are records of a prior run labeled `RUN, 4fcd431` in
`EXPERIMENTS.md:84`. The example's stdout was not executed here, and the
record does not include raw stdout. The current example's corpus cap also
means its printed 60/118 header and the record's 59/118 do not describe
the same corpus; the example's actual 51/100 cap is the code fact.

## The later panels in the same file

`ranking_tradeoff.rs` grew beyond EXP-004. Its later panels include:

- bigram shingling (`with_capacity_levels_and_shingle` / shingle=2) and
  character n-grams (shingle 3/5) against the short-document failures
  (`:226-341`);
- the margin metric over 8 corpora, replacing exact top-1 (`:343-396`),
  which is the EXP-012 measurement;
- stride-versus-window coverage (`:397-448`), EXP-016;
- false-negative rates by edit position and window width (`:627-756`),
  EXP-017;
- the absorption floor by budget (`:450-500`), EXP-019/020;
- the optimal-budget fraction and the 3200-point check (`:502-625`),
  EXP-020..022;
- the margin measurement in the resolvable band (`:769-825`), EXP-013.

This finding does not re-run or re-record those panels. It cross-references
their experiment records and notes that the file is a growing multi-panel
harness, not a single experiment. The prefix-level panel is the part that
answers the journal’s next question.

## What is durable, rejected, and left behind

Durable: the prefix-level API and its clamping, the per-item entry count
(`levels`), the distinct-bucket count, the first-table and length-panel
construction, the corpus cap, and the absence of a production caller. The
examples print and exit; they do not persist measurements.

Rejected by the records: the idea that a single “sweet spot” level count
is safe for all document lengths. At 200 tokens, 32 levels is the
measured fewest without a tie; at 60/20/8, no level count works because
the hash signal is noise, not because the ladder is too coarse. The default
stays at 64 to avoid silent ranking loss. The records also reject treating
bucket entries as `items * levels`: shared prefixes collapse, so the
distinct bucket count is the memory measure.

Left behind: the example does not measure real corpora, query cost, or
false positives. The record’s 59/118 corpus and the current example’s
51/100 cap do not match, so the record’s exact entry counts and top-1
table may not reproduce from the current example without adjusting the
corpus. The later panels are not re-run here. The next measurement is an
execution, which this writer did not perform.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0396a | Prefix API: fields, constructors/clamping, `insert_units`, `prefix_levels`, `entries_per_item`, `bucket_entries` | `lib.rs:407-560,722-735` |
| B-0396b | `ranking_tradeoff.rs`: corpus cap, `measure`, first table, length panel, diagnostic, later panels | `examples/ranking_tradeoff.rs:24-44,102-220,226-832` |
| B-0396c | Recorded EXP-004 table, second sweep, diagnostic bits, conclusion, default-64 advice | `EXPERIMENTS.md:70-142` |

Verification: source inspection via `git show origin/master:<path>` and
scoped `git grep`. No example, test, server, or client was run. The source
head is unchanged from the 0395 fetch.

## Labels

- **Implemented:** the prefix API, the corpus cap, the first-table/length
  panel construction, the distinct-bucket count, the top-tie detection,
  and the absence of a production caller.
- **Documented intent / recorded experiment result:** the EXP-004 table,
  second sweep, 51/11-bit diagnostic, 32-level conclusion, short-document
  no-level-count conclusion, default-64 advice, and the later-panel
  cross-references. These are prior-run records in the source, not
  observations from this invocation.
- **Inferred:** that the 51/100 corpus cap is the operative one for the
  current example; that the record’s 59/118 and entry counts come from a
  different variant set; that the distinct-bucket count is the memory
  measure; that the short-document failure is signal/noise rather than
  level resolution. The code and record support these readings, but the
  example was not run.
- **Unknown:** whether the record’s exact entry counts reproduce with the
  current corpus cap; whether the short-document failure is robust to the
  cap’s effect on variant count; whether 32 levels is safe outside the
  200-token synthetic generator; and whether the later panels’ records
  still hold without rerunning. The finding does not propose a change.

## Change since the previously explained commit

The collisions head did not move since 0395. Finding 0395 documented the
sensitivity example and named `ranking_tradeoff.rs` as next. 0396 documents
the prefix-level panel, the EXP-004 record, the corpus cap mismatch, and
the later panels as a separate multi-panel harness. It does not supersede
0151, 0318, 0392, 0393, 0394, or 0395.

## Next investigation

The next gap is the rest of `ranking_tradeoff.rs` and the sampling
tokenizers: the absorption floor and optimal-budget panels (EXP-019..022),
the stride-versus-window panel (EXP-016), and the `WordsBudget` /
`WordsShuffledBudget` / `WordsWindowBudget` sampling semantics. The
prefix-level finding is 0396; the evidence-FTS intended use remains the
separate Unknown from 0383.