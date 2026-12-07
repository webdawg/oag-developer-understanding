# 0362 — Anonymous search/prune are unauthenticated and the persistence adapter has no in-repo runnable caller

Claim `B-0362`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
the anonymous event search and prune endpoints are unauthenticated,
node-local, and explicit rather than automatic. Search filters the local
`AnonymousEventLog` and paginates by `offset`/`limit` with defaults 100/0
and a hard ceiling of 1000, but it iterates a `HashMap`, so the response
order is not a stable contract; `total` is the pre-pagination match count,
and `offset`/`limit` are clamped. Prune removes every event with
`observed_at < before`, removes now-empty nonce buckets, and returns the
count, but it does not prune the separate `resolved` set, does not touch
subscriptions/inboxes, and does not prune automatically; a cutoff can be
chosen by any caller who can reach the port. The persistence trigger is
`node::MeshNodeAdapter`: `load` reads the base identity/peer tables and
the seven mesh stores, and `save` writes the seven stores plus a commit
marker. The adapter is production library code and is tested, but no
runnable path in the fetched `oag-mesh` or `open-agent-graph` trees calls
`MeshNodeAdapter::load`/`save`; the only callers in `oag-mesh` are its
unit tests. The crate is a library with no binary, and `open-agent-graph`
does not depend on it. The persistence remains host-embedding code: the
host must call `load` at startup and choose when to `save`. The spec and
`OPEN_QUESTIONS.md` describe the adapter as closing the missing-caller
gap and making the persistence layer "run outside a test"; the accurate
statement is that the integration point exists and is outside the test
module, but the repository ships no mesh-node binary that invokes it, and
`save_to_dir` is still not automatic.

## Why it matters

A developer may assume the search/prune endpoints are a small operational
convenience. Search is the only responder-facing read of the anonymous
log, and its pagination is over an unordered map; a caller cannot treat
`offset`/`limit` as a stable cursor, especially while events are arriving.
The `total` is a point-in-time count and the `offset` is clamped, so a
page past the end is empty but reports the clamped offset; the response
does not include a sort key or cursor. Prune is destructive and
unauthenticated: anyone who can reach the listen address can delete the
node's anonymous event history older than a cutoff, and the endpoint does
not distinguish an operator from a third party. The `resolved` set is
separate, so pruning can leave a resolution marker with no events or
leave later reports hidden by a pruned `AllClear`. The persistence
adapter is the intended host integration, but the repository does not
ship a mesh-node binary that calls it; the host must choose when to
save. A host that never calls `save` loses the mesh stores on restart,
and the crate does not fsync or save on shutdown. The spec's
"runs outside a test" is true for the adapter code, but not for a
runnable in-repo mesh node.

## Order of behavior

### Anonymous search

`EventSearchQuery` (`transport.rs:663-671`) flattens an
`anonymous_event::EventFilter` and adds optional `limit`/`offset`. The
filter fields are `kind`, `min_severity`, `location_prefix`, `since`,
and `include_resolved`; the defaults are no kind/minimum/prefix/since
and `include_resolved = false` (`anonymous_event.rs:90-94`). The handler
(`transport.rs:682-696`) acquires the event-log read lock, calls
`log.search(&query.filter)`, computes `total = matches.len()`, clamps
`offset` to `total`, clamps `limit` to `DEFAULT_EVENT_SEARCH_LIMIT`
(100) at the bottom and `MAX_EVENT_SEARCH_LIMIT` (1000) as the ceiling,
then collects `matches[offset..offset+limit]`. The response is
`{"events": [...], "total": total, "limit": limit, "offset": offset}`.
The `events` order is the order produced by
`AnonymousEventLog::search` (`anonymous_event.rs:420-427`), which
iterates `self.events` (a `HashMap<String, Vec<AnonymousEvent>>`) and
flattens it; there is no sort and no stable cursor. The `total` is the
number of matches before pagination. An `offset` greater than `total`
becomes `total`, so the page is empty but the reported `offset` is
`total`; a requested `limit` above 1000 is reported as 1000. The handler
is read-only and unauthenticated; there is no cross-node fan-out.

The search doc says it searches this node's own log, not the wider mesh,
and that anyone who can reach the listen address can run any search
(`transport.rs:673-681`). The endpoint is the narrow responder-search
answer described in `spec/11`; it is not a notification and it does not
guarantee delivery. The default hides resolved nonces; `include_resolved=true`
includes them. Because the order is the HashMap order, paging with
`offset`/`limit` can skip or repeat events if the log changes between
requests (new events alter the map and the vector lengths), and even for
a fixed log the order is arbitrary. The API does not promise a stable
order.

### Anonymous prune

`PruneRequest { before: i64 }` (`transport.rs:700-703`) is the body of
`POST /oag-mesh/v1/anonymous-event/prune`. The handler
(`transport.rs:708-711`) calls
`state.event_log.write().unwrap().prune_before(request.before)` and
returns `{"removed": removed}`. `prune_before`
(`anonymous_event.rs:462-481`) retains only events with
`observed_at >= cutoff`, removes now-empty nonce entries, and bumps the
sequence if anything was removed. It does not remove nonces from the
separate `resolved` set, does not prune responder subscriptions or
inboxes, and does not prune the seven-store persistence files (those are
written later by a host save). The endpoint is explicit, not automatic:
`DEFAULT_EVENT_RETENTION_SECONDS` (30 days, `transport.rs:120-122`) is
only a documented starting point, and nothing calls prune on a timer or
on write. The prune is unauthenticated and destructive; the doc calls it
"an explicit operator action" (`transport.rs:698-707`) but there is no
operator authentication or confirmation. A `before` in the future can
remove every event with an earlier observation time; a `before` in the
past removes none. The removed events are not returned, and the
`resolved` set can outlive the pruned events.

The prune doc (`anonymous_event.rs:462-481`) says the retention policy is
left to the caller and nothing prunes automatically. The spec's
"Retention/expiry" open question remains a caller/deployment decision.

### The persistence trigger

`MeshNodeAdapter::load` (`node.rs:59-64`) reads `<data-dir>/identity.key`
(via `PeerIdentity::load_or_generate`), reads the dialable peer list from
the base `oag.sqlite` peer tables, and calls
`MeshState::load_from_dir(identity, peers, &data_dir/mesh)`. That loader
(`transport.rs:379-451`) verifies the commit marker, loads the seven
stores (`bridge_tree.json`, `claim_corroboration.json`,
`anonymous_events.json`, `membership_registry.json`,
`responder_acknowledgments.json`, `responder_subscriptions.json`,
`responder_inbox.json`), and starts empty for any missing file. A missing
marker is treated as a legacy/pre-marker directory and loads as before; a
present marker with a missing/mismatched file is refused as a torn set.
`verify_commit_marker` (`persistence.rs:115-145`) returns `Legacy` when
there is no marker and `TornSet` for a present marker with a
missing/unreadable/hash-mismatched file or an unsupported version;
`load_from_dir` propagates that error.
`MeshNodeAdapter::save` (`node.rs:93-101`) creates `<data-dir>/mesh/`
and calls `MeshState::save_to_dir`, which writes the seven files and a
commit marker last, with per-file BLAKE3 hashes. The save is not called
automatically: the `save_to_dir` doc says the crate does not call it on a
write, a timer, or shutdown, and the adapter's `save` is an explicit host
call.

The key gap is the caller. In the fetched `oag-mesh` tree, the only
callers of `MeshNodeAdapter::load`/`save` are the unit tests in
`node.rs:129-184` (and the persistence round-trip tests in
`transport.rs`); there is no `src/main.rs` or `[[bin]]` in the crate, so
the crate is a library. The `open-agent-graph` tree does not depend on
`oag-mesh` (the `OPEN_QUESTIONS.md` entry says so), so the core repo does
not invoke the adapter either. The adapter is production library code,
outside the test module, and it is the integration point an embedding
application can call; but the repository ships no runnable mesh-node
binary that calls `load`/`save`, and nothing triggers a save. The spec and
`OPEN_QUESTIONS.md` say the adapter closes the missing-caller gap and the
persistence layer "runs outside a test"; the accurate statement is that
the integration point exists and is outside the test module, but the
persistence is still host-embedding and not wired into a runnable
in-repo mesh node. The host must call `load` at startup and choose when
to `save`; a host that never saves loses the mesh stores on restart, and
there is no fsync, so a power loss can lose the last save.

## What is durable, rejected, and left behind

Durable:

- Search is read-only; a successful search does not change the log,
  sequence, or resolved set. The result reflects the log at the read
  lock's serialization point, but it is one store read, not a
  cross-store transaction.
- Prune removes events older than the cutoff and now-empty nonce
  buckets; the event log and sequence change when anything is removed.
  The removed events are gone from the in-memory log; a subsequent host
  save would persist the pruned set. The `resolved` set is not pruned.
- Persistence: `load` restores the seven stores from the marker-verified
  set (or legacy files), and `save` writes the seven files plus the
  marker. The adapter does not write the base project's identity, peer
  table, or database; it only reads them. The mesh's own stores live
  under `<data-dir>/mesh/`.

Rejected:

- Search does not reject an unauthenticated caller; there is no auth
  check. A malformed query string or filter is a query-deserialization
  failure handled by the extractor, not a data filter. A claim/offset
  past the end is not an error: the offset is clamped and the page is
  empty.
- Prune does not reject an unauthenticated caller; there is no auth
  check. A malformed JSON body is an extractor failure. A `before` that
  removes nothing is not an error; it returns `{"removed": 0}`. There
  is no confirmation or ownership check, so any caller can prune.
- The persistence loader refuses a present-but-torn marker set rather
  than loading a partial set; a missing marker is accepted as legacy.
  A corrupt/unparsable marker is treated as torn. The adapter does not
  auto-recover from a torn set; the host must handle the error.

Left behind / failure scenarios:

- An unauthenticated pruner can delete anonymous event history older
  than a chosen cutoff. The operation is not scoped to an operator,
  subscription, or nonce; it affects the whole log. If the cutoff is
  after an `AllClear`, the `AllClear` and older events may be removed
  while the `resolved` marker remains; later reports can remain hidden
  by a resolution marker whose triggering event is gone. If the cutoff
  is before the `AllClear`, the marker remains but the older reports are
  gone; the resolution state no longer has the reports that caused it.
  The removed events are not returned, so a caller cannot audit what was
  deleted from the response alone.
- Search pagination is not a stable cursor. The `events` order is the
  `HashMap` iteration order; new events or insertions can change the
  order, and `offset`/`limit` can skip or repeat events across requests.
  The `total` is a point-in-time count and can grow or shrink between
  pages. The API does not provide a sort key, cursor, or snapshot.
- A host that never calls `MeshNodeAdapter::save` loses the mesh stores
  on restart, including subscriptions, inboxes, and the anonymous log.
  A host that saves periodically can lose up to the last save; there is
  no fsync, so a power loss can lose the rename even after a successful
  save. A torn set is refused on load, but the host must decide whether
  to start empty or retry; the adapter returns a `PersistenceError`.
- The adapter is not invoked by the crate's library API by itself; an
  embedding application must call `load`/`save`. The repository has no
  mesh-node binary that does so, and the core repo does not depend on
  `oag-mesh`, so the persistence is not an automatic runtime path in the
  fetched source. The spec/OPEN_QUESTIONS "missing caller now exists"
  statement is accurate about the integration point, but not about a
  shipped binary that calls it.

## Evidence labels

- `Implemented`: the search/prune handlers, the `EventFilter` defaults,
  the clamping and total/offset behavior, the `HashMap` iteration order,
  the prune-before logic, the adapter's load/save, the seven-store
  commit-marker save/load, and the absence of a runnable in-repo caller.
  Source-level facts only; no target test or service was run.
- `Inferred`: that pagination can skip/repeat events because the order is
  the HashMap order and the log changes; that a pruned `AllClear` can
  leave a stale resolved marker hiding later reports; that the adapter is
  host-embedding rather than repo-shipped because no binary/caller exists;
  and that a host that never saves loses the stores. These follow from
  the code; no network, persistence, or load test was run.
- `Unknown`: whether an embedding host actually uses the adapter, when it
  saves, and whether its deployment has auth/rate limits; whether the
  project intends to ship a mesh-node binary outside these repos; and
  any deployment-level durability/fsync policy.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0362a | Search query/filter/defaults, handler, clamping, total/offset/limit, no auth/fan-out; `HashMap` iteration order | `oag-mesh/src/transport.rs:663-696`; `oag-mesh/src/anonymous_event.rs:90-94,420-427` |
| B-0362b | Prune request/handler; `prune_before` removes old events and empty buckets, not the resolved set; no automatic retention; unauthenticated | `oag-mesh/src/transport.rs:698-711`, `120-122`; `oag-mesh/src/anonymous_event.rs:462-481` |
| B-0362c | `MeshNodeAdapter::load`/`save` read the base identity/peers and write/read the seven stores; no automatic save; only unit-test callers in the fetched trees; no mesh binary or core dependency | `oag-mesh/src/node.rs:59-101`, `129-184`; `oag-mesh/src/transport.rs:321-451`; `oag-mesh/Cargo.toml` (library only) |
| B-0362d | Commit-marker verification: `Legacy` with no marker, `TornSet` for a present but inconsistent/unsupported marker; save writes the marker last; no automatic save | `oag-mesh/src/persistence.rs:1-12,64-145`; `oag-mesh/src/transport.rs:321-377` |

All source locations are at `oag-mesh`
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Verification: source
inspection only. No target test, server, or service was run.

## Change since the previously explained commit

Finding 0361 covered the responder inbox and claim-value GET surfaces and
the optional subscription/inbox persistence round-trip. This finding
covers the anonymous search/prune semantics and the actual persistence
trigger: the adapter is the caller-side integration point, but no
runnable path in the fetched trees calls it, and the crate does not save
automatically. No source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the distributed route-search fan-out and
amplification bounds in `crates/oag-mesh/src/transport.rs`
(`904-1059`), including the fan-out budget, the deliverability ordering,
and the node-wide route-search limiter. If that is closed, the next
candidate is the persistence call-site/automatic-save policy in the host
embedding and the `OPEN_QUESTIONS` fsync/durability entry.
