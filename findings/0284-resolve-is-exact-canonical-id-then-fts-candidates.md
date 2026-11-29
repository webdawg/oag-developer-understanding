# 0284 — Resolve is exact canonical ID, then FTS candidates

Claim `B-0284`: at core `fb54e431332a030a566099c76fb2558084765422`,
`GraphService::resolve` first canonicalizes the caller's value and tries an
exact canonical-identifier lookup. Only on a miss does it sanitize the original
value into quoted FTS terms and return up to ten matching nodes as candidates.
It never scores those candidates with authority or corroboration.

## Order of behavior

1. `canonicalize_value` maps HTTP(S) URLs through URL canonicalization to
   `url:...`, passes an existing scheme-prefixed identifier through lowercased
   when it has no spaces, and otherwise slugifies to `concept:...`.
2. `nodes::get_by_canonical_identifier` is tried against that derived string.
   A hit returns `ResolveOutcome::Found` with confidence `1.0`, since this was
   a direct lookup rather than a heuristic.
3. On a miss, `sanitize_fts_query` keeps only alphanumeric characters and
   whitespace from the original input, then quotes each remaining word. Empty
   sanitized text returns `NotFound` without a search.
4. The service calls `nodes::search` with the sanitized query, limit 10, and
   offset 0. Any results become `Candidates(Vec<Node>)`; no results become
   `NotFound`.
5. REST converts the outcome to JSON: `Found` exposes node ID, canonical URI,
   canonical identifier, type, and confidence; `Candidates` exposes candidate
   nodes; `NotFound` exposes an empty candidate list.

## What is durable, rejected, and left behind

Durable: nothing is created by resolution. It does not resolve-or-create a
node; that happens on assertion projection.

Rejected: storage/pool errors propagate as `GraphError`. A value that
sanitizes to no terms returns `NotFound` rather than an error. A canonical
identifier that has no exact node falls through to text search, so a
scheme-shaped string can produce unrelated candidates.

The `kind` returned by canonicalization is intentionally discarded here; only
the identifier string is used. Candidate order comes from the underlying FTS
query, not from authority or corroboration. No query or REST call was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0284a | Implemented resolve outcomes and order | `crates/oag-graph/src/resolve.rs:8-41` |
| B-0284b | Implemented canonicalization | `crates/oag-graph/src/identifier.rs:1-41` |
| B-0284c | Implemented FTS sanitization | `crates/oag-graph/src/search.rs:27-40` |
| B-0284d | Implemented REST JSON shape | `crates/oag-api/src/handlers.rs:270-292` |
| B-0284e | Changed search call since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/resolve.rs` (offset `0` added) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No query or
request was run.

## Change since the previously explained commit

The only diff in `resolve.rs` is the search call gaining the explicit offset
argument `0` when `nodes::search` became offset-aware. Resolution semantics are
unchanged. Finding 0223's canonical-identifier summary still holds.

## Next investigation

Trace `oag_storage::repo::nodes::search` and `search_after` at the current
head: FTS query construction, ranking/order guarantees, cursor encoding, and
how suppression affects both paging modes.
