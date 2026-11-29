# 0260 — Pin discovery is an idempotent derived index

Claim `B-0260`: at core `fb54e431332a030a566099c76fb2558084765422`,
`pinned_cids` stores one row per CID, keyed by the CID itself. Re-recording a CID
updates only `pinned_at` and keeps the original `source`. `GET /api/v1/pins`
answers a recorded `holds` boolean or a bounded list; it never checks the IPFS
provider for live retrievability.

## Order of behavior

1. `record_pin` checks the CID length against the shared 128-byte limit, opens
   the local SQLite connection, and calls `pinned_cids::record`.
2. `record` upserts on CID conflict: `pinned_at` becomes the new time, while
   `source` remains from the first insert. Documented sources are `evidence`,
   `cli-pin`, `backup-pin`, and `host-page`.
3. `holds_pin` does a count query for one CID. `list_pins` clamps the caller's
   limit to `[0, 1000]`, lists CIDs by `pinned_at DESC, cid ASC`, and discards
   the source field. `pin_count` counts distinct rows.
4. `GET /api/v1/pins` requires `graph:read`. With `?cid=...` it returns that CID
   and `holds`; otherwise it uses default limit 100 and returns `pins`, `total`,
   and `limit`.
5. The handler passes the caller's raw `limit` into `list_pins` and also echoes
   that raw value in the response. Clamping occurs inside the service, so a
   request for `10000` can return at most 1000 pins while reporting
   `"limit": 10000`.
6. The module documents that migration `0015` backfills older rows from
   `evidence.metadata`'s `ipfs_cid` key.

## What is durable, rejected, and left behind

Durable: CID rows in the peer's SQLite database. No event is committed for a
pin record, and no provider state is inspected when answering discovery
queries. A garbage-collected or deleted block still leaves `holds == true`.

Rejected: overlong CIDs at `record_pin`, storage/authentication failures, and
list lengths beyond the service clamp. A failed `record_pin` from the evidence
path is logged and swallowed; the evidence event is still attempted. The source
field is operator metadata, not a permission or trust signal.

A recorded CID is therefore an assertion that this peer once recorded a pin,
not proof that it currently holds the bytes or that an evidence row's hash
matches them. The REST list omits source and timestamps, so a caller cannot
distinguish old from recent pins in that response. No endpoint was queried.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0260a | Implemented service record/list/hold/count | `crates/oag-graph/src/pins.rs:34-66` |
| B-0260b | Implemented SQLite upsert and ordering | `crates/oag-storage/src/repo/pinned_cids.rs:15-68` |
| B-0260c | Implemented REST handler and raw limit echo | `crates/oag-api/src/handlers.rs:308-337` |
| B-0260d | Implemented query shape | `crates/oag-api/src/dto.rs:162-170` |
| B-0260e | Documented record-not-live-check boundary and sources | `crates/oag-graph/src/pins.rs:1-21` |
| B-0260f | Added since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-graph/src/pins.rs crates/oag-storage/src/repo/pinned_cids.rs crates/oag-api/src/handlers.rs crates/oag-api/src/dto.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No database
query or HTTP request was executed.

## Change since the previously explained commit

The pinned-CID repository, graph service methods, query type, and REST handler
are additions in the compared range
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe..fb54e431332a030a566099c76fb2558084765422`.
Finding 0172 already records the record-not-live-check boundary; this finding
records the current storage shape, idempotency, limits, and response fields.

## Next investigation

Read `crates/oag-storage/migrations/0015_pinned_cids.sql` at the current head:
the exact table definition, backfill statement, and what happens on repeated
migration or pre-existing evidence metadata.
