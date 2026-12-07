# 0363 — Route search is a caller-budgeted, unvalidated fan-out under a node-wide rate limit

Claim `B-0363`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
the distributed route search recursively asks configured peers for a path
between `from` and `target`, spending one unit of a caller-supplied
`fanout_budget` per outbound request and passing the integer-divided
remainder to each child. The hard termination is `remaining_hops`
reaching `0`; `already_asked` is only a per-branch redundancy reducer,
not a global "already asked" ledger. The fan-out is ordered by an
in-memory per-peer deliverability EMA, but ordering never excludes a
peer. The inbound `/route-search` endpoint also has a node-wide token
bucket (capacity 8, refill 2/s) that returns 429 + `Retry-After`; it is
not per-requester because the transport has no requester identity. The
handler does not semantically validate or clamp `remaining_hops`,
`fanout_budget`, `already_asked`, `min_corroboration`, `from`, or
`target`; the budget is whatever the caller sends (the library default
is 256, but the HTTP handler uses the wire value). The search returns the peer-supplied path
without re-validating it or re-running a local shortest path, and a peer
that returns any syntactically valid path is recorded as delivered even
if the path is wrong. The amplification bounds are cost bounds, not
authentication or authorization; the server does not know who the caller
is, and a single caller can exhaust or starve the shared bucket.

## Why it matters

A developer may see a per-search budget and a node-wide token bucket and
assume the endpoint is bounded and trustworthy. The budget bounds the
number of outbound requests one search may cause, but it is not a
server-chosen constant: the caller supplies it, and the handler accepts
it. The node-wide bucket bounds the request rate, not the fan-out of a
single accepted request. A caller can ask for a large budget and large
hop count; the budget then allows many outbound requests within the
bucket's throughput. The search can also be used to probe whether paths
exist between arbitrary members; the response is a path or null, but the
query itself is unauthenticated and the `from` is not the caller. The
result is only as trustworthy as the peers that answered: the code does
not verify a returned path against the local bridge tree or re-run
`shortest_path` on it. The spec's statement that a found path is real
because its edges came from verified declarations is a design assumption
about honest peers, not a check the receiving node performs. The
link-quality ledger is a liveness signal only; a peer that returns a
short but invalid path scores as delivered.

## Order of behavior

### Wire shape and the inbound rate limit

`RouteSearchRequest` (`transport.rs:172-189`) carries `from`,
`target`, `min_corroboration`, `remaining_hops`, `already_asked`, and
`fanout_budget`; `RouteSearchResponse` (`191-194`) carries
`path: Option<Vec<MeshMember>>`. The handler
(`receive_route_search`, `1023-1059`) parses the JSON, then takes one
token from the node-wide `route_search_limiter` (capacity
`ROUTE_SEARCH_RATE_LIMIT_CAPACITY` = 8, refill
`ROUTE_SEARCH_RATE_LIMIT_PER_SEC` = 2.0/s; `transport.rs:99-102`,
`295-299`). If the bucket is empty it returns `429` with a
`Retry-After` header and a JSON error; otherwise it calls
`search_for_route` with the request's fields and returns
`{"path": path}`. The limiter is checked before the search but after
the JSON extractor; a malformed body is an extractor failure, not a
rate-limited search. The limiter is node-wide and in-memory; there is no
requester identity, so one caller can consume the bucket and starve
others. The handler does not clamp or validate `fanout_budget`,
`remaining_hops`, `already_asked`, or `min_corroboration`; it passes
them straight to `search_for_route`. The `from` member is a query
value, not an authenticated sender identity.

### The recursive fan-out

`search_for_route` (`transport.rs:934-1017`) is the same function used by
`find_route_across_mesh` and by every node that receives a route-search
request. Its order is:

1. If this node's local `bridge::MeshTree::shortest_path(from, target,
   min_corroboration)` returns a path, return it immediately. This is free
   and local; no network is used.
2. If `remaining_hops == 0` or `fanout_budget == 0`, return `None`. The
   hop count is the hard termination; a zero budget is local-only
   behavior.
3. Filter the configured `state.peers` to those not in
   `already_asked`, then order them by `link_quality.ordered` (best
   observed deliverability first; stable for equal scores; unseen peers
   score 0.5; ordering never drops an address).
4. Set `ask_count = min(unasked peers, fanout_budget)`. Spend one budget
   unit per peer in `ask_count`. Compute
   `remaining_for_children = fanout_budget - ask_count` and
   `per_child_budget = remaining_for_children / ask_count` using
   integer division. If the current peer list is at least the budget,
   `ask_count == fanout_budget`, `remaining_for_children == 0`, and
   every child gets budget 0: the current hop used the whole budget and
   children can answer locally but cannot fan out further. If there are
   fewer peers than the budget, the remainder is divided by the number
   of children; integer division can leave slack unused, and if
   `remaining_for_children < ask_count`, every child gets 0 even though
   a remainder exists. The budget is an upper bound, not a guarantee
   that the full budget is spent.
5. Build the child request with the same `from`/`target`/
   `min_corroboration`, `remaining_hops - 1`, `already_asked` extended
   with this hop's peers, and `per_child_budget`. Spawn one task per
   peer, call `push_route_search`, and record link quality:
   `delivered = result.is_some()`, where `result` is the child's
   `Option<path>` after any error is flattened to `None`. A peer that
   errors or returns `null` is recorded as a failure; a peer that returns
   any `Some(path)` is recorded as delivered, even if the path is
   invalid.
6. Wait for the tasks. Keep the shortest path seen so far. If a path of
   length `<= 2` (a direct edge for distinct `from`/`target`) arrives,
   abort the remaining tasks and return it, because a direct edge is the
   global minimum. Otherwise, when all tasks finish, return the shortest
   path found, or `None`.

`already_asked` is carried forward per branch. It prevents a branch from
re-asking a peer it already contacted, but it is not a global ledger:
two branches can independently ask the same peer with different
`already_asked` histories. The hard termination is `remaining_hops`
reaching `0`; the budget bounds the total outbound requests per search.
The worst case without the budget is
`O(branching_factor^hops)`; with the budget the sum of outbound requests
is bounded by the starting budget, subject to the integer-division slack
above. The search is not guaranteed to find the global shortest path or
any path; `None` means not found within the local tree, hop budget, and
fan-out budget. The spec/13 anti-amplification section states the same
two bounds as design intent; the code implements them at the lines above
but does not clamp the wire budget or validate the returned path.

### The link-quality ledger

`LinkQualityLedger` (`link_quality.rs:35-145`) is an in-memory map from
peer address to `LinkQuality { attempts, successes, score, updated_at }`.
`record` increments attempts/successes and updates the score with an
EMA of the latest observation: `score = (1 - 0.1) * score + 0.1 *
observation`, where observation is 1.0 for delivered and 0.0 for
failure (`link_quality.rs:35-39`, `62-87`). An unseen peer starts at
`UNKNOWN_PEER_SCORE = 0.5`; a dead peer converges toward 0 and a healthy
one toward 1, but never exactly. `ordered` sorts by score descending with
a stable sort, so equal scores keep configuration order; it never drops
an address. The ledger is per peer address, in-memory only, and is not
one of the seven persisted stores. It is a liveness signal, not a trust
signal: a peer that returns a syntactically valid but wrong path scores
as delivered, and a peer that is slow but eventually answers scores as
delivered. The route-search task records the observation after the
HTTP call; if a direct-path early abort cancels in-flight tasks, those
in-flight observations may not be recorded.

## What is durable, rejected, and left behind

Durable:

- The search is read-only with respect to the bridge tree, claim
  corroboration, membership registry, event log, and responder log. It
  does not persist paths or queries. The only state it changes is the
  in-memory `link_quality` ledger and the in-memory route-search token
  bucket. A restart loses both; they are not part of the seven persisted
  stores.
- A successful response returns the shortest path found within the
  search's local tree, hop budget, and fan-out budget. The path is the
  peer-supplied path, not a locally re-validated route.

Rejected:

- An empty route-search bucket returns `429` with `Retry-After` before
  the search runs. A malformed JSON body is rejected by the axum JSON
  extractor before the limiter/search. A `fanout_budget` of 0 or
  `remaining_hops` of 0 returns `None` after the local shortest-path
  check, without a network call. An empty unasked-peer list returns
  `None`. A peer that errors, times out, or returns `null` is recorded as
  a link-quality failure and does not contribute a path; the search
  continues with the other peers.
- The search does not reject a large `fanout_budget` or
  `remaining_hops`; it honors them. It does not reject a caller that
  supplies an `already_asked` list designed to avoid peers; that list
  only filters the local configured peer set. It does not reject a
  peer-supplied path that is invalid or too short; the path is returned
  if it is the shortest seen.

Left behind / failure scenarios:

- A malicious or compromised peer can return a short, syntactically
  valid but incorrect path. The search compares path lengths and may
  return that path; the receiving node does not re-run
  `MeshTree::shortest_path` on the returned path or verify the edges.
  The spec's "real path" claim is a design assumption about honest
  peers, not a code check at the final node. The link-quality ledger
  records the peer as delivered.
- A single caller can exhaust the shared node-wide bucket and starve
  other callers; the bucket is not per-requester. The bucket is
  in-memory, so a restart resets it. The per-request fan-out budget can
  be caller-supplied and large; the server does not clamp it. A large
  budget with a large peer list can cause many outbound requests within
  the bucket's refill rate, bounded by the budget and the peer count.
- Integer division can waste budget: when `remaining_for_children` is
  smaller than `ask_count`, each child gets 0 and the remainder is
  unused. When the current peer list is at least the budget, children
  get 0 and the search cannot cross another hop, even if the budget was
  "large" in absolute terms. The budget is a total request bound, not a
  guarantee of depth.
- Early direct-path abort cancels in-flight tasks; their link-quality
  observations may not be recorded, so a peer that answered but was
  cancelled may not improve its score. The `best` path is the shortest
  seen before the abort or completion; a longer path that would have
  been found later is not returned.
- The search reveals path existence to any unauthenticated caller who
  can reach the port, within the shared bucket. It does not return
  arbitrary data, but it can be used as a topology probe. The `from`
  value is not the caller; the node does not verify that the caller
  controls `from`.

## Evidence labels

- `Implemented`: the handler/limiter, the recursive fan-out, the budget
  arithmetic, link-quality recording and ordering, the shortest-path
  selection and direct-path abort, and the tests for zero budget, budget
  division across hops, and limiter burst/recovery. Source-level facts
  only; no target test or service was run.
- `Inferred`: that a peer-supplied path can be wrong and still be
  returned because the code does not re-validate it; that a single
  caller can starve others with the shared bucket; that a large
  caller-supplied budget can cause many outbound requests within the
  limiter rate; that integer division can waste budget; and that early
  abort can skip in-flight link-quality records. These follow from the
  code; no network, load, or adversarial test was run.
- `Unknown`: whether a deployment authenticates or rate-limits the
  endpoint outside the crate, whether it clamps `fanout_budget` at a
  proxy/gateway, whether peers are trusted to return valid paths, and
  whether the library default (256) is used or callers supply their own
  budgets. The spec/13 anti-amplification text is design intent; the
  code does not add a server-side budget cap.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0363a | Route-search request/response wire shape; node-wide limiter constants and handler; no validation/clamping of budget/hops/asked fields; 429 + Retry-After | `oag-mesh/src/transport.rs:80-102`, `172-194`, `1023-1059` |
| B-0363b | Recursive search: local shortest path, hop/budget termination, unasked-peer filtering, link-quality ordering, ask count, budget subtraction/integer division, child propagation, parallel tasks, link-quality recording, shortest-path selection, direct-path abort | `oag-mesh/src/transport.rs:934-1017` |
| B-0363c | Link-quality ledger: EMA alpha 0.1, unknown 0.5, stable ordering, never drops, in-memory, liveness-only; delivered = `Some(path)`; failures are errors/`None` | `oag-mesh/src/link_quality.rs:35-145`; `oag-mesh/src/transport.rs:982-995` |
| B-0363d | Tests: zero budget no network, budget 1 vs 2 across a two-hop chain, limiter burst/recovery; link-quality ordering/EMA/never-drop/budget-of-one tests | `oag-mesh/src/transport.rs:4036-4136`; `oag-mesh/src/link_quality.rs:171-300` |

All source locations are at `oag-mesh`
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Verification: source
inspection only. No target test, server, or service was run.

## Change since the previously explained commit

Finding 0362 covered anonymous search/prune and the persistence caller
gap. This finding covers the route-search mechanism: the
caller-supplied fan-out budget and integer-division slack, the
node-wide inbound bucket, the per-branch `already_asked` limitation, the
in-memory liveness-only link-quality ordering, and the fact that the
returned path is not re-validated. No source head moved; the revision
table is unchanged.

## Next investigation

Named next file/symbol: the host persistence call-site/automatic-save
policy and the `OPEN_QUESTIONS.md` fsync/durability entry, including
`MeshNodeAdapter::save`/`MeshState::save_to_dir` call sites and the
seven-store commit-marker behavior. If that is closed, the next candidate
is any deployment-level route-search path validation or gateway
clamping of `fanout_budget`/`remaining_hops` outside the crate.
