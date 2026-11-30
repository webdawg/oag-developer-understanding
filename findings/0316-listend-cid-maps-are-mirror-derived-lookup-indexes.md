# 0316 — Listend CID maps are mirror-derived lookup indexes

Claim `B-0316`: at listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`,
a successful IPFS mirror adds a hash↔CID pair to two in-memory maps and writes
a `<hash>.cid` sidecar. Failed mirrors enter only the bounded outcome log. Those
maps are what let a fetch by CID find held audio and a fetch by hash report an
alternative location.

## Order of behavior

1. `record_mirror` inserts `mirror_cids[content_hash] = cid` and
   `cid_index[cid] = content_hash` only for `MirrorOutcome::Mirrored`.
2. Every outcome, mirrored or failed, is appended to a `VecDeque` capped at
   `MIRROR_LOG_LIMIT` by dropping the oldest entry. `mirror_summary` counts
   mirrored versus failed outcomes in that retained log.
3. `content_id(hash)` and `hash_for_cid(cid)` read those maps. A carrier serving
   an item can use `content_id` as an alternative fetch answer; a CID-based
   input can be reversed to a local content hash.
4. `offer_to_ipfs` skips an item already present in `mirror_cids`, so a restart
   or a second pass does not rewrite the IPFS library.
5. On mirror success with a directory configured, `persist_cid` writes
   `<hash>.cid` under a storage timeout. Best-effort failure leaves the in-memory
   pair intact but loses the restart hint.
6. Directory loading reads valid `.cid` sidecars and restores both maps.
   Eviction removes both map entries and queues the `.cid` sidecar for unlinking.

## What is durable, rejected, and left behind

Durable: `.cid` sidecar files for successfully mirrored items, when a store
directory is configured. The maps and mirror log are in-memory and are rebuilt
on load from sidecars.

Rejected by the mirror path: no configured publisher or an already-mirrored
hash produces no add attempt. Failed/timeout adds record a `Failed` outcome but
no CID pair and no sidecar; the original local audio is unchanged. An invalid
`.cid` sidecar is ignored on load.

These CID pairs record this daemon's own successful offer; they are not proof
that the content remains retrievable from IPFS later. No mirror or load was
executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0316a | Implemented mirror maps and outcome log | `crates/oag-listend/src/lib.rs:818-831` |
| B-0316b | Implemented lookup accessors | `crates/oag-listend/src/lib.rs:766-779` |
| B-0316c | Implemented duplicate suppression and CID sidecar write | `crates/oag-listend/src/lib.rs:748-764`, `1123-1137` |
| B-0316d | Implemented sidecar reload and eviction cleanup | `crates/oag-listend/src/lib.rs:599-607`, `833-843`, `1153-1164`; finding 0153 |
| B-0316e | Implemented GET use of content ID | finding 0187 |
| B-0316f | Unchanged structure at current head | `git diff aad2d9b2..b87dcac9 -- crates/oag-listend/src/lib.rs` |

All source locations are at listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`.
Verification: source inspection via `git show` and a scoped diff. No mirror or
sidecar write was executed.

## Change since the previously explained commit

The explained commit did not have the mirrored-CID sidecar/index mechanism. At
the current head it is central to both startup skipping and CID-based lookup;
findings 0153 and 0187 describe adjacent loader/GET behavior, while this finding
records the index lifecycle.

## Next investigation

Re-fetch all branches and choose the next gap. The rewritten `SPEC.md` and
`http.rs` changes at the current listend head may contain behavior not yet
covered by findings 0183-0186.
