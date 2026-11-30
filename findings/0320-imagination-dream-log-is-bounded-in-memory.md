# 0320 — Imagination's dream log is bounded in memory

Claim `B-0320`: at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`,
`DreamLog` stores only answered requests, evicts oldest-first under both a
1,000-entry cap and an 8 MiB serialized-byte cap, and forgets everything on
restart. The byte cap is the effective memory bound because one request may
carry megabytes of caller-controlled JSON.

## Order of behavior

1. `Engine::handle` adds this node's contribution, asks the resolver, and calls
   `dreams.record(request.clone())` only when the resolver returns an answer.
   Routed, no-route, and too-many-hops requests are not recorded.
2. `DreamLog::record` serializes the request once to compute its byte size,
   caches that size with the request, appends it to a `VecDeque`, and evicts.
3. `evict` pops from the front while either the total cached size exceeds
   `max_bytes` or the entry count exceeds `max_entries`.
4. Defaults are 1,000 entries and `8 * 1024 * 1024` bytes. A single oversized
   entry is appended and then immediately evicted; it is never retained.
5. Query helpers return oldest-first dreams, filter by exact target JSON or by
   a node ID appearing in the contribution chain, and expose the most recent
   dream.
6. The log is a plain `VecDeque` field on `Engine`; no persistence or restore
   path is shown.

## What is durable, rejected, and left behind

Durable: nothing across restarts. During a process lifetime, recent answered
requests remain queryable until count/byte eviction removes them.

Rejected from the log: unanswered requests and any entry that would break
either cap after eviction. Corrupt chain values are not rejected by the log;
this module is only recording the request clone.

The source comments describe the former unbounded `Vec<Request>` as a
memory-exhaustion vector reachable by any peer that can make this node answer.
The byte cap, not the entry count, handles large JSON payloads. No engine was
run and no test was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0320a | Implemented bounded log and defaults | `crates/oag-imagination/src/engine.rs:66-120`, `128-201` |
| B-0320b | Implemented record time size caching and eviction | `crates/oag-imagination/src/engine.rs:144-157` |
| B-0320c | Implemented answered-only recording | `crates/oag-imagination/src/engine.rs:517-534` |
| B-0320d | Implemented eviction tests as source assertions | `crates/oag-imagination/src/engine.rs:606-667` |
| B-0320e | Unchanged since explained commit | `git diff 7b7dcb8e..73fadb3c -- crates/oag-imagination/src/engine.rs` (no output) |

All source locations are at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`.
Verification: source inspection via `git show` and a scoped diff. No engine or
test was run.

## Change since the previously explained commit

`engine.rs` is unchanged from
`7b7dcb8eae70b2df2fa1329fdb7b2dd928e76d29` to
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; only scripts differ. Earlier
findings cover routing and pad behavior, but not this bounded answered-request
log.

## Next investigation

Trace `chain_contribution`, `genesis_previous`, and `MAX_ROUTE_HOPS` at the
current head: what each hop binds, what a malformed prior contribution does,
and when forwarding is refused.
