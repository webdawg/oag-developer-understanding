# 0318 — Domain-separated SimHash is a primitive, not a built index

Claim `B-0318`: at collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`,
`simhash_with_domain` is a public primitive that hashes the same weighted units
under a caller-chosen domain prefix. The repository also contains a deterministic
dual-hash experiment, but no multi-hash index implementation: the experiment's
own recorded conclusion is that doubling memory was not worth the recall gain.

## Order of behavior

1. `simhash_with_domain(domain, units)` BLAKE3-hashes `domain || unit` for each
   unit, uses the first eight digest bytes as a `u64`, and adds `+weight` or
   `-weight` to each of 64 bit positions. A zero weight is skipped.
2. The output bit is set where the accumulated weight is positive; zero and
   negative positions remain clear. `simhash_weighted` is just this function
   with an empty domain, and `simhash` is unit weights through that path.
3. The domain matters because two hashes of the same units under different
   domains tend to place changed bits at different positions, so their prefix
   ladders miss different near-duplicates.
4. `examples/dual_hash.rs` builds a reproducible corpus: an 800-token base,
   window-3 tokenization with a 200-unit budget, 20 variants at each edit
   distance from 2 to 256, and 160 unrelated documents.
5. For each variant it computes both domain hashes, asks whether each would be
   found by the 8-bit prefix ladder, and reports single-hash recall, union
   recall, agreement, false positives, and recall by edit distance.
6. `CollisionIndex` itself stores one hash and one tokenizer. The source has no
   dual-index constructor, union query, or domain field.

## What is durable, rejected, and left behind

Durable in the library: only the pure hash primitive. The example prints a
report; it writes no index and stores no project state. The repository's
`EXPERIMENTS.md` records the observed experimental numbers as Documented intent
from the source repository, not as measurements made by this documentation repo.

Rejected by the recorded conclusion: adding a second index. The documented
result is a 2.5-point union recall gain over the better hash, with a 50-point
spread between the two domains, so memory doubling was judged a bad trade. The
primitive remains public because it is the honest way to ask that question.

This is not "documentation is implementation": the dual-hash index is explicitly
unbuilt. No experiment was run here.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0318a | Implemented domain-separated hash | `crates/oag-collisions/src/lib.rs:325-361` |
| B-0318b | Implemented single-hash index model | `crates/oag-collisions/src/lib.rs:401-426`, `500-532` |
| B-0318c | Implemented deterministic dual-hash example | `crates/oag-collisions/examples/dual_hash.rs:1-19`, `43-97` |
| B-0318d | Documented experimental conclusion | `EXPERIMENTS.md:1415-1450` |
| B-0318e | Unchanged since explained commit | `git diff dfc8ca95..b19fc44d -- crates/oag-collisions/src/lib.rs` (no output) |

All source locations are at collisions `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`.
Verification: source inspection via `git show` and a scoped diff. No example,
benchmark, or experiment was run.

## Change since the previously explained commit

`simhash_with_domain` and `dual_hash.rs` are unchanged from
`dfc8ca95ce9641c29dec6bebe1586936b113c883` to
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`. Finding 0149 named this as the next
investigation; this finding closes it without claiming an unbuilt dual index.

## Next investigation

Trace `oag_collisions::aberration` at the current head beyond its separation
boundary: what its metrics measure, what is synthetic, and what it does not
claim about the production index.
