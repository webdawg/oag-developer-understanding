# 0263 — REST assertion responses expose merged evidence metadata

Claim `B-0263`: at core `fb54e431332a030a566099c76fb2558084765422`,
`GET /api/v1/assertions/{id}` requires `graph:read` and returns the assertion
plus complete evidence, observation, dispute, and retraction lists. Evidence is
serialized as `oag_core::Evidence`; there is no typed `pinned_cid` field in the
response, so an IPFS CID appears only inside the merged `metadata` object under
`ipfs_cid`.

## Order of behavior

1. `EvidenceRequest` accepts `type`, URI/title/excerpt, `content_hash`,
   RFC3339 `observed_at`/`retrieved_at`, `pinned_cid`, and arbitrary JSON
   `metadata`.
2. `into_input` parses the two timestamps to Unix seconds and copies every
   other field into `EvidenceInput` without further validation; graph-layer
   validation happens later.
3. `get_assertion` authenticates the caller, parses the assertion ID, loads the
   assertion, and calls `list_evidence`, `list_observations`, `list_disputes`,
   and `list_retractions`.
4. `list_evidence` loads `Vec<oag_core::Evidence>` from storage. Each row's
   `metadata` is the JSON object built during projection, including the
   convenience `ipfs_cid` key when a typed CID was present in the event.
5. The handler serializes all four lists under `assertion`, `evidence`,
   `observations`, `disputes`, and `retractions`. No field filtering,
   pagination, or metadata redaction is visible in this handler.

## What is durable, rejected, and left behind

Durable on the read side: nothing. The response reflects projected rows in the
local SQLite database. The signed event remains the audit source, while the
projected evidence row is the query model.

Rejected: failed `graph:read` authentication, malformed assertion IDs, a
missing assertion, and storage errors. Request timestamps that are not RFC3339
are rejected during conversion for writes; the read response emits numeric
Unix seconds.

A caller can see both `content_hash` and the CID embedded in `metadata`, but
the endpoint does not verify either. An evidence row created before the typed
field existed has whatever its stored metadata contains; a row created after
the merge has the typed CID at `ipfs_cid`. No HTTP request was sent.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0263a | Implemented request DTO and timestamp parsing | `crates/oag-api/src/dto.rs:7-45` |
| B-0263b | Implemented authenticated response handler | `crates/oag-api/src/handlers.rs:105-128` |
| B-0263c | Implemented evidence list query | `crates/oag-graph/src/assert.rs:371-381` |
| B-0263d | Implemented serialized evidence shape | `crates/oag-core/src/evidence.rs:65-87` |
| B-0263e | Implemented merged CID metadata | `crates/oag-events/src/projector.rs:129-147`, `168-173` |
| B-0263f | Unchanged request fields since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/dto.rs` (only `PinsQuery` added later in the file) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No REST
request was executed.

## Change since the previously explained commit

`EvidenceRequest` and its `EvidenceInput` mapping are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`; the `dto.rs` diff adds the later
`PinsQuery` type, not these fields. Finding 0226 already records that REST
returns full audit rows. This finding records where a pinned CID is and is not
visible in that response.

## Next investigation

Trace the MCP assertion tool definitions at the current head: which graph
service calls they expose, whether they share REST authentication and rate
limits, and whether their evidence view matches this REST shape.
