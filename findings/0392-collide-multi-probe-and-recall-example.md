# 0392 — `collide_multi_probe`, `recall.rs`, and the EXP-025 trade

Claim `B-0392`: at collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`,
`CollisionIndex::collide_multi_probe` is a candidate-expansion API, not a
threshold-preserving one. It takes the normal prefix ladder and adds
perturbed length-[`MIN_COLLISION_BITS`] buckets for nonzero masks of up to
`max_flips` flips among the first `probe_bits` positions. It returns every
id in those buckets with both `shared_bits` and `hamming`, sorted by
`hamming` ascending. It does not re-filter the expanded candidates by
`shared_bits >= MIN_COLLISION_BITS`; a perturbed bucket can therefore
return an item whose shared prefix is shorter than the normal threshold.
`max_flips = 0` is exactly the standard ladder, extra flips never narrow
the candidate set, and every scheme is Hamming-ordered; the source test
pins those properties.

`crates/oag-collisions/examples/recall.rs` measures what that expansion buys
and costs on a synthetic 800-token corpus: 160 near-duplicates (20 at each
edit distance 2..256) and 160 unrelated documents, with window sampling at
width 3 and budget 200. It reports the standard ladder, 1-flip, and 2-flip
schemes' recall, false positives, probe counts, the near-per-unrelated
exchange rate, and recall per edit distance. The `EXPERIMENTS.md` record
for EXP-025 reports 57/65/93 probes, 62/118/143 near-duplicates found,
1/5/22 unrelated documents found, and recommends `max_flips = 1` as the
default. I did not run the example, so those are recorded experiment
results, not `Observed`.

## What `collide_multi_probe` does

The method (`lib.rs:647-699`) is:

1. Hash the query with `simhash(tokens)` over the caller-supplied token
   units (`:667`). The example calls the text wrapper, which passes the
   index tokenizer's windowed units, so the same tokenizer is used for
   insertion and query.
2. Collect the normal ladder: for every prefix length from
   `MIN_COLLISION_BITS` (8) through `prefix_levels.min(64)`, look up
   `(length, hash >> (64 - length))` and add the bucket ids to a `HashSet`
   (`:668-675`).
3. Clamp `probe_bits` to 8 and `max_flips` to `probe_bits`
   (`:676-677`).
4. Take the query's top 8 bits, `base = hash >> (64 - 8)`
   (`:678`).
5. For every nonzero mask in `1..(1 << probe_bits)` with
   `mask.count_ones() <= max_flips`, look up the length-8 bucket
   `(8, base ^ mask)` and add its ids (`:679-686`). The exact length-8
   bucket is already in the normal ladder, so the loop deliberately starts
   at 1; the `HashSet` removes overlap between the normal ladder and the
   perturbed buckets. The schemes are separate calls.
6. Build a `Collision` for every remaining id, with `shared_bits` computed
   from the full hash and `hamming` as the popcount of the xor
   (`:687-696`), and sort by `hamming` ascending (`:697-698`).

The important boundary is step 5. The normal ladder only returns buckets
whose length is at least 8, so every item it returns shares at least 8
leading bits. A perturbed length-8 bucket `(8, base ^ mask)` contains items
whose top 8 bits equal the query's top 8 bits xor `mask`. If `mask` has one
bit set at the top of the 8-bit prefix, an item in that bucket can have
`shared_bits` as low as 0; the bucket only guarantees that the top 8 bits
differ in at most `max_flips` positions, not that at least 8 bits match.
The method does not re-check `shared_bits` after the expansion, so
`collide_multi_probe` can return ids that `collide` would have omitted. It
returns `shared_bits` and `hamming` so a caller can filter if desired, but
the API itself does not do so.

This is consistent with the method's purpose: multi-probe is a recall
widener, and a bucket hit is a candidate, not a certified collision. The
doc says extra probes are buckets that can contain unrelated items
(`lib.rs:647-660`), but it does not state the resulting minimum shared
prefix. The source test (`lib.rs:1085-1129`) pins zero-flips equals the
ladder, extra flips never narrow the set, and Hamming ordering; it does not
pin a minimum `shared_bits` for the expanded results. The unrelated-input
test (`lib.rs:1131-1143`) uses `collide_text`, not multi-probe.

The `probe_bits` and `max_flips` parameters are required; there is no Rust
default argument. The example passes `MIN_COLLISION_BITS` (8) for
`probe_bits` and 0/1/2 for `max_flips`; the doc's phrase "the default
`probe_bits = 8`" is the documented choice, not a function default. The
probe-count formula in the doc (`sum C(probe_bits, k)` for `k = 1..=max_flips`)
matches the example's count of nonzero masks with popcount at most
`max_flips`: 8 extra for 1 flip and 36 extra for 2 flips, on top of the
57-entry ladder (`recall.rs:79-86,109-120`).

## What `recall.rs` measures

The example builds a deterministic corpus (`recall.rs:36-77`):

- An 800-token flat document of `w0..w799`.
- 20 variants at each of the edit distances 2, 4, 8, 16, 32, 64, 128, and
  256, giving 160 near-duplicates. Each variant replaces a run of `distance`
  consecutive tokens with values from an LCG seeded `0x5EED`; positions are
  pseudo-random, not systematic.
- 160 unrelated documents, each with its own token range (`u{i}k{k}`), so
  they do not share a prefix by construction.
- A `CollisionIndex::with_tokenizer(10_000, HASH_BITS, window-3/budget-200)`
  holding all 320 documents.

It then defines the three schemes as `(label, probe_bits, max_flips)`:
standard `(8, 0)`, 1-flip `(8, 1)`, and 2-flip `(8, 2)`
(`recall.rs:79-86`). For each scheme it calls
`collide_multi_probe_text(&flat.join(" "), probe_bits, max_flips)`, collects
the returned ids into a `HashSet`, and counts how many near ids and
unrelated ids appear (`:100-121`). It prints the scheme, probe count,
`near found/total`, `unrelated found/total`, and total unique found. The
probe count is the 57-entry ladder plus the number of nonzero masks with
popcount at most `max_flips` (`:109-120`).

It then computes the baseline separately and prints the trade as extra
near-duplicates per extra unrelated document, using
`extra_unrelated.max(1)` to avoid division by zero (`:123-159`). Finally it
prints a per-distance table: for each of the eight distances, it re-queries
with 0/1/2 flips and counts the near ids for that distance found
(`recall.rs:161-189`). The printed reading says the extra probes buy recall
at a cost in false positives, and that the recall that matters is at the
small edit distances (`:185-189`).

The example does not filter results by `shared_bits` or `MIN_COLLISION_BITS`,
does not print `hamming` or `shared_bits`, and does not write a result file.
It counts every id returned by `collide_multi_probe_text`, so the
false-positive column is the raw candidate count, including any
sub-threshold items that the perturbed buckets can produce. The `EXPERIMENTS.md`
record does not separate sub-threshold candidates from ordinary false
positives; it reports the method's raw found sets. That is an interpretation
caveat for the recorded table, not a correction of the example's stated
trade.

The example also does not measure the cost of the items returned, only the
number of bucket lookups; the doc says the real cost includes the items
those buckets return (`EXPERIMENTS.md:1401-1405`).

## What the recorded EXP-025 result says

`EXPERIMENTS.md:1350-1413` records the trade:

| scheme | probes | near found | unrelated found | total |
|---|---|---|---|---|
| standard | 57 | 62/160 (38.8%) | 1/160 (0.6%) | 63 |
| 1 flip | 65 | 118/160 (73.8%) | 5/160 (3.1%) | 122 |
| 2 flips | 93 | 143/160 (89.4%) | 22/160 (13.8%) | 163 |

The record says the 1-flip scheme nearly doubles recall for 8 extra probes,
with 14 near-duplicates recovered per unrelated document admitted; the
2-flip scheme has a 3.9 near-per-unrelated ratio and a 13.8% unrelated
rate. Its per-distance table recovers every variant at 2, 4, and 8 tokens
with 1 flip, most at 16 and 32, and still only 15/20 at 256 with 2 flips.
The record's conclusion is to use `max_flips = 1` as the default and keep
the plain ladder for callers needing the strictest false-positive bound;
what remains open is the far end, where no probe count short of a full scan
reliably recovers a 256-token variant.

Those numbers are source records of a prior run, not observations from this
invocation. The code and the record are consistent in shape: the probe
counts 57/65/93 are the ladder plus 0/8/36 perturbed buckets; the example's
scheme definitions and count formula produce those totals; the per-distance
table is what the per-distance loop would print. But the actual stdout was
not executed here, and the record does not include the raw stdout.

## What is durable, rejected, and left behind

Durable: the method's candidate set is the union of the normal ladder and
the perturbed length-8 buckets; the result is Hamming-sorted and carries
both signals; the probe count is a count of bucket lookups, not returned
items; and the API does not impose the normal 8-bit threshold on the
expanded set. The example is deterministic (fixed corpus, LCG, tokenizer)
and reproducible in principle, but it prints to stdout and writes nothing.

Rejected by construction: multi-probe does not make the index a distance
oracle; the 256-token recall remains limited (15/20 with 2 flips in the
record). The extra probes cannot recover an item that is absent from every
queried bucket. The sub-threshold candidates are a recall/false-positive
property of the bucket expansion, not a bug in the sort or the set
union.

Left behind: the example's numeric comments and the `EXPERIMENTS.md` table
assert prior outputs. The API does not document or enforce a minimum
`shared_bits` on multi-probe results; callers must decide whether to filter.
The next measurement is an execution, which this writer did not perform.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0392a | `recall.rs` corpus, schemes, probe counts, recall/false-positive/total table, trade, per-distance table, no output files | `examples/recall.rs:1-190` |
| B-0392b | `collide_multi_probe`: normal ladder, clamping, perturbed length-8 buckets, `shared_bits`/`hamming` construction, Hamming sort, no shared-bits re-filter | `lib.rs:647-699` |
| B-0392c | Text wrapper tokenizes with the index tokenizer and delegates | `lib.rs:702-713` |
| B-0392d | Test: zero flips equals ladder, extra flips never narrow, Hamming ordering; no minimum shared-bits pin | `lib.rs:1085-1129` |
| B-0392e | Recorded EXP-025 result table, per-distance table, recommendation, and honest limits | `EXPERIMENTS.md:1350-1413` |
| B-0392f | The example counts raw returned ids; it does not filter or print shared bits | `recall.rs:100-189` |

Verification: source inspection via `git show origin/master:<path>` and
scoped `git grep`. No example, test, server, or client was run. The source
head is unchanged from the 0391 fetch.

## Labels

- **Implemented:** the method's ladder plus perturbed buckets, the
  clamping, the `HashSet` union, the `shared_bits`/`hamming` construction,
  the Hamming sort, the absence of a shared-bits re-filter, the text
  wrapper, the probe-count arithmetic, and the example's corpus/table
  construction.
- **Documented intent / recorded experiment result:** the `EXPERIMENTS.md`
  EXP-025 table, the 57/65/93 probe counts, the 62/118/143 and 1/5/22
  found counts, the per-distance table, the 1-flip recommendation, and the
  honest limits. These are prior-run records in the source, not
  observations from this invocation.
- **Inferred:** that perturbed buckets can return items with
  `shared_bits` below 8 (from the top-8 xor math and the absence of a
  filter); that the example's false-positive column therefore includes
  any such sub-threshold candidates; that the real cost includes the
  items returned, as the record states.
- **Unknown:** whether the API intended to preserve the normal
  `MIN_COLLISION_BITS` threshold on expanded results or intentionally
  returns a raw candidate superset; whether callers should filter; whether
  the recorded EXP-025 table still holds at the current source without
  rerunning; and whether the 1-flip default is appropriate beyond this
  corpus. The finding does not propose a change.

## Change since the previously explained commit

The collisions head did not move since 0391. Finding 0391 documented the
ranking/ordering examples and noted that `recall.rs` is the separate
multi-probe experiment. 0392 documents the method, the example, the
recorded EXP-025 trade, and the threshold-relaxation boundary. It does not
supersede 0350 or 0391.

## Next investigation

The next gap is `crates/oag-collisions/examples/dual_hash.rs` and
`simhash_with_domain` (`lib.rs:329-361`): the second independent hash,
the union recall/false-positive measurement, and the EXP-026 record. The
multi-probe finding is 0392; the evidence-FTS intended use remains the
separate Unknown from 0383.