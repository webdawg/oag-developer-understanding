# 0257 — The crawler writes through stable local named actors

Claim `B-0257`: at core `fb54e431332a030a566099c76fb2558084765422`,
`CrawlerService` does not authenticate to its own graph with an API key or a
remote permission check. It finds or declares a local actor named `crawler` of
type `crawler`, then constructs `AuthContext { GraphAssert }` in process. When
an LLM candidate is asserted, it similarly uses `llm-extractor:<model_name>` of
type `model`.

## Order of behavior

1. `crawl_inner` calls `crawler_auth` before the robots check and page fetch.
2. `crawler_auth` queries `find_actor_by_name("crawler", ActorType::Crawler)`.
   The graph service reads the local actor table by exact name and type. On a
   miss, `declare_actor` commits an `ActorDeclare` event with the same name and
   type, no identity URI, and no key proof.
3. The returned actor ID is placed directly into an `AuthContext` with only
   `Permission::GraphAssert`. The context never crosses a network boundary.
4. Assertions from the page, `llms.txt`, ARD, and agent card use that context.
   If deterministic extraction produced LLM candidates,
   `llm_extractor_auth` performs the same find-or-declare for a `Model` actor
   named `llm-extractor:<model_name>`.
5. `declare_actor` validates optional field lengths, skips proof verification
   because no proof was supplied, and commits an actor event. Its ID is
   deterministic from the declaration, so later processes can find the same
   actor by name/type instead of minting a new one.

## What is durable, rejected, and left behind

Durable: the actor declaration is a graph event and projected actor row in the
local database. All crawl assertions cite one of these local actor IDs. No API
key row is created, and no bearer authorization is consulted for this path.

Rejected: a graph/storage error in `find_actor_by_name` or `declare_actor`
aborts the crawl before any page fetch. A malformed stored name or a validator
failure in `declare_actor` likewise prevents later assertions. Once the actor
exists, there is no per-crawl permission negotiation.

A crawler actor without a verified key has the default assurance associated
with an undeclared identity URI and no key proof. The source comments describe
this as the same local trust used by other local commands. The LLM model actor
is created lazily; a disabled extractor with no candidates does not trigger its
`model_name()` call or actor declaration. No crawl or actor declaration was
executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0257a | Implemented crawler actor find-or-declare | `crates/oag-crawler/src/crawler.rs:100-124` |
| B-0257b | Implemented model actor find-or-declare | `crates/oag-crawler/src/crawler.rs:126-148` |
| B-0257c | Implemented auth call before fetch | `crates/oag-crawler/src/crawler.rs:165-177` |
| B-0257d | Implemented exact name/type lookup | `crates/oag-graph/src/service.rs:219-229` |
| B-0257e | Implemented actor declaration event and no proof branch | `crates/oag-graph/src/service.rs:231-284` |
| B-0257f | Unchanged auth since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-crawler/src/crawler.rs` (no auth hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No crawl,
actor write, or graph query was executed.

## Change since the previously explained commit

Both actor helpers are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. The newer crawler diff adds
best-effort IPFS pinning for the main page and side fetches; it does not change
authentication or actor identity.

## Next investigation

Document that pinning change as one mechanism: which crawler fetches now call
`pin_best_effort`, how a disabled provider behaves, and which evidence rows
receive the resulting CID.
