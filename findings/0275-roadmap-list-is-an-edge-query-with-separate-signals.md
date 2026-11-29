# 0275 — The roadmap list is an ordinary edge query with separate signals

Claim `B-0275`: at core `fb54e431332a030a566099c76fb2558084765422`,
`list_roadmap_proposals` finds the `concept:oag-roadmap-proposal` hub by
canonical identifier, lists `instance_of` edges pointing at it, computes
corroboration for each edge, and sorts by three keys. No proposal-only schema,
predicate, or write path exists. The human roadmap page formats those signals
without collapsing them into a score.

## Order of behavior

1. `roadmap_page` authenticates `?key=`, requires `GraphRead`, and calls
   `list_roadmap_proposals`.
2. The graph query looks up the hub node. If the hub has never been created, it
   returns an empty list rather than an error.
3. It lists edges with predicate `instance_of` and object equal to the hub ID.
   Each edge's subject is loaded as the proposal node; a missing subject is
   skipped.
4. For each edge it calls `get_edge_corroboration`, producing counts and the
   separate signals `source_independence`, `evidence_strength`, `agreement`,
   `freshness`, and `identity_assurance`.
5. Proposals are sorted descending by `active_assertions`, then
   `source_independence`, then `evidence_strength`. NaN comparisons fall back
   to equal in the latter two keys.
6. The Rust view formats the five fractional signals to two decimals and builds
   node links carrying the raw UI key. The template renders signals as separate
   labeled lines.

## What is durable, rejected, and left behind

Durable: only whatever ordinary assertions and evidence already existed. The
hub node is created by the first normal assertion against it through the
existing resolve-or-create path; listing does not seed it.

Rejected: missing/unauthorized UI key stops the page; graph errors become a
`500` HumanError. A missing hub yields an empty list, and a proposal edge whose
subject node cannot be loaded is omitted. The page itself writes nothing.

The sort is deterministic multi-key ordering, not a global reputation rank.
`total_assertions`, disputed counts, and source groups exist in the
corroboration struct but are not shown on this page. No graph query or page
render was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0275a | Implemented UI assembly | `crates/oag-api/src/human.rs:248-285` |
| B-0275b | Implemented hub lookup and edge query | `crates/oag-graph/src/roadmap.rs:1-15`, `23-64` |
| B-0275c | Implemented multi-key sort | `crates/oag-graph/src/roadmap.rs:67-85` |
| B-0275d | Implemented signal struct | `crates/oag-graph/src/corroboration.rs:178-204` |
| B-0275e | Implemented separate template display | `crates/oag-api/templates/roadmap.html:19-35` |
| B-0275f | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/roadmap.rs crates/oag-api/templates/roadmap.html` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No page or
query was executed.

## Change since the previously explained commit

`roadmap.rs`, the roadmap template, and the roadmap page assembly are unchanged
between `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. Finding 0224 already records that
roadmap proposals are ordinary assertions; this finding records the exact list
query, missing-hub behavior, ordering, and displayed fields.

## Next investigation

Trace `oag_graph::corroboration::get_edge_corroboration` at the current head:
which assertions count as active, how control groups and evidence weights are
computed, and what makes `agreement` differ from `evidence_strength`.
