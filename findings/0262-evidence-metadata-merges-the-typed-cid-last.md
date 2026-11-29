# 0262 — Evidence metadata merges the typed CID last

Claim `B-0262`: at core `fb54e431332a030a566099c76fb2558084765422`,
an `ADD_EVIDENCE` event carries both a typed `pinned_cid` field and free-form
`metadata`. The projector stores one JSON metadata object: caller metadata if
it is an object, otherwise `{}`, then inserts `ipfs_cid` from the typed field.
The typed field wins on collision, and this merged key is what migration 0015
backfilled into the pin index.

## Order of behavior

1. `AddEvidencePayload` declares `pinned_cid: Option<String>` with
   `#[serde(default)]`, so older signed events without the field still
   deserialize as `None`. Its doc calls the CID a retrieval pointer, never an
   independently verified claim.
2. `project_add_evidence` resolves the assertion and parses the evidence type
   before building the projected row.
3. `build_evidence_metadata` clones caller metadata only when it is a JSON
   object. A non-object value or `None` becomes an empty object rather than an
   event error.
4. If `pinned_cid` is present, the projector inserts it as the `ipfs_cid` key,
   overwriting any caller-supplied value at that key.
5. The resulting object is stored as the evidence row's `metadata`, beside the
   separate typed columns for `content_hash` and `retrieved_at`.

## What is durable, rejected, and left behind

Durable: the signed event retains both original fields; the projected evidence
row retains the merged metadata JSON. A typed CID therefore appears both as a
typed payload field and as a convenience metadata key. A caller-provided
metadata `ipfs_cid` survives only when no typed `pinned_cid` is supplied.

Rejected: an unknown assertion ID, an evidence type outside the closed parse
set, and storage projection errors. A non-object metadata value is not
rejected; it is replaced by `{}`. No check confirms that the CID is retrievable
or that its bytes match `content_hash`.

Because migration 0015 reads `metadata.ipfs_cid` rather than a typed column,
caller-supplied legacy metadata could also seed a pin-index row. That follows
from the shown query and merge rule; no upgrade was executed. No event was
projected here.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0262a | Implemented payload fields and legacy default | `crates/oag-events/src/payload.rs:62-83` |
| B-0262b | Implemented metadata merge | `crates/oag-events/src/projector.rs:129-147` |
| B-0262c | Implemented projected evidence row | `crates/oag-events/src/projector.rs:149-176` |
| B-0262d | Implemented migration consumer of the merged key | `crates/oag-storage/migrations/0015_pinned_cids.sql:16-25` |
| B-0262e | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-events/src/projector.rs crates/oag-events/src/payload.rs` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and scoped diffs. No event
projection or migration was executed.

## Change since the previously explained commit

`build_evidence_metadata`, `project_add_evidence`, and the payload fields are
unchanged between `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. Finding 0261 explains the migration
that consumes the merged key; this finding explains how the key gets there and
which source wins.

## Next investigation

Trace the REST assertion/evidence response DTOs at the current head: which of
`pinned_cid`, merged `metadata`, `content_hash`, and retrieval times are
exposed to an authenticated `graph:read` caller.
