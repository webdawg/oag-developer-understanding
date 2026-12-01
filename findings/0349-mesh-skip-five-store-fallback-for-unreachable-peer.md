# 0349 — Skip the five-store fallback for an unreachable peer

Claim `B-0349`: at core `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`pull_and_merge` in `crates/oag-mesh/src/transport.rs` treats a transport
failure differently depending on its shape. A heads-request rejection is a
broken-but-serving peer, so the function falls back to a full five-store pull.
A connect failure or a timeout means the peer is unreachable, and five more
requests would pay five more timeouts to learn what the heads request already
said. Such a peer now records a failure and returns without falling back.

## Order of behavior

1. `pull_and_merge` calls `pull_heads` for the peer.
2. `pull_heads` returns `Ok(heads)` if the heads endpoint answered with a
   2xx status.
3. If `pull_heads` returns `Err(e)`:
   - `e` is `PullError::Request(_, error)` where `error.is_connect()` or
     `error.is_timeout()` → the peer is unreachable. The function records
     `false` in the link-quality ledger, logs a warning, and returns
     `false` without the full-pull fallback.
   - `e` is `PullError::Rejected(_, status)` → the peer's heads endpoint is
     broken but serving. The function falls back to the full five-store
     `pull_changed_stores` with `[true; 5]`.
4. The full-pull fallback re-reads changed stores and merges the results.
5. The function records delivery in the link-quality ledger.

## What is durable, rejected, and left behind

Durable: an unreachable peer costs one transport timeout instead of six
(black-holed peer: 1.8s → 0.26s at the test client's 300ms; full suite: 30.6s
→ 28.7s). The peers still serve and the store heads are still recorded on
their next successful pull.

Rejected: the full-pull fallback is skipped for an unreachable peer. The
store heads are not read this tick; they are retried on the next pull from
that peer. The link-quality ledger records `false`, so the peer is ordered
last on future pulls.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0349a | `PullError::Request(_, error) if error.is_connect() || error.is_timeout()` | `crates/oag-mesh/src/transport.rs:1531-1540` |
| B-0349b | Fallback skipped, log warning "peer unreachable; skipping the full-pull fallback" | `crates/oag-mesh/src/transport.rs:1540` |
| B-0349c | Measured: 6 timeouts → 1; suite 30.6s → 28.7s | `git show cb05d267cce867c96990e44d4e5f5ac8070500c1` (commit message) |
| B-0349d | `PullError` enum: `Request` transport vs `Rejected` HTTP status | `crates/oag-mesh/src/transport.rs:1817-1822` |

All source locations are at core `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show`. No target test or service was
executed by this writer.

## Change since the previously explained commit

The five-store fallback skip is new evidence at `45f9fa8`. The earlier
findings covered the link-quality ledger (finding 0336) and the pull-loop
ordering (finding 0348). This finding records the fallback-skip behavior
that the ledger ordering depends on.

## Next investigation

None remains in the mesh repository's 55 commits at `45f9fa8`; all
mechanisms are now documented.
