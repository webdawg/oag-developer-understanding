# 0399 — The detection-to-ranking chain: the thin margin is not the bottleneck, the prefix filter is

**Claim.** EXP-023's 1-2-bit detections and EXP-024's ranking inversion are
two halves of one chain, and the chain shows that the thin margin is **not**
the ranking bottleneck. The index ranks by the **first differing bit** (the
longest shared prefix), while EXP-023 measured the **total** differing bits
(Hamming). The total was already stored in every `Collision` and was unused by
`collide`; `collide_by_hamming` re-sorts the same candidates by Hamming and
fixes 22.3% of pair inversions (29.7% among the 62 candidates). What no re-rank
can fix is the **candidate set**: the prefix ladder only searches buckets at
lengths 8..=64, so an item whose first differing bit is above bit 8 is
invisible at every level, however few bits moved. 98 of 160 variants (61%) are
excluded. The full chain is: detect a near-duplicate, rank the candidates by a
weak prefix signal, optionally re-rank the same candidates by Hamming, and
widen the candidate set with multi-probe if the far near-duplicates matter. A
1-2-bit detection is enough to enter the chain; it is not enough to guarantee
the top-1, and it is not the reason the top-1 fails.

## Why it matters

A developer choosing between `collide`, `collide_by_hamming`, and
`collide_multi_probe` needs to know which stage is failing. If the top-1 is
wrong but the item is in the candidate set, `collide_by_hamming` can fix the
order. If the item is not in the candidate set, no re-rank can find it; only
multi-probe (or a full scan) can widen the candidate set. If the margin is 1-2
bits, the detection is real but weak, and the caller should report the margin;
that is a separate concern from the ranking signal. The three APIs are not
interchangeable: `collide` gives the prefix order and the 8-bit floor;
`collide_by_hamming` gives the same candidates in total-distance order;
`collide_multi_probe` widens the candidate set but does not apply the 8-bit
floor, so it can return sub-threshold items that the caller must filter.

## The chain in code

The query path is shared by all three APIs:

1. The caller supplies units or text. `collide` and `collide_by_hamming` take
   unit slices; `collide_text` and `collide_by_hamming_text` tokenize with the
   index's stored tokenizer (`lib.rs:583-645`). The index was built with
   `Tokenizer::WordsWindowBudget { window: 3, target_units: 200 }` in
   `ranking_margin.rs:61`, so the query and every item use the same window-3,
   budget-200 sample. The 800-token base and each 2..256-token variant have the
   same unit count, so the sampled window positions are the same within a
   comparison.
2. `collide` computes the query hash (`lib.rs:583-598`). It walks prefix
   lengths `MIN_COLLISION_BITS` (8) through `deepest = prefix_levels.min(64)`,
   looks up each `(length, prefix)` bucket, and keeps the maximum length seen
   for each id. That maximum is `shared_bits`: the first differing bit is the
   longest prefix the query shares. It also computes `hamming` from the stored
   full hash (`:599-610`). The 8-bit floor is implicit: an item must be in a
   length-8 bucket to appear. The result is sorted by `shared_bits` descending
   (`:611-612`).
3. `collide_by_hamming` calls `collide` and re-sorts the same `Vec` by
   `hamming` ascending (`lib.rs:632-636`). It does not re-query the buckets and
   does not add or remove candidates. The example's `ranking_margin.rs:181-236`
   measures exactly this: the candidate set and the candidate inversions are
   from `index.collide(&base_refs)`, and the Hamming ordering is
   `index.collide_by_hamming(&base_refs)`.
4. `collide_multi_probe` (`lib.rs:661-699`) builds a `HashSet` of candidates
   from the standard ladder plus perturbed 8-bit prefixes: for each mask with
   1..=max_flips bits set among the first `probe_bits` positions, it looks up
   `(8, base ^ mask)`. It then builds a `Collision` for every candidate,
   computes `shared_bits` with `shared_prefix` and `hamming` from the stored
   full hash, and sorts by Hamming. **It does not re-filter by
   `shared_bits >= MIN_COLLISION_BITS`.** The extra probes can return items
   whose shared prefix is below 8; the 0392 finding records that asymmetry.
   The multi-probe API is therefore a candidate-widening primitive, not a
   drop-in replacement for `collide` unless the caller applies the floor.

## The two signals

EXP-024 (`EXPERIMENTS.md:1272-1348`, documented in 0391) reports:

| signal | Spearman with edit distance |
|---|---|
| Hamming distance | **+0.916** |
| shared prefix (what `collide` ranks by) | **-0.443** |

The Hamming distance is a strong proxy for edit size. The shared prefix is a
weak one: it is dominated by the first differing bit, not by how many bits
moved. The index was ranking by the weaker signal it had. `collide_by_hamming`
uses the stronger signal, and the total was already stored in `Collision::hamming`
and in the index's `hashes` map (`lib.rs:385-399,407-425`); the re-rank is
`O(candidates)` and costs no extra asymptotic memory.

The inversion count makes the difference concrete:

- 2,322 of 10,409 comparable pairs (22.3%) are ordered backwards by the prefix
  ranking relative to the Hamming ranking.
- Among the 62 candidates the prefix filter admits, 479 of 1,613 pairs (29.7%)
  are inverted by the prefix order; the Hamming order has 0 inversions by
  construction.
- The candidate set is 62 of 160 variants. The 98 excluded are 61% of the
  corpus. The exclusion is steepest for far near-duplicates: 14/20 at distances
  2 and 4, 12/20 at 8, 10/20 at 16, 4/20 at 32 and 64, 3/20 at 128, and 1/20
  at 256. An item whose first differing bit is above bit 8 is invisible at
  every prefix level, however small its Hamming distance.

## The detection-to-ranking numbers from EXP-023

EXP-023 (documented in 0398) supplies the detection half of the chain:

- At a 2-token edit, the detection rate is 84.2% at budget 200, with 15.8% of
  trials at 0 bits, 62.2% at 1-2 bits, 21.6% at 3-5 bits, 0.4% at 6-10 bits,
  and 0.0% at 11+ bits. The 62.2% is a share of all trials; as a share of the
  84.2% detections it is 73.9%.
- The 1-2-bit detections are the common case, but the full hash differs by only
  1-2 bits. The prefix can be 0 if the differing bit is above bit 8; a 1-bit
  difference at the most significant position shares no prefix at all, while the
  same 1-bit difference at the least significant position shares 63. The margin
  distribution and the prefix distribution are different views of the same
  hash, and the ranking uses the prefix view.
- The rate is a step function of the stride. At budget 200/stride 4, the
  2-token blind-spot fraction is zero; at budget 100/stride 8, residues 3-6
  are 100% missed and the blind-spot fraction is 50%. The detection half of
  the chain is therefore stride-dependent before the ranking half starts.

The combined reading: a 1-2-bit detection is not the reason the index ranks
poorly. The ranking is poor because the prefix signal is a weak proxy for
edit size and because the candidate set is small. The Hamming re-rank fixes
the first problem within the candidate set; the recall limit is the second.

## What the APIs do and do not do

- `collide` returns the prefix-ordered candidates with the 8-bit floor
  implicit in the bucket search. It is the only one of the three that
  implicitly enforces the floor by construction. Its `shared_bits` is the
  longest shared prefix, and its `hamming` is the total differing bits. It
  sorts by `shared_bits` only.
- `collide_by_hamming` returns the same candidates in Hamming order. It is the
  standard LSH refinement: the buckets decide recall, the full hash decides
  order. It cannot recover an item the prefix filter excluded.
- `collide_multi_probe` widens the candidate set by probing the 8-bit prefix
  and up to `max_flips` perturbed versions. It does not re-filter by the 8-bit
  floor, so it can return sub-threshold items; the caller must decide whether
  to filter. It sorts by Hamming, so it combines widening with the stronger
  order. The 0392 record measures the recall/false-positive frontier:
  57/65/93 probes for the 0/1/2-flip schemes, 62/118/143 near-duplicate
  recalls, and 1/5/22 unrelated hits, with the 1-flip scheme recommended as
  the operating point. The 61% exclusion is not fully closed by multi-probe;
  it is traded for false positives.
- The top-1 is one draw, not a rate. The record's EXP-024 top-1 is a 4-token
  edit under prefix ranking and a 2-token edit under Hamming ranking; the
  closest detectable variant is a 2-token edit. The Hamming ranking is correct
  on this corpus, but the example does not estimate the probability that the
  prefix or Hamming top-1 is the closest detectable variant. The 22.3% and
  29.7% inversion rates are the better summary of the ordering error.

One further source detail: the example calls the run "exactly reproducible"
because the corpus, LCG, and tokenizer are fixed. The `CollisionIndex` uses a
`HashMap` for buckets and hashes, and `collide` builds a `HashMap` of best
`shared_bits` before sorting by `shared_bits` only; `collide_by_hamming`
sorts by `hamming` only. Ties in the sort key are not broken by a documented
rule and inherit the hash iteration order. The corpus and edits are
deterministic; the order of tied candidates is not guaranteed across processes.
The example does not print ties, so the recorded top-1 may still be stable if
the winner is unique, but the code does not guarantee it. This is a
reproducibility caveat, not an observed failure.

## What is durable, rejected, and left behind

Durable:

- The chain is real: the query hash feeds the prefix ladder, the ladder yields
  candidates with a longest shared prefix and a full-hash Hamming distance,
  and the three APIs differ in candidate widening and sort key, not in the
  underlying index storage.
- `collide_by_hamming` fixes order within the candidate set and cannot change
  the candidate set.
- `collide_multi_probe` widens the candidate set but does not re-apply the
  8-bit floor; it can return sub-threshold items.
- The 61% exclusion and the 22.3%/29.7% inversion rates are the measured
  cost of the prefix design. The Hamming signal is much better correlated
  with edit size (+0.916 versus -0.443) but is not a distance oracle.

Rejected:

- The idea that the 1-2-bit margin is the ranking bottleneck. The ranking does
  not use the margin; it uses the first differing bit. The margin is a
  detection-confidence signal, not the order key.
- The idea that `collide_by_hamming` is a full distance oracle. It re-ranks
  only the candidates; the 61% recall limit is untouched.
- The idea that multi-probe is a free recall improvement. It buys recall with
  false positives, and the 0392 record's 1-flip operating point still leaves
  a recall frontier.

Left behind:

- The example does not print ties, does not estimate top-1 accuracy over a
  corpus, and does not join the margin histogram to the ranking table. The
  record's "one draw, not a rate" is the honest limit.
- The multi-probe recall frontier is measured in 0392, but the exact
  trade-off against the 61% exclusion and the 8-bit floor is not joined here.
  A deployment that needs the far near-duplicates must decide between the
  1-flip operating point, more flips, or a full scan.
- The tie-order caveat is a code-reading inference; no run was made to show
  that the recorded top-1 actually varies across processes.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0399a | `collide` prefix ladder, implicit 8-bit floor, `shared_bits`/`hamming` construction, prefix sort; `collide_by_hamming` same-candidate re-sort; `collide_multi_probe` widened candidates without an 8-bit re-filter | `lib.rs:583-699` |
| B-0399b | `ranking_margin.rs` corpus, candidate-set measurement, prefix/Hamming inversions, Spearman, top-1 panel, and the "candidate set is unchanged" reading | `examples/ranking_margin.rs:56-286` |
| B-0399c | Recorded EXP-024 results: +0.916/-0.443 correlations, 2,322/10,409 inversions, 479/1,613 candidate inversions, 62/160 candidates, per-distance exclusion, top-1 4-token vs 2-token | `EXPERIMENTS.md:1272-1348` |
| B-0399d | Recorded EXP-023 detection distribution: 84.2% detection, 62.2% of all trials at 1-2 bits (73.9% of detections), stride step function, 50% blind spot at stride 8 | `EXPERIMENTS.md:1110-1270` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No example, test, server, migration, or client was run. The
source head is unchanged from the 0398 fetch.

## Labels

- **Implemented:** the `collide` prefix ladder and implicit 8-bit floor;
  `shared_bits`/`hamming` construction; the `collide_by_hamming` same-candidate
  re-sort; the `collide_multi_probe` widened-candidate, no-re-filter behavior;
  the `ranking_margin.rs` corpus and panels; the `HashMap`/sort-key tie
  structure.
- **Documented intent / recorded experiment result:** the 22.3%/29.7%
  inversion rates, 2,322/10,409 and 479/1,613, the 62/160 candidate set and
  per-distance exclusion, the +0.916/-0.443 correlations, the top-1 4-token vs
  2-token draw, and the EXP-023 detection/margin numbers. These are prior-run
  records in the source, not observations from this invocation.
- **Inferred:** that the 1-2-bit margin is not the ranking bottleneck; that the
  candidate set is the binding recall limit; that the 61% exclusion is the
  main cost of the prefix design; that the multi-probe 1-flip operating point
  is the practical recall frontier; that the tie-order caveat is real but not
  observed to change the recorded top-1.
- **Unknown:** whether the recorded top-1 reproduces across processes if the
  winner is tied; whether the 61% exclusion can be closed without
  unacceptable false positives at the 1-flip operating point; whether the
  ranking error is dominated by the prefix signal or by the candidate set on
  other corpora; and whether the margin/ranking join changes the recommendation
  for a deployment with a different edit-size distribution. The finding does
  not propose a source change.

## Change since the previously explained commit

The collisions head did not move since 0398. Finding 0398 documented
`distribution.rs` and EXP-023 and named the EXP-023/EXP-024 ranking join as
next. 0399 joins the two: the 1-2-bit detection margin is a detection-confidence
signal, the ranking uses the first differing bit, `collide_by_hamming` fixes
order within the 62-candidate set, and the 61% prefix-filter exclusion is the
recall limit that no re-rank can touch. It does not supersede 0151, 0318, 0391,
0392, 0393, 0394, 0395, 0396, 0397, or 0398.

## Next investigation

Named next file/symbol: `examples/recall.rs` and `EXPERIMENTS.md:1350-1453`
(EXP-025), specifically the multi-probe recall frontier against the 61%
exclusion and the 8-bit floor. The 0392 finding documents
`collide_multi_probe`, the 57/65/93 probe counts, the 62/118/143 near recalls,
the 1/5/22 unrelated hits, and the 1-flip recommendation. The next finding
should synthesize 0399's candidate-set limit with 0392's recall frontier:
which excluded variants are recoverable by 1-flip probing, how many false
positives that costs, and whether the remaining exclusion requires more flips
or a full scan. If that join is considered closed, the next gap is the
oag-listend/admission or oag-imagination surface not yet covered by a finding.