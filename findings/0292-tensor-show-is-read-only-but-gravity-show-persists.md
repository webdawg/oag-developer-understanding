# 0292 — Tensor show is read-only, but gravity show persists a roll

Claim `B-0292`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag tensor show` prints a stored 32-float pad or an in-memory all-zero default
without writing it. `oag gravity show` calls `get_or_generate`, which rolls an
OS-random level and persists it for this peer ID on first use, then re-reads the
stored value.

## Order of behavior

1. `tensor_show` opens the local graph, takes the current peer ID, and reads
   `tensor_pads` by peer ID bytes.
2. With no stored row it substitutes `TensorPad::default()`—32 zeroes—and
   prints the values as JSON. It does not call an upsert.
3. `TensorPad::from_values` always resizes to 32 values, and `update` applies an
   exponential moving average toward a signal, but neither helper is invoked
   by the show command.
4. `gravity_show` opens the graph and calls
   `oag_sync::gravity::get_or_generate(pool, peer_id, now)`.
5. That function returns an existing `node_gravity` row if present. Otherwise
   it rolls `OsRng.gen_range(0.0..1.0)`, inserts the value with
   `insert_if_missing`, and re-reads so concurrent callers converge on the
   row that actually won.
6. The CLI prints `gravity_level`. The gossip-side mapper turns a level into at
   most 500 microseconds of delay per processed peer address; the show command
   itself does not sleep.

## What is durable, rejected, and left behind

Durable: gravity level is stored under the peer ID and stable across restarts
for a permanent identity. Tensor defaults are not persisted; a tensor pad
appears only if some other writer stores one. Both `tensor_pads` and
`node_gravity` are outside the projection rebuild wipe list, so they survive
`oag rebuild`.

Rejected: graph/storage errors propagate. The `insert_if_missing` race is
resolved by re-reading instead of trusting the locally rolled value. Neither
command validates or mutates the other cache. No command was run.

These are local operator views, not signed graph events. The tensor module
calls the pad an "ant memory node" updated by EMA; the source points to a
separate out-of-workspace `oag-brain` crate for the neural computation.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0292a | Implemented tensor show read path | `crates/oag-cli/src/commands.rs:455-464` |
| B-0292b | Implemented pad default and helpers | `crates/oag-tensor/src/lib.rs:1-40` |
| B-0292c | Implemented gravity show and get-or-generate | `crates/oag-cli/src/commands.rs:466-473`; `crates/oag-sync/src/gravity.rs:22-55` |
| B-0292d | Implemented delay mapping | `crates/oag-sync/src/gravity.rs:57-71` |
| B-0292e | Documented rebuild cache survival | `crates/oag-storage/src/repo/rebuild.rs:1-13`, `20-32`; finding 0216 |
| B-0292f | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-tensor/src/lib.rs crates/oag-sync/src/gravity.rs` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and scoped diffs. No command was
executed.

## Change since the previously explained commit

The tensor and gravity modules are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. This finding records the different
read-side durability of the two commands.

## Next investigation

Trace `oag_sync` gossip loop use of `gravity::apply_slowdown` at the current
head: where the delay is applied, what "one peer at a time" means in code, and
whether it affects inbound replication.
