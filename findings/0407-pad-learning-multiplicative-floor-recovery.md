# 0407 — The pad-learning path: multiplicative gains, the stored floor, bounded recovery, and the additive control

**Claim.** The pad learns only through `Engine::observe_hop`, which is called
by the carrier after a hop's outcome is known; `handle` routes but never
changes the pad. For a known neighbor, `Answered` multiplies the slot by
`exp(HOP_STEP)`, `Forwarded` does nothing, and `Failed` multiplies it by
`exp(-HOP_STEP)`, with `HOP_STEP = 0.1`; the code then normalizes the whole
pad to mean 1.0 and floors the first `neighbors.len()` slots at 1% of their
own mean, renormalizing if any slot was floored. The floor is a property of
the stored pad, not only of `route`'s per-call view; it caps the stored
max/min ratio at about `neighbours / PAD_FLOOR_FRAC` (about 100n) and bounds
recovery from a deep lock-in at `ln(ratio) / HOP_STEP` decisions. The source
tests measure the 1,000-failure ratio cap and a recovery bound of 200
decisions for four neighbours (the comment's analytic bound is about 60, with
discrete slack); the pre-floor convergence example measured 1,061 decisions at
a switch after 10,000. `route` is a deterministic weighted choice over the
first neighbor slots using the last contribution's chain value as seed; it
applies its own floor relative to the routing slots' mean and an absolute
`1e-12` floor, but does not modify the pad. `reinforce` is the additive
primitive (out-of-range ignored, no normalization/floor) that the
convergence example's `--no-signal` control uses, reproducing the old
rich-get-richer constant reinforcement; the signal path uses
`observe_hop`. `combine_pads` adds pads element-wise without normalization
and truncates to the shorter length. The pad is the node's routing preference
and its published representation; normalization keeps it at mean 1.0 so
combination reflects preferences rather than traffic counts.

## Why it matters

A developer needs to know how the pad learns, what the carrier must report,
what the engine does with each outcome, why the floor exists, how bounded
recovery is, and why the old constant-reinforcement control behaved
differently. The distinction between `handle` (route only) and `observe_hop`
(learn) is the core: the engine cannot know whether a hop was good until the
carrier has forwarded the request and seen the result. The floor is what
makes unlearning possible; without it a penalized slot can fall to denormal
`f32` and recovery becomes unbounded. The additive `reinforce` primitive is
not the production learning path; it is the control in the convergence
example. The pad is also the published representation, so normalization and
the `PAD_MEAN` choice matter beyond routing.

## The outcomes and the single learning step

`HopOutcome` (`engine.rs:301-315`) has three variants:

- `Answered`: the chain was answered past this hop; the hop carried the
  request somewhere useful.
- `Forwarded`: the hop forwarded onward and nobody further down the chain
  answered; it did its part.
- `Failed`: the hop could not be reached (connect, write, or read failed).

The comment at `:301-306` says the pad is worth something only if
reinforcement is driven by this, and that rewarding whichever hop was taken
by a constant is a rich-get-richer random walk that locks onto an arbitrary
neighbour; the convergence example measures the old behavior at about 96%
share for one neighbour. The `Forwarded` arm is a no-op in `observe_hop`:
the engine does not learn that a hop merely forwarded; it learns only from
`Answered` and `Failed`. The carrier classifies the outcome; 0401 documents
the socket's `forward_and_observe` classification and the direct-TCP path.

`observe_hop` (`engine.rs:561-585`) does:

1. Find the neighbor's index in `self.neighbors`; if there is none, return
   without changing the pad. An unknown neighbor is ignored, matching
   `reinforce`'s out-of-range behavior.
2. `Answered`: `self.pad[index] *= hop_answered_gain()`.
   `Forwarded`: no change. `Failed`: `self.pad[index] *= hop_failed_penalty()`.
3. `normalize(&mut self.pad)`: if the sum is positive, multiply every slot by
   `pad.len() / sum`, so the pad's mean over all slots becomes `PAD_MEAN`
   (1.0). An all-zero or non-positive-sum pad is left alone.
4. `floor_routing_slots(&mut self.pad, self.neighbors.len())`: floor the first
   `n` slots at `mean_of_first_n * PAD_FLOOR_FRAC`, then, if any slot was
   changed, normalize the whole pad again. Slots past `n` are padding and are
   not floored.

The order is multiply, normalize, floor, and renormalize. The floor is
applied after normalization, so the stored pad's relative floor is 1% of the
routing slots' mean at that point; the final renormalization keeps the whole
pad at mean 1.0. The floor is on the stored pad, so a later `route` sees the
bounded ratio even though `route` also applies its own floor.

`HOP_STEP` is `0.1` (`:317-338`). `hop_answered_gain()` returns
`HOP_STEP.exp()` and `hop_failed_penalty()` returns `(-HOP_STEP).exp()`, so
the answered/failed weight ratio is `exp(2 * HOP_STEP)` per comparison. The
comment says one parameter replaces the old independent guesses 1.05 and
0.90; after `n` more failures than answers, a neighbor is down by
`exp(STEP * n)`, so the half-life is `ln 2 / STEP` (about 6.9 observed hops)
and the answered/failed ratio is about 1.22. Recovery after a topology change
is measured in the convergence example, not guessed.

## The floor and the stored pad

`PAD_FLOOR_FRAC` is `0.01` (`:237-257`). The comment explains that the old
absolute `1e-6` floor was meaningless against a pad normalized to `PAD_MEAN`:
a slot penalized without limit fell to denormal `f32` (about `1e-45`), shared
about `1e-8` of traffic, and recovery was unbounded. The measured pre-floor
convergence example took 1,061 decisions to recover after a switch at
decision 10,000 because the initial ratio was about `1e45` and the ratio
decays by `exp(-HOP_STEP)` per decision. The relative floor caps the stored
ratio at about `neighbours / PAD_FLOOR_FRAC` (about 100n) and bounds recovery
at `ln(neighbours / PAD_FLOOR_FRAC) / HOP_STEP` decisions -- about 60 for
four neighbours -- however long the lock-in lasted. The cost is that a
neighbor the pad has learned to avoid keeps a small share of traffic
(`PAD_FLOOR_FRAC / neighbours` of the distribution); that is the price of
being able to unlearn it.

`floor_routing_slots` (`:404-438`) is the stored-pad floor:

- `n = min(neighbors.len(), pad.len())`; if `n == 0`, return.
- `mean = pad[..n].iter().sum::<f32>() / n as f32`; if `mean` is not
  positive, return. An all-zero routing set is left alone; `route`'s own
  floor makes it uniform.
- `floor = mean * PAD_FLOOR_FRAC as f32`.
- For each of the first `n` slots, if `slot < floor`, set it to `floor` and
  set a `changed` flag.
- If `changed`, call `normalize(pad)` to restore the whole-pad mean to 1.0.

The function floors the first `n` slots only; slots past `n` are padding for
neighbors the node does not have and are not given a weight they should not
carry. The floor is relative to the mean of the first `n` slots, not to
`PAD_MEAN`; the `route` comment (`:270-275`) explains why: the pad is
normalized over all `PAD_DIM` slots, so the first `n` slots can sum to more
or less than `n`, and a relative floor based on `PAD_MEAN` would be the wrong
scale. The `route` function also floors relative to the first `n` mean, with
an absolute `1e-12` floor, but it does not modify the pad.

`normalize` (`:383-402`) computes the sum of all slots; if the sum is
positive, it scales every slot by `pad.len() / sum`, making the mean
`PAD_MEAN` (1.0). An all-zero pad is left alone (scaling would divide by
zero, and `route`'s floor already routes uniformly). It does not clamp
negatives; the multiplicative gains keep slots positive, and the floor handles
small positives. `floor_routing_slots` calls `normalize` after flooring, so
the final stored pad has mean 1.0 over all slots and a 1%-of-routing-mean
floor on the first `n` slots.

## `route`: deterministic weighted choice, no pad mutation

`route(pad, neighbors, seed)` (`:259-294`) is the pure routing function:

1. If `neighbors` is empty, return `None`.
2. Build `raw` from the first `neighbors.len()` pad slots, defaulting a
   missing slot to 0.0 and clamping negatives to 0.0.
3. Compute `mean = raw.sum() / raw.len()` (the routing slots' own mean, not
   `PAD_MEAN`).
4. `floor = (mean * PAD_FLOOR_FRAC).max(1e-12)`; replace each weight below
   the floor with the floor; sum the weights to `total`.
5. Hash `ROUTE_DOMAIN` followed by `seed` with BLAKE3; take the first four
   bytes, little-endian, divide by `u32::MAX`, multiply by `total` to get a
   point in `[0, total)`.
6. Walk the cumulative weights; return the first neighbor whose cumulative
   sum is greater than the point. If the point is at or beyond the total
   (floating-point edge), return the last neighbor.

The route is deterministic given `(pad, neighbors, seed)`; `handle` passes
the last contribution's chain value as the seed (`:536-548`). The source's
randomness affects the contribution value and thus the chain value/seed, not
the route function directly. The route does not modify the pad. It floors
the weights it uses but leaves the stored pad unchanged; the stored floor is
applied by `observe_hop`/`with_source`, so a deep lock-in cannot hide in the
stored pad. The route's absolute `1e-12` floor keeps an all-zero pad from
dividing by zero and makes it uniform (the first neighbor gets the point if
the weights are all equal). The route's `total` is the sum of the floored
weights, not the raw sum; the point is scaled to that total.

`Engine::with_source` (`:474-499`) seeds the pad for the neighbor count:
it computes `seed_weight(&pad)` (the mean of the existing pad, or 0.0 if
empty), resizes the pad to `neighbors.len()` with the seed if it is shorter,
replaces zero slots with the seed, normalizes, and floors the first
`neighbors.len()` slots. The comment explains that a neighbor past the end of
the pad could be routed to (the floor keeps it reachable) but never
reinforced, because `reinforce` had no slot; a zero slot was the same trap
from the other side. The seeding gives every neighbor an average share on
first appearance. The default `PAD_DIM` is 32 (`:29`); if the pad is longer
than the neighbor list, the extra slots are padding; if it is shorter,
`with_source` resizes it.

## The additive primitive and the convergence control

`reinforce(pad, index, amount)` (`:340-351`) does
`pad[index] += amount` if the index is in range; an out-of-range index is
ignored rather than panicking. It does not normalize, floor, or clamp; it is a
low-level additive primitive. The convergence example imports it and uses it
in the `--no-signal` control (`examples/convergence.rs:110-121`): when the
control is active, it calls `reinforce(&mut engine.pad, index, 1.0)` for the
hop taken, regardless of outcome. That is the old constant reinforcement; the
example's doc comment (`:12-30`) says the old constant reinforcement produced
a rich-get-richer random walk with about a 96% share for one neighbour, and
the `--no-signal` panel reproduces it as a control. The signal path calls
`engine.observe_hop(&next, outcome)` with `Answered` when the selected
neighbor is the good one and `Failed` otherwise (`:110-116`), then lets the
floor/normalize path update the stored pad. The control does not call
`observe_hop`, so it does not get the floor or the outcome-based penalty; it
only adds to the chosen slot. The example's recovery measurement
(`:94-121`, `:147-163`) tracks the pad's own weights (not the whole-run
counts) and reports the decision at which the new neighbor's weight overtakes
the old one's after a `--switch-at` topology change. The doc comment
(`:24-30`) says the floor reduced recovery from 1,061 decisions to about 69
for four neighbours at a switch at decision 10,000; the analytic bound is
about 60, and the source test allows 200 for discrete slack.

The source tests in `engine.rs` (`:751-793`, `:840-895`, `:897-1000`) cover: routing
alone does not change the pad; `observe_hop(Answered)` increases the slot and
`observe_hop(Failed)` decreases it; a newly covered neighbor starts at the
mean share and `reinforce` plus `normalize` increases its route share; a
penalized neighbor keeps a bounded share (the test uses a pad of
`[1000, 0, 0]` and expects a nonzero share on the order of
`PAD_FLOOR_FRAC / neighbours`); the stored pad keeps a bounded ratio after
1,000 answered/failed cycles (three neighbours, ratio <= 400); and recovery
from a deep lock-in is bounded by 200 decisions for four neighbours (the
comment's analytic bound is about 60). The convergence example is a separate
binary; the source tests are inspected, not executed.

## `combine_pads` and the pad's published role

`combine_pads(a, b)` (`:296-299`) returns `a.iter().zip(b.iter()).map(|(x, y)| x + y).collect()`.
It adds pads element-wise and stops at the shorter length; it does not
normalize and does not check lengths. Because pads are normalized to mean
1.0, combining two same-length pads gives a pad whose mean is 2.0 (before any
subsequent normalization), reflecting the two preferences rather than two
traffic counts. The comment at `:296-299` and the `PAD_MEAN` comment
(`:353-361`) make the trade-off: routing reads ratios, so the absolute scale
is free for routing, but the pad is also the published representation and
`combine_pads` adds it; an unnormalized pad would make a node that forwarded
a million requests dominate one that forwarded ten, and two nodes' pads
would not be comparable. `PAD_MEAN = 1.0` keeps the mean fixed. The
`Engine`'s pad is not automatically renormalized on every `handle` (which
routes only); it is renormalized in `observe_hop` and in `with_source`, and
the source test that uses `reinforce` explicitly calls `normalize` after the
additive update (`engine.rs:888-889`); the convergence example's control
does not normalize and is the old behavior. A caller using `reinforce`
directly must normalize/floor itself if it wants the stored-pad invariants.

## What is durable, rejected, and left behind

The pad is in-memory per engine; the source does not persist it. The engine
initializes the pad from the layer below (`Engine::new`/`with_source`) and
normalizes/floors it; `handle` does not modify the pad, and `observe_hop` is
the only normal learning path. The carrier must call `observe_hop` with the
right `HopOutcome`; if it never does, the pad stays at its initial state and
the node routes but does not learn. A `Forwarded` outcome deliberately does
not change the pad, so a hop that merely forwarded is not rewarded; only
`Answered`/`Failed` move it. An unknown neighbor is ignored, and an
out-of-range `reinforce` index is ignored, so a mismatch between the pad and
the neighbor list degrades to "this path does not learn" rather than panicking.
A non-positive-sum pad is left alone by `normalize`; `route`'s absolute floor
keeps it uniform. An all-zero routing set in `floor_routing_slots` is left
alone; `route` still floors uniformly. The floor's cost is a small permanent
share for avoided neighbors; the recovery bound is the benefit.

`combine_pads` does not normalize, so a combined pad can have mean 2.0 (or
another sum) and can be truncated if the lengths differ; it is a
preference-combination helper, not a normalized ensemble. The `Engine`'s pad
is not clamped to the floor except through `observe_hop`/`with_source`; a
caller that mutates `engine.pad` directly (the field is public) can break the
stored-pad invariants. The tests use the public `engine.pad` field to inspect
and the `reinforce`/`normalize` helpers for the control.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0407a | `HopOutcome`, `HOP_STEP`, gains/penalties, `PAD_FLOOR_FRAC`, `PAD_MEAN`, `route`, `combine_pads`, `reinforce`, `seed_weight`, `normalize`, `floor_routing_slots` | `engine.rs:237-438` |
| B-0407b | `Engine` pad initialization/seeding, `handle` route-only behavior, and `observe_hop` multiply/normalize/floor | `engine.rs:440-585` |
| B-0407c | Source tests for routing-not-learning, answer/fail movement, the seed/reinforce exploration, the bounded share, the stored ratio, and the bounded recovery | `engine.rs:751-793, 840-895, 897-1000` |
| B-0407d | The convergence example's signal/control paths, the old 96% rich-get-richer behavior, the 1,061 pre-floor recovery, and the floor recovery measurement | `examples/convergence.rs:12-30, 94-121, 147-163, 168-218` |

Verification: source inspection only via `git show origin/master:<path>` and
scoped `git grep`. No engine, example, test, server, or client was run. The
source tests and the convergence example's recorded numbers are inspected,
not executed. The imagination head is unchanged from 0406.

## Labels

- **Implemented:** `HopOutcome`; `HOP_STEP`, `hop_answered_gain`,
  `hop_failed_penalty`; `PAD_FLOOR_FRAC`, `PAD_MEAN`; `route`,
  `combine_pads`, `reinforce`, `seed_weight`, `normalize`,
  `floor_routing_slots`; `Engine::with_source` seeding; `handle`'s
  route-only/no-pad-change behavior; `observe_hop`'s multiply/normalize/floor
  order and unknown-neighbor ignore; the source tests' assertions; the
  convergence example's signal/control and recovery measurement. The source
  tests and example numbers are Documented intent/recorded results, not
  executed here.
- **Documented intent / recorded experiment result:** the module comments
  about the single learning step, the rich-get-richer defect, the old 1.05/
  0.90 guesses, the 1,061 pre-floor recovery, the floor's bounded ratio and
  recovery, the PAD_MEAN/combine_pads trade-off, and the convergence example's
  96% control and about-69 post-floor recovery. These are source comments and
  example output, not this invocation's execution.
- **Inferred:** that the floor is intended as the exploration/unlearning
  guarantee rather than a transient numerical guard; that `Forwarded` being a
  no-op is intentional (the engine does not know the final outcome); that the
  additive `reinforce` control is deliberately the old behavior and not the
  production path; and that the `combine_pads` length truncation is a
  limitation rather than a validated contract.
- **Unknown:** whether the carrier always reports `Forwarded` vs. leaving the
  outcome unobserved; whether the floor's 1% and the step 0.1 are intended
  deployment constants; whether the stored-pad ratio cap or the recovery
  bound is the guarantee a deployment should rely on; whether
  `combine_pads` should normalize or reject unequal lengths; and whether the
  public `engine.pad` field is intended for external mutation. The finding
  does not propose a source change.

## Change since the previously explained commit

No source head moved: oag-imagination is still
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`; the other five heads are
unchanged from 0406. 0407 documents the pad-learning path named by 0406's
next investigation and does not supersede 0401-0406.

## Next investigation

Named next file/symbol: the UDP/IPFS carrier paths in `socket.rs`
(`serve_udp`/`serve_udp_on`, `HttpIpfsPublisher`, `ReticulumCarrier`) or the
full `gather_file_with` fan-out/error mapping, whichever the next writer
prefers. The pad-learning gap is closed; the next mechanism is a different
carrier or the full gather path.