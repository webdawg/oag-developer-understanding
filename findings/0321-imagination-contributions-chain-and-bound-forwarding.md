# 0321 — Imagination contributions chain and bound forwarding

Claim `B-0321`: at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`,
each hop appends a contribution whose `previous` is the BLAKE3 chain value of
the prior contribution. A malformed prior value falls back to the all-zero
genesis, and forwarding stops after 64 contributions—but a node can still answer
at that limit. The carrier reports the hop outcome, which is the only pad
reinforcement signal.

## Order of behavior

1. `Contribution::chain_value` hex-decodes `value` and `previous`, requiring
   exactly 32 bytes each, then calls `chain_contribution`.
2. `chain_contribution` BLAKE3-hashes `CONTRIBUTION_DOMAIN || previous || value`
   into the next 32-byte chain value. `genesis_previous()` returns 32 zero bytes.
3. `Engine::handle` asks its `RandomSource` for a value, derives `previous` from
   the last contribution's `chain_value`, and substitutes genesis if that value
   is malformed. It then appends a contribution containing node ID, hex value,
   and hex previous.
4. If the resolver answers, the request stores the answer, the dream is
   recorded, and the outcome is `Answered`.
5. Only after the answer attempt does the engine check
   `contributions.len() >= MAX_ROUTE_HOPS (64)`; over the limit it returns
   `TooManyHops` without routing. Otherwise `route` selects a neighbour using
   the latest chain value as seed.
6. `forward_and_observe` marks connect/write/read failures as `Failed`, a reply
   with an answer as `Answered`, and an unanswered reply as `Forwarded`.
   `observe_hop` multiplies the neighbour's pad slot by `exp(+0.1)` or
   `exp(-0.1)` for answered/failed, leaves forwarded unchanged, normalizes, and
   floors routing slots.

## What is durable, rejected, and left behind

Durable in transit: the contribution chain is carried in the request and
returned to the original caller; it is in-memory unless some carrier persists it.
Durable in the node: the pad update from observed outcomes, also in memory here.

Rejected from forwarding: a request already at 64 contributions. A malformed
prior contribution is not an error to the caller—it silently resets the chain
to genesis for this hop. Failed upstream I/O still relays no answer and records
a failure.

There is no visited set; a cycle between two nodes is possible, and the hop cap
is the amplification bound. No engine, carrier, or test was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0321a | Implemented chain value and genesis | `crates/oag-imagination/src/engine.rs:27-29`, `57-64`, `223-235` |
| B-0321b | Implemented contribution append and hop cap | `crates/oag-imagination/src/engine.rs:66-80`, `454-466`, `517-558` |
| B-0321c | Implemented carrier outcome classification | `crates/oag-imagination/src/socket.rs:610-654` |
| B-0321d | Implemented pad reinforcement | `crates/oag-imagination/src/engine.rs:301-338`, `561-584` |
| B-0321e | Unchanged since explained commit | `git diff 7b7dcb8e..73fadb3c -- crates/oag-imagination/src/engine.rs crates/oag-imagination/src/socket.rs` (no output) |

All source locations are at imagination `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`.
Verification: source inspection via `git show` and a scoped diff. No request was
sent.

## Change since the previously explained commit

These engine/socket paths are unchanged from
`7b7dcb8eae70b2df2fa1329fdb7b2dd928e76d29` to
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; only scripts differ. Finding 0111
covers source-failure and hop-failure scoring, while this finding records the
contribution chain and forwarding bound.

## Next investigation

Trace `oag_imagination::source` at the current head: software, mixed, hardware,
and device randomness sources; what failures are possible; and which ones are
pure test seams.
