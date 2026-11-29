# 0276 — Source independence now uses connected components

Claim `B-0276`: at core `fb54e431332a030a566099c76fb2558084765422`,
`get_edge_corroboration` groups evidence items by the transitive closure of two
relations: identical content hash and identical source control group. An older
implementation grouped only by source key. This change makes syndicated content
and multi-article publishers collapse into one source group.

## Order of behavior

1. The query requires the edge to exist, loads all its assertions, and keeps
   only `Active` assertions for scoring; `Disputed` assertions feed the
   disagreement denominator.
2. Each active assertion contributes one item per evidence row: optional
   `content:<hash>`, a source key from the URI's control group or
   `actor:<id>`, and an evidence-type weight. An assertion with no evidence
   contributes only the actor key at weight zero.
3. Verification observations contribute fixed weights from the closed result
   vocabulary.
4. A union-find merges items sharing a content key or a source key. Because
   the relations are unioned, sharing is transitive: A can share content with B
   while B shares a domain with C, making all three one component.
5. Each component contributes its maximum evidence-type weight. Its displayed
   label is the smallest key shared by more than one member, else the smallest
   key in the component. Components are sorted.
6. `source_independence` is `(distinct_groups - 1) / 2`, clamped to `[0,1]`.
   `evidence_strength` is the mean of per-component maximum weights. Agreement,
   freshness, and identity assurance are computed separately and not folded
   into either value.

## What is durable, rejected, and left behind

Durable: no corroboration result is stored by this function; it reads projected
assertions, evidence, observations, and actors and returns a struct. Callers
may render or sort it.

Rejected: a missing edge returns `NotFound`; storage failures propagate.
Non-active assertions do not contribute evidence or observations to this score,
though disputed assertions still affect agreement. An unparseable stored
verification string contributes zero rather than panicking.

The component label is an explainability hint, not a trust signal. A component
can be formed through a chain of shared hashes and domains that no single pair
of items directly shares. The source comments present this as the intended fix
for syndication and multi-article publishers. No query was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0276a | Implemented union-find | `crates/oag-graph/src/corroboration.rs:78-108` |
| B-0276b | Implemented evidence item construction and weights | `crates/oag-graph/src/corroboration.rs:110-142`, `221-265` |
| B-0276c | Implemented transitive component grouping and labels | `crates/oag-graph/src/corroboration.rs:267-314` |
| B-0276d | Implemented independence/strength formulas | `crates/oag-graph/src/corroboration.rs:316-326` |
| B-0276e | Implemented separate agreement, freshness, identity | `crates/oag-graph/src/corroboration.rs:328-377` |
| B-0276f | Changed since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/corroboration.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No graph
query or scoring run was executed.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, corroboration built a map keyed
only by the source control group and kept each group's strongest weight. At
`fb54e431332a030a566099c76fb2558084765422`, it builds connected components over
both source and content keys. Findings 0054, 0205, 0206, and 0207 still describe
the separate signals and fixed weights; this finding records the new grouping
algorithm.

## Next investigation

Trace `GET /api/v1/edges/{id}/corroboration` and the CLI `edge corroboration`
command at the current head: which of these computed fields each surface
exposes and whether either adds caching.
