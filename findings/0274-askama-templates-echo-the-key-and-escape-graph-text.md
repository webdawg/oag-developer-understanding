# 0274 — Askama templates echo the key and escape graph text

Claim `B-0274`: at core `fb54e431332a030a566099c76fb2558084765422`,
the four human-UI templates carry the raw `?key=` value into forms, search
pagination, JSON links, and node/assertion links. All graph-controlled strings
use `{{ }}` interpolation with Askama's default HTML escaping; no `|safe`
marker appears in these templates.

## Order of behavior

1. `search.html` puts the key in a hidden form field, each result link (built
   in Rust), and previous/next page links with `key`, `q`, and `offset`. It
   displays the current offset and derives "No more pages" from a short page.
2. `node.html` shows the node's name, type, canonical identifier, aliases,
   relationships, assertions with compact evidence type/title/URI/hash,
   disputes, retractions, last observation, and history. Its search and REST
   JSON links include the key.
3. `assertion.html` shows actor, origin peer, three-state signature status,
   evidence with excerpt and hash, created/observed times, verification
   observations, disputes, retractions, supersession, and status. Its search
   and JSON links include the key.
4. `roadmap.html` lists proposal links and separate named corroboration
   signals—active assertions, distinct actors, source independence, evidence
   strength, agreement, freshness, and identity assurance—without collapsing
   them into one score.
5. `human.rs` pre-flattens data into plain view structs. Its module comment says
   crawler-controlled titles/excerpts/names are escaped by Askama, and the
   small HTML error path manually escapes `& < > "`.

## What is durable, rejected, and left behind

Durable: no template writes graph state. The rendered HTML contains the
submitted raw key in several links; this is client-side state in the response,
not a new server-side credential. Graph text is represented as escaped HTML,
not trusted markup.

Rejected by rendering: nothing. `template.render()` errors become a `500`
HumanError. The templates do not filter fields themselves; field selection was
done by the Rust view structs, so omitted REST fields such as evidence metadata
and retrieval times cannot appear here.

The key is HTML-escaped by `{{ }}`, but the Rust link helpers format it into a
URL without a separate percent-encoding step. Issued keys use the safe
`oagk_<hex>` shape, so this observation does not imply a malformed-link failure
for normal keys. No page was rendered.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0274a | Implemented key placement and search pagination | `crates/oag-api/templates/search.html:9-31` |
| B-0274b | Implemented node page fields and links | `crates/oag-api/templates/node.html:8-117` |
| B-0274c | Implemented assertion page fields and links | `crates/oag-api/templates/assertion.html:8-115` |
| B-0274d | Implemented roadmap signal display | `crates/oag-api/templates/roadmap.html:8-36` |
| B-0274e | Implemented view flattening and escape policy | `crates/oag-api/src/human.rs:1-12`, `24-38`, `77-164` |
| B-0274f | Added pagination markup since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/templates/search.html` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No template
was rendered.

## Change since the previously explained commit

`node.html`, `assertion.html`, and `roadmap.html` are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. `search.html` gained the offset
line and previous/next links described in finding 0273. Findings 0204, 0211,
0212, and 0213 still describe the corresponding views; this finding records
the actual template-level key propagation and escaping.

## Next investigation

Trace `oag_api::human::roadmap_page` and its view struct assembly at the current
head: which graph queries produce each displayed corroboration signal and what
happens when an assertion has no origin event.
