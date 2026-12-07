# 0371 — Sync apply order, the 1000-event page, fork blocking, and the missing actor dependency

Claim `B-0371`: the normal sync path is pull-only. `SyncService::sync_with_peer`
fetches `hello`, learns/adds the peer and discovers transitive peers,
takes a snapshot of local heads, then iterates the remote's
`hello.heads` **HashMap** in its own iteration order (not sorted, not
the remote's order, not dependency-aware). For each origin it fetches
`local_seq+1..remote_seq` from `GET /events/{origin}`, which the server
caps at 1000 events and returns ordered by sequence; the client ingests
each event in that returned order. A `Forked` or per-event `Err` breaks
that origin's inner loop, increments/counts the outcome, records the
error, and the outer loop continues with the next origin; the next tick
retries from the local head. A fork does not advance the origin head, so
the same fork point is retried each tick, the `peer_forks` evidence row
is not duplicated (`INSERT OR IGNORE` on `(peer_id, sequence)`), and the
sync never advances past the fork. There is no fork resolution or
merge in this path. The same ordering has an actor-dependency failure
mode: the projector/repo require actor rows for assertions and the
other actor-naming events, but the sync loop neither pre-creates actors
nor reorders or defers across origins. If an actor declaration is in a
different origin processed after the assertion, or later in the same
origin's sequence, the assertion fails a foreign key, the inner loop
breaks, and the origin can stall at that event; the next tick may
succeed if the actor is now present/processed earlier, but there is no
in-call retry or dependency queue. The push endpoint (`POST /events`)
is a separate protocol-completeness path: it processes the submitted
batch in body order, skips (does not break on) `AlreadyKnown`/`Forked`/
`Err`, and does not fetch keys or dependencies; the gossip loop does
not use it.

## Why it matters

A developer may assume sync applies events in a safe global order. It
does not. The only guaranteed order is ascending sequence within one
origin; across origins, the client's `HashMap` iteration order decides
which origin is processed first. That is enough for the common case
where an actor declaration and the assertions that use it are in the
same origin and the actor declaration precedes them in sequence. It is
not enough when the actor declaration is in another origin, or when a
single chain contains an assertion before its actor declaration. The
foreign keys from 0370 turn the resulting ordering problem into a
hard per-event failure, which the pull loop contains by breaking the
inner loop but does not repair: it retries the same page and, for a
same-origin later actor, never reaches the actor. Forks are similar:
the loop records evidence and stops at the fork point, but there is no
merge/resolution step, so a forked origin is parked at the fork until
something outside this path advances it.

## Order of behavior

### The pull loop: `sync_with_peer`

`crates/oag-sync/src/service.rs:349-459`:

1. `GET hello`. Parse the remote peer id and public key; require the
   key to derive to the claimed id; upsert the peer and address; write
   the remote's claimed heads into `replication_known_heads`.
2. `discover_peers(addr)` before the event loop, so keys/addresses for
   transitive origins can be learned in the same pass (the comment at
   `389-394`). Discovery adds peers/addresses; it does not add
   origins to the `hello.heads` snapshot being iterated.
3. `local_heads()` from `event_origins` (the local contiguous head per
   origin) is taken once before the origin loop.
4. For each `(origin_hex, remote_seq)` in `hello.heads`:
   - decode the origin; skip if the federation policy/trust refuses
     it (`federation_allows`);
   - `local_seq` from the snapshot; skip if `remote_seq <= local_seq`;
   - choose the verifying key: the remote peer's key from `hello` if
     the origin is the remote peer itself, otherwise the key in the
     local `peers` table. If the key is unknown, `continue` — that
     origin is not fetched this pass;
   - `GET /events/{origin}?from=local_seq+1&to=remote_seq`. On a
     fetch error, record it in `summary.errors`, apply the peer's
     rate-limit backoff, and `continue` to the next origin;
   - for each `signed` in the returned `events.events`, in the
     returned order, call `ingest_remote_event` with the origin key and
     `received_at = now`.
     - `Applied` increments `summary.applied`;
     - `AlreadyKnown` increments `summary.already_known`;
     - `Forked` increments `summary.forks`, breaks the inner loop;
     - `Err` pushes `{origin}@{seq}: {error}` and breaks the inner
       loop.
   - the outer loop continues with the next origin after an inner
     break; it does not rewind or retry the failed origin in the same
     call.
5. `observe_sync_outcome` updates the local tensor pad from
   applied/known/forks/errors (best-effort; a tensor-pad failure is
   ignored), then returns the `SyncSummary`.

The per-event `Err` is not a whole-`sync_with_peer` error: the function
still returns `Ok(summary)` unless a pre-loop step fails. The gossip
loop logs a summary when `applied > 0 || !summary.errors.is_empty()`;
forks alone (with no applied events and no errors) may not be logged,
but the tensor-pad signal includes them. `record_sync_error` is only
called when `sync_with_peer` returns `Err` (a whole attempt), not for
per-event `Err`/forks; `OPEN_QUESTIONS.md:141-144` explicitly leaves
per-event failure accounting open.

### The pull endpoint: `get_events` and `list_range`

`crates/oag-sync/src/server.rs:82-107` and
`crates/oag-storage/src/repo/events.rs:185-201`:

- The route is `GET /oag/sync/v1/events/{origin}?from=&to=`.
  `range.to < range.from` is a 400. The server clamps `to` to
  `from + MAX_EVENTS_PER_FETCH - 1`, where `MAX_EVENTS_PER_FETCH` is
  1000 (`server.rs:80,92`). So one response can carry at most 1000
  events, even if the client asks for a larger range.
- `list_range` selects
  `WHERE origin_peer_id = ? AND sequence BETWEEN ? AND ? ORDER BY
  sequence` (`events.rs:193-200`): ascending sequence within the
  origin. It returns the rows; the handler deserializes each
  `canonical_payload` into a `SignedEvent`. A malformed stored payload
  makes the whole handler return 500 (the `collect::<Result<...>>`
  at `server.rs:101-105`).
- There is no pagination metadata in `EventsResponse`; the client
  receives a plain `Vec<SignedEvent>` and does not loop to fetch the
  remainder of the requested range. The next sync tick uses the
  advanced local head to fetch the next page. If the ingest stops at
  a fork/error, the local head is before that event, so the next tick
  re-fetches from there, re-processes the already-known prefix as
  `AlreadyKnown`, and hits the same fork/error again.

The client's `SyncClient::fetch_events` (`client.rs:191-200`) is a thin
GET with the 4 MiB response cap and the 429/`Retry-After` handling; it
does not know the 1000-event server cap and does not page. The
`hello`/`heads` responses use `HashMap<String,u64>` (`wire.rs:20,26`);
the client deserializes into a new `HashMap` and iterates it. There is
no sort and no origin priority.

### The push endpoint: `post_events`

`crates/oag-sync/src/server.rs:122-169`:

- Accepts `POST /oag/sync/v1/events` with up to 1000 events
  (`MAX_EVENTS_PER_PUSH`, `server.rs:114,126`).
- For each event in the submitted body order: parse the origin id,
  check `federation_allows`, look up the origin's public key in the
  local `peers` table; if the key is unknown, skip the event without
  fetching it. Then call `ingest_remote_event`.
- `Applied` increments `applied`; `AlreadyKnown`, `Forked`, and `Err`
  all increment `skipped`. It does not break on any of them and does
  not retry skipped events. It returns `{"applied": N, "skipped": M}`
  without per-event reasons.
- The comment at `server.rs:116-121` says this endpoint is kept for
  protocol completeness; the gossip loop and the milestone's tests use
  pull as primary. The `SyncClient` has no push method (only
  `fetch_events`, `hello`, `heads`, `fetch_peers`, presence/cluster
  sends), so the normal gossip loop does not use `post_events`. The
  push path is for an external pusher/tests and relies on the pusher
  already knowing the origin keys and ordering.

### Fork handling

`ingest_remote_event` (`oag-events/src/ingest.rs:88-121`) is the
authority for a fork:

- If `find_event_id_at(origin, sequence)` returns the same event id,
  the ingest is `AlreadyKnown` (no projection, no head advance).
- If it returns a different event id, the ingest upserts the peer,
  calls `record_fork` with the existing/incoming ids, the received
  time, and the incoming signed JSON, calls `mark_forked`, commits,
  and returns `Forked { existing, incoming }`. Neither event is
  projected and the origin head is not advanced.
- `record_fork` (`oag-storage/src/repo/peers.rs:138-161`) is
  `INSERT OR IGNORE INTO peer_forks (...)`, with the primary key
  `(peer_id, sequence)` (`0002_peers.sql:22-29`). A repeated detection
  at the same `(peer_id, sequence)` is ignored; the evidence row is
  not duplicated. The table's `event_b_signed_json` column was added
  by migration `0007_fork_evidence.sql` so the rejected event's full
  signed JSON is retained; the bare ids alone were previously "evidence
  in name only" (`OPEN_QUESTIONS.md:431-440`). `mark_forked` sets
  `peers.forked = 1` (`peers.rs:127-136`).

The sync loop's fork behavior is then:

- `summary.forks += 1`; the inner loop breaks; the outer loop
  continues with the next origin. The failed origin's head is still
  at the sequence before the fork, so the next tick requests the same
  range starting at the fork sequence.
- The next tick sees the same incoming event at the same sequence,
  `ingest_remote_event` returns `Forked` again, `record_fork` is
  ignored by its PK, `mark_forked` re-sets the flag, the fork count
  increments, and the loop breaks again. It never fetches the
  sequences after the fork from that origin, and there is no merge or
  resolution call in `sync_with_peer`.
- The evidence is viewable with `oag peer forks <peer_id>`
  (`oag-cli/src/commands.rs:237-259`), which prints the sequence, both
  event ids, `detected_at`, and the stored `event_b_signed_json`. The
  inspected tree has that read-only command; no `oag peer fork
  resolve`/merge command was found. The `peer_forks` row is evidence;
  the sync loop does not consume or clear it.
- `peers.forked` feeds `compute_trust` -> `trust_score`, which returns
  `0.0` immediately for a forked peer (`trust.rs:69-83,113-141`).
  `federation_allows` compares that score to the service's
  `minimum_trust`; the default is `0.0` (`service.rs:119`), and only
  ephemeral mode sets a nonzero threshold (`service.rs:63-66`,
  `trust.rs:33-39`). With the default, the fork does not by itself
  skip the origin; with a nonzero minimum trust, a forked origin is
  refused by `federation_allows` before the fetch (unless the
  same-cluster exception applies). The sync loop does not clear the
  forked flag.

### The actor dependency

The projector/repo behavior from 0370 is the precondition: `assertions`,
`observations`, `assertion_disputes`, `assertion_retractions`,
`assertion_supersessions`, and `actor_keys` have foreign keys to
`actors`; the projector creates subject/object nodes and edges but not
actors, and it does not check the actor before these inserts. An
undeclared actor therefore fails the foreign key and rolls back the
ingest transaction.

The sync loop has no actor pre-creation, no dependency lookup, and no
reordering/deferral:

- Within an origin, `list_range` returns ascending sequence. If the
  actor declaration is in the same origin and has a lower sequence,
  it is applied before the assertion and the assertion succeeds. If
  the actor declaration is later in the same origin, the pull hits
  the assertion first, breaks on the foreign-key error, does not
  fetch the later actor in that tick, and the origin head stays
  before the assertion. The next tick repeats the same request and the
  same failure; the later actor is never reached through this loop,
  so that origin is stuck at the assertion even though the actor
  declaration exists later in the chain.
- If the actor declaration is in a different origin, the outcome
  depends on whether that origin is processed before the assertion
  origin in the client's `HashMap` iteration. If before, the actor is
  applied and the assertion succeeds. If after, the assertion fails,
  the inner loop breaks, and the outer loop may process the actor
  origin later in the same call or in a later tick. The next tick
  retries from the assertion's sequence; if the actor is now present
  (or is processed earlier in the next map order), the assertion can
  succeed. There is no in-call retry, no deferred queue, and no
  guarantee that the actor origin is processed first. The only
  guaranteed order is ascending sequence within an origin.
- If the actor declaration is in an origin that is not in this
  remote's `hello.heads`, this peer will not fetch it in this pass.
  `discover_peers` may learn the origin/key/address for future
  passes, but it does not add the origin to the current heads
  snapshot. A different peer/relay that has the declaration, or a
  later tick where the remote advertises it, is needed.

The `hello.heads` map is a `HashMap`; the server serializes it and the
client deserializes into a new `HashMap`. The iteration order is not
the remote's advertised order, not sorted by origin id or sequence,
and not a documented contract; the only order guarantee is the
per-origin `ORDER BY sequence` in `list_range`. This is why the
actor outcome is timing/map-order dependent rather than a deterministic
"actor first" rule. The finding does not execute a two-origin sync, so
the exact observed stall is `Inferred` from the code; the individual
mechanisms (FK, break, no head advance, no retry, HashMap iteration)
are `Implemented`.

## What is durable, rejected, and left behind

Durable and committed:

- An applied remote event writes the event row, projection, and origin
  head in one ingest transaction; a successful `AlreadyKnown` commits
  an empty transaction. A fork commits the `peer_forks` evidence row
  (once per peer/sequence) and sets `peers.forked = 1`, but neither
  conflicting event is projected and the origin head does not move.
- A pull page's successful prefix is committed event by event as each
  ingest returns `Applied`; a failing event rolls back only its own
  transaction, so the earlier events in the page remain applied and
  the origin head is past them. The failing event and the remainder
  of the page are not applied in that tick. A fork at sequence S
  leaves the head at S-1; the conflicting S is not applied.
- The tensor pad is updated best-effort after the summary; a failure
  there is ignored and does not affect the sync.

Rejected / skipped / not advanced:

- `Forked`: no projection, no head advance; evidence + forked flag;
  the inner loop breaks. The next tick retries the same fork point and
  re-counts the fork; the evidence row is not duplicated. The origin
  cannot move past the fork through this loop.
- Per-event `Err` (including the actor foreign key): the failing
  ingest transaction rolls back; the sync records
  `{origin}@{seq}: {error}` in `summary.errors` and breaks the inner
  loop; the outer loop continues with other origins. The failing
  origin head does not advance, so the next tick retries the same
  point and the already-applied prefix. The push endpoint instead
  counts the error as `skipped` and continues with the next submitted
  event, but it does not retry the skipped event.
- Unknown origin key: the origin is skipped entirely in the pull loop
  (`continue`), with no fetch; the push endpoint skips the event. This
  is not a fork/error and is not counted as either in the summary.
- `remote_seq <= local_seq`: the origin is skipped. A fetch error is
  recorded and the origin continues to the next; a whole pre-loop
  failure returns `Err` and is counted by `record_sync_error`.
- The 1000-event server cap: a larger range is split across ticks,
  not within one `sync_with_peer` call. The client does not page; the
  next tick uses the advanced local head. If the ingest stops at a
  fork/error, the cap is irrelevant to the retry point because the
  head is behind the failure.

Left behind / not resolved:

- A fork leaves both conflicting events on their respective chains,
  the `peer_forks` evidence row, and the forked flag. The local origin
  head is parked before the fork; later events on either side are not
  pulled through this loop. `oag peer forks` exposes the evidence;
  no resolver/merge command was found in the inspected tree. The
  `peers.forked` flag can zero trust under a nonzero minimum-trust
  policy, but it does not by itself clear or resolve the fork.
- A per-event actor FK failure leaves the prefix applied and the
  failing/remaining events unapplied. If the actor declaration is
  later in the same origin, the loop cannot reach it; if it is in a
  different origin processed later, the next tick may recover. The
  `summary.errors` entry is diagnostic; it is not retried within the
  call and is not counted by `peer_sync_errors` (only whole-attempt
  `Err` is). `OPEN_QUESTIONS.md:141-144` leaves per-event failure
  accounting open.

## Evidence labels

- `Implemented`: the pull loop order and per-origin range/page handling,
  the 1000-event server clamp and `ORDER BY sequence`, the
  `AlreadyKnown`/`Forked`/`Err` break/count/continue behavior, the
  push path's skip-continue behavior and lack of key/dependency
  fetching, the fork evidence table/PK/`INSERT OR IGNORE`, the
  `peers.forked` flag, the trust hard floor, the `oag peer forks`
  read-only command, the tensor-pad/observability wiring, and the
  absence of a resolver call in the sync loop. Source-level facts
  only; no target test, server, or client was run.
- `Inferred`: that a same-origin actor declaration after the assertion
  causes a persistent stall at the assertion (the FK, the sequence
  order, the break, and the absent head advance imply it; not
  executed); that a different-origin actor declaration succeeds or
  fails depending on the client's `HashMap` order/tick timing; and
  that the normal local graph can or cannot produce such a chain
  (the sync exposure is clear; whether normal local operation does
  is not established by this reading).
- `Unknown`: whether any local command/import path resolves or merges
  a fork outside the sync loop; whether the protocol intends origin
  processing order to matter; whether the actor-dependency ordering
  is a known limitation or should be handled by dependency-aware
  sync; whether per-event failures should be counted/retried
  (`OPEN_QUESTIONS.md:141-144` says open); and whether the push
  endpoint's skip-continue behavior is intended or an
  implementation choice. The finding does not claim the sync layer
  has a resolver it does not show.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0371a | Pull loop: hello, key lookup, per-origin range, 1000 cap, break/continue, summary, tensor pad; push path skip-continue | `oag-sync/src/service.rs:349-459`; `oag-sync/src/server.rs:82-169`; `oag-sync/src/client.rs:191-200` |
| B-0371b | Fork evidence, `peers.forked`, trust hard floor, read-only CLI, no resolver in sync | `oag-events/src/ingest.rs:88-121`; `oag-storage/src/repo/peers.rs:127-161`; `0002_peers.sql:22-29`; `0007_fork_evidence.sql`; `oag-sync/src/trust.rs:69-83,113-141`; `oag-cli/src/commands.rs:237-259`; `OPEN_QUESTIONS.md:431-440` |
| B-0371c | Ordering/wire types and the per-origin sequence guarantee; no sort/resolver | `oag-sync/src/wire.rs:9-34`; `oag-storage/src/repo/events.rs:185-201`; `oag-sync/src/service.rs:396-454` |
| B-0371d | Actor FK/no-auto-create dependency from the repo/projector; per-event error accounting open | findings 0370; `oag-sync/src/service.rs:186-193`; `OPEN_QUESTIONS.md:141-144` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0370 documented the repo write functions and the actor
foreign-key/no-auto-create dependency. This finding closes the sync
apply side: the pull-only order, the 1000-event page, the
`Forked`/`Err` break and next-tick retry, the fork evidence and
missing resolution, the push path's skip-continue behavior, and the
actor-dependency stall/recovery conditions. No source head moved; the
revision table is unchanged.

## Next investigation

Named next file/symbol: fork resolution/merge (find whether any
command, CLI/API, or background path can advance past a
`peer_forks` row or merge the two chains; the only fork command found
is the read-only `oag peer forks`), then the protocol/spec text on
actor-key re-add and duplicate semantics, to separate code behavior
from intended policy.
