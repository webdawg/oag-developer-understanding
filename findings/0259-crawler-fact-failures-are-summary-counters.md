# 0259 — Crawler fact failures become counters, not crawl failures

Claim `B-0259`: at core `fb54e431332a030a566099c76fb2558084765422`,
`CrawlerService::assert_extracted` treats each extracted fact independently. A
graph assertion error increments `facts_skipped` and the crawl continues; only
the baseline page assertion uses `?` and can abort the crawl. Alias failures are
silent. Successful evidence CIDs also update the local pin-discovery index
best-effort.

## Order of behavior

1. Public `crawl` increments `crawls_total`, calls `crawl_inner`, and increments
   `crawls_failed` only if that inner call returns `Err`.
2. `crawl_inner` obtains crawler auth, checks robots, fetches the page, pins it
   best-effort, then asserts a baseline `instance_of` for the page with `?`.
   Any error there aborts before extraction or side fetches.
3. For each extracted fact, `assert_extracted` calls `GraphService::assert`
   with the shared evidence, confidence, and
   `ExtractionMethod::StructuredExtraction`. `Ok` increments `facts_asserted`;
   any `Err` increments `facts_skipped` without recording the reason.
4. `GraphService::assert` checks `GraphAssert`, validates field and evidence
   bounds, canonicalizes identifiers, commits an `AssertRelation` event, then
   commits one `AddEvidence` event per evidence item.
5. For each alias, the crawler resolves its node identifier. A missing node or
   failed `declare_alias` is skipped silently; only a successful declaration
   increments `aliases_declared`.
6. LLM candidates have their own loop: successful assertions increment
   `llm_candidates_asserted`, failed ones increment `facts_skipped`. A failure
   to construct the model actor, however, uses `?` and aborts the crawl.
7. When evidence carries `pinned_cid`, `add_evidence_internal` calls
   `record_pin(cid, "evidence")` before committing `AddEvidence`. A failure
   there is only a warning.

## What is durable, rejected, and left behind

Durable on success: signed assertion and evidence events in the local graph,
optional alias events, and derived pin-index rows recorded from evidence CIDs.
The `CrawlSummary` counters and Prometheus-style crawl counters are
process-local, not graph state.

Rejected inside fact loops: validation, permission, and storage errors are
converted to counter increments; they do not mark the crawl failed. Rejected
by the baseline `?`: any auth/robots/fetch/baseline-assert error, which does
increment `crawls_failed`.

`GraphService::assert` commits the relation and evidence in separate calls. If
an evidence commit fails after the relation commit succeeded, the crawler's
`facts_skipped` count does not imply the relation was absent. No transaction
spanning both commits is shown, so that partial durable state is `Inferred`, not
executed. Alias failures have no corresponding skipped counter. No crawl was
run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0259a | Implemented crawl counters and baseline abort | `crates/oag-crawler/src/crawler.rs:150-177`, `202-223` |
| B-0259b | Implemented fact/alias counters | `crates/oag-crawler/src/crawler.rs:346-405` |
| B-0259c | Implemented LLM candidate counters | `crates/oag-crawler/src/crawler.rs:242-282` |
| B-0259d | Implemented assertion validation and separate event commits | `crates/oag-graph/src/assert.rs:105-171` |
| B-0259e | Implemented best-effort pin index write | `crates/oag-graph/src/assert.rs:187-220` |
| B-0259f | Changed since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/assert.rs`, `crates/oag-crawler/src/crawler.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and scoped diffs. No graph write
or crawler execution occurred.

## Change since the previously explained commit

`assert_extracted` and the public crawl counters are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. `add_evidence_internal` gained the
best-effort `record_pin` call, and the crawler now supplies `pinned_cid` on
four fetched bodies (finding 0258). Verification-result counter changes in the
same diff are a different mechanism.

## Next investigation

Trace `oag_graph::GraphService::record_pin` and `GET /api/v1/pins` at the
current head: what a recorded CID proves, which fields are stored, and how a
recorded pin can disagree with the actual evidence row or provider.
