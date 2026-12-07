# 0360 — The unauthenticated `/sync/*` read surface exposes full local snapshots

Claim `B-0360`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
six read-only GET endpoints expose this node's local state without
authentication or application-level pagination/rate limits on the full
snapshots: `/sync/heads` (instance ID plus per-store sequence numbers),
`/sync/bridge-tree` (the whole bridge tree), `/sync/claim-corroboration`
(the whole claim report list), `/sync/membership-registry` (the whole
attestation set), `/sync/anonymous-events` (the whole anonymous event log,
including its `resolved` set and all events), and
`/sync/responder-acknowledgments` (the whole acknowledgment log). They
are the data source for `pull_and_merge`; the pull path treats the
response as the peer's verified state and merges it without re-checking
signature/PoW (finding 0358). The anonymous search endpoint is the one
read endpoint with a filter and pagination, and it hides resolved nonces
by default; the full sync snapshot does not. The code does not label the
snapshots private or rate-limit them. Anyone who can reach the listen
address can read the full local stores, subject only to any deployment
boundary outside this crate.

## Why it matters

A developer may see the `/sync/*` routes and assume they are internal
anti-entropy plumbing. The router has no authentication or TLS layer
(finding 0356); the handlers are plain `GET`s that serialize whole
stores. The heads endpoint is cheap but reveals the node's instance ID
and per-store versions, and a store change forces a full pull. The four
full snapshots can be much larger: they expose bridge topology and peer
IDs, claim reporters/clusters/value hashes, membership subjects/attesters,
the entire anonymous event log (including resolved events and the
resolved set), and responder peer IDs/activity. The anonymous event log
is the most privacy-sensitive: the design strips reporter identity, but
the snapshot still exposes event IDs, coarse locations, rounded times,
event kinds/severities, corroboration nonces, and the resolved set; the
default search endpoint hides resolved nonces, while the sync snapshot
does not. The responder and claim snapshots expose peer IDs that the
anonymous log does not. The read surface is also the trust input for
pull: a malicious or compromised peer can serve a crafted snapshot, and
the merge's trust note (finding 0358) accepts it. The application code
does not cap the snapshot size or rate-limit these GETs; the search
endpoint does paginate, but the full snapshots do not.

## Order of behavior

### The routes and the no-auth scope

The router (`transport.rs:454-498`) registers the six sync GETs directly:

- `/oag-mesh/v1/sync/heads` — `get_sync_heads`
- `/oag-mesh/v1/sync/bridge-tree` — `get_bridge_tree_snapshot`
- `/oag-mesh/v1/sync/claim-corroboration` — `get_claim_corroboration_snapshot`
- `/oag-mesh/v1/sync/membership-registry` — `get_membership_registry_snapshot`
- `/oag-mesh/v1/sync/anonymous-events` — `get_anonymous_event_log_snapshot`
- `/oag-mesh/v1/sync/responder-acknowledgments` — `get_responder_acknowledgment_snapshot`

`run` (`transport.rs:503-507`) binds a TCP listener and serves that
router. The router has no authentication, TLS, or rate-limit middleware
(finding 0356). The sync handlers are read-only: they acquire a read
lock, call the store's `snapshot()`/sequence accessors, and return
`Json`. The adjacent `search_anonymous_events` doc says the same
node-local-only, no-auth scope as every other GET endpoint and that
anyone who can reach the listen address can run a search
(`transport.rs:673-681`); the prune handler says the same
(`698-711`). The sync handlers' doc comments say "Read-only" and describe
them as the pull side of anti-entropy (`1203-1249`), not as private or
authenticated.

### What each endpoint returns

| Endpoint | Handler | Data exposed |
| --- | --- | --- |
| `/sync/heads` | `transport.rs:1203-1216` | `StoreHeads { instance_id, bridge_tree, claim_corroboration, membership_registry, anonymous_events, responder_acknowledgments }`: the node's instance ID and five monotonic per-store sequence numbers |
| `/sync/bridge-tree` | `transport.rs:1218-1224` | `MeshTree::snapshot()`: every `(mesh_group, member)` edge and its set of declaring peer IDs (`bridge.rs:506-510`) |
| `/sync/claim-corroboration` | `transport.rs:1226-1230` | `ClaimCorroboration::snapshot()`: every claim ID and every `RecordedReport`—reporter peer ID, self-asserted reporter cluster, and observed value hash (`corroboration.rs:487-502`, `552-565`) |
| `/sync/membership-registry` | `transport.rs:1232-1236` | `MembershipRegistry::snapshot()`: every `(cluster, subject peer ID)` entry and its set of attester peer IDs (`membership.rs:333-342`, `401-405`) |
| `/sync/anonymous-events` | `transport.rs:1238-1243` | The whole `AnonymousEventLog`, serialized directly: the nonce-to-events map, every event (`event_id`, kind/severity, rounded `observed_at`, coarse location, `corroboration_nonce`), the `resolved` set, and the log sequence (`anonymous_event.rs:201-216`, `340-350`) |
| `/sync/responder-acknowledgments` | `transport.rs:1245-1249` | `ResponderAcknowledgmentLog::snapshot()`: every nonce and every responder's `{responder_peer_id, active, acknowledged_at}` (`responder.rs:221-236`, `282-295`) |

The `/sync/anonymous-events` handler serializes the whole log object
rather than a filtered view. That means it includes resolved nonces and
their events, whereas `GET /anonymous-event/search` defaults to
`include_resolved=false` and paginates with clamped `limit`/`offset`
(`transport.rs:673-696`; `anonymous_event.rs:90-94`, `420-427`). The
full snapshot is the pull input; the search endpoint is the narrow
responder-facing read. The two expose different amounts.

### The pull path uses these responses

`pull_and_merge` (`transport.rs:1527-1566`) pulls heads, identifies
changed stores, and calls the five pull functions for the changed stores
(`pull_changed_stores`, `1633-1694`): `pull_bridge_tree`,
`pull_claim_corroboration`, `pull_membership_registry`,
`pull_anonymous_events`, and `pull_responder_acknowledgments`. Those
functions (`1824-1888`) send `GET` to the corresponding
`/sync/*` URL, require a success status, and deserialize the JSON. The
pull path then merges the snapshots/log without re-checking signatures or
PoW (the trust note in 0358). The read endpoint does not sign its
response or identify the caller; the merge's trust is in the source peer
and the static peer list, not in the read response.

### What the surface does not do

- It does not authenticate the caller, check a token/header, or scope the
  response to a peer/tenant. Any process that can reach the listen
  address can read the full local stores.
- The full snapshots do not paginate or cap entries. The search endpoint
  does; the sync snapshots do not. The application code adds no
  response-size cap or rate limit to the full-sync GETs; the search
  endpoint's limit/offset clamp is the only page-size bound in this
  read family. The push paths have PoW/rate-limit checks; these read
  routes do not share them.
- It does not hide resolved anonymous events. The full anonymous log
  includes the `resolved` set and all events, including resolved ones;
  the default search hides resolved nonces.
- It does not distinguish a puller from a third party. The same response
  serves a trusted peer's anti-entropy pull and any unauthenticated
  reader.
- It does not re-verify or sign the response. The pull path's merge
  treats the JSON as the peer's state (0358/0359).

## What is durable, rejected, and left behind

Durable:

- The read handlers do not mutate state. They take read locks and return
  serialized data; a successful read does not change the store, sequence,
  or resolved set.
- The data exposed is whatever the node holds locally at that moment.
  The full snapshots are consistent with the read lock at the point of
  serialization, but they are not a transactional cross-store snapshot:
  each store is read separately, and the pull path can combine responses
  from different moments. The heads endpoint is a cheap first step, not a
  guarantee that the subsequent full responses match the same instant.

Rejected:

- The read endpoints do not reject an unauthenticated caller; there is no
  auth check to fail. A malformed HTTP request or unsupported method is
  handled by the framework/router, not by an application auth policy.
- The search endpoint does reject/filter by its query semantics and
  clamps `limit`/`offset`; the sync snapshots have no such query
  semantics. A malformed query on the search endpoint is a deserialization
  failure handled by the extractor, not a data filter.
- A poisoned store lock would make the handler's `.read().unwrap()`
  panic rather than return a JSON error. That is a failure mode of the
  shown code; the handlers do not catch lock poisoning.

Left behind / failure scenarios:

- An unauthenticated reader can obtain the full local stores, including
  resolved anonymous events, responder peer IDs, claim reporters/clusters,
  and bridge topology. The exposure is limited by what the node stores
  and by any network/deployment boundary outside the crate; the
  application code adds no per-caller scoping or rate limit.
- A large store can produce a large response and serialization cost for
  the server and the client. The application does not cap the snapshot
  size or rate-limit these GETs; the HTTP layer or a deployment proxy
  may, but that is outside the shown code. Whether a deployment has such
  a boundary is `Unknown`.
- The pull path can accept a crafted snapshot from a malicious/compromised
  peer and merge it according to the merge rules (0358/0359). The read
  endpoint itself does not authenticate the peer or sign the response;
  the trust is the static peer list and the peer's prior verification.
- The `/sync/anonymous-events` snapshot exposes resolved events and the
  resolved set, so a puller or third party sees resolution state that
  the default search would hide. The responder and claim snapshots
  expose peer IDs that the anonymous log does not. The search endpoint
  and the full snapshot are therefore not interchangeable for privacy.
- A failed/partial pull leaves the local store as it was for that store
  if the merge did not run; if the merge partially applied, the merge's
  own idempotence/dedup rules (0357/0358/0359) determine the residual
  state. The read endpoint itself has no write to roll back.

## Evidence labels

- `Implemented`: the route registrations, handlers, snapshot shapes, the
  no-auth/no-middleware router, the full-snapshot/no-pagination behavior,
  the pull functions, and the search/prune doc scope. Source-level facts
  only; no target test, server, or service was run.
- `Inferred`: that the full snapshots expose the data listed and that an
  unauthenticated reader can obtain it; that the resolved events and
  responder/claim peer IDs are more exposed than the default search
  suggests; and that the absence of an application-level size/rate limit
  is a resource consideration. These follow from the handlers/routes; no
  network test or load test was run.
- `Unknown`: whether the deployment puts TLS, an authenticating proxy, a
  network ACL, or response-size/rate limits in front of the listen
  address; whether the snapshots are considered sensitive by the
  project's deployment; and any HTTP-client/server default limits not
  shown here.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0360a | Router/run: plain axum, no auth/TLS/rate-limit middleware; sync GET routes registered | `oag-mesh/src/transport.rs:454-507` |
| B-0360b | Sync handlers: read locks, `snapshot()`/sequence accessors, direct `Json`; full snapshots, no pagination | `oag-mesh/src/transport.rs:1203-1249` |
| B-0360c | Snapshot shapes: bridge edges/peer IDs; claim reports/reporter cluster/value hash; membership attesters; anonymous events/resolved/sequence; responder acks | `oag-mesh/src/bridge.rs:506-510`, `corroboration.rs:487-502,552-565`, `membership.rs:333-342,401-405`, `anonymous_event.rs:201-216,340-350`, `responder.rs:221-236,282-295` |
| B-0360d | Search endpoint: filter/pagination, hides resolved by default, same no-auth scope; full sync log does not filter | `oag-mesh/src/transport.rs:673-711`; `oag-mesh/src/anonymous_event.rs:90-94,420-427` |
| B-0360e | Pull path: `pull_and_merge` and the five pull functions call these `/sync/*` endpoints; merge trusts the response without re-verification | `oag-mesh/src/transport.rs:1527-1694`, `1824-1888` |

All source locations are at `oag-mesh`
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Verification: source
inspection only. No target test, server, or service was run.

## Change since the previously explained commit

Finding 0356 established that the GET/sync endpoints are unauthenticated
and node-local; 0357/0358/0359 covered push dedup, merge trust, and the
responder merge. This finding details the sync read surface itself: what
each `/sync/*` endpoint returns, that the full snapshots include resolved
anonymous events and peer IDs, that the search endpoint is the only
filtered/paginated read, and that the application code does not cap or
rate-limit the full snapshots. No source head moved; the revision table
is unchanged.

## Next investigation

Named next file/symbol: the unauthenticated responder
subscription/inbox and claim-value GET surfaces in
`crates/oag-mesh/src/transport.rs` (`724-753`, `1131+`), including what
the responder inbox drains and whether the opaque subscription ID is the
only access factor, and the claim-value `best`/`best-cross-checked`/
`best-fully-cross-checked` responses and their cross-check scope.