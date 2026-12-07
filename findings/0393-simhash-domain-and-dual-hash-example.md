# 0393 — `simhash_with_domain`, `dual_hash.rs`, and the EXP-026 union

Claim `B-0393`: at collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`,
`simhash_with_domain` is a domain-separated SimHash primitive: it hashes
`domain || token` with BLAKE3, takes the first 8 bytes little-endian as a
64-bit value, and accumulates weighted per-bit votes into a majority hash.
`crates/oag-collisions/examples/dual_hash.rs` uses two caller-chosen
domains to compute two hashes of the same corpus and asks whether the
union of their prefix-ladder predicates recovers more near-duplicates than
either hash alone. It is an example-only measurement of recall and a
ladder predicate, not a merged index, not a memory benchmark, and not a
new index structure. The `EXPERIMENTS.md` EXP-026 record reports hash A
117/160 (73.1%), hash B 36/160 (22.5%), union 121/160 (75.6%), and
0/160 unrelated for all three; it concludes the union's 2.5-point gain
over the better hash is not worth doubling the index memory, and that the
50-point spread between the two hashes points to the base document's
near-zero bit distribution as the controlling factor. I did not run the
example, so those are recorded experiment results, not `Observed`.

## What `simhash_with_domain` does

The function (`lib.rs:329-361`) is:

1. Start with a 64-slot `i32` vote array, all zero.
2. For every `(token, weight)` in the caller's units, skip weight 0.
3. Build a BLAKE3 hasher, update it with `domain`, then with
   `token.as_bytes()`, finalize, and take the first 8 digest bytes as a
   little-endian `u64`.
4. For each of the 64 bit positions, add `weight` if the digest bit is 1
   and subtract `weight` if it is 0. Negative weights therefore vote the
   other way; zero weights are skipped.
5. Set each output bit to 1 if its accumulated vote is positive, else 0.

The domain is prepended to every token's BLAKE3 input, so two domains
produce two different hashes of the same units. `simhash_weighted` is
exactly this with the empty domain (`lib.rs:325-327`). The primitive is
order-insensitive for a fixed multiset: the vote is summed over units, and
the same token twice contributes twice. It is not a cryptographic
independence proof; the domains are caller-chosen labels, and the
independence claim is the experiment's hypothesis, not a theorem in the
function.

The function is public and is a primitive, not an index. Findings 0151 and
0318 document it as a domain-separated SimHash primitive; this finding
documents the EXP-026 experiment that uses it.

## What `dual_hash.rs` measures

The example (`dual_hash.rs:1-181`) builds the same corpus construction as
EXP-025: an 800-token flat document, 20 variants at each edit distance
2, 4, 8, 16, 32, 64, 128, and 256 (160 near-duplicates), 160 unrelated
documents with unique token ranges, and a fixed LCG seeded `0x5EED`
(`:43-92`). It uses the window tokenizer at width 3 and budget 200
(`:48-49`), and two domain labels: `oag-collisions/index-a` and
`oag-collisions/index-b` (`:52-53`).

It computes `base_a` and `base_b` from the same base units (`:56-60`).
For every near variant it computes `a` and `b` from the same variant
units and records whether each ladder would find the variant
(`dual_hash.rs:62-81`). For every unrelated document it does the same
(`dual_hash.rs:83-92`). The ladder predicate is:

```text
found_by_ladder(query, item) = item == query || (query ^ item).leading_zeros() >= 8
```

(`dual_hash.rs:33-41`), which is exactly "the first differing bit is at or
below bit 8" — the same threshold as `MIN_COLLISION_BITS` for a full
64-level index. The example does not build a `CollisionIndex`, does not
count bucket lookups, and does not measure memory; it measures the
predicate's recall and false-positive counts on the corpus.

It counts A-found, B-found, the union (`A || B`), and both (`A && B`)
(`dual_hash.rs:94-97,124-127`). The local variables are named
`a_only`/`b_only`, but they actually count each hash's found set, not
exclusive-only sets; the panel labels "hash A alone" and "hash B alone"
mean each hash alone, not "A and not B". The panel also prints the
"both" agreement count, which the record does not tabulate. It prints
panel 1 with hash A alone, hash B alone, the union, and the agreement
rate. Panel 2 prints A/B/union counts over the 160 unrelated documents (not
the both count), and panel 3 prints A/B/union recall per edit distance
(`dual_hash.rs:132-179`). The printed
reading says the union's gain over the better single hash is the recall a
second index would add, and the union's unrelated rate is the cost; the
example does not compute a memory total or a merged index (`dual_hash.rs:175-179`).

The example is deterministic: the corpus, domains, LCG, and tokenizer are
fixed. It prints to stdout and writes no files. It has no production
caller.

## The recorded EXP-026 result

`EXPERIMENTS.md:1415-1450` records:

| scheme | near-duplicates found | unrelated found |
|---|---|---|
| hash A alone | 117/160 (73.1%) | 0/160 (0.0%) |
| hash B alone | 36/160 (22.5%) | 0/160 (0.0%) |
| union of A and B | 121/160 (75.6%) | 0/160 (0.0%) |

The record says the union gains 2.5 points over the better hash; the two
hashes' recalls differ by 50 points on the same corpus; and the union is
close to the independence prediction
`1 - (1 - 0.731)(1 - 0.225) = 0.791`, so the misses are roughly
independent, but the gain is bounded by the better hash and one hash
happened to be poor. The conclusion is that doubling the index memory for
2.5 points is not worth it, and that the recall is a property of the base
document's near-zero bit distribution, which EXP-027 measures directly.
`simhash_with_domain` stays public because it is the honest way to ask the
question.

The panel's `both` count is not in the record; the union count 121 implies
32 items found by both if the counts are over the same 160 items, but the
example's exact agreement row is an output, not a record. This writer did
not run it. The record's 0/160 unrelated rate is a property of the
synthetic unrelated documents with unique token ranges, not a general
false-negative/false-positive bound.

Those numbers are source records of a prior run, not observations from this
invocation. The example's stdout was not executed, and the record does not
include raw stdout. The code and the record are consistent in shape: the
same corpus construction, the same two domains, the same `found_by_ladder`
predicate, and the same union/agreement counts. The actual numbers would
come from running the example.

## What is durable, rejected, and left behind

Durable: the domain-separated hash function, the two-domain corpus
construction, the ladder predicate, and the example's panels. The example
does not persist measurements or build an index. The primitive remains
available for other experiments.

Rejected by the experiment's recorded conclusion: a second independent hash
is not worth doubling the index memory for the 2.5-point union gain on this
corpus, especially when one hash's recall is 22.5% and the other is 73.1%.
That conclusion is an argument from the recorded recall numbers and the
obvious memory cost of a second hash/index; the example does not measure
memory, so the "not worth it" is a design judgment, not a benchmark.

Left behind: the record's conclusion that the recall is a base-document
property is an inference from the 73.1%/22.5% spread and is the premise
for EXP-027, not something `dual_hash.rs` proves. The example does not
measure the far end at each edit distance against a full scan, does not
measure bucket-lookup cost, and does not measure a real dual-hash index's
memory or query path. The next measurement is an execution, which this
writer did not perform.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0393a | Domain-separated BLAKE3 hash, weighted vote, majority output | `lib.rs:329-361` |
| B-0393b | `dual_hash` corpus, domains, per-variant A/B hashes, `found_by_ladder`, panels 1-3, no index/memory | `examples/dual_hash.rs:1-181` |
| B-0393c | Recorded EXP-026 table, independence prediction, conclusion, honest limits | `EXPERIMENTS.md:1415-1450` |
| B-0393d | Primitive status and prior domain experiments | 0151/0318; `lib.rs:329-361` |

Verification: source inspection via `git show origin/master:<path>` and
scoped `git grep`. No example, test, server, or client was run. The source
head is unchanged from the 0392 fetch.

## Labels

- **Implemented:** the domain hashing, the weighted vote, the majority
  output, the corpus construction, the two-domain hashes, the ladder
  predicate, the A/B/union/both counts, the three panels, and the absence
  of an index/memory measurement.
- **Documented intent / recorded experiment result:** the EXP-026 table,
  the 73.1%/22.5%/75.6% figures, the 2.5-point gain, the 50-point spread,
  the independence prediction 0.791, the "not worth its memory" conclusion,
  and the base-document-property premise. These are prior-run records in
  the source, not observations from this invocation.
- **Inferred:** that the two domains produce sufficiently different hashes
  to make the misses roughly independent for this corpus; that the union's
  121/160 is close to the independence prediction; that the 50-point spread
  points to base-document near-zero bit positions; that the example's 0/160
  unrelated rate is a corpus property. The 32-both arithmetic is derived
  from the recorded counts, not printed in the record.
- **Unknown:** whether another domain pair would give a different pair of
  recalls; whether a real dual-hash index would have the same recall and
  cost; whether the 2.5-point gain is worth memory in a deployment; whether
  the base-document-property conclusion holds outside the 800-token,
  window-3, budget-200, 32/256-token edit model; and whether the recorded
  table still holds without rerunning. The finding does not propose a
  change.

## Change since the previously explained commit

The collisions head did not move since 0392. Finding 0392 documented the
multi-probe API and `recall.rs`, and named `dual_hash.rs` as the next gap.
0393 documents `simhash_with_domain`, the `dual_hash.rs` experiment, and
the recorded EXP-026 union result. It does not supersede 0151, 0318, or
0392.

## Next investigation

The next gap is `crates/oag-collisions/examples/recall_variance.rs` and
the EXP-027 record: the 24-base-document recall distribution, the
standard/1-flip/2-flip comparison, and the base-document near-zero bit
mechanism. The dual-hash finding is 0393; the evidence-FTS intended use
remains the separate Unknown from 0383.