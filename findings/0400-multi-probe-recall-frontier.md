# 0400 — The multi-probe recall frontier: what widened the candidate set can and cannot recover

**Claim.** EXP-025's multi-probe is a **candidate-set widening**, not a distance
oracle. The 1-flip scheme nearly doubles near-duplicate recall (62 to 118 of 160)
for 8 extra bucket lookups and adds 4 unrelated hits (1 to 5 of 160), a ratio of
14 near-duplicates per unrelated document. The 2-flip scheme adds 25 more near
recalls (118 to 143) but 17 more unrelated hits (5 to 22). Measured from the
standard baseline it adds 81 near per 21 unrelated, or 3.9 to 1; its marginal
ratio over the 1-flip scheme is 25/17 ≈ 1.5.
The 1-flip scheme is the better trade for the near end: it recovers every
2/4/8-token variant and most at 16/32. The far end remains: 256 tokens is 15/20
even at 2 flips. The 8-bit floor is implicit in `collide` but **not** re-applied
by `collide_multi_probe`, so the extra probes can return sub-threshold items;
the example counts them as found and does not filter. Multi-probe reduces the
61% exclusion from EXP-024; it does not close it.

## Why it matters

The choice between `collide`, `collide_by_hamming`, and `collide_multi_probe`
is a choice about which stage to spend memory and probes on. `collide_by_hamming`
reorders the candidates; it cannot add one. `collide_multi_probe` adds candidates
but buys them with false positives and with bucket lookups whose returned item
count is not the same as the probe count. A deployment that needs the near
duplicates should use the 1-flip ladder; a deployment that needs the far
end should expect to pay in unrelated hits or to scan. The 61% exclusion from
0399 is the starting point, and EXP-025 measures how much of it multi-probe can
recover and what it costs.

## The code path

`collide_multi_probe` (`lib.rs:661-699`) does the following:

1. Computes the query hash and starts with the standard ladder of buckets at
   every prefix length from `MIN_COLLISION_BITS` (8) to `prefix_levels.min(64)`.
2. Clamps `probe_bits` to 8 and `max_flips` to `probe_bits` (`:676-677`).
3. For every mask in `1..(1 << probe_bits)` with at most `max_flips` bits set,
   looks up the 8-bit bucket `base ^ mask`, where `base` is the query's 8-bit
   prefix (`:678-686`). The extra probe count is
   `sum_{k=1..=max_flips} C(8,k)`: 8 for 1 flip, 28 for 2 flips.
4. Builds a `Collision` for every candidate in the union, with `shared_bits`
   computed by `shared_prefix` and `hamming` from the stored full hash
   (`:687-696`). It **does not filter by `shared_bits >= MIN_COLLISION_BITS`**.
   The extra probes can return items with a shared prefix below 8; the caller
   must apply the floor if it wants the strict `collide` semantics.
5. Sorts by `hamming` ascending (`:697-698`). The order is the stronger
   total-distance order, but the candidate set is the union, not the prefix
   ladder alone.

The example computes the probe count as the ladder (`HASH_BITS - MIN_COLLISION_BITS + 1`
= 57) plus the number of masks with popcount <= `max_flips` (`recall.rs:79-120`).
It counts near and unrelated hits by id and does not filter by `shared_bits`.
The real cost also includes the items the buckets return; the probe count is a
lower bound on lookups, not on work.

## The measured trade

`EXPERIMENTS.md:1350-1413`, documented in 0392, gives:

| scheme | probes | near found | unrelated found | total |
|---|---|---|---|---|
| standard (no extra probes) | 57 | 62/160 (38.8%) | 1/160 (0.6%) | 63 |
| multi-probe, 1 flip | 65 | 118/160 (73.8%) | 5/160 (3.1%) | 122 |
| multi-probe, 2 flips | 93 | 143/160 (89.4%) | 22/160 (13.8%) | 163 |

The 1-flip scheme adds 8 probes, 56 near recalls, and 4 unrelated hits: 14 near
per unrelated. The 2-flip scheme adds 28 probes, 25 near recalls, and 17
unrelated hits. Against the standard baseline, that is 81 near per 21
unrelated, or 3.9 near per unrelated; against the 1-flip scheme, the marginal
ratio is 25/17 ≈ 1.5. The unrelated rate rises from 0.6% to 3.1% to 13.8%; the
2-flip scheme increases the 1-flip false-positive rate by about 4.5x for 15.6
more near points.

The per-distance table is the part that matters for a deployment:

| distance | standard | 1 flip | 2 flips |
|---|---|---|---|
| 2 | 14/20 | 20/20 | 20/20 |
| 4 | 14/20 | 20/20 | 20/20 |
| 8 | 12/20 | 20/20 | 20/20 |
| 16 | 10/20 | 18/20 | 19/20 |
| 32 | 4/20 | 12/20 | 17/20 |
| 64 | 4/20 | 11/20 | 14/20 |
| 128 | 3/20 | 10/20 | 18/20 |
| 256 | 1/20 | 7/20 | 15/20 |

The 1-flip scheme recovers every variant at 2, 4, and 8 tokens, and most at 16
(18/20) and 32 (12/20). The 2-flip scheme improves the far end: 17/20 at 32,
14/20 at 64, 18/20 at 128, and 15/20 at 256. The near end is where a lost
near-duplicate is a felt false negative; the far end is a weaker inference. The
record's recommendation is `max_flips = 1` as the default, with the plain ladder
for callers that need the strictest false-positive bound. The far end remains
open: 256 tokens is 15/20 even at 2 flips, and no probe count short of a full
scan reliably recovers a 256-token variant.

## The 8-bit floor and the sub-threshold items

The 0392 finding records that `collide_multi_probe` does not re-filter by
`shared_bits >= 8`. The example's `found_ids` includes every returned id, so the
"unrelated found" and "near found" counts are counts of returned ids, not counts
of ids that pass an 8-bit threshold. The standard scheme's 62 near and 1
unrelated are the ids that survive the prefix ladder; the extra probes add ids
that may have a shared prefix below 8. The record's table is consistent with
that: the multi-probe schemes find more near ids and more unrelated ids, but the
example does not separate "true 8-bit-floor near" from "sub-threshold near." A
caller that wants the strict floor must filter the returned `Collision` values
by `shared_bits` (or by a re-query), and the filter changes the recall/false-
positive balance. This is a source-reading caveat, not an observed mismatch: the
example does not claim to apply the floor.

The probe count is also a lower bound. The extra buckets can contain many items;
the example counts lookups, not returned items or their hash comparisons. The
0392 finding's 57/65/93 is a bucket-lookup count, not a cost model.

## What is durable, rejected, and left behind

Durable:

- Multi-probe widens the candidate set and improves order; it does not change
  the index's storage or add a distance oracle.
- The 1-flip scheme is the best near-end trade in this corpus: 100% recall at
  2/4/8, 18/20 at 16, and 14 near per unrelated.
- The 2-flip scheme trades a 4.5x unrelated-rate increase for 25 more near
  recalls; it is not a free improvement.
- The far end is still excluded: 256 tokens is 15/20 with 2 flips, and the
  record says no probe count short of a full scan reliably recovers it.

Rejected:

- The idea that multi-probe closes the 61% exclusion. It reduces the exclusion
  but leaves the far end; 256 tokens is still 15/20.
- The idea that more flips are always worth it. The 2-flip scheme's total
  incremental ratio over the standard baseline is 3.9, far below the 1-flip 14;
  its marginal ratio over the 1-flip scheme is about 1.5. The extra probes buy
  far-end recall at a worse false-positive rate.
- The idea that the probe count is the full cost. It is a bucket-lookup count;
  the returned items and the sub-threshold candidates matter.

Left behind:

- The example does not filter by `shared_bits`, does not count returned items,
  and does not sweep a corpus with a different unrelated generator. The false-
  positive rate is a property of the 160 synthetic unrelated documents, which
  share a token-range prefix with each other.
- The record's far-end recommendation is corpus-dependent. Whether the 256-token
  gap matters depends on the deployment's edit-size distribution.
- The next gap after this synthesis is a different corpus or a finer far-end
  sweep, not another read of the same tables. If the project needs a different
  repository, the oag-listend/admission or oag-imagination surface is the next
  candidate.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0400a | `collide_multi_probe`: standard ladder, clamped `probe_bits`/`max_flips`, perturbed 8-bit masks, union of candidates, no 8-bit re-filter, Hamming sort | `lib.rs:661-699` |
| B-0400b | `recall.rs`: corpus construction, the three schemes, the probe-count formula, near/unrelated counts, the trade, and the per-distance table | `examples/recall.rs:36-190` |
| B-0400c | Recorded EXP-025 procedure, the 57/65/93 probe counts, 62/118/143 near, 1/5/22 unrelated, the trade ratios, the per-distance table, and the far-end limit | `EXPERIMENTS.md:1350-1413` |
| B-0400d | The 0399 candidate-set result (62/160, 61% excluded) and the 0392 multi-probe asymmetry (no 8-bit re-filter) | `findings/0399-...md`, `findings/0392-...md` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No example, test, server, migration, or client was run. The
source head is unchanged from the 0399 fetch.

## Labels

- **Implemented:** the multi-probe ladder and perturbed masks, the clamped
  parameters, the candidate union, the absent 8-bit re-filter, the Hamming
  sort, the example's probe-count formula, the corpus construction, and the
  per-distance counting.
- **Documented intent / recorded experiment result:** the 57/65/93 probe counts,
  62/118/143 near, 1/5/22 unrelated, the 14 and 3.9 ratios, the per-distance
  table, the 1-flip recommendation, and the far-end limit. These are prior-run
  records in the source, not observations from this invocation.
- **Inferred:** that the 1-flip scheme is the better near-end trade for this
  corpus; that the sub-threshold returns are included in the example's counts;
  that the probe count understates the real cost; and that the far-end gap is
  corpus-dependent rather than a fixed property of the index.
- **Unknown:** whether the recorded tables reproduce with the current source and
  corpus; whether filtering by `shared_bits` changes the 1-flip trade materially;
  whether a different unrelated generator changes the false-positive rate; and
  whether the far-end gap can be closed by a different index design rather than
  a full scan. The finding does not propose a source change.

## Change since the previously explained commit

The collisions head did not move since 0399. Finding 0399 documented the
detection-to-ranking chain and named the multi-probe recall frontier as next.
0400 documents the multi-probe implementation and EXP-025: the 57/65/93 probe
counts, the 62/118/143 near recalls, the 1/5/22 unrelated hits, the 14 and 3.9
ratios, the per-distance table, the 1-flip recommendation, the absent 8-bit
re-filter, and the 256-token far-end limit. It does not supersede 0151, 0318,
0391, 0392, 0393, 0394, 0395, 0396, 0397, 0398, or 0399.

## Next investigation

Named next file/symbol: a new corpus or a finer far-end sweep for the same
`collide_multi_probe` API, or, if the project needs a different repository, the
oag-listend/admission or oag-imagination surface not yet covered by a finding.
The direct next measurement is a corpus with a different unrelated generator
and a wider edit-size distribution, to test whether the 1-flip 100% at 2/4/8
and the 15/20 at 256 hold outside this synthetic corpus. The source-side
question is whether filtering `collide_multi_probe` results by `shared_bits >= 8`
changes the 1-flip trade; the example does not do that. Neither is a source
change.