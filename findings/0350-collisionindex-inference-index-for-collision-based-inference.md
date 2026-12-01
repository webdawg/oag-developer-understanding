# 0350 — CollisionIndex: the inference index for collision-based inference

Claim `B-0350`: at core `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`,
`CollisionIndex` in `crates/oag-collisions/src/lib.rs` is the inference engine
of the `oag-collisions` layer. It stores items under every prefix of their
SimHash, so a query can collide partially with everything already indexed and
the longest shared prefix ranks the result. No vector database, no embedding
model, no training -- one deterministic function and a `HashMap`.

## Order of behavior

1. An index is created with a capacity and a prefix-level count:
   `CollisionIndex::with_capacity_and_levels(max_items, prefix_levels)`.
2. Each item is hashed by `simhash_weighted` over its tokenizer units.
3. The item is stored under every prefix of that hash:
   `buckets.entry((length, prefix)).or_default().push(id)` for `length` in
   `1..=prefix_levels`.
4. A query hashes its tokens the same way and looks up the same prefix
   buckets, collecting the longest shared prefix per item.
5. Items sharing fewer than `MIN_COLLISION_BITS` are omitted as
   indistinguishable from chance.
6. `enforce_capacity` evicts the oldest items when the index exceeds
   `max_items`, keeping memory bounded at `O(items * prefix_levels)`.

## What is durable, rejected, and left behind

Durable: the index maps every item id to its longest shared prefix among all
items sharing at least `MIN_COLLISION_BITS`. The ranking is deterministic:
insert order decides eviction, prefix length decides similarity score.

Rejected: items sharing fewer than `MIN_COLLISION_BITS` are omitted; a bucket
that does not exist is silently treated as "no collision"; a second hash
built from a different domain misses independently and is not retrieved by
the first index (which is what makes a redundant index a recall mechanism).

The index is deliberately small: each item costs `entries_per_item` map
entries, so a 100,000-item index costs 6.4 million entries. The bound on the
item count, not the bucket count, is the real memory gate.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0350a | Indexed by all prefix lengths; bucket key `(length, prefix)` | `crates/oag-collisions/src/lib.rs:434-520` |
| B-0350b | Eviction oldest-first; no usage statistics | `crates/oag-collisions/src/lib.rs:508-545` |
| B-0350c | Query ranks by longest shared prefix | `crates/oag-collisions/src/lib.rs:583-623` |
| B-0350d | Memory is `O(items * prefix_levels)`, not item count alone | `crates/oag-collisions/src/lib.rs:45-52` |

All source locations are at core `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`.
Verification: source inspection via `git show`. No target test or service was
executed by this writer.

## Change since the previously explained commit

The `CollisionIndex` mechanism is new evidence at `b19fc44`. Earlier
findings (0061, 0149, 0150) covered parts of it: the ranking filter, the
unit-count bound, and the multi-probe shortcut. This finding documents the
whole index as one mechanism.

## Next investigation

None remains in the collisions repository. The next gap, if any, is in a
different repository. All six repositories are at their latest commits and
all mechanisms are documented.
