# 0341 — Mesh route-search direct-edge short-circuit

Claim `OAG-MESH-ROUTE-002`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`search_for_route` aborts all in-flight fan-out peers as soon as it finds a
two-member path (a direct edge from `from` to `target`). A two-member path is the
shortest possible answer for distinct `from`/`target`, so no other branch can
beat it; aborting saves network work without changing the "shortest among those
found" guarantee.

## Why it matters

`search_for_route` is the recursive core of distributed route search. It fans
out to peer-to-peer hops looking for a path that no single node knows
end-to-end. Without a short-circuit, a search with a direct edge would still
launch every other peer's request, spend the whole fan-out budget, and wait for
all of them to answer before returning. Spec/13's "deduplication" note says the
search can do more work than the minimum needed; this mechanism removes that
waste for the one case where the answer is provably final.

## What changed since the explained commit

The jump from `9f5d89e9` to `45f9fa8a` (44 commits) added the short-circuit in
`02465cd`. The code paths changed in `search_for_route` (the recursive core) and
`receive_route_search` (the per-node entry point).

## The mechanism

### The recursive core

`search_for_route(state, from, target, min_corroboration, remaining_hops,
already_asked, fanout_budget)`:

1. **Local check first**: if `state.tree.read().unwrap().shortest_path(from,
   target, min_corroboration)` succeeds, return the local path immediately.
   No network is involved.
2. **Budget guard**: if `remaining_hops == 0` or `fanout_budget == 0`, return
   `None` (termination is guaranteed by either of these, plus the
   `already_asked` set, which reduces but does not eliminate duplicate peer
   requests across branches).
3. **Order peers by deliverability**: `state.link_quality.ordered(...)` returns
   peers sorted best-first. Ordering is a stable descending sort; every peer
   stays in the list, so a down peer is still tried when the budget allows.
4. **Spend budget**: `ask_count = peers_to_ask.len().min(fanout_budget)`.
   Convert the first `ask_count` peers to a list. Compute
   `remaining_for_children = fanout_budget - ask_count`, and give each child
   `per_child_budget = remaining_for_children / ask_count`.
5. **Fan out in parallel**: spawn one `tokio` task per peer. Each task calls
   `push_route_search(http, &peer, &child_request)` and records its outcome
   with `link_quality.record(&peer, result.is_some(), now)` -- a success (a
   path was found) or a failure (no path). A peer that did not answer is
   exactly the observation the next search needs.
6. **Collect results**: wait for tasks with `tasks.join_next()`. For each
   successful result, update `best` with the shortest path found so far.
7. **Short-circuit**: when a result is found whose path length is <= 2, set
   `best` and call `tasks.abort_all()` then `break`. A two-member path is the
   global minimum; no other branch can beat it, so there is no point waiting.

### The receive endpoint

`receive_route_search(State(state), Json(request))` is the per-node entry
point. It first enforces a node-wide token bucket (`route_search_limiter`,
`ROUTE_SEARCH_RATE_LIMIT_CAPACITY` = 8 tokens, refilling at
`ROUTE_SEARCH_RATE_LIMIT_PER_SEC` = 2.0/s). If the bucket is empty it returns
`429 Too Many Requests` with a `Retry-After` header. Otherwise it calls
`search_for_route` and returns the path (or an empty JSON object).

### Local-first check

The local `MeshTree::shortest_path` check runs before any network is used.
This means a node that already knows a path never asks its peers -- a
significant saving in the common case.

## Durability and failure boundaries

- `tasks.abort_all()` cancels in-flight requests. A cancelled task returns
  `None` (or an error that propagates as `None`), so the caller never sees a
  partial result from a cancelled peer.
- A peer that did not answer is still recorded as a failure, so the next
  search knows to try it last (or never, if the budget is exhausted).
- The "shortest among those found" guarantee holds: the search returns the
  shortest path among whatever branches actually completed, and a direct edge
  is the global minimum, so aborting does not change the result.
- The fan-out budget is divided among children using integer division, so the
  sum of children's budgets may be less than the parent's. The search can
  still cause no more than the initial budget worth of outbound requests.

## Evidence

Source: `crates/oag-mesh/src/transport.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Key lines shown:

- `search_for_route` (lines ~916-990): local check, budget guard, ordering,
  budget spend, fan-out, result collection, and the `tasks.abort_all()` on a
  direct edge.
- `receive_route_search` (lines ~1023-1050): rate-limit check, then
  `search_for_route`.

## Bearing on the original claim

The short-circuit is the mechanism that turns spec/13's "no deduplication
against results already in flight" from a warning into a concrete
optimization. It preserves the "shortest among those found" guarantee while
avoiding the network work that a broad fan-out would otherwise waste.

## Open items

- The short-circuit only fires when a direct edge (path length <= 2) is found
  in the current fan-out; a shorter path could in theory be discovered by a
  later branch, in which case the abort is harmless (the best result is only
  updated, not replaced).
- A peer that did not answer is recorded as a failure, so the next search
  knows to try it last. The failure is not retried greedily; the next search
  uses the same ordering logic.
- The `already_asked` set does not prevent duplicate peer requests across
  branches: two different branches of the fan-out can independently reach the
  same peer and ask it again. The spec/13 note says this is unavoidable and
  accepted as a cost of distributed search.
