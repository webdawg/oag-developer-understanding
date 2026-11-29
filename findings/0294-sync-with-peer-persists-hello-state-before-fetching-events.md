# 0294 — Sync persists hello state before fetching events

Claim `B-0294`: at core `fb54e431332a030a566099c76fb2558084765422`,
`SyncService::sync_with_peer` verifies the remote peer's self-certified
identity, stores the peer/address/heads from `hello`, discovers peers, and only
then pulls missing events. A later event-fetch failure leaves the hello-derived
writes in place and returns a partial summary.

## Order of behavior

1. `client.hello(addr)` is called first. A transport-level rate-limit error
   records a backoff deadline for that address before the error propagates.
2. The service parses the advertised peer ID and public key, derives the ID
   from the key, and rejects a mismatch.
3. It upserts the peer row, adds the address, and persists one known-head row
   per decodable `(origin, sequence)` in `hello.heads` for replication status.
4. `discover_peers(addr)` runs before event fetching so keys for transitively
   known origins are available in the same pass.
5. Local heads are loaded. For each remote head, the service skips origins
   denied by federation, origins with no greater sequence, and origins whose
   signing key is unknown.
6. Events from `local_seq + 1` through `remote_seq` are fetched and ingested.
   Applied/already-known/fork counts and error strings accumulate in a
   `SyncSummary`; a fork or ingest error breaks that origin's event loop.
7. `observe_sync_outcome` nudges this peer's tensor pad with `ln(count + 1)`
   signals using learning rate `0.1`; persistence failures are ignored.
8. The summary is returned. Only `sync_with_peer` returning `Err` increments
   the whole-attempt `peer_sync_errors` counter.

## What is durable, rejected, and left behind

Durable even on a partial fetch failure: peer row, address, and hello known
heads. Durable on successful ingestion: applied events and an updated tensor
pad. The tensor pad is best-effort and may silently fail to persist.

Rejected: malformed hello identity/key mismatch, storage errors, denied
origins, unknown keys, fetch failures, and individual event ingest errors.
Fetch rate limits set a backoff and become a summary error; they do not abort
the whole round. A whole-attempt hello failure propagates to the gossip loop,
which records one sync error.

The summary's counters are local to one call. `errors` is a `Vec<String>`, not
a failure return value; callers must inspect it. No network call was made.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0294a | Implemented hello verification and durable writes | `crates/oag-sync/src/service.rs:349-394` |
| B-0294b | Implemented head-driven event pull and summary | `crates/oag-sync/src/service.rs:396-459` |
| B-0294c | Implemented summary shape | `crates/oag-sync/src/service.rs:42-48` |
| B-0294d | Implemented tensor observation | `crates/oag-sync/src/service.rs:461-484` |
| B-0294e | Implemented whole-attempt counter boundary | `crates/oag-sync/src/service.rs:186-193` |
| B-0294f | Added backoff/byte-counter accessors since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-sync/src/service.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No sync
request was executed.

## Change since the previously explained commit

The hello/heads/events sequence and summary semantics are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. The compared diff adds shared
backoff state and a replication-byte counter accessor; finding 0293 records
where backoff affects gossip.

## Next investigation

Trace `SyncClient::hello` and `fetch_events` at the current head: endpoint
paths, request/response shapes, body-size limits, and where replication byte
counters are incremented.
