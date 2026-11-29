# 0258 — The crawler now pins side-fetch evidence too

Claim `B-0258`: at core `fb54e431332a030a566099c76fb2558084765422`,
`CrawlerService::pin_best_effort` pins the main page and three successful side
fetches (`llms.txt`, `/.well-known/ard.json`, and
`/.well-known/agent-card.json`). A pin error, including the default disabled
provider, only logs a warning and leaves `pinned_cid = None`; evidence and
assertions still proceed.

## Order of behavior

1. After `safe_fetch` succeeds for the main page, `pin_best_effort(&page.body,
   "crawled page")` runs before the `web_page` evidence is built.
2. The main CID is attached to the page evidence used by the `instance_of`
   assertion, deterministic extraction, and any LLM candidate assertions.
3. Each side fetch is attempted only if its URL joins successfully and
   `safe_fetch` succeeds. After parsing, its raw body is pinned with labels
   `llms.txt`, `ARD`, or `agent card`.
4. The resulting CID is put into that fetch's `EvidenceInput.pinned_cid` next
   to its URI, BLAKE3 `content_hash`, and retrieval time. Extracted facts and
   aliases then cite that evidence.
5. A failed `pin` returns `None`, emits one warning, and does not change the
   assertion path. A failed side fetch is skipped entirely, so it has neither
   evidence nor a pin attempt.

## What is durable, rejected, and left behind

Durable on success: content stored by the configured pinning provider and a CID
recorded in the evidence row. Provider choice matters here: the default
`disabled` provider always errors, so crawl evidence normally has a hash and
URI but no CID. Kubo or embedded providers may store the bytes.

Rejected only at the pin layer: pin errors are swallowed. They do not reject
the page, the extractors, or the assertions. This is deliberately "best
effort"—the source comment says a disabled provider must never fail a crawl.
A BLAKE3 content hash remains present even when no CID exists; the two fields
carry different evidence (finding 0030).

The source comment explicitly records that an earlier version pinned only the
main page and treated side fetches as mere metadata. That position was
overturned because those responses are the evidence for extracted
relationships. No crawl or pin operation was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0258a | Implemented best-effort pin helper | `crates/oag-crawler/src/crawler.rs:77-90` |
| B-0258b | Implemented main-page pin and evidence CID | `crates/oag-crawler/src/crawler.rs:181-200` |
| B-0258c | Implemented `llms.txt` pin and evidence CID | `crates/oag-crawler/src/crawler.rs:286-305` |
| B-0258d | Implemented ARD and agent-card pins | `crates/oag-crawler/src/crawler.rs:309-341` |
| B-0258e | Implemented disabled-provider failure semantics | `crates/oag-ipfs/src/provider.rs:42-65` |
| B-0258f | Changed since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-crawler/src/crawler.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No provider,
crawler, or HTTP client was run.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, only the main page was pinned;
the source comment said side fetches were left unpinned. At
`fb54e431332a030a566099c76fb2558084765422`, `pin_best_effort` is shared across
all four fetched bodies and each side fetches' evidence stores a `pinned_cid`.
This corrects the older scope in an additive finding rather than rewriting
earlier records.

## Next investigation

Trace `oag_graph::GraphService::assert` at the current head for crawler facts:
how evidence rows are validated and persisted, what an actor-confidence value
becomes, and which assertion errors increment `facts_skipped`.
