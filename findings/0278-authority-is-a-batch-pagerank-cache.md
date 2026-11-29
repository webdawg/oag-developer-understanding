# 0278 — Authority is a batch PageRank cache, not a live rank

Claim `B-0278`: at core `fb54e431332a030a566099c76fb2558084765422`,
node authority is computed only when an operator runs `oag authority
recompute`. It is a PageRank-style score over all current edges, written into a
rebuildable `node_authority` table. REST node responses read that cached value;
they do not recompute it, and search ranking does not consult it.

## Order of behavior

1. `authority_recompute` opens the local graph, calls `recompute_authority`,
   and prints an `AuthoritySummary` with nodes scored, edges considered, and
   iterations run.
2. `recompute_authority` loads every edge, maps each to `(subject, object)`,
   and runs pure power iteration. Only nodes appearing in an edge are scored.
3. Scores start at `1/n`. Damping is `0.85`; dangling nodes' mass is spread
   uniformly; each source distributes its score across its outgoing targets.
   Iteration stops when total absolute movement is below `1e-6` or after 50
   iterations.
4. The service clears all `node_authority` rows, then upserts each score with
   the current timestamp. A node that lost all edges is removed by the clear
   and not reinserted.
5. `get_node_authority` reads one stored score. `GET /api/v1/nodes/{id}`
   includes it as `authority`—`null` if no computation has stored that node.
6. Projection rebuild explicitly does not wipe `node_authority`; the source
   comments say reconstructed edges are byte-identical, so stored scores stay
   valid.

## What is durable, rejected, and left behind

Durable: `node_authority(node_id, score, computed_at)` rows. They survive
restarts and projection rebuilds until another recompute clears and replaces
them. No event is committed for a score.

Rejected: storage failures during edge load, clear, or upsert. A failed
recompute after `clear_all` can leave the table partially repopulated; the
shown code has no enclosing transaction, so that failure state is `Inferred`.
An isolated node has no authority row rather than a zero score.

Authority is structural: "who points to me, weighted by who points to them."
It is separate from edge corroboration and from semantic similarity ranking.
No recompute, rebuild, or REST read was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0278a | Implemented PageRank iteration | `crates/oag-graph/src/authority.rs:15-89` |
| B-0278b | Implemented batch recompute and storage replacement | `crates/oag-graph/src/authority.rs:91-124` |
| B-0278c | Implemented stored-score repository | `crates/oag-storage/src/repo/node_authority.rs:1-44` |
| B-0278d | Implemented CLI and REST read/write surfaces | `crates/oag-cli/src/commands.rs:312-317`; `crates/oag-cli/src/main.rs:281-290`; `crates/oag-api/src/handlers.rs:50-65` |
| B-0278e | Documented rebuild exclusion | `crates/oag-storage/src/repo/rebuild.rs:1-13` |
| B-0278f | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/authority.rs` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and scoped diffs. No command or
query was run.

## Change since the previously explained commit

`authority.rs` is unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. Finding 0054 already states the
batch-versus-search boundary; this finding records the current algorithm,
cache lifecycle, and read surface.

## Next investigation

Trace `oag_graph::semantic_search` at the current head: provider use, candidate
retrieval, cosine ranking, and why the authority cache is not part of that
order.
