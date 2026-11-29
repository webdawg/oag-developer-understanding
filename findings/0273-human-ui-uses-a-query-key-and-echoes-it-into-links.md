# 0273 — Human UI uses a query key and echoes it into links

Claim `B-0273`: at core `fb54e431332a030a566099c76fb2558084765422`,
`/ui/*` routes accept the same `graph:read` API key as REST through `?key=`
instead of an `Authorization` header. The raw key is then placed back into the
rendered template and node/assertion links so follow-up clicks remain
authenticated. Human UI search is separately bounded to 50 results per page.

## Order of behavior

1. `authenticate_query` requires `key` to be present, passes the raw string to
   the same `GraphService::authenticate`, and then requires `GraphRead`.
2. Failures map to escaped HTML: missing or invalid key `401`, missing
   permission `403`, not found `404`, other graph errors `500`.
3. `search_page` authenticates first, then unwraps the key into a plain
   `String`, reads `q` and `offset`, and clamps the offset to at least zero.
4. It calls `GraphService::search` with fixed page size 50. A full page sets
   `has_next`; an offset above zero sets `has_prev`.
5. `node_link` and `assertion_link` format `/ui/nodes/{id}?key={key}` and
   `/ui/assertions/{id}?key={key}`. The search template also stores the raw
   key. Askama escapes template interpolations, but the link helpers do not
   percent-encode the key themselves.
6. `/ui/*` routes are authenticated; `/ipfs-site/*` and `/metrics` are
   deliberately unauthenticated exceptions in the same router.

## What is durable, rejected, and left behind

Durable: no new key or session is created. The submitted key is in the
in-memory template values and the HTML response. Graph reads are the only
durable-source work.

Rejected: missing key, unknown/revoked key hash, and missing `GraphRead`.
Those produce small HTML error pages rather than JSON. GraphQL-like permission
errors are not downgraded to anonymous access.

The query-key transport is a browser-link convenience, not a different
credential namespace: it resolves through the same hashed active-key lookup as
bearer auth (finding 0272). No actual HTML page was rendered or requested.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0273a | Implemented query authentication and error mapping | `crates/oag-api/src/human.rs:24-67` |
| B-0273b | Implemented raw key propagation into links | `crates/oag-api/src/human.rs:69-75`, `166-191`, `203-231` |
| B-0273c | Implemented fixed page size and offset pagination | `crates/oag-api/src/human.rs:183-231` |
| B-0273d | Implemented escape policy | `crates/oag-api/src/human.rs:1-12`, `26-38` |
| B-0273e | Implemented route authentication contrast | `crates/oag-api/src/lib.rs:108-116`, `43` |
| B-0273f | Added pagination since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/human.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No HTTP
request or template render was executed.

## Change since the previously explained commit

The query-key authentication is unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. The compared diff adds fixed-size
offset pagination to the human search page and changes its `GraphService::search`
call from two arguments to three. Findings 0204/0212/0213 still describe the
rendered node/assertion views.

## Next investigation

Read the four Askama templates at the current head for actual key placement,
link construction, and HTML escaping; compare that rendering to the Rust view
structs in `human.rs`.
