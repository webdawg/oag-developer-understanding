# 0404 — The dream log: bounded in-memory answered requests, the exact record point, and no persistence or wire query

**Claim.** `Engine::handle` records every answered request as a clone in
`DreamLog`, a per-engine in-memory ring with both a 1,000-entry cap and an
8 MiB serialized-size cap. `record` pushes the newest request, caches its
serialized size, and evicts from the front until both caps hold. The log is
not used for routing or the pad; it is an observation/debug record of answered
requests. Only answered requests are recorded: `handle` adds the node's
contribution, resolves, and if the resolver returns `Some` it sets the answer,
records the mutated request, and returns `Answered`; if the resolver returns
`None` it checks the hop budget after the resolver attempt and routes or returns
`TooManyHops`/`NoRoute` without recording. Queries are `dreams()` (oldest
first), `for_target` (exact JSON target equality), `for_node` (any
contribution with the matching node ID), `last` (most recently recorded),
`len`, `is_empty`, and `bytes`. The log is per-engine and in-memory only; a
restart forgets it. There is no persistence and no wire/API query; the
socket/adapter has no dream endpoint. The `Engine.dreams` field is public, so
Rust callers can read or replace it; tests use `DreamLog::with_bounds` to
exercise eviction. A single entry larger than the byte cap is evicted along
with the older entries, leaving the log empty; the log does not reject the
answer, only retention. A serialization failure is cached as size 0, so the
byte cap cannot account for that entry; the count cap still bounds the log.
The dream log does not verify or store transfer receipts: it stores the
resolved answer and the contribution chain, so a peer-fetched answer has no
receipt attached (the resolver drops the receipt, per 0403).

## Why it matters

A developer needs to know what the node remembers after answering, how much
and for how long, what queries exist, and that the log is not a transfer
record or a persisted audit. The log is bounded because any caller that can
make the node answer can otherwise grow it with caller-controlled JSON and a
long contribution chain: the count cap alone is insufficient because a single
request can be up to the carrier's 16 MiB message maximum, while the default
byte cap is 8 MiB. The log is an operational memory bound, not a security
boundary. The exact record point matters: it is after the node's contribution
and the resolver answer, before the return, and the stored request is the
mutated request, not the original. The log is not a routing input and does not
affect the pad. The absence of a wire query means a remote responder cannot
ask the node what it has answered; only in-process Rust code holding the
`Engine` can read the log.

## The log

`DreamEntry` (`engine.rs:94-98`) is a private struct with the stored `Request`
and a cached `size: usize`; the size is the serialized request length computed
at record time, not the TCP-framed message length. `DreamLog`
(`:114-120`) is a public struct with a `VecDeque<DreamEntry>` (oldest at the
front, newest at the back), `max_entries`, `max_bytes`, and `current_bytes`.
The defaults are `DEFAULT_DREAM_LOG_MAX_ENTRIES = 1_000` (`:80`) and
`DEFAULT_DREAM_LOG_MAX_BYTES = 8 * 1024 * 1024` (8 MiB, `:88`).
`DreamLog::new` uses those defaults (`:128-131`); `with_bounds(max_entries,
max_bytes)` exists for a different deployment trade-off or a cheap test
(`:133-142`). The `Engine` starts with `DreamLog::new()` in
`with_source` (`:498`); the tests replace the public `engine.dreams` field with
`DreamLog::with_bounds` to exercise eviction (`:611-666`).

`DreamLog::record` (`:144-149`) does:

1. Serialize the request with `serde_json::to_vec`; the size is the vector
   length, or `0` if serialization fails (`unwrap_or(0)`).
2. Add the size to `current_bytes`.
3. Push a `DreamEntry { request, size }` to the back.
4. Call `evict`.

`evict` (`:151-157`) pops from the front while
`current_bytes > max_bytes || dreams.len() > max_entries`, subtracting each
popped entry's cached size. It does not special-case the newest entry. The
result is a FIFO ring bounded by both caps: the newest entry is retained when
it fits, and the oldest are dropped first. If the newest entry alone is larger
than `max_bytes`, the loop continues past the older entries and pops the new
one too, leaving the log empty. The source test
`a_single_entry_larger_than_the_budget_is_not_retained` (`:653-667`) uses an
8-byte budget and a 1,024-character payload and asserts the log is empty. The
count-only test (`:606-631`) uses a 2-entry cap and three requests and expects
the two most recent (`req-2`, `req-3`). The byte-cap test (`:633-651`) uses a
64-byte budget and five 256-character payloads and asserts the retained bytes
are at most 64 and the count is below five. These are source tests, inspected
not executed.

The stored request is the mutated request after the node's contribution and
answer: `handle` pushes the node's `Contribution`, sets `request.answer`,
then records `request.clone()` (`:517-533`). The log therefore includes the
node's own contribution, the full contribution chain gathered so far, the
target/payload, and the answer. It does not store the original request before
the contribution, the resolver input separately, or the raw TCP framing. The
log does not deduplicate by `id`: recording the same request twice stores two
entries, and the count cap can evict one. There is no timestamp or sequence
field; `last` means the most recently recorded entry, not the latest by wall
clock. There is no query by ID, answer, prefix, or time.

## The exact record point in `Engine::handle`

`Engine::handle` (`engine.rs:517-558`) is the only place that records a dream
(`self.dreams.record` appears only at `:532`). In order:

1. Draw `value` from `self.source.next()`.
2. Compute `previous` from the last existing contribution's
   `chain_value()`, falling back to `genesis_previous()` if the last
   contribution is absent or its chain value cannot be decoded (`:518-523`).
3. Push a new `Contribution { node_id, value, previous }`
   (`:524-528`). The log is not consulted here; this happens before the
   resolver.
4. Call `resolver.resolve(&Target::infer(&request.target), &request.payload)`
   (`:530`). The resolver is the same composite/inference path documented in
   0402.
5. If it returns `Some(answer)`, set `request.answer = Some(answer)`,
   record a clone of the now-mutated request, and return
   `HandleOutcome::Answered` (`:530-534`). This is the only recording point.
6. If it returns `None`, compute the routing seed from the last contribution,
   then check `request.contributions.len() >= MAX_ROUTE_HOPS` (64)
   (`:536-546`). The check is deliberately after the resolver attempt: a node
   that can answer at the hop budget still answers and records; a node that
   cannot answer at the budget returns `TooManyHops` without recording. Then
   `route` returns `RouteTo(next)` or `NoRoute`; neither path records.

So the log is a log of **answered** requests, not a general request log. A
request routed onward is not a dream at this node; the receiving node may
record its own answer. A request that hits the hop budget without an answer
is not a dream. A request that answers at the budget is a dream. The log does
not affect the answer, the pad, or the routing decision; `observe_hop` is the
pad-learning path, and the dream log is not consulted by it.

## Queries and visibility

- `dreams()` (`:159-162`) returns an iterator over `&Request` in deque order,
  oldest first. It does not clone or filter.
- `for_target(&serde_json::Value)` (`:177-185`) collects every dream whose
  `target` is exactly equal to the query by `serde_json::Value` equality, in
  deque order. It does not normalize numbers, match prefixes, or filter by
  answer/contribution. It can return multiple dreams with the same target.
- `for_node(&str)` (`:187-195`) collects every dream whose
  `contributions` contain at least one contribution with the matching
  `node_id`, in deque order. It includes any node in the chain, not only the
  node that answered; because the log contains only answered requests, it is
  effectively "what this node answered that involved this node in the chain."
  The source test (`:669-685`) expects two dreams for `node-a` after two
  answered requests and one for a different target.
- `last()` (`:197-200`) returns the back of the deque, the most recently
  recorded dream, or `None` if the log is empty. There is no `first`/`oldest`
  method, though `dreams().next()` would provide the oldest.
- `len`, `is_empty`, and `bytes` (`:164-175`) expose the count and the summed
  cached serialized size. `bytes` is `current_bytes`, the same value used by
  `evict`; it is the sum of the cached sizes, not a re-serialization.
- The `Engine` has a public `dreams: DreamLog` field (`:442-452`) and
  `DreamLog` is exported from `lib.rs:30`. The socket/adapter has no dream
  query; 0401 documents the `Request`/`PadRequest`/`PadResponse` dispatch and
  does not include a dream endpoint. A remote peer therefore cannot ask the
  node for its dream log; only in-process Rust code with the `Engine` (or a
  cloned/reference access to the public field) can read it. The `Engine` is
  `Debug`, so a debugger or log can print it, but that is not a network/API
  surface.

## What is durable, rejected, and left behind

Durable: none across processes. `DreamLog`/`DreamEntry` derive only `Debug`
(`:94`, `:114`); they do not derive `Serialize`/`Deserialize`, and the
inspected code has no persistence call, database table, or append-only file
for the log. The `Engine` is per-process and starts with `DreamLog::new()`;
a restart forgets the log. The comment says persisting would need its own
storage decision (where, how long, who may read it), which is not made here
(`:100-113`). The log is also per-engine: two engines have separate logs, and
the log does not share state with the pad, the source, or another node's log.

Rejected/failed retention:

- An oversized single entry is evicted entirely, not truncated or partially
  retained. If it is the only entry, the log ends empty; if older entries
  exist, the loop also pops them until the oversized newest is gone. The
  answer is still returned to the caller; only retention is affected.
- A count-cap eviction drops the oldest entries and retains the newest
  entries that fit the byte cap. The caller's request object is unaffected;
  the log holds a clone.
- A serialization failure in `record` is cached as size 0, so the entry is
  still retained until the count cap and the byte cap cannot account for it.
  The code does not fail the answer on that path. Whether the JSON wire path
  can produce a serialization failure for these fields is Unknown; the fields
  are JSON-compatible in the inspected code.
- A malformed prior contribution chain value does not stop `handle`: it falls
  back to `genesis_previous()` for the new contribution and can still answer
  and record. The log stores the resulting request; it does not re-validate
  the chain. This is a fallback in `handle` (`:518-528`), not a log check.
- There is no deduplication or ID lookup, so repeated records consume count
  and byte budget; an attacker who can make the node answer repeatedly can
  force evictions and fill the log with the newest answers, but the log
  cannot grow past its caps. The log is not an access-controlled store; it
  holds caller-controlled JSON and answers in process. No wire query means no
  remote read path, but any in-process code with the `Engine` can read it.

The log does not interact with the transfer receipt path. It stores the
resolved answer and the contribution chain, not a receipt, nonce, content
hash, or server peer ID. The imagination `PeerResolver` drops the receipt
(0403), and the imagination engine does not call the base
`record_transfer`/`verify_receipt`; a dream created by a peer fetch therefore
has no receipt attached. The base `oag-api` transfer path's graph records are
a separate implementation. The dream log is not a substitute for either the
base transfer record or a general audit log.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0404a | `DreamEntry`, `DreamLog` fields/defaults, `record`, `evict`, `dreams`, `bytes`, `len`, `is_empty`, `for_target`, `for_node`, `last` | `engine.rs:66-200` |
| B-0404b | `Engine` fields, `with_source` initialization, `handle` contribution/resolve/record point, non-answered paths, hop-budget check | `engine.rs:440-558` |
| B-0404c | Source tests for count eviction, byte eviction, oversized single entry, target/node queries, and the answer/save path | `engine.rs:606-685, 795-805` |
| B-0404d | The public `Engine.dreams` field, the `DreamLog` export, and the absence of a socket dream query/persistence | `engine.rs:440-452`, `lib.rs:30`, `findings/0401` (socket dispatch) |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No resolver, network call, test, server, or client was run.
The source tests are inspected, not executed. The imagination head is
unchanged from 0403.

## Labels

- **Implemented:** the `DreamEntry`/`DreamLog` struct and defaults;
  `record`, `evict`, `dreams`, `bytes`, `len`, `is_empty`, `for_target`,
  `for_node`, and `last`; the `Engine` field and `with_source` initialization;
  the `handle` contribution/resolve/record point and the non-answered
  paths; the public field/export; the absence of persistence and of a socket
  dream query. The source tests' assertions are Documented
  intent/recorded results, not executed here.
- **Documented intent / recorded experiment result:** the comments about the
  unbounded `Vec<Request>` memory-exhaustion defect, the 16 MiB/8 MiB
  rationale, the in-memory/restart posture, the "what has this node been
  asked for" query intent, and the source tests' expectations.
- **Inferred:** that the log is an observation/debug surface rather than an
  audit or a transfer record; that the per-engine/per-process posture is
  intentional; that a serialization failure is not reachable from the JSON
  wire path in the inspected code; that the absence of a wire query is a
  scope limit rather than an oversight; and that the log is not a security
  boundary.
- **Unknown:** whether persistence, retention limits beyond the two caps, or
  a wire/API dream query are intended; whether the log should include routed
  or unfulfilled requests or transfer receipts; whether the `unwrap_or(0)`
  serialization-failure path is reachable; whether the byte cap should include
  TCP framing rather than the serialized `Request`; whether the log should
  deduplicate by `id`; and whether the `for_node` query is meant to include
  the node's own contributions (it does, by the code). The finding does not
  propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0403. 0404 closes the dream-log part of 0403's next
investigation: the log is bounded, in-memory, answered-only, queryable only
in process, and not a transfer record. It does not supersede 0401-0403.

## Next investigation

Named next file/symbol: a new corpus/far-end sweep for
`collide_multi_probe` in oag-collisions (`crates/oag-collisions/src/lib.rs:661-699`),
using `examples/recall.rs` as the experiment harness. The dream log itself has
no persistence/query gap to close. The 0403 next candidate was the recall
frontier rather than another transport carrier; the next finding should
record what a new corpus changes about the 1-flip/2-flip far-end recall
without treating the recorded example as an execution.