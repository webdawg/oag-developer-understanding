# 0339 — Mesh distributed route search (spec/13)

Claim `OAG-MESH-ROUTE-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`find_route_across_mesh` extends peer-local pathfinding across the whole mesh.
It first checks this node's own `bridge::MeshTree::shortest_path` (free, no
network), and if that is not enough, fans the identical query out to every
configured peer not already asked in this search, in parallel. A hop budget
(`max_hops`) and a fan-out budget (`fanout_budget`) bound the entire operation:
the total number of outbound requests one search can cause is bounded by the
budget it started with, no matter how the fan-out branches.

## Why it matters

`MeshTree::shortest_path` only answers from a single node's own local edges.
find_route_across_mesh is the mechanism that turns the mesh's founding
principle -- "you can route faster in any direction: search for the host moving
forward through random clusters of nodes" -- into concrete operation. It makes
route search a true peer-to-peer lookup: every hop re-runs the same check-and-
forward logic against its own state.

## What changed since the explained commit

The jump from `9f5d89e9` to `45f9fa8a` (44 commits) added the distributed
route search in commit `6e79eb0`. The module's public entry point
`find_route_across_mesh` calls the recursive `search_for_route`, which runs the
same logic on every node that the search reaches (including the starting node).

## The mechanism

### Entry point

`find_route_across_mesh(state, from, target, min_corroboration, max_hops)`:

1. Calls `search_for_route` with `remaining_hops = max_hops` and an empty
   `already_asked` list and a full fanout budget.

### Recursive core

`search_for_route(state, from, target, min_corroboration, remaining_hops,
already_asked, fanout_budget)`:

1. **Local check first** (free, no network): if `state.tree.read().unwrap().shortest_path(from,
   target, min_corroboration)` succeeds, return that path immediately.
2. **Budget guard**: if `remaining_hops == 0` or `fanout_budget == 0`, return
   `None` (the termination condition).
3. **Ordering**: call `state.link_quality.ordered(...)` to order the peers that
   have not been asked in this search by observed deliverability. Ordering is a
   stable descending sort; every peer stays in the list (only the order
   changes).
4. **Spend budget**: `ask_count = peers_to_ask.len().min(fanout_budget)`. Take
   the first `ask_count` peers. Compute `remaining_for_children = fanout_budget -
   ask_count`, and give each child `per_child_budget = remaining_for_children /
   ask_count`.
5. **Fan out in parallel**: spawn one async task per peer, each calling
   `push_route_search(http, peer, child_request)`. The child request has
   `remaining_hops - 1` and the `per_child_budget`.
6. **Record outcomes**: every spawned task records its result with
   `link_quality.record(&peer, result.is_some(), now)` -- a success (a path was
   found) or a failure (no path). A peer that did not answer is exactly the
   observation the next search needs.
7. **Aggregate**: collect the shortest path found across all children. If a
   direct edge (path length <= 2) is found, abort all tasks early -- no other
   branch can beat it, so the "shortest among those found" guarantee is
   preserved without waiting for every peer.

### Termination

- `remaining_hops == 0` ends the recursion.
- `fanout_budget == 0` ends the recursion (the total number of outbound
  requests is bounded by the initial budget).
- `already_asked` prevents re-asking the same peer in the same search branch,
  but not across branches: two different branches can independently reach the
  same peer with different `already_asked` histories and ask it again. The
  spec/13 "what this explicitly is not" section states this in full; it is the
  cost of the distributed, async fan-out design.

### Local-first check

The local `MeshTree::shortest_path` check is the key optimization: if a node
already knows a path from `from` to `target`, no network is used at all. Only
when the local view is insufficient does the search fan out.

### Route-search rate limit

Each node also enforces a node-wide token bucket on the route-search endpoint
(`route_search_limiter`, `DEFAULT_ROUTE_SEARCH_FANOUT_BUDGET` = 256 budget,
`ROUTE_SEARCH_RATE_LIMIT_CAPACITY` = 8, `ROUTE_SEARCH_RATE_LIMIT_PER_SEC` = 2.0).
The bucket is the same one used by the onion endpoint: the endpoint makes the
node send traffic to an address chosen by the caller, so a volume bound is
needed even though there is no requester identity.

## State and failure boundaries

- `search_for_route` returns `None` when no path is found within the hop budget
  and fan-out budget -- this does **not** mean no path exists in the mesh,
  only that none was found within the search's constraints.
- The path found is not guaranteed to be the global shortest path; it is the
  shortest one found among whatever the search actually reached.
- A path of two members (a direct edge) is the global minimum: once found, no
  other branch can beat it, so all other tasks are aborted.
- A peer that does not answer is recorded as a failure and is invisible in
  future searches until it answers again. This is the observation the next
  search uses to order that peer last.

## Evidence

Source: `crates/oag-mesh/src/transport.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Key lines shown:

- `search_for_route` (lines ~916-990): recursive, local-first, budget-bounded,
  parallel fan-out, shortest-path aggregation, early abort.
- `find_route_across_mesh` (lines ~1000-1010): the public entry point.
- `receive_route_search` (lines ~1023-1050): rate-limit check, then
  `search_for_route`.
- `RouteSearchRequest` (line ~177): `already_asked`, `fanout_budget`, `remaining_hops`.

## Bearing on the original claim

The distributed route search is the mesh mechanism that realizes the
founding-principle statement "move forward through random clusters of nodes."
It is a true peer-to-peer lookup, but it trades a fan-out/amplification cost
for the chance of finding a path no single node knows end-to-end. It also is
not a global shortest-path guarantee.

## Open items

- The fan-out budget is divided among children (integer division), so the sum
  of children's budgets may be less than the parent's budget. This is a
  conservative bound: a search can cause no more than the initial budget worth
  of outbound requests.
- A peer that answers late (after the best path is already found) may not be
  asked at all, because the search aborts all outstanding tasks once a direct
  edge is found.
- The `link_quality` ledger is updated for every asked peer, including the
  failures. A peer that is down for hours will move to the end of the order
  but never out of it (the "degrade, don't drop" policy in
  `link_quality.rs`).
