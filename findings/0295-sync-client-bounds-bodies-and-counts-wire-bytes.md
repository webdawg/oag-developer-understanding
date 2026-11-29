# 0295 — Sync client bounds response bodies and counts wire bytes

Claim `B-0295`: at core `fb54e431332a030a566099c76fb2558084765422`,
`SyncClient` uses five GET endpoints and two POST endpoints under
`/oag/sync/v1`. Every response body is streamed under a 4 MiB cap, a `429` is
classified as `RateLimited` with a retry deadline, and byte counters increment
from actual POST bodies and streamed GET responses.

## Order of behavior

1. `base(addr)` appends `/oag/sync/v1`. GET paths are `hello`, `heads`,
   `events/{origin}?from=..&to=..`, and `peers`; POST paths are `presence` and
   `cluster`.
2. `send_capped` sends the request. A `429` becomes `RateLimited` carrying
   `Retry-After` parsed as whole seconds, or a 30-second default if absent.
   Other non-success statuses become an HTTP error.
3. `capped_json` streams the body in chunks, accumulating into a vector. When
   the length exceeds 4 MiB it returns `ResponseTooLarge`.
4. `bytes_in` is incremented after a complete body and also on the oversized
   path, before returning the error. Invalid JSON is counted too: the bytes
   crossed the wire.
5. Presence and cluster POSTs serialize their body first, increment
   `bytes_out` by its length, then send. Their small response bodies are not
   read and therefore not counted as `bytes_in`.
6. `SyncClient::new` uses a 10-second connect timeout and 120-second total
   request timeout. `with_http` accepts a caller-configured client without
   imposing those bounds.

## What is durable, rejected, and left behind

Durable outside the client: only the process-lifetime atomic counters. Their
`Arc`s are exposed so `/metrics` reads the same counters the gossip loop
increments. No response bodies are persisted by the client.

Rejected: oversized responses, `429`s with a typed retry deadline, other HTTP
errors, transport errors, timeouts, and invalid JSON. A rejected oversized
response still contributes its accumulated bytes to `bytes_in`; the error is
about parsing/acceptance, not about denying that traffic occurred.

The cap is applied before project-specific item limits such as peer-list
bounds, because `.json()` would otherwise buffer the whole body first. No
request was sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0295a | Implemented endpoint paths | `crates/oag-sync/src/client.rs:176-205` |
| B-0295b | Implemented 429 classification and timeouts | `crates/oag-sync/src/client.rs:17-56`, `87-103`, `140-158` |
| B-0295c | Implemented capped streaming and byte-in counting | `crates/oag-sync/src/client.rs:105-118` |
| B-0295d | Implemented POST byte-out counting | `crates/oag-sync/src/client.rs:121-125`, `211-248` |
| B-0295e | Implemented counter accessors | `crates/oag-sync/src/client.rs:160-174` |
| B-0295f | Added byte counters/timeouts since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-sync/src/client.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No HTTP
request was executed.

## Change since the previously explained commit

At `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`, the client had a basic size cap
but no shared byte counters, typed `429` handling, or bounded default client.
All three are present at the current head and feed findings 0267/0294.

## Next investigation

Trace `oag_sync::server` routes and request-side limits at the current head:
which endpoints validate signatures, how push bodies are bounded, and how the
server-side limiter produces the `429` this client classifies.
