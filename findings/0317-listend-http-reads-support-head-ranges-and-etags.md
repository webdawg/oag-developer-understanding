# 0317 — Listend HTTP reads support HEAD, ranges, and ETags

Claim `B-0317`: at listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`,
the HTTP GET routes are cache- and player-friendly: `HEAD` is treated as `GET`
with the body removed, audio responses advertise and honor one byte range, and
content-addressed items carry immutable ETags. The list route returns a bounded
page with total/offset headers.

## Order of behavior

1. `route` first handles malformed/too-large requests, then maps `HEAD` to
   `GET` with `head_only`. For every normal response, HEAD sets
   `Content-Length` to the would-be body length and clears the body.
2. The query string is split off the path, so `/audio?offset=0` is a list
   request. `parse_query` accepts `offset` and `limit`; unparsable values are
   ignored, and the caller clamps `limit` to `MAX_LIST_LIMIT`.
3. `GET /audio` copies one page of hashes under the lock, builds the newline
   body after release, and reports `X-Total-Count` and `X-Offset`.
4. `GET /audio/{hash}` lowercases and validates the 64-hex hash, snapshots the
   item plus any mirrored CID under a short lock, then derives the content type
   from sniffed bytes before falling back to declared type.
5. `parse_range` supports one `bytes=start-end`, `bytes=start-`, or suffix
   `bytes=-N` range. Multiple ranges are ignored; an unsatisfiable range gets
   `416` with `Content-Range: bytes */len`. A valid range gets `206` with an
   inclusive `Content-Range`.
6. Audio responses include `ETag: "<hash>"`, one-year immutable cache control,
   a sniff-derived filename, and `X-IPFS-CID` when a mirror is known.
   `If-None-Match` with `*` or the exact ETag turns the response into `304`,
   removing body and range fields.
7. `/ping` uses the same range and cache headers over a generated fixed WAV;
   `/ipfs/{cid}` is a read-only fetch path that applies the same audio rule to
   fetched bytes.

## What is durable, rejected, and left behind

Durable: no HTTP read writes graph/store state. A mirror CID may be returned as
a header, but that comes from the previously recorded CID index.

Rejected: invalid hash paths and unknown items return `404`; unsatisfiable
ranges return `416`; malformed or oversized requests are handled before
routing. A `304` carries no body, though HEAD still reports the entity's length.

The cache claim is content-addressed immutability, not freshness negotiation:
the ETag is the BLAKE3 hash from the filename. Range handling is one contiguous
stream, not multipart. No HTTP client or daemon was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0317a | Implemented route dispatch, HEAD, query split, list page | `crates/oag-listend/src/http.rs:406-562`, `803-823` |
| B-0317b | Implemented audio GET, ETag, cache, range, CID header | `crates/oag-listend/src/http.rs:563-687` |
| B-0317c | Implemented ETag matching and range parser | `crates/oag-listend/src/http.rs:793-866` |
| B-0317d | Implemented ping and IPFS read routes | `crates/oag-listend/src/http.rs:457-532`, `688-790` |
| B-0317e | Unchanged at current head | `git diff aad2d9b2..b87dcac9 -- crates/oag-listend/src/http.rs` (generic-stream and small response changes only in these paths) |

All source locations are at listend `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`.
Verification: source inspection via `git show` and a scoped diff. No HTTP
request was sent.

## Change since the previously explained commit

The route semantics above are present at
`aad2d9b2cc763239764fa8ba11ec7e871be00e11` and remain at
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`; the compared diff changes generic
stream signatures, active counting, and response-writing details, not these
rules. Findings 0185/0186 describe the carrier and framing; this finding
records the read semantics.

## Next investigation

Re-fetch and choose the next gap; if budget is tight, stop with this clean,
pushed checkpoint rather than starting a large new audit.
