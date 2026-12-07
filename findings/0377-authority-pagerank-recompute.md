# 0377 — Node authority: batch PageRank over the edge list, CLI-only recompute, and the stale/non-atomic cache boundary

Claim `B-0377`: `authority` is a node-level, query-independent
PageRank-style score computed by `GraphService::recompute_authority`
over the plain `edges` table (subject/object pairs only). It uses
damping 0.85, a 50-iteration cap, a 1e-6 convergence threshold,
uniform dangling-node redistribution, and initial 1/n; it scores only
nodes that appear in at least one edge and returns `None` for
isolated/no-edge nodes. The recompute is not automatic on writes or
at `oag serve` startup; it is CLI-only
(`oag authority recompute`), and the API/MCP only read the stored
score in the node payload (`authority: null` if never computed or
the node has no edge). The recompute is not transactional: it clears
all `node_authority` rows and then upserts the new scores, so a
failure/interruption can leave the table empty or partially
populated. `rebuild_projection` does not clear or recompute the
table; it reconstructs edges byte-identically and leaves the old
cache in place, so a rebuild with the same event log keeps a valid
rank, while new edges or a different graph require an explicit
recompute. Evidence redaction (title/excerpt), actor
identity-URI redaction, and search suppression do not change the
edge list, so a previously recomputed rank is not invalidated by
those local operations; retraction/supersession also leave the edges
in place, so the authority graph is the full AssertRelation edge set,
not active-assertion-only. A new `AssertRelation` that adds an edge
makes the stored authority stale until the next recompute.

## Why it matters

A developer may assume authority is maintained with the graph. It is
a separate, operator-triggered cache: the only writer is the CLI
recompute, and the read path never recomputes. The authority is
about the edge topology, not the content or status of the assertions
behind the edges; evidence redaction and search suppression are
projection/read filters that leave the edge list intact, so they do
not invalidate a rank. Conversely, the recompute is a full-table
replace with no transaction, and the rebuild does not refresh it, so
the failure/partial state and the staleness boundary are the
interesting parts. The `node_authority` table is a cache by design,
but the rebuild does not treat it as automatically rebuilt; the
explicit `oag authority recompute` is the rebuild.

## The algorithm and the stored score

`oag-graph/src/authority.rs:1-125`,
`oag-storage/migrations/0004_node_authority.sql:1-11`, and
`oag-storage/src/repo/node_authority.rs:1-44`:

- `pagerank(edges: &[(NodeId, NodeId)])` is pure: it builds a
  `BTreeSet` of nodes from the edge list, initializes each to
  `1/n`, and iterates at most `MAX_ITERATIONS = 50` times. Each
  iteration computes the dangling mass (nodes with no outgoing
  edges), the base
  `(1 - DAMPING)/n + DAMPING * dangling_mass/n` with
  `DAMPING = 0.85`, and adds
  `DAMPING * score[source] / targets.len()` for each outgoing edge.
  It stops when the sum of absolute per-node score differences is
  below `CONVERGENCE_EPSILON = 1e-6`; otherwise it stops at 50 and
  returns the current scores with `iterations = 50`. Only nodes
  appearing in at least one edge are in the set; an empty graph
  returns an empty map and 0 iterations. Isolated nodes with no
  edges get no row/`None`. Dangling nodes redistribute their score
  uniformly across all nodes each iteration (the standard PageRank
  fix); the tests check a hub outranks leaves, dangling mass does
  not leak, and a symmetric 3-cycle converges evenly. Parallel
  edges are separate entries in the list, so multiple rows between
  the same subject/object each contribute a share and count toward
  the source's out-degree; the function does not dedupe them.
- `recompute_authority` (`authority.rs:91-117`) reads
  `edges_repo::list_all` (every edge, no status filter), maps each
  edge to `(subject, object)`, runs `pagerank`, then
  `node_authority_repo::clear_all` and upserts every scored node with
  `score` and `computed_at = self.now()`. It returns
  `AuthoritySummary { nodes_scored, edges_considered, iterations }`.
  The `clear_all` comment says it drops stale scores for nodes that
  dropped out of the graph. The `node_authority` schema is
  `(node_id BLOB PRIMARY KEY, score REAL NOT NULL, computed_at
  INTEGER NOT NULL)`; `upsert` is
  `INSERT ... ON CONFLICT(node_id) DO UPDATE SET score/computed_at`,
  `clear_all` is `DELETE FROM node_authority`, and `get` returns
  `Option<f32>` (the score, or `None` if no row). The table is a
  cache; the migration comment calls it fully rebuildable, but the
  rebuild path does not call `recompute_authority` (see below).
- The recompute reads **all edges**, not just active assertions.
  Retraction/supersession insert status rows but do not delete the
  original edge, so the authority graph includes edges from
  retracted/superseded assertions. It does not read evidence
  content, assertion confidence, actor metadata, or search
  suppression. Evidence redaction (title/excerpt), actor
  identity-URI redaction, and search suppression therefore do not
  change the input edge list. The `authority` signal is topology,
  not corroboration strength.

## Trigger, read surface, and rebuild interaction

`recompute_authority` is the only writer. The CLI
`oag authority recompute` (`oag-cli/src/commands.rs:312-317`) opens
the graph, calls it, and prints the summary JSON; it is not gated by
a permission check in the service (it is local filesystem trust, like
other CLI maintenance commands). The command has only the
`Recompute` variant; there is no per-node print or `--dry-run`. The
API and MCP read the stored score: `GET /nodes/{id}` includes
`"authority": <score or null>` (`oag-api/src/handlers.rs:50-64`), and
MCP `graph_get_node` includes the same (`oag-mcp/src/server.rs:
191-206`). Neither exposes a recompute trigger; the spec/06 says
REST/MCP expose per-edge corroboration but not a direct
authority-recompute trigger, CLI-only like `oag rebuild`. The read
requires the normal node-read authentication in the API/MCP paths;
`get_node_authority` itself is a plain repository read.

`rebuild_projection` (`oag-graph/src/rebuild.rs:41-82`) wipes the
eleven projection tables (including `edges`, `actors`, and `nodes`),
replays the event log in insertion order, reapplies evidence and
actor redactions, and commits. It does **not** clear or recompute
`node_authority`; the `clear_projection_tables` list
(`oag-storage/src/repo/rebuild.rs:1-43`) excludes
`node_authority`, and the rebuild doc says it is separately
recomputed. The `edges` are reconstructed in insertion order; the
spec/06/0365 notes the edge reconstruction is byte-identical, so if
the event log is unchanged, the existing authority table remains
consistent with the replayed edge graph and the old
`computed_at` remains. If the rebuild includes new edges (new
AssertRelation events) or a different graph, the authority table is
stale until `oag authority recompute`; the rebuild summary has no
authority field and does not trigger it. The `recompute_authority`
is also not automatic on normal writes or at `oag serve` startup;
the `authority.rs` doc says an operator re-runs it periodically or
after a large import.

## Failure, staleness, and the redaction/suppression answer

Non-atomic recompute: the function reads the edges and computes
scores in memory, then calls `clear_all` and loops `upsert` with no
explicit transaction. If it fails or is interrupted after the
clear but before/during the upserts, the table is empty or a subset
of the new scores; there is no rollback to the old scores and no
mixed old/new rows (the clear removed them first). The next
`get_node_authority` returns `None` for nodes not yet re-inserted,
and the API/MCP node payload shows `authority: null` until another
recompute completes. The `clear_all`/upsert sequence is the only
writer; the `AuthoritySummary` is returned only after the upserts.
The non-atomicity is code-level (`Implemented`); the specific crash
window/partial table is `Inferred` (not executed). The `computed_at`
is the same `now` for all rows in a run, but the read surfaces only
the score, not the timestamp.

Staleness:

- New `AssertRelation` events add edges; the authority table is not
  updated automatically, so it is stale until a recompute. A new
  assertion that creates an edge changes the topology even if the
  assertion is later retracted (the edge remains). A retraction or
  supersession does not remove the edge, so it does not change the
  authority input; it changes assertion status/corroboration, not
  the PageRank graph.
- Evidence redaction (title/excerpt) and actor identity-URI
  redaction do not change the `edges` table or the authority input;
  search suppression does not remove the node/edges from the graph.
  Therefore a previously recomputed authority rank remains valid
  after those local operations, and the API/MCP read returns the
  old stored score. This is the direct answer to the redaction/
  suppression question: those operations are outside the authority
  input. A rebuild with the same event log reconstructs the same
  edges and leaves the table intact, so the rank remains valid; a
  rebuild with new/different edges requires a recompute. The
  `rebuild` does not clear/recompute the table, so it can also
  preserve a stale rank if the edge set changed without a prior
  recompute.
- The API/MCP read never recomputes or lazy-fills; it returns the
  stored `Option<f32>` (`None` if no row). The CLI `oag authority
  recompute` is the only way to refresh. The spec/06 says the
  recompute is on-demand/batch, not continuously maintained, and
  the CLI-only posture matches `oag rebuild`.

## Evidence labels

- `Implemented`: the pure PageRank parameters/algorithm, the
  all-edges input and no evidence/status/suppression filtering, the
  CLI-only recompute and summary output, the API/MCP stored-score
  read (`None` behavior), the schema/repo upsert/clear/get, the
  rebuild exclusion/non-recomputation, and the non-atomic
  clear/all-upsert sequence. Source-level facts only; no target
  test, server, migration, or client was run.
- `Inferred`: the exact partial-table outcome after an interruption
  (the no-transaction code implies empty/partial new scores, but no
  crash test was executed); that a rebuild with a different edge set
  leaves a stale table (the rebuild does not touch it; the edge
  reconstruction is byte-identical only for the same event log);
  and that parallel edges/retracted edges behave as described (the
  code includes all edge rows; the implications are direct but not
  executed).
- `Unknown`: whether the operator is expected to recompute after
  every import/large write (the spec says periodic/after large
  import, not every write); whether the non-atomic clear/upsert
  should be transactional (the code does not say); whether the
  authority read should expose `computed_at` (it exposes only the
  score); and whether the CLI-only posture is intended for all
  deployments (the spec says CLI-only).

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0377a | PageRank algorithm, all-edges input, no evidence/status/suppression filtering, isolated-node/`None`, summary | `oag-graph/src/authority.rs:1-125` |
| B-0377b | Schema/repo upsert/clear/get; non-atomic clear/all-upsert; rebuild exclusion/non-recomputation | `oag-storage/migrations/0004_node_authority.sql:1-11`; `oag-storage/src/repo/node_authority.rs:1-44`; `oag-graph/src/rebuild.rs:15-82`; `oag-storage/src/repo/rebuild.rs:1-43` |
| B-0377c | CLI-only recompute/summary; API/MCP stored-score read; spec/06 CLI-only posture | `oag-cli/src/commands.rs:312-317`; `oag-cli/src/main.rs:642-644`; `oag-api/src/handlers.rs:50-64`; `oag-mcp/src/server.rs:191-206`; `spec/06-corroboration-and-authority.md:63-91` |
| B-0377d | Authority tests (empty/hub/dangling/cycle) and the spec/06 algorithm description | `oag-graph/src/authority.rs:127-184`; `spec/06-corroboration-and-authority.md:67-72` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0376 documented evidence redaction and search suppression.
This finding closes the authority/PageRank path: the edge-list-only
input and algorithm, the CLI-only recompute/API-MCP read split, the
non-atomic clear/all-upsert recompute, the rebuild non-recomputation
and stale-cache boundary, and the answer that evidence/actor-URI
redaction and search suppression do not change the authority input
while new edges (or a different graph) do. No source head moved; the
revision table is unchanged.

## Next investigation

Named next file/symbol: the embedding recompute/caching path —
`oag-graph` embedding recompute, `oag-embeddings` providers, the
`node_embeddings` table, and the `oag embeddings recompute` command
— to document what feeds the embeddings, whether redacted/suppressed
data affects them, the recompute trigger/caching, and whether the
rebuild refreshes them.
