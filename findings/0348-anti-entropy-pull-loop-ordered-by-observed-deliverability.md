# 0348 — Anti-entropy pull loop ordered by observed deliverability

Claim `B-0348`: at core `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`sync_with_all_peers` pulls peers sequentially, so the order it pulls in
decides whether the live peers' data arrives before the dead peers' timeouts
are paid. Pulling in configuration order means every black-holed peer is
waited out with a full connect/request timeout before a single live peer is
reached. The fix orders peers by the link_quality ledger first, while
pulling every configured peer exactly as before.

## Order of behavior

1. `sync_with_all_peers` is a sequential loop over all configured peers.
2. Each peer is pulled in turn; a black-holed peer blocks the loop until its
   connect/request timeout fires.
3. The loop now orders peers by the observed deliverability ledger first.
4. Peers with recent successful deliveries are pulled first; black-holed
   peers are pulled last, but every configured peer is still pulled.
5. The ordering is read-only: link quality only ranks peers, it does not
   skip any of them.
6. The test is a control experiment: same hanging peer, same live peer, same
   client, only difference is whether the ledger has an opinion. Without
   history the live data does not arrive while the hanging peer blocks (in
   configuration order); with history it does, within a second, while the
   hanging peer is still blocking.

## What is durable, rejected, and left behind

Durable: every configured peer is still pulled, exactly as before. The
ordering only changes which peer is pulled next; it never skips a peer.

Rejected: configuration order (which blocked live data behind hanging
peers) and any scheme that dropped a peer instead of deferring it.

The change is a pure ordering correction. It does not add new peers, new
protocols, or new timeouts; it only changes which of the already-configured
peers is contacted first.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0348a | Ordering by link quality ledger; all configured peers still pulled | `git show 740576b2c6c079665325ad25a32b52dc8853aa95` (commit message) |
| B-0348b | Control experiment: same peer set, only ledger opinion differs | `git show 740576b2c6c079665325ad25a32b52dc8853aa95` (commit message) |
| B-0348c | Unchanged behavior: all configured peers pulled in both cases | `git show 740576b2c6c079665325ad25a32b52dc8853aa95` (commit message) |

All source locations are at core `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show`. No target test or service was
executed by this writer.

## Change since the previously explained commit

The anti-entropy pull loop ordering is new evidence at `45f9fa8`. The
earlier findings covered the link-quality ledger itself (finding 0336) and
the per-store heads check (finding 0343), but not the pull-loop ordering
applied on top of it. This finding records the observed ordering rule.

## Next investigation

The next undocumented mesh mechanism is `cb05d26` (`Skip the five-store
fallback for an unreachable peer`). It is the next gap in the mesh
repository.
