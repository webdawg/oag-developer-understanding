# 0394 — `recall_variance.rs` and the EXP-027 base-document recall spread

Claim `B-0394`: at collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`,
`crates/oag-collisions/examples/recall_variance.rs` is an example-only
experiment that measures how much the prefix ladder's recall varies across
base documents for a fixed 32-token edit model. It builds 24 base
documents of 800 tokens each, generates 24 variants per base, and compares
the standard ladder, a 1-flip multi-probe, and a 2-flip multi-probe using
direct hash predicates rather than a built index. It also records the
highest near-zero bit position of each base. The `EXPERIMENTS.md` EXP-027
record reports standard ladder min/median/max 20.8/50.0/95.8% with a 4.2
variant standard deviation, 1-flip 66.7/91.7/100% with 2.5, and 2-flip
91.7/100/100% with 0.7; the 2-flip scheme makes every base recall at least
19 of 24 variants. The record's mechanism is that a near-duplicate's flipped bits
are the base document's near-zero vote-sum positions, which are effectively
random per base, while the standard ladder only looks at the first differing
bit and multi-probe perturbs the high-order bits to cross a shallow
near-zero bit. I did not run the example, so the table is a recorded
experiment result, not `Observed`.

## What `recall_variance.rs` measures

The example (`recall_variance.rs:1-141`) uses 24 bases, 800 tokens each,
window sampling at width 3 with a budget of 200, and 24 variants per base
at a 32-token edit (`:45-52`). The base tokens are alphanumeric
(`b{b}w{i}`), so the tokenizer does not split them (`:58-61`).

For each base (`:58-98`):

1. Tokenize the base and compute `base_hash` with
   `simhash_with_domain(b"", &base_refs)` (`:61-64`). The empty domain is
   the ordinary weighted SimHash.
2. Recompute the same per-bit vote sums independently for the near-zero
   analysis (`:67-74`): for each unit, BLAKE3-hash the unit alone, take
   the first 8 bytes little-endian, and add or subtract the unit's weight
   per bit. This is the same vote that `simhash_with_domain(b"", ...)`
   computes, because an empty BLAKE3 update is a no-op.
3. Mark the bits whose absolute vote sum is at most 1 as `near_zero`, and
   record the highest such bit position (`:75-77`). Those are the positions
   a small edit can cross without moving the majority bit.
4. Generate 24 variants by replacing a 32-token run at an LCG-chosen
   position (`:82-90`). The LCG is seeded `0x5EED` and is deterministic
   (`:21-34`).
5. Hash each variant and count whether the standard ladder finds it and
   whether the 1-flip and 2-flip multi-probe predicates find it
   (`:91-93`):
   - standard: `diff == 0 || diff.leading_zeros() >= 8`;
   - multi-probe: the same, or the top 8 bits of `diff` have at most
     `max_flips` bits set (`recall_variance.rs:28-43`).

The multi-probe predicate is the direct condition the index's perturbed
length-8 buckets encode: the exact top-8 bucket covers the standard
ladder's membership, and the extra buckets flip up to `max_flips` of
those top 8 bits. The example does not build a `CollisionIndex`, does
not count bucket lookups, and does not include unrelated documents, so it
measures recall only, not the false-positive cost or the bucket-lookup
cost.

It then prints the per-base arrays for the standard and 1-flip schemes
(`recall_variance.rs:128-130`) and summarizes all three with
`summarise` (`:100-133`). That helper sorts each vector, computes the mean,
min, max, upper-middle median (the value at `len/2` for even counts), and
the population standard deviation, and prints min/median/max as percentages
of the 24 variants plus the mean and standard deviation in variants
(`:111-118`). The record's table uses the min/median/max/std-dev columns;
the example also prints the mean.

The example is deterministic: the bases, variants, LCG, tokenizer, and
hash inputs are fixed. It prints to stdout and writes no files. It has no
production caller.

## The recorded EXP-027 result

`EXPERIMENTS.md:1454-1497` records:

| scheme | min | median | max | std dev |
|---|---|---|---|---|
| standard ladder | 20.8% | 50.0% | 95.8% | 4.2 variants |
| 1-flip multi-probe | 66.7% | 91.7% | 100.0% | 2.5 variants |
| 2-flip multi-probe | 91.7% | 100.0% | 100.0% | 0.7 variants |

The record says the standard ladder ranges from one base in five to nearly
all; the 2-flip scheme makes it nearly deterministic, with every base
recalling at least 19 of 24 variants, and the standard deviation falling
from 4.2 to 0.7. The mechanism is stated as: the prefix ladder finds an
item iff its first differing bit is at or below bit 8; a near-duplicate's
flipped bits are the base's near-zero bit positions; those positions are
essentially random per base; multi-probe perturbs the high-order bits,
which is what crosses a shallow near-zero bit. The record concludes the
recall is not a stable quantity and a deployment should measure it per
corpus; the multi-probe both raises and stabilizes it. It cites EXP-025
for the cost: 1 flip is 8 extra probes and 3.1% unrelated hits, 2 flips
are 36 extra probes and 13.8%.

The record's honest limits are important: one edit model (a 32-token run),
one document size, one window width, one budget; the 24 bases are synthetic
and share a token shape, so the spread is a property of this corpus; and
the multi-probe rows are computed from the condition the index uses, not
from a built index. EXP-025 measured the built index and its per-distance
table agrees. The example's `summarise` also prints a mean, which the
record table omits.

Those numbers are source records of a prior run, not observations from this
invocation. The example's stdout was not executed, and the record does not
include raw stdout. The code and the record are consistent in shape: the
same 24/24/32-token construction, the same empty-domain SimHash, the same
standard and multi-probe predicates, and the same per-base arrays. The
actual numbers would come from running the example.

## What is durable, rejected, and left behind

Durable: the 24-base/24-variant/32-token construction, the near-zero
computation, the standard and multi-probe predicates, the per-base
recalls, and the summaries. The example does not persist measurements or
build an index.

Rejected by the recorded conclusion: a single recall number for the layer
is not stable across base documents on this corpus. The standard ladder's
20.8%–95.8% range is wide; the 2-flip scheme's 91.7%–100% range is much
tighter. That is a statement about this corpus and edit model, not a proof
that every deployment will see the same spread.

Left behind: the example does not measure false positives, bucket-lookup
cost, or a real index's candidate set. The record's "multi-probe both
raises and stabilizes" is a recorded result, not a theorem. The next
measurement is an execution, which this writer did not perform. The
`highest` near-zero bit is printed per base, but the example does not
statistically test whether it predicts the per-base recall; that would be
a separate analysis.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0394a | 24 bases, 24 variants at 32 tokens, empty-domain SimHash, near-zero sums/highest, standard/1/2 predicates, summaries, arrays | `examples/recall_variance.rs:1-141` |
| B-0394b | Recorded EXP-027 table, mechanism, cost cross-reference, honest limits | `EXPERIMENTS.md:1454-1497` |
| B-0394c | `simhash_with_domain` empty domain and per-unit hash used by the example | `lib.rs:329-361` |

Verification: source inspection via `git show origin/master:<path>` and
scoped `git grep`. No example, test, server, or client was run. The source
head is unchanged from the 0393 fetch.

## Labels

- **Implemented:** the 24/24/32 construction, the empty-domain hash, the
  near-zero sums and highest position, the standard and multi-probe
  predicates, the per-base recalls, the summary helper, and the absence
  of an index/false-positive measurement.
- **Documented intent / recorded experiment result:** the EXP-027 table,
  the 20.8/50.0/95.8, 66.7/91.7/100, and 91.7/100/100 figures, the
  19/24 minimum, the 4.2-to-0.7 standard-deviation reduction, the
  mechanism statement, the cost cross-reference, and the honest limits.
  These are prior-run records in the source, not observations from this
  invocation.
- **Inferred:** that the near-zero positions are the relevant shallow
  bits and that their per-base randomness produces the spread; that the
  multi-probe predicates correspond to the index's perturbed length-8
  buckets for a full 64-level index; that the 2-flip minimum of 19/24 is
  the lower end of the recorded distribution. The example's `highest`
  array is printed, but no statistical test connects it to the recall.
- **Unknown:** whether the spread holds at other edit distances, document
  sizes, window widths, budgets, or base-token shapes; whether the 24
  bases are representative; whether the condition-based multi-probe
  matches a built index on this exact 24-base/32-token setup; and whether
  the recorded table still holds without rerunning. The finding does not
  propose a change.

## Change since the previously explained commit

The collisions head did not move since 0393. Finding 0393 documented the
domain hash and `dual_hash.rs` and named `recall_variance.rs` as the next
gap. 0394 documents the base-document recall experiment and the recorded
EXP-027 table. It does not supersede 0151, 0318, 0392, or 0393.

## Next investigation

The next gap is `crates/oag-collisions/examples/sensitivity.rs` and the
EXP-007 record: the unit-count/sensitivity surface, the noise floor, and
the claim that document size, not the tokenizer choice, is the binding
constraint. The base-document finding is 0394; the evidence-FTS intended
use remains the separate Unknown from 0383.