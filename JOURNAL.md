## 2026-11-29 — finding 0341: mesh route-search direct-edge short-circuit

All six source branches re-fetched at 2026-11-29; heads unchanged. Compared
`oag-mesh` `45f9fa8a` with the pre-short-circuit state: `search_for_route`
aborts all in-flight fan-out peers as soon as it finds a two-member path (a
direct edge from `from` to `target`). A two-member path is the shortest
possible answer for distinct `from`/`target`, so no other branch can beat it;
aborting saves network work without changing the "shortest among those
found" guarantee.

- Learn: `search_for_route` checks local `MeshTree::shortest_path`, spends
  fan-out budget per peer, fans out in parallel, and aborts remaining tasks
  when a direct edge arrives. The short-circuit preserves "shortest among
  those found" because a direct edge is the global minimum.
- Learn: `receive_route_search` also enforces a node-wide token bucket (8
  tokens, refilling at 2.0/s) before calling `search_for_route`.

Next: trace the mesh retention primitive for anonymous events added in
`9578d53` and the heads check added to pull-based anti-entropy in
`4bb4399`.