# OAG developer understanding

Reverse-built, evidence-backed explanations of the Open Agent Graph family. The
goal is that a developer can understand real mechanisms without opening source.
Source references are an audit trail, not a substitute for explanation.

License: [AGPL-3.0-or-later](LICENSE).

## Start here

1. [JOURNAL.md](JOURNAL.md) — what has been investigated and what comes next.
2. [findings/](findings/) — mechanism findings `0001` through `0664`.
3. [flows/connection-register.md](flows/connection-register.md) — established and proposed cross-repository connections.
4. [diagrams/0001-local-assertion-commit.md](diagrams/0001-local-assertion-commit.md) — local assertion sequence.

Findings cite the commit they inspected. Live tracking lives in
[specs/revisions.md](specs/revisions.md): `latest` is the fetched branch head,
`explained` is how far the write-up has caught up. The loop keeps fetching and
never treats a catch-up as finished. This repository does not modify the target
repositories.

## Baseline inputs already explained

| Repository | Branch | Commit |
| --- | --- | --- |
| [open-agent-graph](https://github.com/webdawg/open-agent-graph) | main | `fb54e431332a030a566099c76fb2558084765422` |
| [oag-mesh](https://github.com/webdawg/oag-mesh) | main | `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574` |
| [oag-listend](https://github.com/webdawg/oag-listend) | master | `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41` |
| [oag-collisions](https://github.com/webdawg/oag-collisions) | master | `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b` |
| [oag-imagination-random-data-compute](https://github.com/webdawg/oag-imagination-random-data-compute) | master | `73fadb3ccdc6249fb21d0410e1b5a794be70fe40` |
| [data-roads](https://github.com/webdawg/data-roads) | main | `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e` |

Mesh locks core `ce1122589909c151056de33325b14d7022efe2f0`; its inspected
`oag-core` and `oag-crypto` source matches the inspected core checkout.
Imagination locks core `4bdef2d00b706b9d210b9f2b1678978f94a2b4f1`; its inspected
core, crypto, and storage source also matches, and it reads core storage.
Data Roads has no executable implementation. Shared names alone are not
integration.

## Current coverage

- Core local assertion commit and serialization, remote ingestion, sync,
  discovery, federation,
  cluster admission, gossip gravity/backoff order, sync hello durability and
  bounded client and server, sync wire claims, event identity, peer-ID
  derivation, domain-separated
  signing, derived event IDs, remote ingest, local commit, and commit
  serialization transactions,
  closed event payload vocabulary, node and alias
  type vocabularies, canonical identifiers, schema constraints, actor identity,
  types, permissions, key issue and revocation, doctor side effects, config
  resolution, embedded IPFS startup, persisted libp2p identity and shutdown
  ownership, crawler local named actors, public browser-side IPFS site
  bootstrap, transfer
  receipt assertions, verification, relay failure boundaries, and the
  verifying CLI fetch,
  roadmap proposal listing and separate corroboration signals,
  crawl,
  search, embedding providers, vector cache, and brute-force ranking, batch authority cache lifecycle,
  exact rebuild wipe boundary, the SQLite pool/migration configuration,
  the atomic graph rebuild transaction with redaction reapplication, the
  `VACUUM INTO` backup, and the separate row-level schema-version shim
  with its version-1/empty-chain no-op behavior and Admin/CLI
  convert-perm path,
  insertion-order replay, crawler fact-failure counters,
  projection-time target checks, crawler body acceptance, content hashing,
  narrow extraction, redirect-revalidated bounded fetch, fail-open robots subset,
  best-effort evidence pinning, optional LLM fallback,
  open normalized predicates, keyset
  and semantic search paths, offset and keyset pagination, trigger-maintained
  FTS indexes, evidence redaction projection, admin redaction surfaces, the
  local-only search-suppression lifecycle (reversible, no node join,
  rebuild-surviving, Admin-gated CLI/API/MCP, `--force` asymmetry) and the
  corrected evidence-FTS no-consumer boundary, the durable operator/fork table set
  audit (FK/no-FK invariants tied to rebuild treatment, replay/reapply order and
  tombstone counts, operator-vs-ingest writers, irreversible vs reversible, the
  separate fork viewer, and the evidence-FTS boundary), the evidence-FTS
  no-consumer/no-unsearched-search-path conclusion (schema/trigger-only index, only
  `nodes_fts` MATCH queries, relational evidence reads, no full-text evidence search,
  intended use still Unknown), the evidence retrieval traversal/coverage
  (`find_sources` OR edge/assertion/evidence traversal and `list_evidence`’s direct
  read, no status/order/dedup, flat Evidence list with assertion id but no edge/node
  context, self-loop-once, projection/event-log boundary, redaction/suppression
  non-filtering), the evidence-redaction visibility gap (separate Admin-only
  `redactions` tombstone keyed by the evidence event id, no join/redacted flag in
  evidence reads, NULL-text indistinguishability from never-textual evidence,
  search-only suppression that does not hide evidence reads, and the
  already-NULL-text tombstone edge), the redaction/suppression authorization/visibility
  matrix (Admin mutation/list vs graph:read evidence/actor/search; no tombstone join or
  reason in read responses; suppression keyword-only; CLI synthetic/local vs API/MCP real
  bearer keys; `--force` vs Admin), the actor redaction read/assurance parity (actor
  read no tombstone join; presence-only assurance 1.0 -> 0.7 / 0.3 -> 0.0; mean edge
  aggregation; Admin list/reason only; rebuild/no-FK/reapply), the --force/Admin policy
  and human ?key= exposure (CLI --force+synthetic Admin vs API/MCP real Admin/no
  --force; Admin security boundary; human ?key= graph:read, links embed key, no
  redaction actions/list; /ipfs-site separate), the redact-list/actor-assurance
  exposure (Admin list combines evidence/suppressed/actor tombstones, no assurance;
  actor assurance only in edge corroboration mean; actor read no assurance; human
  ?key= GraphRead/link propagation/no session-cookie-POST, no redaction/list/assurance
  route; remaining exposure/replacement Unknowns), CLI synthetic admin, migrate force
  gates, identity backup/restore,
  tensor and gravity storage/views, and durable operator interventions,
  subgraph limits and ordering, node and assertion JSON views, node-source
  evidence sweeps, subgraph soft bounds, and exact-then-FTS resolution.
  Database backup has one CLI caller and no restore command; identity
  restore is key-only. The projector maps validated payloads to
  projections with caller-enforced event-id idempotence and
  order-dependent cross-event references; the local commit/remote ingest
  single-transaction event write, origin advance, duplicate/fork/gap
  handling, remote signature/key-orig origin checks, and the
  `ProjectionOutcome::ActorDeclared` return; the repo write layer's
  insert-if-missing vs. plain-insert/foreign-key behavior, duplicate
  node/edge/actor/alias no-ops, duplicate assertion/key failures, and
  the missing-actor ordering dependency; the pull-only sync apply
  order (HashMap across origins, ascending sequence per origin), the
  1000-event server page and next-tick continuation, fork evidence
  with no in-loop resolution and the resolver/merge gap (parked head,
  read-only evidence/list/remove, no accept/merge path), and the actor
  foreign-key ordering stall/recovery conditions.
- Assertion identity, confidence, and extraction provenance, last-write status
  cache, origin-ordered history, human views, observation display versus
  scoring,
  closed evidence types and weights, verification result weights, visibility,
  connected-component source grouping, corroboration scoring, and its full
  REST/CLI surfaces.
- REST and MCP bearer authorization, read-tool shapes, first-run admin key, and
  shared rate budget,
  REST write DTO boundaries, router-wide body and rate limits, human-UI query
  keys, pagination, and escaped templates,
  unauthenticated status and
  metrics including verification-counter boundary, verification-result parsing, timestamp,
  latency bucket, chain-fragment, metrics-snapshot, rate-limit, and live-counter wiring boundaries,
  gateway
  signature, fanout, nonce, relay bounds, NTP wire answers
  kept separate from graph clocks, crawler-shared DNS validation and pinning,
  recorded CID pin index, migration, evidence metadata merge, and discovery,
  REST and MCP evidence surfaces and transport, request span and metrics wiring,
  manual gateway query
  boundaries, quorum agreement counting, silent NTP front-end failure, HTTP
  reverse-proxy path rewriting, deterministic DNS pinning, and re-verified
  event provenance with three-state UI display.
- The separate `oag-brain` evolution layer: its out-of-workspace build,
  one-shot and HTTP exchange modes, fixed two-pad attention, `tensor_pads`
  row, sync EMA interaction, concurrent-writer/last-upsert behavior, and
  the routing/data-pad ideas in spec/23 that the code does not implement.
- Mesh signing reuse, self-certified bridge declarations, caller-selected
  corroboration thresholds, committed JSON snapshot persistence, route
  limiters, blinded responder dispatch, onion relays, liveness-ordered peers
  with a non-persistent EMA, membership attestations, advisory responder
  acknowledgments, distributed
  route search, per-store sync, bounded HTTP pulls, inbound rate limiters,
  explicit anonymous-event prune, snapshot-persisted blinded dispatch, latest-wins
  responder acknowledgments, distinct-attester membership, symmetric bridge
  paths, distinct-cluster claim corroboration, escalating anonymous
  proof-of-work, dispatch-and-relay acceptance, derived-key onion layers, and
  the implemented base-to-mesh node adapter. The mesh transport's per-message
  Ed25519 authentication has no connection-level source check: the bridge
  self-reference check is constructor-only, and the anonymous, onion,
  route-search, read, prune, subscription, and inbox paths have no
  requester authentication. Replay and dedup are per-type: bridge and
  membership set inserts are idempotent, claim appends duplicates while
  distinct counts deduplicate, responder acks are timestamp
  last-writer-wins, and anonymous events append duplicates with
  escalating PoW and exact-equality merge. Pull anti-entropy trusts
  static-list peers and does not re-verify; anonymous `AllClear` is a
  `resolved`-set marker hidden by default, not an enforced state. The
  responder merge keeps the newest acknowledgment per responder but
  re-bumps the sequence on equal-timestamp re-merge. The unauthenticated
  `/sync/*` read endpoints expose full local snapshots, including resolved
  anonymous events and peer IDs, with no application-level pagination or
  rate limit. The responder inbox is an opaque-ID unauthenticated drain
  (unregister does not clear it), and the claim-value GETs are
  local-only, unauthenticated cross-checks. Anonymous search/prune are
  unauthenticated, and the persistence adapter is host-embedding: no
  in-repo runnable path calls `MeshNodeAdapter::load`/`save`. Route
  search is a caller-budgeted fan-out under a node-wide limiter; a
  returned path is not re-validated. Persistence is a host-driven
  seven-file set plus marker with no fsync or automatic save; torn
  sets are refused, not rolled back.
- Imagination's one-shot storage read, seed-dependent routing, bounded in-memory
  dream log, chained bounded forwarding, fallback random sources, inferred
  targets and resolver seams, scoped receipt verification, bounded TCP frames,
  local-only UDP answers, separate framed Reticulum carrier, verified
  file-sharding pads, and fan-out pad gathering.
- Listend admission, read-only check, advisory writability probe, dual byte
  bounds, bounded loading, persistence, and
  post-bind IPFS mirroring and CID indexes, closed audio-signature sniffing,
  deterministic
  generated audio, ping responses, bounded sessions, length-first frame
  decoding, concurrent UDP replies, bounded one-shot HTTP connections, and
  strict HTTP request framing, HEAD/range/ETag reads, bounded IPFS audio GET,
  Unix path binding, and
  process lifecycle; collisions prefix behavior, bounded tokenization,
  multi-probe recall, domain-separated primitive without a built dual index,
  multi-strategy experiments, and the separated physics aberration experiment.
- The oag-collisions example-only ranking and ordering experiments: EXP-024's
  prefix-versus-Hamming inversion, candidate-set, and top-1 measurement and
  EXP-008's unigram order invariance versus bigram order sensitivity, through
  `collide_by_hamming` and `collide_text`; the `EXPERIMENTS.md` result tables
  are recorded, not executed.
- The oag-collisions multi-probe API and EXP-025 example: `collide_multi_probe`
  combines the normal prefix ladder with perturbed length-8 buckets, does not
  re-filter the expanded set by `MIN_COLLISION_BITS`, and returns
  `shared_bits`/`hamming` for a caller to filter; the example reports the
  recorded 57/65/93 probe counts, 62/118/143 near-duplicate recalls,
  1/5/22 unrelated hits, the per-distance table, and the 1-flip
  recommendation. The example is recorded, not executed.
- The oag-collisions domain-separated SimHash primitive and EXP-026 dual-hash
  example: `simhash_with_domain` hashes `domain || token` with BLAKE3 and
  weighted majority votes; `dual_hash.rs` computes two domains over the same
  160 near/160 unrelated corpus and records A 117/160, B 36/160, union
  121/160, and 0/160 unrelated, with the 2.5-point union gain and 50-point
  hash spread recorded as an experiment, not a memory benchmark or an
  execution.
- The oag-collisions base-document recall experiment and EXP-027:
  `recall_variance.rs` measures 24 bases x 24 variants at a 32-token edit
  with standard/1-flip/2-flip predicates and near-zero bit positions; the
  record reports 20.8/50.0/95.8, 66.7/91.7/100, and 91.7/100/100
  min/median/max with 4.2/2.5/0.7 variant standard deviations, and
  concludes the recall is base-dependent and multi-probe stabilizes it.
  The example is recorded, not executed.
- The oag-collisions sensitivity example and EXP-007: `sensitivity.rs`
  maps 10..800 tokens against 1..64 edits (capped at half the document,
  8 seeds) to bits moved; the record reports a ~19.5-bit unrelated noise
  floor, sensitivity falling with unit count (800 units: 0.5 bits at e=1,
  7.8 at e=64), and the e2/e4 ranking gap collapsing from 5.1 bits at 10
  units to 0.1 at 800. The record concludes a ranking window, not a
  detection window. The same file contains fixed-50-budget/budget-sweep
  (EXP-014) and stride-vs-shuffle (EXP-015) panels whose records show the
  unit-count constraint is bypassable by a fixed budget and the stride's
  structural step function; all recorded, not executed.
- The oag-collisions prefix-level trade-off and EXP-004: `ranking_tradeoff.rs`
  builds a 200-token corpus with 60 requested variants (capped by
  `words/4+1` to 51 documents), indexes at 64/32/16/8 levels, and reports
  top-1, top ties, distinct bucket keys, and entry ratios. The record shows
  32 levels is the fewest without a tie (16/8 tied) while 60/20/8 tokens
  have no working level count; the default stays 64. The same file contains
  later panels for EXP-012/013/016/017/019-022; 0397 documents the sampling tokenizers
  and those panels; all recorded, not executed.
- The oag-collisions sampling tokenizers and the later EXP-016..022 panels: `WordsBudget`
  strides word/shingle units and includes index 0; `WordsShuffledBudget` uses a seeded
  Fisher-Yates subset restored to document order; `WordsWindowBudget` samples overlapping
  windows by window start. All build the full unit vector before sampling, so the budget
  bounds returned units and hashing, not transient allocation or index bucket storage. The
  later panels record stride-versus-window 1.0/0.0/1.0/0.0 versus 1.0/1.0/2.0/1.0 differing
  bits; false-negative rates 35.4% stride, 40.6% shuffle, 86.5% windows; window widths
  40.7/86.5/97.2/95.4%; the absorption sweep peaks at budget 200 (86.5%) and falls to 44.9%
  at 800; and the optimal-fraction sweep is withdrawn by EXP-022 because the 1600 peak
  moves from 25.1% to 49.9% with the grid. The example labels the absorption panel
  EXP-019; the record has no EXP-019 heading and folds it into EXP-020. The width-3 jump
  is read as the stride-4 gap closing (width 2 leaves 2-token gaps, width 3 closes
  the 2-token gap, widths 5/8 are continuous), and the budget-200 plateau is budgets 200-265; both are
  inferred from the stride formula. The example and records are not executed for this
  finding; no test/server/migration/client was run.
- The oag-collisions distribution example and EXP-023: `distribution.rs` measures a
  fine 10..200 budget grid, 100 pseudo-random positions x 5 seeds, a stride helper,
  a 0/1-2/3-5/6-10/11+ margin histogram, a residue table at budget 100, and an
  edit-length margin panel at budget 200. The record shows the rate is a step function
  of the window stride (same-stride budgets are identical; 8 of 19 adjacent pairs
  exceed their combined Wilson half-widths), the 2-token blind-spot fraction
  `(stride - window - 1) / stride` (50% at budget 100/stride 8), and a margin that
  grows with edit length (1.12 bits at 1 token to 4.06 at 16) while detection
  saturates (56.8% to 99.2%). The record's "62.2% of detections" is a denominator
  error: 62.2% is of all trials, or 73.9% of the 84.2% detections. The example and
  record are not executed for this finding; no test/server/migration/client was run.
- The oag-collisions detection-to-ranking chain (synthesis of 0398 and 0391): the
  1-2-bit margin is a detection-confidence signal, not the ranking key. `collide`
  searches prefixes 8..=64, returns the longest shared prefix and the full-hash
  Hamming distance, and sorts by prefix; `collide_by_hamming` re-sorts the same
  candidates by Hamming; `collide_multi_probe` widens the candidate set with
  perturbed 8-bit prefixes but does not re-apply the 8-bit floor. EXP-024 records
  +0.916 Hamming vs -0.443 prefix Spearman with edit distance, 22.3% prefix
  inversion among 10,409 pairs (29.7% among 62 candidates), 62/160 candidates
  (61% excluded), and a top-1 that is 4-token under prefix vs 2-token under
  Hamming. EXP-023's 84.2% detection and 62.2%-of-all-trials 1-2-bit margin
  (73.9% of detections) do not explain the ranking error; the candidate set is
  the recall limit. The finding also notes the HashMap/sort-key tie-order caveat:
  the corpus and LCG are deterministic, but tied candidates are not guaranteed
  to order the same across processes. The records are not executed for this
  finding; no test/server/migration/client was run.
- The oag-collisions multi-probe recall frontier (synthesis of 0392 and 0399): `collide_multi_probe`
  adds the standard 57-bucket ladder plus perturbed 8-bit prefixes (65 for 1 flip, 93 for 2)
  and sorts the union by Hamming, but does not re-apply the 8-bit floor. EXP-025 records
  62/118/143 near-duplicate finds, 1/5/22 unrelated hits, and 14 vs 3.9 near-per-unrelated
  ratios against the standard baseline (the 2-flip marginal over 1-flip is 25/17 ≈ 1.5). The
  1-flip scheme recovers every 2/4/8-token variant and 18/20 at 16; the far end remains at
  15/20 for 256 tokens even with 2 flips. The example counts all returned ids and does not
  filter by `shared_bits`, so its false-positive counts include sub-threshold items. The
  records are not executed for this finding; no test/server/migration/client was run.
- The oag-imagination TCP serving loop and pad gathering: `socket.rs` is a
  one-message-per-connection 4-byte JSON carrier with a 16 MiB cap, a
  pre-accept connection semaphore, a 30s inbound read timeout, and a 30s upstream
  forward timeout. A `Request` becomes an engine contribution, a resolver answer, or
  a `RouteTo`; the carrier forwards the same request over direct TCP, classifies
  the reply as `Answered`/`Forwarded`/`Failed`, and relays it or returns the
  partial request. A `PadRequest` returns the node's local pad and ignores the
  requested `pad_id`; `gather_file_with` sends an empty `pad_id` to every node,
  fans out with at most 32 in flight, collects `PadResponse`s, and lets
  `datapad::gather`/`reconstruct` select by the manifest's `pad_ids`. The
  gather is all-or-nothing. The finding records that the engine handle/resolver
  is not wrapped in a `Limits` timeout (the docs' "timeouts make each connection
  finite" covers the wire read and the forward, not the engine path), that the
  server is TCP-only for forwarding even though `gather_file_with` can use any
  `Transport`, and that the `pad_id` is a seam rather than a current selector.
  Source inspection only; no server, node, test, or client was run.
- The oag-imagination target inference and resolver chain: `Target::infer`
  maps URL/CID/peer prefixes to `Url`/`Cid`/`Peer`, other strings to `Query`,
  and non-strings to `Other`, but never produces `Target::Store`. The example
  composes `LocalResolver`, `StoreResolver`, `UrlResolver`, `CidResolver`, and
  `PeerResolver`, yet the `Store` arms are unreachable through the engine's
  `Target::infer` path; `StoreResolver` and the local store arm need a typed
  `Target::Store` that no engine path constructs. `UrlResolver` answers HTTP
  errors as a status JSON object, uses no explicit timeout, and returns `None`
  for transport/non-UTF-8 failures; `CidResolver` trusts gateway bytes without
  checking the CID; `PeerResolver` calls `fetch`, dropping the receipt that
  `HttpPeerFetcher` can return and that `verify_receipt` can check. The
  verifier and the signed transfer request exist, but the normal peer resolver
  does not verify. Source inspection only; no resolver, network call, test,
  server, or client was run.
- The base transfer receipt wiring and the imagination clone: the base
  `oag-api`/`oag-cli` path signs a request, POSTs it, requires the
  `x-oag-transfer-receipt` header, recomputes the content hash, runs the full
  `verify_receipt` (CID, client nonce, peer/key pairing, signature, 300s skew,
  mutual `receipt_hash`), checks the expected server peer ID, relays through
  configured peers with per-hop re-signing and path/cycle handling, and records
  a `sent_to` assertion plus `service_receipt` evidence on the client after
  verification and on the server before responding. The imagination
  `HttpPeerFetcher`/`PeerResolver` are written to the same route/header, but
  `PeerResolver` calls `fetch` and drops the receipt; the local
  `verify_receipt` checks only the client nonce, content hash, and signature
  under a caller-supplied key, not the CID binding, mutual `receipt_hash`,
  clock skew, or peer-ID/key pairing. The imagination crate does not depend on
  `oag-api`, does not implement the base route, and has no adapter; its
  `fetch` returns bytes with a missing/invalid receipt. The typed
  `Target::Store` path remains unreachable through `Target::infer`; direct
  construction is a test/example convenience. Source inspection only; no
  transfer, resolver, test, server, or client was run.
- The imagination dream log: `Engine::handle` records only answered requests
  as clones in `DreamLog`, a per-engine FIFO with a 1,000-entry cap and an
  8 MiB serialized-size cap. `record` caches the serialized size and evicts
  the oldest until both caps hold; a single entry larger than the byte cap is
  evicted entirely, leaving the log empty. The log is not routing or pad
  state. The record point is after the node's contribution and resolver
  answer; the hop-budget check is after the resolver, so an answer at the
  budget is recorded while an unfulfilled over-budget request is not.
  Queries are `dreams()`/`for_target` (exact JSON target equality)/
  `for_node` (any contribution node ID)/`last`, plus counts and bytes; there
  is no ID/time/answer query, no persistence, and no wire/API dream query.
  The log stores the resolved answer and contribution chain, not a transfer
  receipt. Source inspection only; no test, server, or client was run.
- The data-pad split/gather/reconstruct library: `split` rejects a zero shard
  count, uses a ceiling shard size (`len.div_ceil(count).max(1)`), chunks the
  data, pads to exactly the requested count with empty tail shards, and
  returns a manifest with the blake3 file hash, the ceiling, and default
  `pad-0..` IDs; `split_to_pads` substitutes the supplied pad IDs. `gather`
  maps manifest pad IDs to `DataPad`s, walks them in manifest order, clones
  shards, and returns `CountMismatch` with `actual` set to the manifest index
  for a missing pad or shard; `reconstruct` checks the shard count, sorts by
  index, rejects gaps/duplicates with `OutOfOrder`, concatenates, and checks
  the blake3 hash against `file_id`, never using `shard_size`. The library is
  not erasure coding or redundancy; a missing shard is an error. The socket's
  32-way all-or-nothing fan-out is 0401. Source inspection only; no
  split/gather/reconstruct/socket/test was run.
- The contribution randomness sources: `Engine::handle` draws each 32-byte
  contribution from a `RandomSource` (`source.rs:15-196`); the default is
  `SoftwareRandom` via `Engine::new`/`NodeAdapter::load`. `MixedSource<F>`
  always draws a software candidate, uses only `candidate[0] as f32 / 255.0`
  and a strict `<` against the clamped `random_probability` to choose the
  candidate or a caller `real_data` closure, and falls back to the candidate
  when the closure returns `None`; the choice is a 256-bin approximation (at
  1.0 one first-byte value still takes the real-data branch; at 0.0 it always
  asks real data). `HardwareRandom` is a software-fallback placeholder;
  `DeviceRandom` reads exactly 32 bytes from a path (default `/dev/hwrng`)
  and falls back to software on any open/read/short-read failure, with no
  log/retry. The mixed/hardware/device sources are exported and tested but
  not the default node path; the convergence example uses a custom
  `CounterSource`. Source inspection only; no source/engine/example/test was
  run.
- The pad-learning path: `Engine::handle` routes only; `observe_hop` is the
  learning call. For a known neighbor, `Answered` multiplies the slot by
  `exp(HOP_STEP)`, `Forwarded` does nothing, `Failed` multiplies by
  `exp(-HOP_STEP)` (`HOP_STEP=0.1`), then the pad is normalized to mean 1.0
  and the first `neighbors.len()` slots are floored at 1% of their mean and
  renormalized. The floor is on the stored pad, caps the max/min ratio at
  about `neighbours / 0.01`, and bounds recovery at `ln(ratio)/0.1`
  decisions; source tests measure a <=400 ratio for three neighbours after
  1,000 cycles and recovery <=200 for four neighbours (analytic ~60; the
  convergence example records 1,061 pre-floor and ~69 post-floor). `route`
  is a deterministic BLAKE3-seeded weighted choice over the first neighbor
  slots with its own 1% / 1e-12 floor and does not modify the pad;
  `reinforce` is additive, out-of-range ignored, no normalization/floor, and
  the convergence `--no-signal` control uses it to reproduce the old
  rich-get-richer ~96% behavior; the signal path uses `observe_hop`.
  `combine_pads` adds element-wise, no normalization, truncates to the shorter
  length. Source inspection only; no engine/example/test was run.
- The alternate carriers: `ProxiedTransport` tunnels the framed JSON through
  an HTTP CONNECT proxy (status line 200, then `write_message`/
  `read_message`); `HttpIpfsPublisher` POSTs a multipart `file`/`message`
  part to `<api>/api/v0/add` and returns `Hash`; `PublishingIpfsTransport`
  publishes and answers `{"cid":...}` while ignoring the destination;
  `IpfsTransport` treats the address as a CID, fetches through a
  `CidFetcher`, and parses the bytes as a `Message`; `HttpTransport` POSTs
  JSON to `<address>/oag-imagination/v1/message`; `UdpTransport`/
  `serve_udp_on` do one JSON datagram in/out with `MAX_DATAGRAM_BYTES`
  65,507, drop unparseable datagrams, handle only `Message::Request`,
  ignore the `HandleOutcome`, and send the mutated request back (local
  answers only, no routed forwarding, no pad requests); `ReticulumCarrier`
  is a trait seam with no implementation. The UDP server has no TCP-style
  limits/timeouts. Source inspection only; no carrier/proxy/IPFS/UDP/test was
  run.
- The imagination node read adapter: `NodeAdapter::load` opens the oag pool
  with `open_pool` (base migrations only), acquires one connection, reads
  this node's pad from `tensor_pads` (missing -> empty `Vec<f32>`), lists
  peers, skips self and peers with no address, takes each peer's first
  address, and builds `Engine::with_source(hex(node_peer_id), pad,
  neighbors, SoftwareRandom)` with shard `None`. It writes no pad/peer rows,
  adds no migrations, and returns only the engine; the pool/connection
  drop, so it is a one-shot snapshot, not a subscription. A missing pad with
  neighbors is zero-filled to the neighbor count by `with_source`; the
  tests cover a loaded pad/one address and missing-pad/self/no-address, but
  not missing-pad-with-neighbors. Acquire errors become
  `NodeError::Sqlx(String)`, query/open errors `NodeError::Storage`; no
  retries/timeouts/address validation/sorting. Source inspection only; no
  database/pool/engine/test was run.
- The full file gather: `gather_file_with` sends one empty-pad-id
  `PadRequest` per node over `Arc<dyn Transport>` with a 32-permit semaphore
  and a `JoinSet`; each task maps semaphore/transport/join errors to
  `DataPadError::Transport`, accepts only `Message::PadResponse` (else
  `NotAPad`), and collects pads in completion order; `datapad::gather`
  selects by manifest `pad_ids`, then `datapad::reconstruct` applies
  count/order/hash checks. The first failing completion returns immediately;
  the `JoinSet` drop abandons the remaining tasks (Tokio behavior, Inferred),
  so the result is all-or-nothing and no partial file escapes. The requests
  do not use manifest pad IDs (the server returns the local pad and the
  manifest selects), nodes are not deduplicated, the semaphore bounds
  concurrency not total tasks, and there is no outer gather timeout.
  `gather_file` is the `TcpTransport` wrapper. Source inspection only; no
  gather/transport/node/test was run.
- The separate Reticulum adapter: `oag-imagination-reticulum` derives a
  Reticulum identity from a seed string, connects a `TcpClient` to an
  uplink, and holds an announce receiver; sends serialize, wait for the
  destination announce (30s), link activation (15s), frame JSON + 4-byte
  length (8 MiB max) in 1400-byte chunks, and wait up to 15s for a
  reassembled reply; `ReticulumCarrier::send` maps every error to `None`
  and `Transport::send` maps that to a generic `TimedOut` io error.
  `serve`/`serve_on` announce every 5s, keep a per-link `Reassembler`, and
  answer only `Message::Request` by locking the engine, calling
  `engine.handle` in place, and sending the mutated request back; they do
  not forward `RouteTo`, relay, gather, or persist. `local_address(seed)`
  recomputes the identity because the transport does not store the seed; a
  different seed yields a different address. The loopback test (real link,
  no graph/TCP engine carrier/public network) and the test-only TCP
  `integration.rs` (real oag DB, NodeAdapter, 3-node chain) are inspected,
  not executed. Source inspection only; no Reticulum/engine/test was run.
- The example composition and absent production wiring: the imagination repo
  has no binary; `examples/node.rs` is the only application-level node
  composition. It takes `<oag.sqlite> <node-peer-id-hex> <listen-addr>`,
  hex-decodes the peer ID, loads the 0409 adapter, builds a five-resolver
  `CompositeResolver` in order Local (empty), Store (in-memory), Url, Cid
  (`HttpGatewayFetcher` to hardcoded `https://ipfs.io`), and Peer
  (`HttpPeerFetcher` with a fresh `oag_crypto::PeerIdentity::generate()` per
  run), logs to stderr, and calls TCP `socket::serve` forever. The comments'
  "assembled from the resolvers the node happens to have" overstate the
  code: the list is hardcoded, the store is not the oag store, and the peer
  path uses `fetch` (no receipt verification). No Reticulum seed/uplink,
  gather path, persistence, custom source/shard, graceful shutdown, or
  metrics. The Reticulum crate has no example/binary (loopback test only);
  `integration.rs` is test-only TCP. Source inspection only; no
  example/engine/database/resolver/server/client was run.
- The TCP 3-node chain: `integration.rs:70-139` (test-only) builds in-memory
  `node-a`/`node-b`/`node-c` engines (C zero pad/no neighbors and a resolver
  answering `answer-from-c`; A/B 32-slot pads with one neighbor and `None`
  resolvers), serves them with `serve_on` (default 30s/30s/1024), sleeps 50ms,
  sends one request to A, and asserts the answer and exactly contributions in
  order A/B/C. A/B/C each append a contribution, resolve or route via
  `Engine::handle` (resolver before `MAX_ROUTE_HOPS`, no reinforcement), and
  the TCP server's `forward_and_observe` opens a new connection per hop,
  classifies `Answered` when the upstream response has an answer else
  `Forwarded` (a `NoRoute`/`TooManyHops` unanswered response is relayed as
  `Forwarded`, not `Failed`), observes the hop, and relays;
  connect/write/read failure observes `Failed` and writes the original
  request back unanswered. It exercises the in-memory chain and relay, not
  the adapter/storage/Reticulum/gather/pad-learning effect/failure paths; the
  companion full-stack test covers the adapter/storage read and a
  single-node answer. The 50ms sleep is not a readiness barrier; handles are
  aborted, not joined. Source inspection only; no test/engine/server/client/
  database was run.
- Refusal paths: `NoRoute` (empty neighbor list), `TooManyHops`
  (64-contribution forwarding budget checked after the resolver), and a
  failed forward (`forward_and_observe` connect/write/read/non-Request
  failure) have no distinct wire status. `Request` has only
  id/target/payload/contributions/answer; `NoRoute`/`TooManyHops` are
  written back as `Request` with `answer: None` and the contributions so
  far, and a failed forward writes the local request back. `send`/
  `send_with` return that `Request` on I/O success; the caller must check
  `answer.is_none()`, and the response cannot distinguish the refusal
  reasons. The engine budget tests cover near-limit RouteTo, at-limit
  TooManyHops with 64 contributions, and an answerable long chain; the TCP
  3-node chain uses 3 hops and never refuses. `forward_and_observe` observes
  Failed on failure (no relay) and Forwarded for a relayed unanswered
  response (no pad change), relays it; the client-relay and non-route
  writes are ignored, so a client write failure can drop the connection.
  Source inspection only; no engine/test/server/client/database was run.
- The unreachable-next-hop test: `socket.rs:798-837` (test-only) drops a
  listener to get a closed port, builds `node-a` with a `[1.0; PAD_DIM]`
  pad and one dead neighbor, a `None` resolver, default limits, a 50ms
  startup sleep, and a 5s client timeout; it asserts the response has
  `answer: None`, exactly one contribution `node-a`, and no hang. The path
  is A appends/resolves None/routes to the dead neighbor,
  `forward_and_observe` connect is refused and observes `Failed`,
  `serve_on` writes the local request back. The test proves the
  refused-connect no-hang/local-unanswered behavior but does not inspect
  the engine's pad, so the `Failed` penalty is code behavior, not asserted;
  it does not cover write/read/non-Request/client-relay failures or relayed
  `NoRoute`/`TooManyHops` propagation. The 2-node successful chain test
  (`:679-711`) asserts the answer and 2 contributions without pads. No
  inspected example/test defines a general `answer: None`
  retry/fallback/typed-refusal policy. Source inspection only; no
  test/engine/server/client/database was run.
- Pad learning under TCP forwarding: the only TCP-path pad mutation is
  `forward_and_observe` -> `Engine::observe_hop`. From the tests' uniform
  32-slot pad of 1.0, one Answered hop leaves the chosen slot at ~1.10155
  and the other 31 at ~0.99672 (ratio exp(0.1)); one Failed hop leaves
  ~0.90754/~1.00298 (ratio exp(-0.1)); the floor (0.01) does not bind. The
  3-node chain: A observes B as Answered and B observes C as Answered; C
  doesn't observe its own answer and its zero pad isn't updated. The
  unreachable test: A observes the refused connect as Failed. The tests
  assert only the answer/contributions and move the engines into spawned
  tasks, so the pads/observations are not asserted; the 0407 unit
  tests/convergence example cover the math/recovery, not the TCP relay's
  outcome choice. A pad-inspection test would need a kept engine
  handle/callback or a second request. The pad is updated before the
  client-relay write, so a client write failure still leaves the
  observation. Source inspection only; no engine/test/server/client/database
  was run; the arithmetic is derived, not executed.
- The imagination client API contract: `send`/`send_with` return
  `Ok(Message::Request)` for any request response, including
  `answer: None`; only a non-Request/transport/JSON/16 MiB error is Err.
  The Reticulum crate has `ReticulumCarrier::send` -> Option (any error ->
  None) and `Transport::send` -> generic TimedOut io error. The repo's
  client call sites are tests: integration full-stack/3-node, socket
  2-node/full-server/unreachable/IPFS-publish/HTTP/tunnel/UDP/custom assert
  Some or None/ID as appropriate; the full-server test checks only
  is_ok/elapsed; the IPFS retrieve test checks the request ID, not the
  answer; the Reticulum success test retries at the test level and asserts
  None for unknown/bad destination. No example/production client implements
  a retry/fallback/typed-refusal policy; `node.rs` is a server and
  `convergence.rs` is an engine-direct learning loop. The base transfer
  client has a different receipt/--out contract (0403). A client must add
  the policy; `answer: None` is ambiguous among NoRoute/TooManyHops/failed
  forward/relayed dead end, with contributions the only metadata. Source
  inspection only; no client/engine/test was run.
- Proposed pad-inspection test: no source test reads `engine.pad` after a
  real TCP forward; the current TCP tests move the `Arc<Mutex<Engine>>`
  into `serve_on` and keep only the response. Proposed test-only design:
  keep `Arc` clones outside, snapshot the pad, send, read after the
  response; assert the 0416 one-hop values for Answered (chosen/other
  ~exp(0.1), ~1.10155/~0.99672), Failed (~exp(-0.1), ~0.90754/~1.00298),
  and Forwarded (1.0 multiplier, effectively unchanged on an already
  normalized/floored pad); 3-node must show A/B gaining and C unchanged;
  the Forwarded scenario needs a downstream that refuses (empty
  neighbors/`None` resolver) so the upstream observes `Forwarded`, not a
  dead connect. Proposed, not present; the source repo is not modified and
  no test was run. 0407 unit tests/convergence cover the arithmetic/
  recovery directly.
- The typed-refusal model: the base transfer has a typed success/receipt
  and two-sided record (client verifies content/receipt/identity/expected
  server, records, returns `VerifiedFetch`; CLI writes `--out` only after
  success; server records before responding; non-success HTTP is
  `TransferError::Internal` with status/body, not the server's typed
  variants; the receipt has no status/reason/route; the write is a direct
  `std::fs::write`, not temp+rename). The engine has
  `answer: Option<Value>`, an internal `HandleOutcome`
  (`NoRoute`/`TooManyHops`), and `send_with` returns the request even when
  `answer: None`; `forward_and_observe` classifies `Answered`/`Forwarded`/
  `Failed`, but the wire has no refusal status. A client cannot tell origin
  `NoRoute`, origin forward failure, relayed `NoRoute`/`TooManyHops`, a
  failed forward after upstream hops, or a 64-contribution budget stop.
  Proposed, not implemented: a distinct response/enum or response envelope
  with a reason taxonomy, a transport/client contract returning it, and a
  separate decision on durable refusal logging; the base receipt is a
  success-only content proof, and the engine's only dream log is
  answered-only/in-memory. The base record can outlive a client rejection;
  the engine has no equivalent refusal record. Proposed model, no source
  change; no client/engine/test was run.
- Multi-neighbor TCP pad/route test: `Engine::handle` computes the seed
  from its own contribution (the last after appending) and calls `route`
  with the pre-forward pad; `route` (`engine.rs:259-294`) reads the first
  `neighbors.len()` slots, clamps negatives, floors relative to their
  mean, hashes `ROUTE_DOMAIN || seed`, and walks the cumulative weights.
  `forward_and_observe` (`socket.rs:617-654`) classifies the chosen next
  hop as `Answered`/`Forwarded`/`Failed` and `observe_hop` (`:571-584`)
  multiplies only the chosen slot, then normalizes/floors the whole pad.
  Current tests have one neighbor per relevant node (2-node
  `socket.rs:679-711`, 3-node `integration.rs:70-139`, unreachable
  `socket.rs:798-837`), and 0418 is one-neighbor; none asserts which
  neighbor was chosen or that the non-chosen neighbor was not contacted.
  Proposed, test-only design: keep the 0418 outer `Arc`/snapshot/
  read-after-response pattern; use a fixed `RandomSource` (the trait is
  public at `source.rs:15-18`; the example's `CounterSource` is the same
  idea) or compute the expected choice with `route` from the pre-send pad
  and the origin contribution's chain value. Four scenarios: A chooses
  between answerers B/D (B wins, D not contacted, B slot gains
  exp(0.1)); A chooses a forwarder B to answerer C (A/B/C, both choices
  asserted, D not contacted); A chooses a forwarder B whose downstream C
  refuses `NoRoute` (A/B answer None, A and B see `Forwarded` and are
  effectively unchanged on an already normalized/floored pad, D not
  contacted); A chooses a dead B while D is alive (response one
  contribution A/None, B slot gains exp(-0.1), D not contacted). Assert
  the first two slots are routing and the rest padding; assert the
  chosen/other ratio and mean, not the non-chosen slot's absolute
  pre-send value (normalization can rescale it); use f32-relative
  tolerance; keep the `Arc` clones outside and read after `send` returns;
  the 50ms sleep is not a readiness barrier. Proposed, not present; the
  source repo is not modified and no test was run.
- Multi-hop multi-choice TCP pad/route test: 0420 extended to two
  multi-choice nodes. A chooses between B/D and B chooses between C/E,
  with C/E leaves and D a non-chosen neighbor at A; the 3-node
  `integration.rs:70-139` has one neighbor per node, so it cannot
  distinguish the pad's choice from the only option. Proposed, test-only
  design: keep A and B `Arc<Mutex<Engine>>` clones outside `serve_on`,
  snapshot both pre-forward pads, and compute the expected choices with
  `route` from the pre-forward pads and the relevant contribution chain
  values (A's seed is A's own contribution, first in the response; B's
  is B's own, second). Fixed `RandomSource` values make the seeds
  reproducible; choose/verify the pads so the expected choices are B at A
  and C at B. Scenarios: (1) 2x2 Answered — A->B, B->C, C answers, E/D
  not chosen; response A/B/C, A/B chosen slots gain exp(0.1), D/E not
  contacted; (2) 2x2 Forwarded at the second hop — C has no neighbors/
  `None` resolver and returns `NoRoute`; B observes C `Forwarded` (1.0),
  relays unanswered to A, and A observes B `Forwarded` (1.0); response
  A/B answer None; D/E not contacted; chosen slots ~1.0 on the already
  normalized/floored pad; (3) 2x2 Failed at the second hop — C dead; B
  observes `Failed` on C and penalizes C's slot by exp(-0.1), writes the
  local B request back unanswered; A reads an unanswered `Message::Request`
  and classifies B `Forwarded` (1.0), not Failed; response A/B answer
  None; B's ratio ~exp(-0.1), A's ~1.0; D/E not contacted. The failure
  asymmetry is the point: B observes the failed connect; A sees a
  forwarded unanswered response. Assert the first two slots at each node
  are routing and the rest padding; assert the chosen/other ratio and
  mean, not the non-chosen slot's absolute pre-send value (normalization
  can rescale it); f32-relative tolerance; the 50ms sleep is not a
  readiness barrier. Proposed, not present; the source repo is not
  modified and no test was run.
- Concrete typed-refusal client design: the engine client currently
  returns `Ok(Request)` even when `answer: None`; `HandleOutcome`
  (`NoRoute`/`TooManyHops`) and the carrier's `Forwarded`/`Failed` are
  internal and not on the wire. The base transfer has `TransferError`/
  status mapping and `VerifiedFetch`, but `fetch_and_verify` collapses
  non-success HTTP into `Internal`, and its receipt is a
  content/immediate-server proof with no status/reason/route. Proposed
  design: an `Outcome` enum (`Answered` vs `Refused` with `NoRoute`,
  `TooManyHops`, `ForwardFailed` with hop/kind, `Relayed` with inner
  reason/path, optional `Timeout`/`Internal`), an additive
  `send_typed` returning `Result<Outcome, TransportError>` (or a single
  error enum with a clear `Refused` variant), and a versioned response
  envelope (e.g. `Message::Response(TypedResponse)`) carrying
  `request_id`, outcome/reason, contributions, and optional origin/hop
  detail; the old `Message::Request`/`send_with` path remains for
  compatibility. The server must attach the final outcome; an intermediate
  relays the inner reason (optionally `Relayed` with `via`) while its pad
  observation stays `Forwarded` for a relayed refusal or `Failed` for a
  forward failure. The pad observation and client reason must stay
  separate: a relayed `NoRoute` is still a `Forwarded` hop (no pad
  change), and a failed connect is `Failed` at the node that attempted
  it. A `Timeout` reason needs a defined deadline scope; the current
  source has per-connection/per-hop timeouts, not an overall request
  deadline. Client policy (retry/fallback/logging) is application-level;
  the engine client only has an origin address, so fallback needs a
  higher-level registry/router, and the base transfer client also has no
  retry/fallback. Durability/observability is a separate choice: the
  answered-only/in-memory `DreamLog` would need extension or a new log if
  refusals are recorded; the base transfer's two-sided graph records are
  not required for a typed refusal. Proposed test matrix: origin
  `NoRoute`, `TooManyHops`, origin `ForwardFailed`, relayed
  `NoRoute`/`TooManyHops`, second-hop `ForwardFailed` (the attempting
  node gets `ForwardFailed` and penalizes its hop; the origin relays the
  inner reason), transport/protocol error (`Err`, not `Refused`), and a
  compatibility check that the old `send_with`/wire path still returns
  the current `Request` shape. The 0414/0415/0417 tests currently assert
  `answer: None`/contributions; a typed design would add reason
  assertions. Proposed, not present; the source repo is not modified and
  no test was run.
- Longer multi-hop multi-choice TCP pad/route test: 0420 covered one
  choice and 0421 a 2x2. 0423 extends to A choosing B/D, B choosing
  C/E, and C choosing F/G, with F/G leaves and D/E non-chosen
  answerers. Proposed, test-only design: keep A/B/C `Arc<Mutex<Engine>>`
  clones outside `serve_on`, snapshot all three pre-forward pads, send
  one request, read all three after `send` returns, then abort. Expected
  choices are computed with `route` from the pre-forward pads and the
  contribution chain values (A's seed is A's own contribution, first;
  B's second; C's third); fixed `RandomSource` values make the seeds
  reproducible, and the pads/fixed sources should be chosen/verified so
  the expected choices are B at A, C at B, and F at C. Scenarios:
  (1) three-choice Answered — A->B, B->C, C->F, F answers; G answers but
  is not chosen; D/E non-chosen; response A/B/C/F, answer F; A/B/C
  chosen slots gain exp(0.1); D/E/G not contacted; chosen/other ratios
  ~exp(0.1), means ~1.0. (2) three-choice Forwarded at the last choice —
  F has no neighbors/`None` resolver and returns `NoRoute`; G answers but
  is not chosen; F relays unanswered to C; C observes F `Forwarded` (1.0),
  relays to B; B observes C `Forwarded` (1.0); B relays to A; A observes
  B `Forwarded` (1.0); response A/B/C/F with no answer (F's contribution
  is present because F refused); D/E/G not contacted; all chosen/other
  ratios ~1.0 on the already normalized/floored pad. (3) three-choice
  Failed at the last choice — F dead; C's connect to F fails, so C
  observes `Failed` on F, penalizes F's slot by exp(-0.1), and writes
  the local A/B/C request back unanswered; B observes C `Forwarded`
  (1.0, not Failed); A observes B `Forwarded` (1.0); response A/B/C with
  no answer; F is not in the contributions because the connection
  failed; D/E/G not contacted; C's ratio ~exp(-0.1), A/B's ~1.0. The
  asymmetry is the point: the failure is observed by C, the node that
  attempted the forward, while B/A only see forwarded unanswered
  responses; the Forwarded response includes F, while Failed stops at C.
  Assert the first two slots at each node are routing and the rest
  padding; assert the chosen/other ratio and mean, not the non-chosen
  slot's absolute pre-send value (normalization can rescale it);
  f32-relative tolerance; the 50ms sleep is not a readiness barrier;
  0407 covers floor/recovery. Proposed, not present; the source repo is
  not modified and no test was run.
- Client-side `answer: None` policy/test matrix: the engine client
  currently returns `Ok(Request)` even when `answer: None`; the
  `HandleOutcome` (`NoRoute`/`TooManyHops`) and the carrier's
  `Forwarded`/`Failed` are internal and not on the wire, and there is no
  client policy. The base `peer_fetch` writes `--out` only after
  `fetch_and_verify` succeeds (direct `std::fs::write`, not temp+rename)
  but maps any error to anyhow, has no typed refusal reason, and has no
  retry/fallback; non-success HTTP becomes `TransferError::Internal`, so
  the server's taxonomy is not surfaced. Proposed pure policy:
  `Action` (`UseAnswer`, `RetryOrigin { next }`, `Fallback { next }`,
  `Report(RefusalReason)`, `Abort(TransportError)`, `Escalate`) and a
  `PolicyContext` (origins, attempts, deadline, allow_fallback,
  max_attempts, backoff), with a pure `decide(outcome, context) ->
  Action`. `RetryOrigin { next }` means the next configured origin, not
  the same origin. `Answered` -> `UseAnswer`, no retry; the caller's
  write/commit/record happens only after success. `NoRoute` ->
  fallback/retry another origin if allowed, else report; no same-path
  retry by default. `TooManyHops` -> no blind same-path retry; only an
  explicitly allowed different budget/route/origin. `ForwardFailed` ->
  fallback/retry another origin if plausibly transient, else report
  hop/kind; distinguish `Connect` from `Write`/`Read`/`NotARequest`.
  `Relayed` -> surface the inner reason, then apply the inner rule.
  `Timeout` -> retry/fallback only with a retry budget/transient
  failure, else report; the deadline scope is a design Unknown.
  `Internal` -> report/abort by default. `Err(TransportError)` -> the
  default retryable category with backoff/timeout/max attempts, but no
  success side effect until a verified `Answered`; classify the error
  because a malformed/protocol response may not be safely retried. The
  pure policy can be unit-tested with injected outcomes; fallback needs
  a higher-level origin/neighbor registry/router because the engine
  client has one origin address. Test matrix: unit tests of `decide`
  with injected outcomes/contexts (zero/one/many origins, max
  attempts/deadline, each refusal reason, answered/transport split); a
  stub typed transport integration matrix to verify next-origin/
  fallback, no write/commit/record on refusal or transport error, stop
  at attempt/deadline, and refusal-vs-transport distinction; a
  compatibility test that old `send_with` still returns
  `Ok(Request)` with `answer: None`; and a base `peer_fetch` contrast
  test that `--out` is written only after success and is not
  created/overwritten on failure (fresh path; a pre-existing file would
  remain; the direct write is not atomic). The 0414/0415/0417 tests
  currently assert `answer: None`/contributions; a typed client/policy
  would add reason assertions. The 0420/0421/0423 pad/route tests are
  server/pad tests and do not exercise this policy. Proposed, not
  present; the source repo is not modified and no test was run.
- Four-choice multi-hop multi-choice TCP pad/route test: 0420 covered
  one choice, 0421 a 2x2, and 0423 a three-choice chain. 0425 extends
  to A choosing B/X1, B choosing C/X2, C choosing D/X3, and D choosing
  E/X4, with E the chosen leaf and X1–X4 non-chosen answerers; the chain
  is A->B->C->D->E. Proposed, test-only design: keep A/B/C/D
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshot all four
  pre-forward pads, send one request, read all four after `send`
  returns, then abort. Expected choices are computed with `route` from
  the pre-forward pads and the contribution chain values (A's seed is
  A's own contribution, first; B's second; C's third; D's fourth);
  fixed `RandomSource` values make the seeds reproducible, and the
  pads/fixed sources should be chosen/verified so the expected choices
  are B at A, C at B, D at C, and E at D. Scenarios: (1) four-choice
  Answered — A->B, B->C, C->D, D->E, E answers; X1–X4 answer but are
  not chosen; response A/B/C/D/E, answer E; A/B/C/D chosen slots gain
  exp(0.1); X1–X4 not contacted; chosen/other ratios ~exp(0.1), means
  ~1.0. (2) four-choice Forwarded at the last choice — E has no
  neighbors/`None` resolver and returns `NoRoute`; X4 answers but is not
  chosen; E relays unanswered to D; D observes E `Forwarded` (1.0),
  relays to C; C observes D `Forwarded` (1.0); C relays to B; B observes
  C `Forwarded` (1.0); B relays to A; A observes B `Forwarded` (1.0);
  response A/B/C/D/E with no answer (E's contribution is present because
  E refused); X1–X4 not contacted; all chosen/other ratios ~1.0 on the
  already normalized/floored pad. (3) four-choice Failed at the last
  choice — E dead; D's connect to E fails, so D observes `Failed` on E,
  penalizes E's slot by exp(-0.1), and writes the local A/B/C/D request
  back unanswered; C observes D `Forwarded` (1.0, not Failed); B
  observes C `Forwarded` (1.0); A observes B `Forwarded` (1.0); response
  A/B/C/D with no answer; E is not in the contributions because the
  connection failed; X1–X4 not contacted; D's ratio ~exp(-0.1),
  C/B/A's ~1.0. The asymmetry is the point: the failure is observed by
  D, the node that attempted the forward, while C/B/A only see forwarded
  unanswered responses; the Forwarded response includes E, while Failed
  stops at D. Assert the first two slots at each node are routing and
  the rest padding; assert the chosen/other ratio and mean, not the
  non-chosen slot's absolute pre-send value (normalization can rescale
  it); f32-relative tolerance; the 50ms sleep is not a readiness
  barrier; 0407 covers floor/recovery. Proposed, not present; the source
  repo is not modified and no test was run.
- Client-policy test harness and scoped no-policy search: 0426
  documents a proposed standalone test-only harness for the 0424
  `decide`/`Action` design — pure policy tests, a stub typed transport,
  an action loop, a compatibility check for old `send_with` (still
  `Ok(Request)` with `answer: None`), and a base `peer_fetch`
  write-boundary contrast (`--out` written only after success; fresh
  path; a pre-existing file would remain; the direct `std::fs::write`
  is not atomic). The scoped search found no existing client policy,
  retry/fallback loop, or `decide`/`Action` type in the base
  transfer/CLI or imagination engine/examples; the only matches were the
  `relay_fetch` "caller decides" comment, an unrelated semantic-search
  runtime-fallback comment, and pad/device fallback comments. The
  harness, matrix, and run plan are Proposed; no source change and no
  test was run.
- Five-choice / middle-choice multi-hop pad/route test: 0427 extends
  0425's four-choice pattern by E->F and adds the new middle-choice
  classification. A chooses B/X1, B C/X2, C D/X3, D E/X4, and E
  F/X5, with F the leaf and X1–X5 non-chosen answerers. The base
  scenarios (Answered, Forwarded at the last choice, Failed at the
  last choice) extend 0425 by one choice; the new case is a
  middle-choice Failed at D: D's chosen E is a dead forwarder, so D
  observes `Failed` on E and the response stops at D (A/B/C/D, no
  answer, no E/F), while C/B/A see `Forwarded`. The companion
  middle-choice Forwarded has E as a live leaf with no
  neighbors/`None` resolver; D observes `Forwarded`, the response is
  A/B/C/D/E with no answer and no F/X5. Expected choices are computed
  with `route` from pre-forward pads and contribution chain values
  (A first, B second, C third, D fourth, E fifth); fixed
  `RandomSource` or the real source; do not assume the first neighbor
  is chosen. The test keeps the relevant Arc clones outside, snapshots
  the pre-forward pads, reads after `send` returns, then aborts; assert
  the chosen/other ratio and whole-pad mean, not the non-chosen
  slot's absolute pre-send value (normalization may rescale it);
  f32-relative tolerance; the 50ms sleep is not a readiness barrier;
  0407 covers floor/recovery. Proposed, not present; the source repo
  is not modified and no test was run.
- Six-choice / middle-choice multi-hop pad/route test: 0428 extends
  0427's five-choice pattern by F->G and adds a middle-choice
  classification at a different position. A chooses B/X1, B C/X2,
  C D/X3, D E/X4, E F/X5, and F G/X6, with G the leaf and X1–X6
  non-chosen answerers. The base scenarios (Answered, Forwarded at the
  last choice, Failed at the last choice) extend 0427 by one choice.
  The new cases are a middle-choice Failed at C: C's chosen D is a
  dead forwarder, so C observes `Failed` on D and the response stops
  at C (A/B/C, no answer, no D/E/F/G), while B/A see `Forwarded`; and
  a middle-choice Forwarded at E: E chooses F, a live leaf with no
  neighbors/`None` resolver, so E observes `Forwarded` and the
  response is A/B/C/D/E/F with no answer and no G/X6 (F is present,
  G absent). Expected choices are computed with `route` from
  pre-forward pads and contribution chain values (A first, B second,
  C third, D fourth, E fifth, F sixth); fixed `RandomSource` or the
  real source; do not assume the first neighbor is chosen. The test
  keeps the relevant Arc clones outside, snapshots the pre-forward
  pads, reads after `send` returns, then aborts; assert the
  chosen/other ratio and whole-pad mean, not the non-chosen slot's
  absolute pre-send value (normalization may rescale it);
  f32-relative tolerance; the 50ms sleep is not a readiness barrier;
  0407 covers floor/recovery. Proposed, not present; the source repo
  is not modified and no test was run.
- Seven-choice / early-middle-choice and non-chosen forwarder-subtree
  test: 0429 extends 0428's six-choice pattern by G->H and adds an
  earlier middle-choice classification and a viable-subtree pruning
  case. A chooses B/X1, B C/X2, C D/X3, D E/X4, E F/X5, F G/X6, and
  G H/X7, with H the leaf and X1–X7 non-chosen answerers. The base
  scenarios (Answered, Forwarded at the last choice, Failed at the
  last choice) extend 0428 by one choice. The new primary case is a
  middle-choice Failed at B: B's chosen C is a dead forwarder, so B
  observes `Failed` on C and the response stops at B (A/B, no answer,
  no C/D/E/F/G/H), while A sees `Forwarded`. The new secondary case
  is a non-chosen forwarder subtree at C: C's chosen D is the live
  path, while C's non-chosen X3 is a forwarder to an answerer Z, so
  the route choice must prune X3/Z; the response is
  A/B/C/D/E/F/G/H with answer H and no X3/Z. Expected choices are
  computed with `route` from pre-forward pads and contribution chain
  values (A first through G seventh); fixed `RandomSource` or the real
  source; do not assume the first neighbor is chosen. The test keeps
  the relevant Arc clones outside, snapshots the pre-forward pads,
  reads after `send` returns, then aborts; assert the chosen/other
  ratio and whole-pad mean, not the non-chosen slot's absolute
  pre-send value (normalization may rescale it); f32-relative
  tolerance; the 50ms sleep is not a readiness barrier; 0407 covers
  floor/recovery. Proposed, not present; the source repo is not
  modified and no test was run.
- Eighth-choice / origin-B forwarder-subtree test: 0430 extends
  0429's seven-choice pattern by H->I and adds origin/B pruning of
  viable forwarder subtrees. A chooses B/X1, B C/X2, C D/X3,
  D E/X4, E F/X5, F G/X6, G H/X7, and H I/X8, with I the leaf and
  X1–X8 non-chosen answerers. The base scenarios (Answered, Forwarded
  at the last choice, Failed at the last choice) extend 0429 by one
  choice. The new pruning case: A chooses B over a non-chosen X1 that
  is a forwarder to answerer Z1; B chooses C over a non-chosen X2
  that is a forwarder to answerer Z2; the chosen path
  A/B/C/D/E/F/G/H/I is active and I answers, while X1/Z1 and X2/Z2
  are viable alternatives that must not be contacted. The response is
  A/B/C/D/E/F/G/H/I with answer I and no X1/Z1/X2/Z2. Expected
  choices are computed with `route` from pre-forward pads and
  contribution chain values (A first through H eighth); fixed
  `RandomSource` or the real source; do not assume the first neighbor
  is chosen. The test keeps the chosen-path Arc clones outside,
  snapshots the pre-forward pads, reads after `send` returns, then
  aborts; assert the chosen/other ratio and whole-pad mean, not the
  non-chosen slot's absolute pre-send value (normalization may
  rescale it); f32-relative tolerance; the 50ms sleep is not a
  readiness barrier; 0407 covers floor/recovery. Proposed, not
  present; the source repo is not modified and no test was run.
- Ninth-choice / later-position forwarder-subtree test: 0431 extends
  0430's eight-choice pattern by I->J and adds pruning at C and D.
  A chooses B/X1, B C/X2, C D/X3, D E/X4, E F/X5, F G/X6,
  G H/X7, H I/X8, and I J/X9, with J the leaf and X1–X9 non-chosen
  answerers. The base scenarios (Answered, Forwarded at the last
  choice, Failed at the last choice) extend 0430 by one choice. The
  new pruning case: C's non-chosen X3 is a forwarder to answerer Z3;
  D's non-chosen X4 is a forwarder to answerer Z4; C chooses D over
  X3 and D chooses E over X4; the chosen path
  A/B/C/D/E/F/G/H/I/J is active and J answers, while X3/Z3 and
  X4/Z4 are viable alternatives that must not be contacted. The
  response is A/B/C/D/E/F/G/H/I/J with answer J and no X3/Z3/X4/Z4.
  Expected choices are computed with `route` from pre-forward pads
  and contribution chain values (A first through I ninth); fixed
  `RandomSource` or the real source; do not assume the first neighbor
  is chosen. The test keeps the chosen-path Arc clones outside,
  snapshots the pre-forward pads, reads after `send` returns, then
  aborts; assert the chosen/other ratio and whole-pad mean, not the
  non-chosen slot's absolute pre-send value (normalization may
  rescale it); f32-relative tolerance; the 50ms sleep is not a
  readiness barrier; 0407 covers floor/recovery. Proposed, not
  present; the source repo is not modified and no test was run.
- Tenth-choice / later-position forwarder-subtree test: 0432 extends
  0431's nine-choice pattern by J->K and adds pruning at E and F.
  A chooses B/X1, B C/X2, C D/X3, D E/X4, E F/X5, F G/X6,
  G H/X7, H I/X8, I J/X9, and J K/X10, with K the leaf and X1–X10
  non-chosen answerers. The base scenarios (Answered, Forwarded at the
  last choice, Failed at the last choice) extend 0431 by one choice.
  The new pruning case: E's non-chosen X5 is a forwarder to answerer
  Z5; F's non-chosen X6 is a forwarder to answerer Z6; E chooses F
  over X5 and F chooses G over X6; the chosen path
  A/B/C/D/E/F/G/H/I/J/K is active and K answers, while X5/Z5 and
  X6/Z6 are viable alternatives that must not be contacted. The
  response is A/B/C/D/E/F/G/H/I/J/K with answer K and no
  X5/Z5/X6/Z6. Expected choices are computed with `route` from
  pre-forward pads and contribution chain values (A first through J
  tenth); fixed `RandomSource` or the real source; do not assume the
  first neighbor is chosen. The test keeps the chosen-path Arc clones
  outside, snapshots the pre-forward pads, reads after `send` returns,
  then aborts; assert the chosen/other ratio and whole-pad mean, not
  the non-chosen slot's absolute pre-send value (normalization may
  rescale it); f32-relative tolerance; the 50ms sleep is not a
  readiness barrier; 0407 covers floor/recovery. Proposed, not
  present; the source repo is not modified and no test was run.
- Eleventh-choice / later-position forwarder-subtree test: 0433
  extends 0432's ten-choice pattern by K->L and adds pruning at G
  and H. A chooses B/X1, B C/X2, C D/X3, D E/X4, E F/X5,
  F G/X6, G H/X7, H I/X8, I J/X9, J K/X10, and K L/X11, with L the
  leaf and X1–X11 non-chosen answerers. The base scenarios
  (Answered, Forwarded at the last choice, Failed at the last choice)
  extend 0432 by one choice. The new pruning case: G's non-chosen X7
  is a forwarder to answerer Z7; H's non-chosen X8 is a forwarder to
  answerer Z8; G chooses H over X7 and H chooses I over X8; the
  chosen path A/B/C/D/E/F/G/H/I/J/K/L is active and L answers, while
  X7/Z7 and X8/Z8 are viable alternatives that must not be contacted.
  The response is A/B/C/D/E/F/G/H/I/J/K/L with answer L and no
  X7/Z7/X8/Z8. Expected choices are computed with `route` from
  pre-forward pads and contribution chain values (A first through K
  eleventh); fixed `RandomSource` or the real source; do not assume
  the first neighbor is chosen. The test keeps the chosen-path Arc
  clones outside, snapshots the pre-forward pads, reads after `send`
  returns, then aborts; assert the chosen/other ratio and whole-pad
  mean, not the non-chosen slot's absolute pre-send value
  (normalization may rescale it); f32-relative tolerance; the 50ms
  sleep is not a readiness barrier; 0407 covers floor/recovery.
  Proposed, not present; the source repo is not modified and no test
  was run.
- Twelfth-choice / late middle-choice `Failed` and pruning test: 0434
  extends 0433's eleven-choice pattern by L->M and adds a late
  middle-choice `Failed` at I plus I/J pruning. A chooses B/X1,
  B C/X2, C D/X3, D E/X4, E F/X5, F G/X6, G H/X7, H I/X8,
  I J/X9, J K/X10, K L/X11, and L M/X12, with M the leaf and
  X1–X12 non-chosen answerers. The base scenarios (Answered,
  Forwarded at the last choice, Failed at the last choice) extend
  0433 by one choice. The new cases: a middle-choice `Failed` at I,
  where I's chosen J is a dead forwarder and I observes `Failed` on J,
  so the response stops at I (A/B/C/D/E/F/G/H/I, no answer, no
  J/K/L/M), while H sees `Forwarded`; and I/J pruning, where I chooses
  J over a non-chosen X9 that is a forwarder to answerer Z9, and J
  chooses K over a non-chosen X10 that is a forwarder to answerer
  Z10, with the chosen path A/B/C/D/E/F/G/H/I/J/K/L/M active and M
  answering, while X9/Z9 and X10/Z10 are viable alternatives that must
  not be contacted. The response is A/B/C/D/E/F/G/H/I/J/K/L/M with
  answer M and no X9/Z9/X10/Z10. Expected choices are computed with
  `route` from pre-forward pads and contribution chain values (A first
  through L twelfth); fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. The test keeps the relevant Arc
  clones outside, snapshots the pre-forward pads, reads after `send`
  returns, then aborts; assert the chosen/other ratio and whole-pad
  mean, not the non-chosen slot's absolute pre-send value (normalization
  may rescale it); f32-relative tolerance; the 50ms sleep is not a
  readiness barrier; 0407 covers floor/recovery. Proposed, not
  present; the source repo is not modified and no test was run.
- Thirteenth-choice / late middle-choice `Failed` and pruning test: 0435
  extends 0434's twelve-choice pattern by M->N and adds a late
  middle-choice `Failed` at K plus K/L pruning. A chooses B/X1,
  B C/X2, C D/X3, D E/X4, E F/X5, F G/X6, G H/X7, H I/X8,
  I J/X9, J K/X10, K L/X11, L M/X12, and M N/X13, with N the leaf
  and X1–X13 non-chosen answerers. The base scenarios (Answered,
  Forwarded at the last choice, Failed at the last choice) extend
  0434 by one choice. The new cases: a middle-choice `Failed` at K,
  where K's chosen L is a dead forwarder and K observes `Failed` on L,
  so the response stops at K (A/B/C/D/E/F/G/H/I/J/K, no answer, no
  L/M/N), while J sees `Forwarded`; and K/L pruning, where K chooses
  L over a non-chosen X11 that is a forwarder to answerer Z11, and L
  chooses M over a non-chosen X12 that is a forwarder to answerer
  Z12, with the chosen path A/B/C/D/E/F/G/H/I/J/K/L/M/N active and N
  answering, while X11/Z11 and X12/Z12 are viable alternatives that
  must not be contacted. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N with answer N and no
  X11/Z11/X12/Z12. Expected choices are computed with `route` from
  pre-forward pads and contribution chain values (A first through M
  thirteenth); fixed `RandomSource` or the real source; do not assume
  the first neighbor is chosen. The test keeps the relevant Arc
  clones outside, snapshots the pre-forward pads, reads after `send`
  returns, then aborts; assert the chosen/other ratio and whole-pad
  mean, not the non-chosen slot's absolute pre-send value (normalization
  may rescale it); f32-relative tolerance; the 50ms sleep is not a
  readiness barrier; 0407 covers floor/recovery. Proposed, not
  present; the source repo is not modified and no test was run.
- Fourteenth-choice / late middle-choice `Failed` and pruning test: 0436
  extends 0435's thirteen-choice pattern by N->O and adds a late
  middle-choice `Failed` at M plus M/N pruning. A chooses B/X1,
  B C/X2, C D/X3, D E/X4, E F/X5, F G/X6, G H/X7, H I/X8,
  I J/X9, J K/X10, K L/X11, L M/X12, M N/X13, and N O/X14, with O
  the leaf and X1–X14 non-chosen answerers. The base scenarios
  (Answered, Forwarded at the last choice, Failed at the last choice)
  extend 0435 by one choice. The new cases: a middle-choice `Failed`
  at M, where M's chosen N is a dead forwarder and M observes `Failed`
  on N, so the response stops at M (A/B/C/D/E/F/G/H/I/J/K/L/M, no
  answer, no N/O), while L sees `Forwarded`; and M/N pruning, where M
  chooses N over a non-chosen X13 that is a forwarder to answerer Z13,
  and N chooses O over a non-chosen X14 that is a forwarder to answerer
  Z14, with the chosen path A/B/C/D/E/F/G/H/I/J/K/L/M/N/O active and O
  answering, while X13/Z13 and X14/Z14 are viable alternatives that
  must not be contacted. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with answer O and no
  X13/Z13/X14/Z14. Expected choices are computed with `route` from
  pre-forward pads and contribution chain values (A first through N
  fourteenth); fixed `RandomSource` or the real source; do not assume
  the first neighbor is chosen. The test keeps the relevant Arc
  clones outside, snapshots the pre-forward pads, reads after `send`
  returns, then aborts; assert the chosen/other ratio and whole-pad
  mean, not the non-chosen slot's absolute pre-send value (normalization
  may rescale it); f32-relative tolerance; the 50ms sleep is not a
  readiness barrier; 0407 covers floor/recovery. Proposed, not
  present; the source repo is not modified and no test was run.
- Fifteenth-choice / late middle-choice `Failed` and pruning test: 0437
  extends 0436's fourteenth-choice pattern by O->P and adds a late
  middle-choice `Failed` at N plus N/O pruning. A chooses B/X1,
  B C/X2, C D/X3, D E/X4, E F/X5, F G/X6, G H/X7, H I/X8,
  I J/X9, J K/X10, K L/X11, L M/X12, M N/X13, N O/X14, and
  O P/X15, with P the leaf and X1–X15 non-chosen answerers. The base
  scenarios (Answered, Forwarded at the last choice, Failed at the
  last choice) extend 0436 by one choice. The new cases: a
  middle-choice `Failed` at N, where N's chosen O is a dead forwarder
  and N observes `Failed` on O, so the response stops at N
  (A/B/C/D/E/F/G/H/I/J/K/L/M/N, no answer, no O/P), while M sees
  `Forwarded`; and N/O pruning, where N chooses O over a non-chosen
  X14 that is a forwarder to answerer Z14, and O chooses P over a
  non-chosen X15 that is a forwarder to answerer Z15, with the chosen
  path A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P active and P answering, while
  X14/Z14 and X15/Z15 are viable alternatives that must not be
  contacted. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P with answer P and no
  X14/Z14/X15/Z15. Expected choices are computed with `route` from
  pre-forward pads and contribution chain values (A first through O
  fifteenth); fixed `RandomSource` or the real source; do not assume
  the first neighbor is chosen. The test keeps the relevant Arc
  clones outside, snapshots the pre-forward pads, reads after `send`
  returns, then aborts; assert the chosen/other ratio and whole-pad
  mean, not the non-chosen slot's absolute pre-send value (normalization
  may rescale it); f32-relative tolerance; the 50ms sleep is not a
  readiness barrier; 0407 covers floor/recovery. Proposed, not
  present; the source repo is not modified and no test was run.
- Cyclic two-hop TooManyHops test: 0438 adds a different mechanism
  from the linear chain series. A neighbors B/X1 with a pad favoring
  B; B neighbors A/X2 with a pad favoring A; X1/X2 are non-chosen
  answerers. The test keeps the A/B Arc clones outside, snapshots the
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are B at A and A at B,
  computed with `route` from pre-forward pads and contribution chain
  values; fixed `RandomSource` or the real source; do not assume the
  first neighbor is chosen. A appends A (1) and routes B; B appends B
  (2) and routes A; the cycle repeats. When B receives 63 contributions,
  it appends B (64), checks `64 >= 64`, and returns `TooManyHops`
  without routing. The response has 64 contributions alternating A/B
  and ending with B, `answer: None`, and no X1/X2. Every forward is
  `Forwarded`, so the A/B pads are effectively unchanged on the
  already normalized/floored pad; assert chosen/other ~1.0 and mean
  ~1.0, not the non-chosen slot's absolute pre-send value. The test
  proves the budget under a pad-chosen cycle, the alternating 64-entry
  response ending with B, the `Forwarded` no-op at every hop, and the
  distinction from `NoRoute`/`Failed`; it does not prove a linear
  64-hop chain (0414), convergence/recovery (0407), pad persistence,
  client policy (0417/0419/0422/0424/0426), or a different
  termination. The existing 50ms sleep is not a readiness barrier; the
  current `UPSTREAM_TIMEOUT` is 30s per connection/hop, not an overall
  deadline; the test should use a generous client timeout. Proposed,
  not present; the source repo is not modified and no test was run.
- Dead non-chosen neighbor vs live chosen forwarder test: 0439 adds
  the other side of 0415's unreachable test. A neighbors B (live
  forwarder to C) and X1 (dead address), A's pad favors B; B has one
  neighbor C and no resolver; C answers "answer-from-c"; X1 is not an
  engine. The test keeps the A/B/C Arc clones outside, snapshots the
  A/B pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are B at A and C at B,
  computed with `route` from pre-forward pads and contribution chain
  values; fixed `RandomSource` or the real source; do not assume the
  first neighbor is chosen. A appends A (1) and routes B; B appends B
  (2) and routes C; C appends C (3) and answers. A observes B
  `Answered` (B slot gains exp(0.1)); B observes C `Answered` (C slot
  gains exp(0.1)). X1 is never contacted, so it receives no `Failed`
  observation; the response is A/B/C with the C answer and no X1.
  A's X1 slot is not multiplied, though normalization may rescale it;
  assert chosen/other ~exp(0.1) and mean ~1.0, not X1's absolute
  pre-send value. The test proves the dead non-chosen avoidance and
  the absence of a Failed observation for X1; it does not prove a
  multi-choice chain, convergence/recovery (0407), pad persistence,
  client policy (0417/0419/0422/0424/0426), or a dead chosen neighbor
  (0415). The 50ms sleep is not a readiness barrier; no source
  readiness API. Proposed, not present; the source repo is not modified
  and no test was run.
- Middle dead non-chosen vs live chosen forwarder test: 0440 extends
  0439 from the origin to a middle position. A neighbors B (live
  chosen forwarder to C) and XA (dead); B neighbors C (live chosen
  forwarder to D) and X2 (dead); C has one neighbor D; D answers
  "answer-from-d"; XA/X2 are dead addresses, not engines. The test
  keeps the A/B/C/D Arc clones outside, snapshots the A/B/C
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are B at A, C at B, and
  D at C, computed with `route` from pre-forward pads and contribution
  chain values; fixed `RandomSource` or the real source; do not assume
  the first neighbor is chosen. A appends A (1) and routes B; B
  appends B (2) and routes C, not X2; C appends C (3) and routes D;
  D appends D (4) and answers. B's forward to C reads C's response
  carrying D's answer, classifies C `Answered`, and observes C;
  C's forward to D reads D's answer, classifies D `Answered`, and
  observes D. The response is A/B/C/D with D's answer and no X2.
  A/B/C observe the chosen Answered hops; B's X2 slot is not
  multiplied (not contacted), though normalization may rescale it;
  assert chosen/other ~exp(0.1) and mean ~1.0, not X2's absolute
  pre-send value. The test proves the dead non-chosen avoidance at a
  middle position, the absence of a Failed observation for X2, and the
  multi-hop Answered propagation; it does not prove a longer chain,
  convergence/recovery (0407), pad persistence, client policy
  (0417/0419/0422/0424/0426), or a dead chosen neighbor (0415/
  0429–0437). The 50ms sleep is not a readiness barrier; no source
  readiness API. Proposed, not present; the source repo is not modified
  and no test was run.
- Sixteenth-choice chain with a middle dead non-chosen: 0441 extends
  0440 from a short chain to a long chain. The chain
  A->B->...->P->Q has Q as the leaf and X1–X16 non-chosen
  answerers; M (the thirteenth choice) neighbors N (chosen live
  forwarder to O) and X13 (dead); M's pad favors N; M never contacts
  X13. The test keeps the A..Q Arc clones outside, snapshots the A..P
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are B at A ... Q at P,
  computed with `route` from pre-forward pads and contribution chain
  values; fixed `RandomSource` or the real source; do not assume the
  first neighbor is chosen. A appends A (1) and routes B; ...; L
  appends L (12) and routes M; M appends M (13) and routes N, not X13;
  N appends N (14) and routes O; O appends O (15) and routes P; P
  appends P (16) and routes Q; Q appends Q (17) and answers.
  M's forward to N reads N's response carrying Q's answer, classifies
  N `Answered`, and observes N; M's X13 slot is not multiplied (not
  contacted), though normalization may rescale it. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q with Q's answer and no X13.
  A..P observe the chosen Answered hops; chosen/other ~exp(0.1), mean
  ~1.0, not the non-chosen slot's absolute pre-send value. The test
  proves the dead non-chosen avoidance in a long chain, the full 17-
  contribution answer, and the absence of X13; it does not prove a
  seventeenth-choice or longer chain, convergence/recovery (0407), pad
  persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen neighbor (0415/0429–0437). The 50ms sleep is not a readiness
  barrier; no source readiness API. Proposed, not present; the source
  repo is not modified and no test was run.
- Seventeenth-choice chain with a middle dead non-chosen at O: 0442
  extends 0441 from sixteen choices/M to seventeen choices/O. The
  chain A->B->...->Q->R has R as the leaf and X1–X17 non-chosen
  answerers; O (the fifteenth choice) neighbors P (chosen live
  forwarder to Q) and X15 (dead); O's pad favors P; O never contacts
  X15. The test keeps the A..R Arc clones outside, snapshots the A..Q
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are B at A ... R at Q,
  computed with `route` from pre-forward pads and contribution chain
  values; fixed `RandomSource` or the real source; do not assume the
  first neighbor is chosen. A appends A (1) and routes B; ...; N
  appends N (14) and routes O; O appends O (15) and routes P, not X15;
  P appends P (16) and routes Q; Q appends Q (17) and routes R; R
  appends R (18) and answers. O's forward to P reads P's response
  carrying R's answer, classifies P `Answered`, and observes P; O's
  X15 slot is not multiplied (not contacted), though normalization may
  rescale it. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R with
  R's answer and no X15. A..Q observe the chosen Answered hops;
  chosen/other ~exp(0.1), mean ~1.0, not the non-chosen slot's absolute
  pre-send value. The test proves the dead non-chosen avoidance at a
  later position in a long chain, the full 18-contribution answer, and
  the absence of X15; it does not prove an eighteenth-choice or longer
  chain, convergence/recovery (0407), pad persistence, client policy
  (0417/0419/0422/0424/0426), or a dead chosen neighbor (0415/
  0429–0437). The 50ms sleep is not a readiness barrier; no source
  readiness API. Proposed, not present; the source repo is not modified
  and no test was run.
- Eighteenth-choice chain with a middle Failed at O: 0443 extends
  0442 from seventeen choices/O dead non-chosen to eighteen choices/O
  middle Failed. The nominal chain A->B->...->R->S has S as the leaf
  and X1–X18 non-chosen answerers; O (the fifteenth choice) neighbors
  P (dead chosen forwarder) and X15 (live answerer); O's pad favors P,
  not X15; O's connect to P fails, so O observes Failed on P,
  penalizes P's slot, and writes the local A..O request back. N
  observes O Forwarded (1.0, not Failed); M..A observe Forwarded. The
  response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with answer None; P/Q/R/S
  are not in the contributions; X15 is not contacted. P is a dead
  address, not an engine. The test keeps the A..O Arc clones outside,
  snapshots the A..O pre-forward pads, sends one request, reads the
  pads after `send` returns, then aborts. The expected choices are B
  at A ... O at N, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source;
  do not assume the first neighbor is chosen. O's computed choice must
  be P, not X15. O's X15 slot is not multiplied (not contacted),
  though normalization may rescale it; O's chosen/other ~exp(-0.1);
  the upstream ~1.0. The response is A..O no answer; P/Q/R/S and X15
  absent. The test proves the middle Failed at O in an 18-choice
  nominal chain, the live non-chosen X15 non-contact/non-penalty, and
  the upstream Forwarded no-ops; it does not prove a nineteenth-choice
  or longer chain, convergence/recovery (0407), pad persistence,
  client policy (0417/0419/0422/0424/0426), or a dead non-chosen at O
  (0442 covers). The 50ms sleep is not a readiness barrier; no source
  readiness API. Proposed, not present; the source repo is not modified
  and no test was run.
- Nineteenth-choice chain with a middle Failed at Q: 0444 extends
  0443 from eighteen choices/O middle Failed to nineteen choices/Q
  middle Failed. The nominal chain A->B->...->S->T has T as the leaf
  and X1–X19 non-chosen answerers; Q (the seventeenth choice) neighbors
  R (dead chosen forwarder) and X17 (live answerer); Q's pad favors R,
  not X17; Q's connect to R fails, so Q observes Failed on R,
  penalizes R's slot, and writes the local A..Q request back. P
  observes Q Forwarded (1.0, not Failed); O..A observe Forwarded. The
  response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q with answer None;
  R/S/T are not in the contributions; X17 is not contacted. R is a
  dead address, not an engine. The test keeps the A..Q Arc clones
  outside, snapshots the A..Q pre-forward pads, sends one request,
  reads the pads after `send` returns, then aborts. The expected
  choices are B at A ... Q at P, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. Q's
  computed choice must be R, not X17. Q's X17 slot is not multiplied
  (not contacted), though normalization may rescale it; Q's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..Q no
  answer; R/S/T and X17 absent. The test proves the middle Failed at Q
  in a 19-choice nominal chain, the live non-chosen X17
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a twentieth-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at Q (0442 covers dead non-chosen at O; a dead
  non-chosen at Q would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Twentieth-choice chain with a middle Failed at S: 0445 extends
  0444 from nineteen choices/Q middle Failed to twenty choices/S
  middle Failed. The nominal chain A->B->...->T->U has U as the leaf
  and X1–X20 non-chosen answerers; S (the nineteenth choice) neighbors
  T (dead chosen forwarder) and X19 (live answerer); S's pad favors T,
  not X19; S's connect to T fails, so S observes Failed on T,
  penalizes T's slot, and writes the local A..S request back. R
  observes S Forwarded (1.0, not Failed); Q..A observe Forwarded. The
  response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S with answer None;
  T/U are not in the contributions; X19 is not contacted. T is a dead
  address, not an engine. The test keeps the A..S Arc clones outside,
  snapshots the A..S pre-forward pads, sends one request, reads the
  pads after `send` returns, then aborts. The expected choices are B
  at A ... S at R, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source;
  do not assume the first neighbor is chosen. S's computed choice must
  be T, not X19. S's X19 slot is not multiplied (not contacted),
  though normalization may rescale it; S's chosen/other ~exp(-0.1);
  the upstream ~1.0. The response is A..S no answer; T/U and X19
  absent. The test proves the middle Failed at S in a 20-choice nominal
  chain, the live non-chosen X19 non-contact/non-penalty, and the
  upstream Forwarded no-ops; it does not prove a twenty-first-choice or
  longer chain, convergence/recovery (0407), pad persistence, client
  policy (0417/0419/0422/0424/0426), or a dead non-chosen at S (0442
  covers dead non-chosen at O; a dead non-chosen at S would be a
  different case). The 50ms sleep is not a readiness barrier; no source
  readiness API. Proposed, not present; the source repo is not modified
  and no test was run.
- Twenty-first-choice chain with a middle Failed at T: 0446 extends
  0445 from twenty choices/S middle Failed to twenty-one choices/T
  middle Failed. The nominal chain A->B->...->U->V has V as the leaf
  and X1–X21 non-chosen answerers; T (the twentieth choice) neighbors
  U (dead chosen forwarder) and X20 (live answerer); T's pad favors U,
  not X20; T's connect to U fails, so T observes Failed on U,
  penalizes U's slot, and writes the local A..T request back. S
  observes T Forwarded (1.0, not Failed); R..A observe Forwarded. The
  response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T with answer None;
  U/V/W are not in the contributions; X20 is not contacted. U is a
  dead address, not an engine. The test keeps the A..T Arc clones
  outside, snapshots the A..T pre-forward pads, sends one request,
  reads the pads after `send` returns, then aborts. The expected
  choices are B at A ... T at S, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. T's
  computed choice must be U, not X20. T's X20 slot is not multiplied
  (not contacted), though normalization may rescale it; T's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..T no
  answer; U/V/W and X20 absent. The test proves the middle Failed at T
  in a 21-choice nominal chain, the live non-chosen X20
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a twenty-second-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at T (0442 covers dead non-chosen at O; a dead
  non-chosen at T would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Twenty-second-choice chain with a middle Failed at U: 0447 extends
  0446 from twenty-one choices/T middle Failed to twenty-two choices/U
  middle Failed. The nominal chain A->B->...->W->X has X as the leaf
  and X1–X22 non-chosen answerers; U (the twenty-first choice) neighbors
  V (dead chosen forwarder) and X21 (live answerer); U's pad favors V,
  not X21; U's connect to V fails, so U observes Failed on V,
  penalizes V's slot, and writes the local A..U request back. T
  observes U Forwarded (1.0, not Failed); S..A observe Forwarded. The
  response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U with answer None;
  V/W/X are not in the contributions; X21 is not contacted. V is a
  dead address, not an engine. The test keeps the A..U Arc clones
  outside, snapshots the A..U pre-forward pads, sends one request,
  reads the pads after `send` returns, then aborts. The expected
  choices are B at A ... U at T, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. U's
  computed choice must be V, not X21. U's X21 slot is not multiplied
  (not contacted), though normalization may rescale it; U's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..U no
  answer; V/W/X and X21 absent. The test proves the middle Failed at U
  in a 22-choice nominal chain, the live non-chosen X21
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a twenty-third-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at U (0442 covers dead non-chosen at O; a dead
  non-chosen at U would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Twenty-third-choice chain with a middle Failed at V: 0448 extends
  0447 from twenty-two choices/U middle Failed to twenty-three choices/V
  middle Failed. The nominal chain A->B->...->X->Y has Y as the leaf
  and X1–X23 non-chosen answerers; V (the twenty-second choice) neighbors
  W (dead chosen forwarder) and X22 (live answerer); V's pad favors W,
  not X22; V's connect to W fails, so V observes Failed on W,
  penalizes W's slot, and writes the local A..V request back. U
  observes V Forwarded (1.0, not Failed); T..A observe Forwarded. The
  response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V with answer None;
  W/X/Y are not in the contributions; X22 is not contacted. W is a
  dead address, not an engine. The test keeps the A..V Arc clones
  outside, snapshots the A..V pre-forward pads, sends one request,
  reads the pads after `send` returns, then aborts. The expected
  choices are B at A ... V at U, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. V's
  computed choice must be W, not X22. V's X22 slot is not multiplied
  (not contacted), though normalization may rescale it; V's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..V no
  answer; W/X/Y and X22 absent. The test proves the middle Failed at V
  in a 23-choice nominal chain, the live non-chosen X22
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a twenty-fourth-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at V (0442 covers dead non-chosen at O; a dead
  non-chosen at V would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Twenty-fourth-choice chain with a middle Failed at W: 0449 extends
  0448 from twenty-three choices/V middle Failed to twenty-four choices/W
  middle Failed. The nominal chain A->B->...->X->Y has Y as the leaf
  and X1–X24 non-chosen answerers; W (the twenty-third choice) neighbors
  X (dead chosen forwarder) and X23 (live answerer); W's pad favors X,
  not X23; W's connect to X fails, so W observes Failed on X,
  penalizes X's slot, and writes the local A..W request back. V
  observes W Forwarded (1.0, not Failed); U..A observe Forwarded. The
  response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W with answer None;
  X/Y are not in the contributions; X23 is not contacted. X is a
  dead address, not an engine. The test keeps the A..W Arc clones
  outside, snapshots the A..W pre-forward pads, sends one request,
  reads the pads after `send` returns, then aborts. The expected
  choices are B at A ... W at V, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. W's
  computed choice must be X, not X23. W's X23 slot is not multiplied
  (not contacted), though normalization may rescale it; W's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..W no
  answer; X/Y and X23 absent. The test proves the middle Failed at W
  in a 24-choice nominal chain, the live non-chosen X23
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a twenty-fifth-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at W (0442 covers dead non-chosen at O; a dead
  non-chosen at W would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Twenty-fifth-choice chain with a middle Failed at X: 0450 extends
  0449 from twenty-four choices/W middle Failed to twenty-five choices/X
  middle Failed. The nominal chain A->B->...->Y->Z has Z as the leaf
  and X1–X25 non-chosen answerers; X (the twenty-fourth choice)
  neighbors Y (dead chosen forwarder) and X24 (live answerer); X's pad
  favors Y, not X24; X's connect to Y fails, so X observes Failed on Y,
  penalizes Y's slot, and writes the local A..X request back. W
  observes X Forwarded (1.0, not Failed); V..A observe Forwarded. The
  response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X with answer None;
  Y/Z are not in the contributions; X24 is not contacted. Y is a
  dead address, not an engine. The test keeps the A..X Arc clones
  outside, snapshots the A..X pre-forward pads, sends one request,
  reads the pads after `send` returns, then aborts. The expected
  choices are B at A ... X at W, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. X's
  computed choice must be Y, not X24. X's X24 slot is not multiplied
  (not contacted), though normalization may rescale it; X's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..X no
  answer; Y/Z and X24 absent. The test proves the middle Failed at X
  in a 25-choice nominal chain, the live non-chosen X24
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a twenty-sixth-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at X (0442 covers dead non-chosen at O; a dead
  non-chosen at X would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Twenty-fifth-choice chain with a middle dead non-chosen at W: 0451 extends
  0450 from a middle Failed at X (the twenty-fourth choice) to the dead
  non-chosen branch. The nominal chain A->B->...->Y->Z has Z as the leaf
  and X1–X25 non-chosen answerers; W (the twenty-third choice) neighbors
  X (chosen live forwarder to Y) and X23 (dead non-chosen); W's pad
  favors X; W never contacts X23; the chosen path A..Z is active and Z
  answers. The response is A..Z with Z's answer and no X23; there is no
  Failed. X23 is a dead address, not an engine. The test keeps the A..Z
  Arc clones outside, snapshots the A..W pre-forward pads (and optionally
  Z's pad), sends one request, reads the pads after `send` returns, then
  aborts. The expected choices are B at A ... Y at X, computed with
  `route` from pre-forward pads and contribution chain values; fixed
  `RandomSource` or the real source; do not assume the first neighbor is
  chosen. W's computed choice must be X, not X23. W's X23 slot is not
  multiplied (not contacted), though normalization may rescale it;
  W's chosen/other ~exp(0.1); the upstream ~1.0. The response is the full
  A..Z chain (26 contributions) with Z's answer; X23 absent. The test
  proves the dead non-chosen avoidance at W in a 25-choice chain, the
  chosen path's completion, the absence of a Failed at any hop, and the
  X23 non-contact/non-multiplication; it does not prove a dead
  non-chosen at another position, a middle Failed, a twenty-sixth-choice
  or longer chain, convergence/recovery (0407), pad persistence, client
  policy (0417/0419/0422/0424/0426), or a dead chosen neighbor (0415
  covers the origin; 0429–0450 cover chosen dead forwarders at later
  positions). The 50ms sleep is not a readiness barrier; no source
  readiness API. Proposed, not present; the source repo is not modified
  and no test was run.
- Twenty-sixth-choice chain with a middle dead non-chosen at X: 0452 extends
  0451 from a dead non-chosen at W (the twenty-third choice) in a
  twenty-fifth-choice chain to a dead non-chosen at X (the twenty-fourth
  choice) in a twenty-sixth-choice chain. The nominal chain A->B->...->Z->AA
  has AA as the leaf and X1–X26 non-chosen answerers; X neighbors Y
  (chosen live forwarder to Z) and X24 (dead non-chosen); X's pad
  favors Y; X never contacts X24; the chosen path A..AA is active and
  AA answers. The response is A..AA with AA's answer and no X24; there
  is no Failed. X24 is a dead address, not an engine. The test keeps
  the A..AA Arc clones outside, snapshots the A..X pre-forward pads
  (and optionally AA's pad), sends one request, reads the pads after
  `send` returns, then aborts. The expected choices are B at A ... AA
  at Z, computed with `route` from pre-forward pads and contribution
  chain values; fixed `RandomSource` or the real source; do not assume
  the first neighbor is chosen. X's computed choice must be Y, not X24.
  X's X24 slot is not multiplied (not contacted), though normalization
  may rescale it; X's chosen/other ~exp(0.1); the upstream ~1.0. The
  response is the full A..AA chain (27 contributions) with AA's answer;
  X24 absent. The test proves the dead non-chosen avoidance at X in a
  26-choice chain, the chosen path's completion, the absence of a
  Failed at any hop, and the X24 non-contact/non-multiplication; it
  does not prove a dead non-chosen at another position, a middle
  Failed, a twenty-seventh-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead chosen neighbor (0415 covers the origin; 0429–0451 cover
  chosen dead forwarders at later positions). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Twenty-seventh-choice chain with a middle Failed at Y: 0453 extends
  0452 from a dead non-chosen at X (the twenty-fourth choice) in a
  twenty-sixth-choice chain to a middle Failed at Y (the twenty-fifth
  choice) in a twenty-seventh-choice chain. The nominal chain
  A->B->...->Z->AA->AB has AB as the leaf and X1–X27 non-chosen
  answerers; Y (the twenty-fifth choice) neighbors Z (dead chosen
  forwarder) and X25 (live answerer); Y's pad favors Z, not X25; Y's
  connect to Z fails, so Y observes Failed on Z, penalizes Z's slot,
  and writes the local A..Y request back. X observes Y Forwarded
  (1.0, not Failed); W..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y with answer None;
  Z/AA/AB are not in the contributions; X25 is not contacted. Z is a
  dead address, not an engine. The test keeps the A..Y Arc clones
  outside, snapshots the A..Y pre-forward pads, sends one request,
  reads the pads after `send` returns, then aborts. The expected
  choices are B at A ... Y at X, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. Y's
  computed choice must be Z, not X25. Y's X25 slot is not multiplied
  (not contacted), though normalization may rescale it; Y's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..Y no
  answer; Z/AA/AB and X25 absent. The test proves the middle Failed at Y
  in a 27-choice nominal chain, the live non-chosen X25
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a twenty-eighth-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at Y (0442 covers dead non-chosen at O; a dead
  non-chosen at Y would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Twenty-eighth-choice chain with a middle dead non-chosen at Z: 0454 extends
  0453 from a middle Failed at Y (the twenty-fifth choice) in a
  twenty-seventh-choice chain to a dead non-chosen at Z (the twenty-sixth
  choice) in a twenty-eighth-choice chain. The nominal chain
  A->B->...->AB->AC has AC as the leaf and X1–X28 non-chosen answerers;
  Z (the twenty-sixth choice) neighbors AA (chosen live forwarder to AB)
  and X26 (dead non-chosen); Z's pad favors AA; Z never contacts X26;
  the chosen path A..AC is active and AC answers. The response is A..AC
  with AC's answer and no X26; there is no Failed. X26 is a dead address,
  not an engine. The test keeps the A..AC Arc clones outside, snapshots
  the A..Z pre-forward pads (and optionally AC's pad), sends one request,
  reads the pads after `send` returns, then aborts. The expected choices
  are B at A ... AC at AB, computed with `route` from pre-forward pads
  and contribution chain values; fixed `RandomSource` or the real source;
  do not assume the first neighbor is chosen. Z's computed choice must be
  AA, not X26. Z's X26 slot is not multiplied (not contacted), though
  normalization may rescale it; Z's chosen/other ~exp(0.1); the upstream
  ~1.0. The response is the full A..AC chain (29 contributions) with AC's
  answer; X26 absent. The test proves the dead non-chosen avoidance at Z
  in a 28-choice chain, the chosen path's completion, the absence of a
  Failed at any hop, and the X26 non-contact/non-multiplication; it does
  not prove a dead non-chosen at another position, a middle Failed, a
  twenty-ninth-choice or longer chain, convergence/recovery (0407), pad
  persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen neighbor (0415 covers the origin; 0429–0453 cover chosen dead
  forwarders at later positions). The 50ms sleep is not a readiness
  barrier; no source readiness API. Proposed, not present; the source
  repo is not modified and no test was run.
- Twenty-ninth-choice chain with a middle Failed at AA: 0455 extends
  0454 from a dead non-chosen at Z (the twenty-sixth choice) in a
  twenty-eighth-choice chain to a middle Failed at AA (the twenty-seventh
  choice) in a twenty-ninth-choice chain. The nominal chain
  A->B->...->AC->AD has AD as the leaf and X1–X29 non-chosen answerers;
  AA (the twenty-seventh choice) neighbors AB (dead chosen forwarder)
  and X27 (live answerer); AA's pad favors AB, not X27; AA's connect
  to AB fails, so AA observes Failed on AB, penalizes AB's slot, and
  writes the local A..AA request back. Z observes AA Forwarded
  (1.0, not Failed); Y..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA with answer
  None; AB/AC/AD are not in the contributions; X27 is not contacted.
  AB is a dead address, not an engine. The test keeps the A..AA Arc
  clones outside, snapshots the A..AA pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. The
  expected choices are B at A ... AA at Z, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. AA's
  computed choice must be AB, not X27. AA's X27 slot is not multiplied
  (not contacted), though normalization may rescale it; AA's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AA no
  answer; AB/AC/AD and X27 absent. The test proves the middle Failed at AA
  in a 29-choice nominal chain, the live non-chosen X27
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a thirty-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at AA (0442 covers dead non-chosen at O; a dead
  non-chosen at AA would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Thirtieth-choice chain with a middle Failed at AB: 0456 extends
  0455 from a middle Failed at AA (the twenty-seventh choice) in a
  twenty-ninth-choice chain to a middle Failed at AB (the twenty-eighth
  choice) in a thirtieth-choice chain. The nominal chain
  A->B->...->AD->AE has AE as the leaf and X1–X30 non-chosen answerers;
  AB (the twenty-eighth choice) neighbors AC (dead chosen forwarder)
  and X28 (live answerer); AB's pad favors AC, not X28; AB's connect
  to AC fails, so AB observes Failed on AC, penalizes AC's slot, and
  writes the local A..AB request back. AA observes AB Forwarded
  (1.0, not Failed); Z..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB with answer
  None; AC/AD/AE are not in the contributions; X28 is not contacted.
  AC is a dead address, not an engine. The test keeps the A..AB Arc
  clones outside, snapshots the A..AB pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. The
  expected choices are B at A ... AB at AA, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. AB's
  computed choice must be AC, not X28. AB's X28 slot is not multiplied
  (not contacted), though normalization may rescale it; AB's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AB no
  answer; AC/AD/AE and X28 absent. The test proves the middle Failed at AB
  in a 30-choice nominal chain, the live non-chosen X28
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a thirty-one-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at AB (0442 covers dead non-chosen at O; a dead
  non-chosen at AB would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Thirty-first-choice chain with a middle Failed at AC: 0457 extends
  0456 from a middle Failed at AB (the twenty-eighth choice) in a
  thirtieth-choice chain to a middle Failed at AC (the twenty-ninth
  choice) in a thirty-first-choice chain. The nominal chain
  A->B->...->AE->AF has AF as the leaf and X1–X31 non-chosen answerers;
  AC (the twenty-ninth choice) neighbors AD (dead chosen forwarder)
  and X29 (live answerer); AC's pad favors AD, not X29; AC's connect
  to AD fails, so AC observes Failed on AD, penalizes AD's slot, and
  writes the local A..AC request back. AB observes AC Forwarded
  (1.0, not Failed); AA..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC with answer
  None; AD/AE/AF are not in the contributions; X29 is not contacted.
  AD is a dead address, not an engine. The test keeps the A..AC Arc
  clones outside, snapshots the A..AC pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. The
  expected choices are B at A ... AC at AB, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. AC's
  computed choice must be AD, not X29. AC's X29 slot is not multiplied
  (not contacted), though normalization may rescale it; AC's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AC no
  answer; AD/AE/AF and X29 absent. The test proves the middle Failed at AC
  in a 31-choice nominal chain, the live non-chosen X29
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a thirty-two-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at AC (0442 covers dead non-chosen at O; a dead
  non-chosen at AC would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Thirty-second-choice chain with a middle Failed at AD: 0458 extends
  0457 from a middle Failed at AC (the twenty-ninth choice) in a
  thirty-first-choice chain to a middle Failed at AD (the thirtieth
  choice) in a thirty-second-choice chain. The nominal chain
  A->B->...->AF->AG has AG as the leaf and X1–X32 non-chosen answerers;
  AD (the thirtieth choice) neighbors AE (dead chosen forwarder)
  and X30 (live answerer); AD's pad favors AE, not X30; AD's connect
  to AE fails, so AD observes Failed on AE, penalizes AE's slot, and
  writes the local A..AD request back. AC observes AD Forwarded
  (1.0, not Failed); AB..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD with answer
  None; AE/AF/AG are not in the contributions; X30 is not contacted.
  AE is a dead address, not an engine. The test keeps the A..AD Arc
  clones outside, snapshots the A..AD pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. The
  expected choices are B at A ... AD at AC, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. AD's
  computed choice must be AE, not X30. AD's X30 slot is not multiplied
  (not contacted), though normalization may rescale it; AD's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AD no
  answer; AE/AF/AG and X30 absent. The test proves the middle Failed at AD
  in a 32-choice nominal chain, the live non-chosen X30
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a thirty-three-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at AD (0442 covers dead non-chosen at O; a dead
  non-chosen at AD would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Thirty-third-choice chain with a middle Failed at AE: 0459 extends
  0458 from a middle Failed at AD (the thirtieth choice) in a
  thirty-second-choice chain to a middle Failed at AE (the thirty-first
  choice) in a thirty-third-choice chain. The nominal chain
  A->B->...->AG->AH has AH as the leaf and X1–X33 non-chosen answerers;
  AE (the thirty-first choice) neighbors AF (dead chosen forwarder)
  and X31 (live answerer); AE's pad favors AF, not X31; AE's connect
  to AF fails, so AE observes Failed on AF, penalizes AF's slot, and
  writes the local A..AE request back. AD observes AE Forwarded
  (1.0, not Failed); AC..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE with answer
  None; AF/AG/AH are not in the contributions; X31 is not contacted.
  AF is a dead address, not an engine. The test keeps the A..AE Arc
  clones outside, snapshots the A..AE pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. The
  expected choices are B at A ... AE at AD, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. AE's
  computed choice must be AF, not X31. AE's X31 slot is not multiplied
  (not contacted), though normalization may rescale it; AE's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AE no
  answer; AF/AG/AH and X31 absent. The test proves the middle Failed at AE
  in a 33-choice nominal chain, the live non-chosen X31
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a thirty-four-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at AE (0442 covers dead non-chosen at O; a dead
  non-chosen at AE would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Thirty-fourth-choice chain with a middle Failed at AF: 0460 extends
  0459 from a middle Failed at AE (the thirty-first choice) in a
  thirty-third-choice chain to a middle Failed at AF (the thirty-second
  choice) in a thirty-fourth-choice chain. The nominal chain
  A->B->...->AH->AI has AI as the leaf and X1–X34 non-chosen answerers;
  AF (the thirty-second choice) neighbors AG (dead chosen forwarder)
  and X32 (live answerer); AF's pad favors AG, not X32; AF's connect
  to AG fails, so AF observes Failed on AG, penalizes AG's slot, and
  writes the local A..AF request back. AE observes AF Forwarded
  (1.0, not Failed); AD..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF with answer
  None; AG/AH/AI are not in the contributions; X32 is not contacted.
  AG is a dead address, not an engine. The test keeps the A..AF Arc
  clones outside, snapshots the A..AF pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. The
  expected choices are B at A ... AF at AE, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. AF's
  computed choice must be AG, not X32. AF's X32 slot is not multiplied
  (not contacted), though normalization may rescale it; AF's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AF no
  answer; AG/AH/AI and X32 absent. The test proves the middle Failed at AF
  in a 34-choice nominal chain, the live non-chosen X32
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a thirty-five-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at AF (0442 covers dead non-chosen at O; a dead
  non-chosen at AF would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Thirty-fifth-choice chain with a middle Failed at AG: 0461 extends
  0460 from a middle Failed at AF (the thirty-second choice) in a
  thirty-fourth-choice chain to a middle Failed at AG (the thirty-third
  choice) in a thirty-fifth-choice chain. The nominal chain
  A->B->...->AI->AJ has AJ as the leaf and X1–X35 non-chosen answerers;
  AG (the thirty-third choice) neighbors AH (dead chosen forwarder)
  and X33 (live answerer); AG's pad favors AH, not X33; AG's connect
  to AH fails, so AG observes Failed on AH, penalizes AH's slot, and
  writes the local A..AG request back. AF observes AG Forwarded
  (1.0, not Failed); AE..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG with answer
  None; AH/AI/AJ are not in the contributions; X33 is not contacted.
  AH is a dead address, not an engine. The test keeps the A..AG Arc
  clones outside, snapshots the A..AG pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. The
  expected choices are B at A ... AG at AF, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. AG's
  computed choice must be AH, not X33. AG's X33 slot is not multiplied
  (not contacted), though normalization may rescale it; AG's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AG no
  answer; AH/AI/AJ and X33 absent. The test proves the middle Failed at AG
  in a 35-choice nominal chain, the live non-chosen X33
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a thirty-six-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at AG (0442 covers dead non-chosen at O; a dead
  non-chosen at AG would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Thirty-sixth-choice chain with a middle Failed at AH: 0462 extends
  0461 from a middle Failed at AG (the thirty-third choice) in a
  thirty-fifth-choice chain to a middle Failed at AH (the thirty-fourth
  choice) in a thirty-sixth-choice chain. The nominal chain
  A->B->...->AJ->AK has AK as the leaf and X1–X36 non-chosen answerers;
  AH (the thirty-fourth choice) neighbors AI (dead chosen forwarder)
  and X34 (live answerer); AH's pad favors AI, not X34; AH's connect
  to AI fails, so AH observes Failed on AI, penalizes AI's slot, and
  writes the local A..AH request back. AG observes AH Forwarded
  (1.0, not Failed); AF..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH with answer
  None; AI/AJ/AK are not in the contributions; X34 is not contacted.
  AI is a dead address, not an engine. The test keeps the A..AH Arc
  clones outside, snapshots the A..AH pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. The
  expected choices are B at A ... AH at AG, computed with `route` from
  pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. AH's
  computed choice must be AI, not X34. AH's X34 slot is not multiplied
  (not contacted), though normalization may rescale it; AH's
  chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AH no
  answer; AI/AJ/AK and X34 absent. The test proves the middle Failed at AH
  in a 36-choice nominal chain, the live non-chosen X34
  non-contact/non-penalty, and the upstream Forwarded no-ops; it does
  not prove a thirty-seven-choice or longer chain, convergence/recovery
  (0407), pad persistence, client policy (0417/0419/0422/0424/0426),
  or a dead non-chosen at AH (0442 covers dead non-chosen at O; a dead
  non-chosen at AH would be a different case). The 50ms sleep is not a
  readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Thirty-seventh-choice chain with a dead non-chosen at AI: 0463 extends
  0462 from a middle Failed at AH (the thirty-fourth choice) in a
  thirty-sixth-choice chain to a dead non-chosen at AI (the
  thirty-fifth choice) in a thirty-seventh-choice chain. The nominal
  chain A->B->...->AK->AL has AL as the leaf and X1–X37 non-chosen
  answerers; AI (the thirty-fifth choice) has AJ (chosen live) and X35
  (dead non-chosen); AI's pad favors AJ, not X35; AI's connect to AJ
  succeeds, so AI relays the chosen path to AL and the answer
  propagates back. X35 is never contacted and leaves no Failed
  observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL with the leaf answer; AI..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AK Arc clones outside, plus the AL engine, snapshots the A..AK pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X35 is a dead address, not an engine; there is no X35 clone. The expected choices are B at A ... AK at AJ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AI's computed choice must be AJ, not X35. The X35 slot is not multiplied (X35 is not contacted), though normalization may rescale it; AI's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AL with the leaf answer; X35 absent. The test proves the dead non-chosen at AI in a 37-choice nominal chain, the live chosen path unaffected, no Failed, the full A..AL sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AI (0462's chosen Failure is at AH, the thirty-fourth choice), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AI (a 35th-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Thirty-eighth-choice chain with a middle Failed at AI: 0464 extends
  0463 from a dead non-chosen at AI (the thirty-fifth choice) in a
  thirty-seventh-choice chain to a middle Failed at AI (the thirty-fifth
  choice) in a thirty-eighth-choice chain. The nominal chain
  A->B->...->AL->AN has AN as the leaf and X1–X38 non-chosen answerers;
  AI (the thirty-fifth choice) has AJ (chosen dead) and X35 (live
  non-chosen); AI's pad favors AJ, not X35; AI's connect to AJ fails,
  so AI observes Failed on AJ, penalizes AJ's slot, and writes the
  local A..AI request back. AH observes AI Forwarded (1.0, not Failed);
  AG..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI with answer None; AJ/AK/AL/AN are not in the contributions; X35 is not contacted. AJ is a dead address, not an engine. The test keeps the A..AI Arc clones outside, snapshots the A..AI pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AI at AH, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AI's computed choice must be AJ, not X35. The X35 slot is not multiplied (X35 is not contacted), though normalization may rescale it; AI's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AI no answer; AJ/AK/AL/AN and X35 absent. The test proves the middle Failed at AI in a 38-choice nominal chain, the chosen-slot penalty, the live non-chosen X35 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a thirty-nine-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AI (0463 covers the dead non-chosen at AI in a thirty-seventh-choice chain; a dead non-chosen at AI in a thirty-eighth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Thirty-ninth-choice chain with a dead non-chosen at AJ: 0465 extends
  0464 from a middle Failed at AI (the thirty-fifth choice) in a
  thirty-eighth-choice chain to a dead non-chosen at AJ (the
  thirty-sixth choice) in a thirty-ninth-choice chain. The nominal
  chain A->B->...->AM->AN has AN as the leaf and X1–X39 non-chosen
  answerers; AJ (the thirty-sixth choice) has AK (chosen live) and X36
  (dead non-chosen); AJ's pad favors AK, not X36; AJ's connect to AK
  succeeds, so AJ relays the chosen path to AN and the answer
  propagates back. X36 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN with the leaf answer; AJ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AM Arc clones outside, plus the AN engine, snapshots the A..AM pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X36 is a dead address, not an engine; there is no X36 clone. The expected choices are B at A ... AM at AL, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AJ's computed choice must be AK, not X36. The X36 slot is not multiplied (X36 is not contacted), though normalization may rescale it; AJ's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AN with the leaf answer; X36 absent. The test proves the dead non-chosen at AJ in a 39-choice nominal chain, the live chosen path unaffected, no Failed, the full A..AN sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AJ (0464's chosen Failure is at AI, the thirty-fifth choice), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AJ (a 36th-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fortieth-choice chain with a middle Failed at AJ: 0466 extends
  0465 from a dead non-chosen at AJ (the thirty-sixth choice) in a
  thirty-ninth-choice chain to a middle Failed at AJ (the thirty-sixth
  choice) in a fortieth-choice chain. The nominal chain
  A->B->...->AN->AO has AO as the leaf and X1–X40 non-chosen answerers;
  AJ (the thirty-sixth choice) has AK (chosen dead) and X36 (live
  non-chosen); AJ's pad favors AK, not X36; AJ's connect to AK fails,
  so AJ observes Failed on AK, penalizes AK's slot, and writes the
  local A..AJ request back. AI observes AJ Forwarded (1.0, not Failed);
  AH..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ with answer None; AK/AL/AM/AN/AO are not in the contributions; X36 is not contacted. AK is a dead address, not an engine. The test keeps the A..AJ Arc clones outside, snapshots the A..AJ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AJ at AI, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AJ's computed choice must be AK, not X36. The X36 slot is not multiplied (X36 is not contacted), though normalization may rescale it; AJ's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AJ no answer; AK/AL/AM/AN/AO and X36 absent. The test proves the middle Failed at AJ in a 40-choice nominal chain, the chosen-slot penalty, the live non-chosen X36 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a forty-first-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AJ (0465 covers the dead non-chosen at AJ in a thirty-ninth-choice chain; a dead non-chosen at AJ in a fortieth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Forty-first-choice chain with a dead non-chosen at AK: 0467 extends
  0466 from a middle Failed at AJ (the thirty-sixth choice) in a
  fortieth-choice chain to a dead non-chosen at AK (the thirty-seventh
  choice) in a forty-first-choice chain. The nominal chain
  A->B->...->AO->AP has AP as the leaf and X1–X41 non-chosen answerers;
  AK (the thirty-seventh choice) has AL (chosen live) and X37 (dead
  non-chosen); AK's pad favors AL, not X37; AK's connect to AL
  succeeds, so AK relays the chosen path to AP and the answer
  propagates back. X37 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP with the leaf answer; AK..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AO Arc clones outside, plus the AP engine, snapshots the A..AO pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X37 is a dead address, not an engine; there is no X37 clone. The expected choices are B at A ... AO at AN, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AK's computed choice must be AL, not X37. The X37 slot is not multiplied (X37 is not contacted), though normalization may rescale it; AK's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AP with the leaf answer; X37 absent. The test proves the dead non-chosen at AK in a 41-choice nominal chain, the live chosen path unaffected, no Failed, the full A..AP sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AK (0466's chosen Failure is at AJ, the thirty-sixth choice), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AK (a 37th-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Forty-second-choice chain with a middle Failed at AK: 0468 extends
  0467 from a dead non-chosen at AK (the thirty-seventh choice) in a
  forty-first-choice chain to a middle Failed at AK (the thirty-seventh
  choice) in a forty-second-choice chain. The nominal chain
  A->B->...->AP->AQ has AQ as the leaf and X1–X42 non-chosen answerers;
  AK (the thirty-seventh choice) has AL (chosen dead) and X37 (live
  non-chosen); AK's pad favors AL, not X37; AK's connect to AL fails,
  so AK observes Failed on AL, penalizes AL's slot, and writes the
  local A..AK request back. AJ observes AK Forwarded (1.0, not Failed);
  AI..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK with answer None; AL/AM/AN/AO/AP/AQ are not in the contributions; X37 is not contacted. AL is a dead address, not an engine. The test keeps the A..AK Arc clones outside, snapshots the A..AK pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AK at AJ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AK's computed choice must be AL, not X37. The X37 slot is not multiplied (X37 is not contacted), though normalization may rescale it; AK's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AK no answer; AL/AM/AN/AO/AP/AQ and X37 absent. The test proves the middle Failed at AK in a 42-choice nominal chain, the chosen-slot penalty, the live non-chosen X37 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a forty-third-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AK (0467 covers the dead non-chosen at AK in a forty-first-choice chain; a dead non-chosen at AK in a forty-second-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Forty-third-choice chain with a dead non-chosen at AL: 0469 extends
  0468 from a middle Failed at AK (the thirty-seventh choice) in a
  forty-second-choice chain to a dead non-chosen at AL (the
  thirty-eighth choice) in a forty-third-choice chain. The nominal
  chain A->B->...->AQ->AR has AR as the leaf and X1–X43 non-chosen
  answerers; AL (the thirty-eighth choice) has AM (chosen live) and
  X38 (dead non-chosen); AL's pad favors AM, not X38; AL's connect
  to AM succeeds, so AL relays the chosen path to AR and the answer
  propagates back. X38 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR with the leaf answer; AL..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AQ Arc clones outside, plus the AR engine, snapshots the A..AQ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X38 is a dead address, not an engine; there is no X38 clone. The expected choices are B at A ... AQ at AP, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AL's computed choice must be AM, not X38. The X38 slot is not multiplied (X38 is not contacted), though normalization may rescale it; AL's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AR with the leaf answer; X38 absent. The test proves the dead non-chosen at AL in a 43-choice nominal chain, the live chosen path unaffected, no Failed, the full A..AR sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AL (0468's chosen Failure is at AK, the thirty-seventh choice), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AL (a 38th-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Forty-fourth-choice chain with a middle Failed at AL: 0470 extends
  0469 from a dead non-chosen at AL (the thirty-eighth choice) in a
  forty-third-choice chain to a middle Failed at AL (the thirty-eighth
  choice) in a forty-fourth-choice chain. The nominal chain
  A->B->...->AR->AS has AS as the leaf and X1–X44 non-chosen answerers;
  AL (the thirty-eighth choice) has AM (chosen dead) and X38 (live
  non-chosen); AL's pad favors AM, not X38; AL's connect to AM fails,
  so AL observes Failed on AM, penalizes AM's slot, and writes the
  local A..AL request back. AK observes AL Forwarded (1.0, not Failed);
  AJ..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL with answer None; AM/AN/AO/AP/AQ/AR/AS are not in the contributions; X38 is not contacted. AM is a dead address, not an engine. The test keeps the A..AL Arc clones outside, snapshots the A..AL pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AL at AK, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AL's computed choice must be AM, not X38. The X38 slot is not multiplied (X38 is not contacted), though normalization may rescale it; AL's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AL no answer; AM/AN/AO/AP/AQ/AR/AS and X38 absent. The test proves the middle Failed at AL in a 44-choice nominal chain, the chosen-slot penalty, the live non-chosen X38 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a forty-fifth-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AL (0469 covers the dead non-chosen at AL in a forty-third-choice chain; a dead non-chosen at AL in a forty-fourth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Forty-fifth-choice chain with a dead non-chosen at AM: 0471 extends
  0470 from a middle Failed at AL (the thirty-eighth choice) in a
  forty-fourth-choice chain to a dead non-chosen at AM (the
  thirty-ninth choice) in a forty-fifth-choice chain. The nominal
  chain A->B->...->AS->AT has AT as the leaf and X1–X45 non-chosen
  answerers; AM (the thirty-ninth choice) has AN (chosen live) and
  X39 (dead non-chosen); AM's pad favors AN, not X39; AM's connect
  to AN succeeds, so AM relays the chosen path to AT and the answer
  propagates back. X39 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT with the leaf answer; AM..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AS Arc clones outside, plus the AT engine, snapshots the A..AS pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X39 is a dead address, not an engine; there is no X39 clone. The expected choices are B at A ... AS at AR, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AM's computed choice must be AN, not X39. The X39 slot is not multiplied (X39 is not contacted), though normalization may rescale it; AM's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AT with the leaf answer; X39 absent. The test proves the dead non-chosen at AM in a 45-choice nominal chain, the live chosen path unaffected, no Failed, the full A..AT sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AM (0470's chosen Failure is at AL, the thirty-eighth choice), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AM (a 39th-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Forty-sixth-choice chain with a middle Failed at AM: 0472 extends
  0471 from a dead non-chosen at AM (the thirty-ninth choice) in a
  forty-fifth-choice chain to a middle Failed at AM (the thirty-ninth
  choice) in a forty-sixth-choice chain. The nominal chain
  A->B->...->AT->AU has AU as the leaf and X1–X46 non-chosen answerers;
  AM (the thirty-ninth choice) has AN (chosen dead) and X39 (live
  non-chosen); AM's pad favors AN, not X39; AM's connect to AN fails,
  so AM observes Failed on AN, penalizes AN's slot, and writes the
  local A..AM request back. AL observes AM Forwarded (1.0, not Failed);
  AK..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM with answer None; AN/AO/AP/AQ/AR/AS/AT/AU are not in the contributions; X39 is not contacted. AN is a dead address, not an engine. The test keeps the A..AM Arc clones outside, snapshots the A..AM pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AM at AL, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AM's computed choice must be AN, not X39. The X39 slot is not multiplied (X39 is not contacted), though normalization may rescale it; AM's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AM no answer; AN/AO/AP/AQ/AR/AS/AT/AU and X39 absent. The test proves the middle Failed at AM in a 46-choice nominal chain, the chosen-slot penalty, the live non-chosen X39 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a forty-seventh-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AM (0471 covers the dead non-chosen at AM in a forty-fifth-choice chain; a dead non-chosen at AM in a forty-sixth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Forty-seventh-choice chain with a dead non-chosen at AN: 0473 extends
  0472 from a middle Failed at AM (the thirty-ninth choice) in a
  forty-sixth-choice chain to a dead non-chosen at AN (the fortieth
  choice) in a forty-seventh-choice chain. The nominal chain
  A->B->...->AU->AV has AV as the leaf and X1–X47 non-chosen answerers;
  AN (the fortieth choice) has AO (chosen live) and X40 (dead
  non-chosen); AN's pad favors AO, not X40; AN's connect to AO
  succeeds, so AN relays the chosen path to AV and the answer
  propagates back. X40 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV with the leaf answer; AN..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AU Arc clones outside, plus the AV engine, snapshots the A..AU pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X40 is a dead address, not an engine; there is no X40 clone. The expected choices are B at A ... AU at AT, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AN's computed choice must be AO, not X40. The X40 slot is not multiplied (X40 is not contacted), though normalization may rescale it; AN's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AV with the leaf answer; X40 absent. The test proves the dead non-chosen at AN in a 47-choice nominal chain, the live chosen path unaffected, no Failed, the full A..AV sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AN (0472's chosen Failure is at AM, the thirty-ninth choice), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AN (a 40th-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Forty-eighth-choice chain with a middle Failed at AN: 0474 extends
  0473 from a dead non-chosen at AN (the fortieth choice) in a
  forty-seventh-choice chain to a middle Failed at AN (the fortieth
  choice) in a forty-eighth-choice chain. The nominal chain
  A->B->...->AV->AW has AW as the leaf and X1–X48 non-chosen answerers;
  AN (the fortieth choice) has AO (chosen dead) and X40 (live
  non-chosen); AN's pad favors AO, not X40; AN's connect to AO fails,
  so AN observes Failed on AO, penalizes AO's slot, and writes the
  local A..AN request back. AM observes AN Forwarded (1.0, not Failed);
  AL..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN with answer None; AO/AP/AQ/AR/AS/AT/AU/AV/AW are not in the contributions; X40 is not contacted. AO is a dead address, not an engine. The test keeps the A..AN Arc clones outside, snapshots the A..AN pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AN at AM, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AN's computed choice must be AO, not X40. The X40 slot is not multiplied (X40 is not contacted), though normalization may rescale it; AN's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AN no answer; AO/AP/AQ/AR/AS/AT/AU/AV/AW and X40 absent. The test proves the middle Failed at AN in a 48-choice nominal chain, the chosen-slot penalty, the live non-chosen X40 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a forty-ninth-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AN (0473 covers the dead non-chosen at AN in a forty-seventh-choice chain; a dead non-chosen at AN in a forty-eighth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Forty-ninth-choice chain with a dead non-chosen at AO: 0475 extends
  0474 from a middle Failed at AN (the fortieth choice) in a
  forty-eighth-choice chain to a dead non-chosen at AO (the
  forty-first choice) in a forty-ninth-choice chain. The nominal chain
  A->B->...->AW->AX has AX as the leaf and X1–X49 non-chosen answerers;
  AO (the forty-first choice) has AP (chosen live) and X41 (dead
  non-chosen); AO's pad favors AP, not X41; AO's connect to AP
  succeeds, so AO relays the chosen path to AX and the answer
  propagates back. X41 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX with the leaf answer; AO..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AW Arc clones outside, plus the AX engine, snapshots the A..AW pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X41 is a dead address, not an engine; there is no X41 clone. The expected choices are B at A ... AW at AV, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AO's computed choice must be AP, not X41. The X41 slot is not multiplied (X41 is not contacted), though normalization may rescale it; AO's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AX with the leaf answer; X41 absent. The test proves the dead non-chosen at AO in a 49-choice nominal chain, the live chosen path unaffected, no Failed, the full A..AX sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AO (0474's chosen Failure is at AN, the fortieth choice), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AO (a 41st-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fiftieth-choice chain with a middle Failed at AO: 0476 extends
  0475 from a dead non-chosen at AO (the forty-first choice) in a
  forty-ninth-choice chain to a middle Failed at AO (the forty-first
  choice) in a fiftieth-choice chain. The nominal chain
  A->B->...->AX->AY has AY as the leaf and X1–X50 non-chosen answerers;
  AO (the forty-first choice) has AP (chosen dead) and X41 (live
  non-chosen); AO's pad favors AP, not X41; AO's connect to AP fails,
  so AO observes Failed on AP, penalizes AP's slot, and writes the
  local A..AO request back. AN observes AO Forwarded (1.0, not Failed);
  AM..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO with answer None; AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY are not in the contributions; X41 is not contacted. AP is a dead address, not an engine. The test keeps the A..AO Arc clones outside, snapshots the A..AO pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AO at AN, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AO's computed choice must be AP, not X41. The X41 slot is not multiplied (X41 is not contacted), though normalization may rescale it; AO's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AO no answer; AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY and X41 absent. The test proves the middle Failed at AO in a 50-choice nominal chain, the chosen-slot penalty, the live non-chosen X41 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a fifty-first-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AO (0475 covers the dead non-chosen at AO in a forty-ninth-choice chain; a dead non-chosen at AO in a fiftieth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fifty-first-choice chain with a dead non-chosen at AP: 0477 extends
  0476 from a middle Failed at AO (the forty-first choice) in a
  fiftieth-choice chain to a dead non-chosen at AP (the forty-second
  choice) in a fifty-first-choice chain. The nominal chain
  A->B->...->AY->AZ has AZ as the leaf and X1–X51 non-chosen answerers;
  AP (the forty-second choice) has AQ (chosen live) and X42 (dead
  non-chosen); AP's pad favors AQ, not X42; AP's connect to AQ
  succeeds, so AP relays the chosen path to AZ and the answer
  propagates back. X42 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ with the leaf answer; AP..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..AY Arc clones outside, plus the AZ engine, snapshots the A..AY pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X42 is a dead address, not an engine; there is no X42 clone. The expected choices are B at A ... AY at AX, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AP's computed choice must be AQ, not X42. The X42 slot is not multiplied (X42 is not contacted), though normalization may rescale it; AP's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..AZ with the leaf answer; X42 absent. The test proves the dead non-chosen at AP in a 51-choice nominal chain, the live chosen path unaffected, no Failed, the full A..AZ sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AP (0476's chosen Failure is at AO, the forty-first choice), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AP (a 42nd-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fifty-second-choice chain with a middle Failed at AP: 0478 extends
  0477 from a dead non-chosen at AP (the forty-second choice) in a
  fifty-first-choice chain to a middle Failed at AP (the forty-second
  choice) in a fifty-second-choice chain. The nominal chain
  A->B->...->AZ->BA has BA as the leaf and X1–X52 non-chosen answerers;
  AP (the forty-second choice) has AQ (chosen dead) and X42 (live
  non-chosen); AP's pad favors AQ, not X42; AP's connect to AQ fails,
  so AP observes Failed on AQ, penalizes AQ's slot, and writes the
  local A..AP request back. AO observes AP Forwarded (1.0, not Failed);
  AN..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP with answer None; AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA are not in the contributions; X42 is not contacted. AQ is a dead address, not an engine. The test keeps the A..AP Arc clones outside, snapshots the A..AP pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AP at AO, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AP's computed choice must be AQ, not X42. The X42 slot is not multiplied (X42 is not contacted), though normalization may rescale it; AP's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AP no answer; AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA and X42 absent. The test proves the middle Failed at AP in a 52-choice nominal chain, the chosen-slot penalty, the live non-chosen X42 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a fifty-third-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AP (0477 covers the dead non-chosen at AP in a fifty-first-choice chain; a dead non-chosen at AP in a fifty-second-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fifty-third-choice chain with a dead non-chosen at AQ: 0479 extends
  0478 from a middle Failed at AP (the forty-second choice) in a
  fifty-second-choice chain to a dead non-chosen at AQ (the
  forty-third choice) in a fifty-third-choice chain. The nominal chain
  A->B->...->BA->BB has BB as the leaf and X1–X53 non-chosen answerers;
  AQ (the forty-third choice) has AR (chosen live) and X43 (dead
  non-chosen); AQ's pad favors AR, not X43; AQ's connect to AR
  succeeds, so AQ relays the chosen path to BB and the answer
  propagates back. X43 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB with the leaf answer; AQ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BA Arc clones outside, plus the BB engine, snapshots the A..BA pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X43 is a dead address, not an engine; there is no X43 clone. The expected choices are B at A ... BA at AZ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AQ's computed choice must be AR, not X43. The X43 slot is not multiplied (X43 is not contacted), though normalization may rescale it; AQ's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BB with the leaf answer; X43 absent. The test proves the dead non-chosen at AQ in a 53-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BB sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AQ (0478's chosen Failure is at AP, the forty-second choice), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AQ (a 43rd-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fifty-fourth-choice chain with a middle Failed at AQ: 0480 extends
  0479 from a dead non-chosen at AQ (the forty-third choice) in a
  fifty-third-choice chain to a middle Failed at AQ (the forty-third
  choice) in a fifty-fourth-choice chain. The nominal chain
  A->B->...->BB->BC has BC as the leaf and X1–X54 non-chosen answerers;
  AQ (the forty-third choice) has AR (chosen dead) and X43 (live
  non-chosen); AQ's pad favors AR, not X43; AQ's connect to AR
  fails, so AQ observes Failed on AR, penalizes AR's slot, and writes
  the local A..AQ request back. AP observes AQ Forwarded (1.0, not
  Failed); AO..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ with answer None; AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC are not in the contributions; X43 is not contacted. AR is a dead address, not an engine; AS..BB and BC are nominal/unstarted because AR is dead. The test keeps the A..AQ Arc clones outside, snapshots the A..AQ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AQ at AP, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AQ's computed choice must be AR, not X43. The X43 slot is not multiplied (X43 is not contacted), though normalization may rescale it; AQ's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AQ no answer; AR/AS/.../BC and X43 absent. The test proves the middle Failed at AQ in a 54-choice nominal chain, the chosen-slot penalty, the live non-chosen X43 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a fifty-fifth-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AQ (0479 covers the dead non-chosen at AQ in a fifty-third-choice chain; a dead non-chosen at AQ in a fifty-fourth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fifty-fifth-choice chain with a dead non-chosen at AR: 0481 extends
  0480 from a middle Failed at AQ (the forty-third choice) in a
  fifty-fourth-choice chain to a dead non-chosen at AR (the forty-fourth
  choice) in a fifty-fifth-choice chain. The nominal chain
  A->B->...->BC->BD has BD as the leaf and X1–X55 non-chosen answerers;
  AR (the forty-fourth choice) has AS (chosen live) and X44 (dead
  non-chosen); AR's pad favors AS, not X44; AR's connect to AS
  succeeds, so AR relays the chosen path to BD and the answer
  propagates back. X44 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD with the leaf answer; AR..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BC Arc clones outside, plus the BD engine, snapshots the A..BC pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X44 is a dead address, not an engine; there is no X44 clone. The expected choices are B at A ... BC at BB, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AR's computed choice must be AS, not X44. The X44 slot is not multiplied (X44 is not contacted), though normalization may rescale it; AR's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BD with the leaf answer; X44 absent. The test proves the dead non-chosen at AR in a 55-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BD sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AR (0480's chosen Failure is at AQ, the forty-third choice), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AR (a 44th-position chosen Failure would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fifty-sixth-choice chain with a middle Failed at AR: 0482 extends
  0481 from a dead non-chosen at AR (the forty-fourth choice) in a
  fifty-fifth-choice chain to a middle Failed at AR (the forty-fourth
  choice) in a fifty-sixth-choice chain. The nominal chain
  A->B->...->BD->BE has BE as the leaf and X1–X56 non-chosen answerers;
  AR (the forty-fourth choice) has AS (chosen dead) and X44 (live
  non-chosen); AR's pad favors AS, not X44; AR's connect to AS
  fails, so AR observes Failed on AS, penalizes AS's slot, and writes
  the local A..AR request back. AQ observes AR Forwarded (1.0, not
  Failed); AP..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR with answer None; AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE are not in the contributions; X44 is not contacted. AS is a dead address, not an engine; AT..BE and BE are nominal/unstarted because AS is dead. The test keeps the A..AR Arc clones outside, snapshots the A..AR pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AR at AQ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AR's computed choice must be AS, not X44. The X44 slot is not multiplied (X44 is not contacted), though normalization may rescale it; AR's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AR no answer; AS/AT/.../BE and X44 absent. The test proves the middle Failed at AR in a 56-choice nominal chain, the chosen-slot penalty, the live non-chosen X44 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a fifty-seventh-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AR (0481 covers the dead non-chosen at AR in a fifty-fifth-choice chain; a dead non-chosen at AR in a fifty-sixth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fifty-seventh-choice chain with a dead non-chosen at AS: 0483 extends
  0482 from a middle Failed at AR (the forty-fourth choice) in a
  fifty-sixth-choice chain to a dead non-chosen at AS (the forty-fifth
  choice) in a fifty-seventh-choice chain. The nominal chain
  A->B->...->BE->BF has BF as the leaf and X1–X57 non-chosen answerers;
  AS (the forty-fifth choice) has AT (chosen live) and X45 (dead
  non-chosen); AS's pad favors AT, not X45; AS's connect to AT
  succeeds, so AS relays the chosen path to BF and the answer
  propagates back. X45 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF with the leaf answer; AS..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BE Arc clones outside, plus the BF engine, snapshots the A..BE pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X45 is a dead address, not an engine; there is no X45 clone. The expected choices are B at A ... BE at BB, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AS's computed choice must be AT, not X45. The X45 slot is not multiplied (X45 is not contacted), though normalization may rescale it; AS's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BF with the leaf answer; X45 absent. The test proves the dead non-chosen at AS in a 57-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BF sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AS (a 45th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AS. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fifty-eighth-choice chain with a middle Failed at AS: 0484 extends
  0483 from a dead non-chosen at AS (the forty-fifth choice) in a
  fifty-seventh-choice chain to a middle Failed at AS (the forty-fifth
  choice) in a fifty-eighth-choice chain. The nominal chain
  A->B->...->BF->BG has BG as the leaf and X1–X58 non-chosen answerers;
  AS (the forty-fifth choice) has AT (chosen dead) and X45 (live
  non-chosen); AS's pad favors AT, not X45; AS's connect to AT
  fails, so AS observes Failed on AT, penalizes AT's slot, and writes
  the local A..AS request back. AR observes AS Forwarded (1.0, not
  Failed); AQ..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS with answer None; AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG are not in the contributions; X45 is not contacted. AT is a dead address, not an engine; AU..BG are nominal/unstarted because AT is dead. The test keeps the A..AS Arc clones outside, snapshots the A..AS pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AS at AR, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AS's computed choice must be AT, not X45. The X45 slot is not multiplied (X45 is not contacted), though normalization may rescale it; AS's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AS no answer; AT/AU/.../BG and X45 absent. The test proves the middle Failed at AS in a 58-choice nominal chain, the chosen-slot penalty, the live non-chosen X45 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a fifty-ninth-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AS (0483 covers the dead non-chosen at AS in a fifty-seventh-choice chain; a dead non-chosen at AS in a fifty-eighth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Fifty-ninth-choice chain with a dead non-chosen at AT: 0485 extends
  0484 from a middle Failed at AS (the forty-fifth choice) in a
  fifty-eighth-choice chain to a dead non-chosen at AT (the forty-sixth
  choice) in a fifty-ninth-choice chain. The nominal chain
  A->B->...->BG->BH has BH as the leaf and X1–X59 non-chosen answerers;
  AT (the forty-sixth choice) has AU (chosen live) and X46 (dead
  non-chosen); AT's pad favors AU, not X46; AT's connect to AU
  succeeds, so AT relays the chosen path to BH and the answer
  propagates back. X46 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH with the leaf answer; AT..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BG Arc clones outside, plus the BH engine, snapshots the A..BG pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X46 is a dead address, not an engine; there is no X46 clone. The expected choices are B at A ... BG at BB, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AT's computed choice must be AU, not X46. The X46 slot is not multiplied (X46 is not contacted), though normalization may rescale it; AT's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BH with the leaf answer; X46 absent. The test proves the dead non-chosen at AT in a 59-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BH sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AT (a 46th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AT. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Sixtieth-choice chain with a middle Failed at AT: 0486 extends
  0485 from a dead non-chosen at AT (the forty-sixth choice) in a
  fifty-ninth-choice chain to a middle Failed at AT (the forty-sixth
  choice) in a sixtieth-choice chain. The nominal chain
  A->B->...->BH->BI has BI as the leaf and X1–X60 non-chosen answerers;
  AT (the forty-sixth choice) has AU (chosen dead) and X46 (live
  non-chosen); AT's pad favors AU, not X46; AT's connect to AU
  fails, so AT observes Failed on AU, penalizes AU's slot, and writes
  the local A..AT request back. AS observes AT Forwarded (1.0, not
  Failed); AR..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT with answer None; AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI are not in the contributions; X46 is not contacted. AU is a dead address, not an engine; AV..BI are nominal/unstarted because AU is dead. The test keeps the A..AT Arc clones outside, snapshots the A..AT pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AT at AS, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AT's computed choice must be AU, not X46. The X46 slot is not multiplied (X46 is not contacted), though normalization may rescale it; AT's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AT no answer; AU/AV/.../BI and X46 absent. The test proves the middle Failed at AT in a 60-choice nominal chain, the chosen-slot penalty, the live non-chosen X46 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a sixty-first-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AT (0485 covers the dead non-chosen at AT in a fifty-ninth-choice chain; a dead non-chosen at AT in a sixtieth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Sixty-first-choice chain with a dead non-chosen at AV: 0487 extends
  0486 from a middle Failed at AT (the forty-sixth choice) in a
  sixtieth-choice chain to a dead non-chosen at AV (the forty-eighth
  choice) in a sixty-first-choice chain. The nominal chain
  A->B->...->BI->BJ has BJ as the leaf and X1–X61 non-chosen answerers;
  AV (the forty-eighth choice) has AW (chosen live) and X48 (dead
  non-chosen); AV's pad favors AW, not X48; AV's connect to AW
  succeeds, so AV relays the chosen path to BJ and the answer
  propagates back. X48 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ with the leaf answer; AV..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BI Arc clones outside, plus the BJ engine, snapshots the A..BI pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X48 is a dead address, not an engine; there is no X48 clone. The expected choices are B at A ... BI at BB, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AV's computed choice must be AW, not X48. The X48 slot is not multiplied (X48 is not contacted), though normalization may rescale it; AV's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BJ with the leaf answer; X48 absent. The test proves the dead non-chosen at AV in a 61-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BJ sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AV (a 48th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AV. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Sixty-second-choice chain with a middle Failed at AV: 0488 extends
  0487 from a dead non-chosen at AV (the forty-eighth choice) in a
  sixty-first-choice chain to a middle Failed at AV (the forty-eighth
  choice) in a sixty-second-choice chain. The nominal chain
  A->B->...->BJ->BK has BK as the leaf and X1–X62 non-chosen answerers;
  AV (the forty-eighth choice) has AW (chosen dead) and X48 (live
  non-chosen); AV's pad favors AW, not X48; AV's connect to AW
  fails, so AV observes Failed on AW, penalizes AW's slot, and writes
  the local A..AV request back. AU observes AV Forwarded (1.0, not
  Failed); AT..A observe Forwarded. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV with answer None; AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK are not in the contributions; X48 is not contacted. AW is a dead address, not an engine; AX..BK are nominal/unstarted because AW is dead. The test keeps the A..AV Arc clones outside, snapshots the A..AV pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. The expected choices are B at A ... AV at AU, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AV's computed choice must be AW, not X48. The X48 slot is not multiplied (X48 is not contacted), though normalization may rescale it; AV's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AV no answer; AW/AX/.../BK and X48 absent. The test proves the middle Failed at AV in a 62-choice nominal chain, the chosen-slot penalty, the live non-chosen X48 non-contact/non-penalty, and the upstream Forwarded no-ops; it does not prove a sixty-third-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AV (0487 covers the dead non-chosen at AV in a sixty-first-choice chain; a dead non-chosen at AV in a sixty-second-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Sixty-third-choice chain with a dead non-chosen at AW: 0489 extends
  0488 from a middle Failed at AV (the forty-eighth choice) in a
  sixty-second-choice chain to a dead non-chosen at AW (the forty-ninth
  choice) in a sixty-third-choice chain. The nominal chain
  A->B->...->BK->BL has BL as the leaf and X1–X63 non-chosen answerers;
  AW (the forty-ninth choice) has AX (chosen live) and X49 (dead
  non-chosen); AW's pad favors AX, not X49; AW's connect to AX
  succeeds, so AW relays the chosen path to BL and the answer
  propagates back. X49 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL with the leaf answer; AW..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BK Arc clones outside, plus the BL engine, snapshots the A..BK pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X49 is a dead address, not an engine; there is no X49 clone. The expected choices are B at A ... BK at BJ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AW's computed choice must be AX, not X49. The X49 slot is not multiplied (X49 is not contacted), though normalization may rescale it; AW's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BL with the leaf answer; X49 absent. The test proves the dead non-chosen at AW in a 63-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BL sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AW (a 49th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AW. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Sixty-fourth-choice chain with a middle `Failed` at AW: 0490 extends
  0489 from a dead non-chosen at AW (the forty-ninth choice) in a
  sixty-third-choice chain to a middle `Failed` at AW (the forty-ninth
  choice) in a sixty-fourth-choice chain. The nominal chain
  A->B->...->BL->BM has BM as the leaf and X1–X65 non-chosen slots;
  AW (the forty-ninth choice) has AX (chosen dead) and X49 (live
  non-chosen); AW's pad favors AX, not X49; AW's connect to AX
  fails, so AW observes `Failed` on AX, penalizes AX's slot, and
  writes the local A..AW request back. AV observes AW `Forwarded`
  (1.0, not `Failed`); AU..A observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW with answer None; AX/AY/.../BM are not in the contributions; X49 is not contacted. Only AW observes `Failed` on AX; no upstream hop does. The test keeps the A..AW Arc clones outside, snapshots the A..AW pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. AX is a dead address, not an engine; there is no AX clone. X49 is a live non-chosen answerer; an optional X49 clone can assert no X49 contribution and no `Failed` observation for X49, but the response absence is the main check. The expected choices are B at A ... AW at AV, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AW's computed choice must be AX, not X49. The X49 slot is not multiplied (X49 is not contacted), though normalization may rescale it; AW's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AW no answer; AX/AY/.../BM and X49 absent. The test proves the middle `Failed` at AW in a 64-choice nominal chain, the chosen-slot penalty, the live non-chosen X49 non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not prove a sixty-fifth-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AW (0489 covers the dead non-chosen at AW in a sixty-third-choice chain; a dead non-chosen at AW in a sixty-fourth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Sixty-fifth-choice chain with a dead non-chosen at AX: 0491 extends
  0490 from a middle `Failed` at AW (the forty-ninth choice) in a
  sixty-fourth-choice chain to a dead non-chosen at AX (the fiftieth
  choice) in a sixty-fifth-choice chain. The nominal chain
  A->B->...->BM->BN has BN as the leaf and X1–X66 non-chosen slots;
  AX (the fiftieth choice) has AY (chosen live) and X50 (dead
  non-chosen); AX's pad favors AY, not X50; AX's connect to AY
  succeeds, so AX relays the chosen path to BN and the answer
  propagates back. X50 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN with the leaf answer; AX..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BM Arc clones outside, plus the BN engine, snapshots the A..BM pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X50 is a dead address, not an engine; there is no X50 clone. The expected choices are B at A ... BM at BL, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AX's computed choice must be AY, not X50. The X50 slot is not multiplied (X50 is not contacted), though normalization may rescale it; AX's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BN with the leaf answer; X50 absent. The test proves the dead non-chosen at AX in a 65-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BN sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AX (a 50th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AX. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Sixty-sixth-choice chain with a middle `Failed` at AX: 0492 extends
  0491 from a dead non-chosen at AX (the fiftieth choice) in a
  sixty-fifth-choice chain to a middle `Failed` at AX (the fiftieth
  choice) in a sixty-sixth-choice chain. The nominal chain
  A->B->...->BN->BO has BO as the leaf and X1–X67 non-chosen slots;
  AX (the fiftieth choice) has AY (chosen dead) and X50 (live
  non-chosen); AX's pad favors AY, not X50; AX's connect to AY
  fails, so AX observes `Failed` on AY, penalizes AY's slot, and
  writes the local A..AX request back. AW observes AX `Forwarded`
  (1.0, not `Failed`); AV..A observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX with answer None; AY/AZ/.../BO are not in the contributions; X50 is not contacted. Only AX observes `Failed` on AY; no upstream hop does. The test keeps the A..AX Arc clones outside, snapshots the A..AX pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. AY is a dead address, not an engine; there is no AY clone. X50 is a live non-chosen answerer; an optional X50 clone can assert no X50 contribution and no `Failed` observation for X50, but the response absence is the main check. The expected choices are B at A ... AX at AW, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AX's computed choice must be AY, not X50. The X50 slot is not multiplied (X50 is not contacted), though normalization may rescale it; AX's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AX no answer; AY/AZ/.../BO and X50 absent. The test proves the middle `Failed` at AX in a 66-choice nominal chain, the chosen-slot penalty, the live non-chosen X50 non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not prove a sixty-seventh-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AX (0491 covers the dead non-chosen at AX in a sixty-fifth-choice chain; a dead non-chosen at AX in a sixty-sixth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Sixty-seventh-choice chain with a dead non-chosen at AY: 0493 extends
  0492 from a middle `Failed` at AX (the fiftieth choice) in a
  sixty-sixth-choice chain to a dead non-chosen at AY (the fifty-first
  choice) in a sixty-seventh-choice chain. The nominal chain
  A->B->...->BO->BP has BP as the leaf and X1–X68 non-chosen slots;
  AX (the fiftieth choice) chooses AY (live), and AY (the fifty-first
  choice) has AZ (chosen live) and X51 (dead non-chosen); AY's pad
  favors AZ, not X51; AY's connect to AZ succeeds, so AY relays the
  chosen path to BP and the answer propagates back. X51 is never
  contacted and leaves no Failed observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP with the leaf answer; AY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BO Arc clones outside, plus the BP engine, snapshots the A..BO pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X51 is a dead address, not an engine; there is no X51 clone. The expected choices are B at A ... BO at BN, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AY's computed choice must be AZ, not X51. The X51 slot is not multiplied (X51 is not contacted), though normalization may rescale it; AY's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BP with the leaf answer; X51 absent. The test proves the dead non-chosen at AY in a 67-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BP sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AY (a 51st-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AY. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Sixty-eighth-choice chain with a middle `Failed` at AY: 0494 extends
  0493 from a dead non-chosen at AY (the fifty-first choice) in a
  sixty-seventh-choice chain to a middle `Failed` at AY (the fifty-first
  choice) in a sixty-eighth-choice chain. The nominal chain
  A->B->...->BP->BQ has BQ as the leaf and X1–X69 non-chosen slots;
  AX (the fiftieth choice) chooses AY (live), and AY (the fifty-first
  choice) has AZ (chosen dead) and X51 (live non-chosen); AY's pad
  favors AZ, not X51; AY's connect to AZ fails, so AY observes
  `Failed` on AZ, penalizes AZ's slot, and writes the local A..AY
  request back. AX observes AY `Forwarded` (1.0, not `Failed`); AW..A
  observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY with answer None; AZ/BA/.../BQ are not in the contributions; X51 is not contacted. Only AY observes `Failed` on AZ; no upstream hop does. The test keeps the A..AY Arc clones outside, snapshots the A..AY pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. AZ is a dead address, not an engine; there is no AZ clone. X51 is a live non-chosen answerer; an optional X51 clone can assert no X51 contribution and no `Failed` observation for X51, but the response absence is the main check. The expected choices are B at A ... AY at AX, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AY's computed choice must be AZ, not X51. The X51 slot is not multiplied (X51 is not contacted), though normalization may rescale it; AY's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AY no answer; AZ/BA/.../BQ and X51 absent. The test proves the middle `Failed` at AY in a 68-choice nominal chain, the chosen-slot penalty, the live non-chosen X51 non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not prove a sixty-ninth-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AY (0493 covers the dead non-chosen at AY in a sixty-seventh-choice chain; a dead non-chosen at AY in a sixty-eighth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Sixty-ninth-choice chain with a dead non-chosen at AZ: 0495 extends
  0494 from a middle `Failed` at AY (the fifty-first choice) in a
  sixty-eighth-choice chain to a dead non-chosen at AZ (the fifty-second
  choice) in a sixty-ninth-choice chain. The nominal chain
  A->B->...->BQ->BR has BR as the leaf and X1–X70 non-chosen slots;
  AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), and AZ (the fifty-second choice) has BA
  (chosen live) and X52 (dead non-chosen); AZ's pad favors BA, not
  X52; AZ's connect to BA succeeds, so AZ relays the chosen path to
  BR and the answer propagates back. X52 is never contacted and
  leaves no Failed observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR with the leaf answer; AZ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BQ Arc clones outside, plus the BR engine, snapshots the A..BQ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X52 is a dead address, not an engine; there is no X52 clone. The expected choices are B at A ... BQ at BP, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AZ's computed choice must be BA, not X52. The X52 slot is not multiplied (X52 is not contacted), though normalization may rescale it; AZ's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BR with the leaf answer; X52 absent. The test proves the dead non-chosen at AZ in a 69-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BR sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at AZ (a 52nd-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at AZ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Seventieth-choice chain with a middle `Failed` at AZ: 0496 extends
  0495 from a dead non-chosen at AZ (the fifty-second choice) in a
  sixty-ninth-choice chain to a middle `Failed` at AZ (the fifty-second
  choice) in a seventieth-choice chain. The nominal chain
  A->B->...->BR->BS has BS as the leaf and X1–X71 non-chosen slots;
  AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), and AZ (the fifty-second choice) has BA
  (chosen dead) and X52 (live non-chosen); AZ's pad favors BA, not
  X52; AZ's connect to BA fails, so AZ observes `Failed` on BA,
  penalizes BA's slot, and writes the local A..AZ request back. AY
  observes AZ `Forwarded` (1.0, not `Failed`); AX..A observe
  `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ with answer None; BA/BB/.../BS are not in the contributions; X52 is not contacted. Only AZ observes `Failed` on BA; no upstream hop does. The test keeps the A..AZ Arc clones outside, snapshots the A..AZ pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BA is a dead address, not an engine; there is no BA clone. X52 is a live non-chosen answerer; an optional X52 clone can assert no X52 contribution and no `Failed` observation for X52, but the response absence is the main check. The expected choices are B at A ... AZ at AY, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. AZ's computed choice must be BA, not X52. The X52 slot is not multiplied (X52 is not contacted), though normalization may rescale it; AZ's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..AZ no answer; BA/BB/.../BS and X52 absent. The test proves the middle `Failed` at AZ in a 70-choice nominal chain, the chosen-slot penalty, the live non-chosen X52 non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not prove a seventy-first-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AZ (0495 covers the dead non-chosen at AZ in a sixty-ninth-choice chain; a dead non-chosen at AZ in a seventieth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Seventy-first-choice chain with a dead non-chosen at BA: 0497 extends
  0496 from a middle `Failed` at AZ (the fifty-second choice) in a
  seventieth-choice chain to a dead non-chosen at BA (the fifty-third
  choice) in a seventy-first-choice chain. The nominal chain
  A->B->...->BS->BT has BT as the leaf and X1–X72 non-chosen slots;
  AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), and BA (the fifty-third choice) has BB (chosen live) and
  X53 (dead non-chosen); BA's pad favors BB, not X53; BA's connect to
  BB succeeds, so BA relays the chosen path to BT and the answer
  propagates back. X53 is never contacted and leaves no Failed
  observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT with the leaf answer; BA..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BS Arc clones outside, plus the BT engine, snapshots the A..BS pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X53 is a dead address, not an engine; there is no X53 clone. The expected choices are B at A ... BS at BR, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BA's computed choice must be BB, not X53. The X53 slot is not multiplied (X53 is not contacted), though normalization may rescale it; BA's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BT with the leaf answer; X53 absent. The test proves the dead non-chosen at BA in a 71-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BT sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at BA (a 53rd-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at BA. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Seventy-second-choice chain with a middle `Failed` at BA: 0498 extends
  0497 from a dead non-chosen at BA (the fifty-third choice) in a
  seventy-first-choice chain to a middle `Failed` at BA (the fifty-third
  choice) in a seventy-second-choice chain. The nominal chain
  A->B->...->BT->BU has BU as the leaf and X1–X73 non-chosen slots;
  AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), and BA (the fifty-third choice) has BB (chosen dead) and
  X53 (live non-chosen); BA's pad favors BB, not X53; BA's connect to
  BB fails, so BA observes `Failed` on BB, penalizes BB's slot, and
  writes the local A..BA request back. AZ observes BA `Forwarded`
  (1.0, not `Failed`); AY..A observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA with answer None; BB/BC/.../BU are not in the contributions; X53 is not contacted. Only BA observes `Failed` on BB; no upstream hop does. The test keeps the A..BA Arc clones outside, snapshots the A..BA pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BB is a dead address, not an engine; there is no BB clone. X53 is a live non-chosen answerer; an optional X53 clone can assert no X53 contribution and no `Failed` observation for X53, but the response absence is the main check. The expected choices are B at A ... BA at AZ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BA's computed choice must be BB, not X53. The X53 slot is not multiplied (X53 is not contacted), though normalization may rescale it; BA's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BA no answer; BB/BC/.../BU and X53 absent. The test proves the middle `Failed` at BA in a 72-choice nominal chain, the chosen-slot penalty, the live non-chosen X53 non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not prove a seventy-third-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BA (0497 covers the dead non-chosen at BA in a seventy-first-choice chain; a dead non-chosen at BA in a seventy-second-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Seventy-third-choice chain with a dead non-chosen at BB: 0499 extends
  0498 from a middle `Failed` at BA (the fifty-third choice) in a
  seventy-second-choice chain to a dead non-chosen at BB (the fifty-fourth
  choice) in a seventy-third-choice chain. The nominal chain
  A->B->...->BT->BU->BV has BV as the leaf and X1–X74 non-chosen slots;
  AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), and BB (the
  fifty-fourth choice) has BC (chosen live) and X54 (dead non-chosen);
  BB's pad favors BC, not X54; BB's connect to BC succeeds, so BB
  relays the chosen path to BV and the answer propagates back. X54 is
  never contacted and leaves no Failed observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV with the leaf answer; BB..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BU Arc clones outside, plus the BV engine, snapshots the A..BU pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X54 is a dead address, not an engine; there is no X54 clone. The expected choices are B at A ... BU at BT, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BB's computed choice must be BC, not X54. The X54 slot is not multiplied (X54 is not contacted), though normalization may rescale it; BB's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BV with the leaf answer; X54 absent. The test proves the dead non-chosen at BB in a 73-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BV sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at BB (a 54th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at BB. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Seventy-fourth-choice chain with a middle `Failed` at BB: 0500 extends
  0499 from a dead non-chosen at BB (the fifty-fourth choice) in a
  seventy-third-choice chain to a middle `Failed` at BB (the fifty-fourth
  choice) in a seventy-fourth-choice chain. The nominal chain
  A->B->...->BU->BV->BW has BW as the leaf and X1–X75 non-chosen slots;
  AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), and BB (the
  fifty-fourth choice) has BC (chosen dead) and X54 (live non-chosen);
  BB's pad favors BC, not X54; BB's connect to BC fails, so BB observes
  `Failed` on BC, penalizes BC's slot, and writes the local A..BB
  request back. BC observes BB `Forwarded` (1.0, not `Failed`); BD..A
  observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB with answer None; BC/BD/.../BW are not in the contributions; X54 is not contacted. Only BB observes `Failed` on BC; no upstream hop does. The test keeps the A..BB Arc clones outside, snapshots the A..BB pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BC is a dead address, not an engine; there is no BC clone. X54 is a live non-chosen answerer; an optional X54 clone can assert no X54 contribution and no `Failed` observation for X54, but the response absence is the main check. The expected choices are B at A ... BB at BA, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BB's computed choice must be BC, not X54. The X54 slot is not multiplied (X54 is not contacted), though normalization may rescale it; BB's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BB no answer; BC/BD/.../BW and X54 absent. The test proves the middle `Failed` at BB in a 74-choice nominal chain, the chosen-slot penalty, the live non-chosen X54 non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not prove a seventy-fifth-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BB (0499 covers the dead non-chosen at BB in a seventy-third-choice chain; a dead non-chosen at BB in a seventy-fourth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Seventy-fifth-choice chain with a dead non-chosen at BC: 0501 extends
  0500 from a middle `Failed` at BB (the fifty-fourth choice) in a
  seventy-fourth-choice chain to a dead non-chosen at BC (the fifty-fifth
  choice) in a seventy-fifth-choice chain. The nominal chain
  A->B->...->BV->BW->BX has BX as the leaf and X1–X76 non-chosen slots;
  AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), and BC (the fifty-fifth
  choice) has BD (chosen live) and X55 (dead non-chosen); BC's pad
  favors BD, not X55; BC's connect to BD succeeds, so BC relays the
  chosen path to BX and the answer propagates back. X55 is never
  contacted and leaves no Failed observation. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX with the leaf answer; BC..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..BW Arc clones outside, plus the BX engine, snapshots the A..BW pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X55 is a dead address, not an engine; there is no X55 clone. The expected choices are B at A ... BW at BV, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BC's computed choice must be BD, not X55. The X55 slot is not multiplied (X55 is not contacted), though normalization may rescale it; BC's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..BX with the leaf answer; X55 absent. The test proves the dead non-chosen at BC in a 75-choice nominal chain, the live chosen path unaffected, no Failed, the full A..BX sequence, and the upstream Forwarded no-ops; it does not prove a middle Failed at BC (a 55th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at BC. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Seventy-sixth-choice chain with a middle `Failed` at BC: 0502 extends
  0501 from a dead non-chosen at BC (the fifty-fifth choice) in a
  seventy-fifth-choice chain to a middle `Failed` at BC (the fifty-fifth
  choice) in a seventy-sixth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY has BY as the leaf and X1–X77 non-chosen slots;
  AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), and BC (the fifty-fifth
  choice) has BD (chosen dead) and X55 (live non-chosen); BC's pad
  favors BD, not X55; BC's connect to BD fails, so BC observes
  `Failed` on BD, penalizes BD's slot, and writes the local A..BC
  request back. BB observes BC `Forwarded` (1.0, not `Failed`); AZ..A
  observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC with answer None; BD/BE/.../BY are not in the contributions; X55 is not contacted. Only BC observes `Failed` on BD; no upstream hop does. The test keeps the A..BC Arc clones outside, snapshots the A..BC pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. BD is a dead address, not an engine; there is no BD clone. X55 is a live non-chosen answerer; an optional X55 clone can assert no X55 contribution and no `Failed` observation for X55, but the response absence is the main check. The expected choices are B at A ... BC at AZ, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BC's computed choice must be BD, not X55. The X55 slot is not multiplied (X55 is not contacted), though normalization may rescale it; BC's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BC no answer; BD/BE/.../BY and X55 absent. The test proves the middle `Failed` at BC in a 76-choice nominal chain, the chosen-slot penalty, the live non-chosen X55 non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not prove a seventy-seventh-choice or longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BC (0501 covers the dead non-chosen at BC in a seventy-fifth-choice chain; a dead non-chosen at BC in a seventy-sixth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Seventy-seventh-choice chain with a dead non-chosen at BD: 0503 extends
  0502 from a middle `Failed` at BC (the fifty-fifth choice) in a
  seventy-sixth-choice chain to a dead non-chosen at BD (the fifty-sixth
  choice) in a seventy-seventh-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ has BZ as the leaf and X1–X77 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), and BD (the fifty-sixth choice) has BE (chosen live)
  and X56 (dead non-chosen); BD's pad favors BE, not X56; BD's connect to
  BE succeeds, so BD relays to BZ and the answer propagates back. X56 is
  never contacted and leaves no `Failed` observation. BD..A observe
  `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The
  response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ
  with the leaf answer; X56 is absent. The test keeps the A..BY Arc clones
  outside `serve_on`, plus the BZ engine, snapshots the A..BY pre-forward
  pads, sends one request, reads the pads after `send` returns, then
  aborts. X56 is a dead address, not an engine; there is no X56 clone. BE..BZ
  are live forwarders/leaf; X56 is never contacted. If the test wants to
  assert non-contact, the response absence and the absence of an X56 clone
  are the checks; there is no X56 observation to read. The expected choices
  are B at A ... BY at BX, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BD's computed choice must be BE, not
  X56. If `route` says X56 at BD, the pad/fixed source is wrong. The X56
  slot is not multiplied (X56 is not contacted), though normalization may
  rescale it; BD's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..BZ with the leaf answer; X56 absent. The test proves the dead
  non-chosen at BD in a 77-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..BZ contribution
  sequence; it does not prove a middle `Failed` at BD (a 56th-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BD (a 56th-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Seventy-eighth-choice chain with a middle `Failed` at BD: 0504 extends
  0503 from a dead non-chosen at BD (the fifty-sixth choice) in a
  seventy-seventh-choice chain to a middle `Failed` at BD (the fifty-sixth
  choice) in a seventy-eighth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA has CA as the leaf and X1–X78 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), and BD (the fifty-sixth choice) has BE (chosen dead)
  and X56 (live non-chosen); BD's pad favors BE, not X56; BD's connect to
  BE fails, so BD observes `Failed` on BE, penalizes BE's slot, and writes
  the local A..BD request back. BC observes BD `Forwarded` (1.0, not
  `Failed`); BD..A observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD
  with `answer: None`; BE/BF/.../CA and X56 are absent; X56 is not contacted.
  Only BD observes `Failed` on BE; no upstream hop does. The test keeps the
  A..BD Arc clones outside `serve_on`, snapshots the A..BD pre-forward pads,
  sends one request, reads the pads after `send` returns, then aborts. BE is
  a dead address, not an engine; there is no BE clone. X56 is a live
  non-chosen answerer; an optional X56 clone can assert no X56 contribution
  and no `Failed` observation for X56, but the response absence is the main
  check. The expected choices are B at A ... BD at BC, computed with `route`
  from pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. BD's
  computed choice must be BE, not X56. If `route` says X56 at BD, the
  pad/fixed source is wrong. The X56 slot is not multiplied (X56 is not
  contacted), though normalization may rescale it; BD's chosen/other
  ~exp(-0.1); the upstream ~1.0. The response is A..BD no answer; BE/BF/.../CA
  and X56 absent. The test proves the middle `Failed` at BD in an 78-choice
  nominal chain, the chosen-slot penalty, the live non-chosen X56
  non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not
  prove a seventy-ninth-choice or longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  non-chosen at BD (0503 covers the dead non-chosen at BD in a
  seventy-seventh-choice chain; a dead non-chosen at BD in a
  seventy-eighth-choice chain would be a different case). The 50ms sleep is
  not a readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Seventy-ninth-choice chain with a dead non-chosen at BE: 0505 extends
  0504 from a middle `Failed` at BD (the fifty-sixth choice) in a
  seventy-eighth-choice chain to a dead non-chosen at BE (the fifty-seventh
  choice) in a seventy-ninth-choice chain. The nominal chain
  A->B->...->BW->BX->BY->BZ->CA->CB has CB as the leaf and X1–X79 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), and
  BE (the fifty-seventh choice) has BF (chosen live) and X57 (dead
  non-chosen); BE's pad favors BF, not X57; BE's connect to BF succeeds,
  so BE relays to CB and the answer propagates back. X57 is never contacted
  and leaves no `Failed` observation. BE..A observe `Forwarded` (1.0, not
  `Failed`); no `Failed` occurs at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB
  with the leaf answer; X57 is absent. The test keeps the A..CB Arc clones
  outside `serve_on`, snapshots the A..CA pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X57 is a dead
  address, not an engine; there is no X57 clone. BF..CB are live
  forwarders/leaf; X57 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X57 clone are the
  checks; there is no X57 observation to read. The expected choices are
  B at A ... CB at CA, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BE's computed choice must be BF, not
  X57. If `route` says X57 at BE, the pad/fixed source is wrong. The X57
  slot is not multiplied (X57 is not contacted), though normalization may
  rescale it; BE's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CB with the leaf answer; X57 absent. The test proves the dead
  non-chosen at BE in a 79-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CB contribution
  sequence; it does not prove a middle `Failed` at BE (a 57th-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BE (a 57th-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Eightieth-choice chain with a middle `Failed` at BE: 0506 extends
  0505 from a dead non-chosen at BE (the fifty-seventh choice) in a
  seventy-ninth-choice chain to a middle `Failed` at BE (the fifty-seventh
  choice) in an eighty-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC has CC as the leaf and X1–X80 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), and
  BE (the fifty-seventh choice) has BF (chosen dead) and X57 (live
  non-chosen); BE's pad favors BF, not X57; BE's connect to BF fails,
  so BE observes `Failed` on BF, penalizes BF's slot, and writes the
  local A..BE request back. BD observes BE `Forwarded` (1.0, not
  `Failed`); BE..A observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE
  with `answer: None`; BF/BG/.../CC and X57 are absent; X57 is not contacted.
  Only BE observes `Failed` on BF; no upstream hop does. The test keeps the
  A..BE Arc clones outside `serve_on`, snapshots the A..BE pre-forward pads,
  sends one request, reads the pads after `send` returns, then aborts. BF is
  a dead address, not an engine; there is no BF clone. X57 is a live
  non-chosen answerer; an optional X57 clone can assert no X57 contribution
  and no `Failed` observation for X57, but the response absence is the main
  check. The expected choices are B at A ... BE at BD, computed with `route`
  from pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. BE's
  computed choice must be BF, not X57. If `route` says X57 at BE, the
  pad/fixed source is wrong. The X57 slot is not multiplied (X57 is not
  contacted), though normalization may rescale it; BE's chosen/other
  ~exp(-0.1); the upstream ~1.0. The response is A..BE no answer; BF/BG/.../CC
  and X57 absent. The test proves the middle `Failed` at BE in an 80-choice
  nominal chain, the chosen-slot penalty, the live non-chosen X57
  non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not
  prove an eighty-first-choice or longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  non-chosen at BE (0505 covers the dead non-chosen at BE in a
  seventy-ninth-choice chain; a dead non-chosen at BE in an
  eighty-choice chain would be a different case). The 50ms sleep is
  not a readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Eighty-first-choice chain with a dead non-chosen at BG: 0507 extends
  0506 from a middle `Failed` at BE (the fifty-seventh choice) in an
  eighty-choice chain to a dead non-chosen at BG (the fifty-ninth choice)
  in an eighty-first-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD has CD as the leaf and X1–X81 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), and BG (the
  fifty-ninth choice) has BH (chosen live) and X59 (dead non-chosen);
  BG's pad favors BH, not X59; BG's connect to BH succeeds, so BG
  relays to CD and the answer propagates back. X59 is never contacted
  and leaves no `Failed` observation. BG..A observe `Forwarded` (1.0, not
  `Failed`); no `Failed` occurs at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD
  with the leaf answer; X59 is absent. The test keeps the A..CD Arc clones
  outside `serve_on`, snapshots the A..CC pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X59 is a dead
  address, not an engine; there is no X59 clone. BH..CD are live
  forwarders/leaf; X59 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X59 clone are the
  checks; there is no X59 observation to read. The expected choices are
  B at A ... CD at CC, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BG's computed choice must be BH, not
  X59. If `route` says X59 at BG, the pad/fixed source is wrong. The X59
  slot is not multiplied (X59 is not contacted), though normalization may
  rescale it; BG's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CD with the leaf answer; X59 absent. The test proves the dead
  non-chosen at BG in an 81-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CD contribution
  sequence; it does not prove a middle `Failed` at BG (a 59th-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BG (a 59th-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Eighty-second-choice chain with a middle `Failed` at BG: 0508 extends
  0507 from a dead non-chosen at BG (the fifty-ninth choice) in an
  eighty-first-choice chain to a middle `Failed` at BG (the fifty-ninth
  choice) in an eighty-second-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE has CE as the leaf and X1–X82 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), and BG (the
  fifty-ninth choice) has BH (chosen dead) and X59 (live non-chosen);
  BG's pad favors BH, not X59; BG's connect to BH fails, so BG
  observes `Failed` on BH, penalizes BH's slot, and writes the local
  A..BG request back. BF observes BG `Forwarded` (1.0, not `Failed`);
  BG..A observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG
  with `answer: None`; BH/BI/.../CE and X59 are absent; X59 is not contacted.
  Only BG observes `Failed` on BH; no upstream hop does. The test keeps the
  A..BG Arc clones outside `serve_on`, snapshots the A..BG pre-forward pads,
  sends one request, reads the pads after `send` returns, then aborts. BH is
  a dead address, not an engine; there is no BH clone. X59 is a live
  non-chosen answerer; an optional X59 clone can assert no X59 contribution
  and no `Failed` observation for X59, but the response absence is the main
  check. The expected choices are B at A ... BG at BF, computed with `route`
  from pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. BG's
  computed choice must be BH, not X59. If `route` says X59 at BG, the
  pad/fixed source is wrong. The X59 slot is not multiplied (X59 is not
  contacted), though normalization may rescale it; BG's chosen/other
  ~exp(-0.1); the upstream ~1.0. The response is A..BG no answer; BH/BI/.../CE
  and X59 absent. The test proves the middle `Failed` at BG in an 82-choice
  nominal chain, the chosen-slot penalty, the live non-chosen X59
  non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not
  prove an eighty-third-choice or longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  non-chosen at BG (0507 covers the dead non-chosen at BG in an
  eighty-first-choice chain; a dead non-chosen at BG in an
  eighty-second-choice chain would be a different case). The 50ms sleep is
  not a readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Eighty-third-choice chain with a dead non-chosen at BI: 0509 extends
  0508 from a middle `Failed` at BG (the fifty-ninth choice) in an
  eighty-second-choice chain to a dead non-chosen at BI (the sixty-first
  choice) in an eighty-third-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF has CF as the leaf and X1–X83 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), and
  BI (the sixty-first choice) has BJ (chosen live) and X61 (dead
  non-chosen); BI's pad favors BJ, not X61; BI's connect to BJ
  succeeds, so BI relays to CF and the answer propagates back. X61 is
  never contacted and leaves no `Failed` observation. BI..A observe
  `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The
  response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF
  with the leaf answer; X61 is absent. The test keeps the A..CF Arc clones
  outside `serve_on`, snapshots the A..CE pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X61 is a dead
  address, not an engine; there is no X61 clone. BJ..CF are live
  forwarders/leaf; X61 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X61 clone are the
  checks; there is no X61 observation to read. The expected choices are
  B at A ... CF at CE, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BI's computed choice must be BJ, not
  X61. If `route` says X61 at BI, the pad/fixed source is wrong. The X61
  slot is not multiplied (X61 is not contacted), though normalization may
  rescale it; BI's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CF with the leaf answer; X61 absent. The test proves the dead
  non-chosen at BI in an 83-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CF contribution
  sequence; it does not prove a middle `Failed` at BI (a 61st-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BI (a 61st-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Eighty-fourth-choice chain with a middle `Failed` at BI: 0510 extends
  0509 from a dead non-chosen at BI (the sixty-first choice) in an
  eighty-third-choice chain to a middle `Failed` at BI (the sixty-first
  choice) in an eighty-fourth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG has CG as the leaf and X1–X84 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), and
  BI (the sixty-first choice) has BJ (chosen dead) and X61 (live
  non-chosen); BI's pad favors BJ, not X61; BI's connect to BJ fails,
  so BI observes `Failed` on BJ, penalizes BJ's slot, and writes the
  local A..BI request back. BH observes BI `Forwarded` (1.0, not
  `Failed`); BI..A observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI
  with `answer: None`; BJ/BK/.../CG and X61 are absent; X61 is not contacted.
  Only BI observes `Failed` on BJ; no upstream hop does. The test keeps the
  A..BI Arc clones outside `serve_on`, snapshots the A..BI pre-forward pads,
  sends one request, reads the pads after `send` returns, then aborts. BJ is
  a dead address, not an engine; there is no BJ clone. X61 is a live
  non-chosen answerer; an optional X61 clone can assert no X61 contribution
  and no `Failed` observation for X61, but the response absence is the main
  check. The expected choices are B at A ... BI at BH, computed with `route`
  from pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. BI's
  computed choice must be BJ, not X61. If `route` says X61 at BI, the
  pad/fixed source is wrong. The X61 slot is not multiplied (X61 is not
  contacted), though normalization may rescale it; BI's chosen/other
  ~exp(-0.1); the upstream ~1.0. The response is A..BI no answer; BJ/BK/.../CG
  and X61 absent. The test proves the middle `Failed` at BI in an 84-choice
  nominal chain, the chosen-slot penalty, the live non-chosen X61
  non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not
  prove an eighty-fifth-choice or longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  non-chosen at BI (0509 covers the dead non-chosen at BI in an
  eighty-third-choice chain; a dead non-chosen at BI in an
  eighty-fourth-choice chain would be a different case). The 50ms sleep is
  not a readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Eighty-fifth-choice chain with a dead non-chosen at BJ: 0511 extends
  0510 from a middle `Failed` at BI (the sixty-first choice) in an
  eighty-fourth-choice chain to a dead non-chosen at BJ (the sixty-second
  choice) in an eighty-fifth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH has CH as the leaf and X1–X85 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), and BJ (the
  sixty-second choice) has BK (chosen live) and X62 (dead
  non-chosen); BJ's pad favors BK, not X62; BJ's connect to BK
  succeeds, so BJ relays to CH and the answer propagates back. X62 is
  never contacted and leaves no `Failed` observation. BJ..A observe
  `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The
  response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH
  with the leaf answer; X62 is absent. The test keeps the A..CH Arc clones
  outside `serve_on`, snapshots the A..CG pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X62 is a dead
  address, not an engine; there is no X62 clone. BK..CH are live
  forwarders/leaf; X62 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X62 clone are the
  checks; there is no X62 observation to read. The expected choices are
  B at A ... CH at CG, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BJ's computed choice must be BK, not
  X62. If `route` says X62 at BJ, the pad/fixed source is wrong. The X62
  slot is not multiplied (X62 is not contacted), though normalization may
  rescale it; BJ's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CH with the leaf answer; X62 absent. The test proves the dead
  non-chosen at BJ in an 85-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CH contribution
  sequence; it does not prove a middle `Failed` at BJ (a 62nd-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BJ (a 62nd-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Eighty-sixth-choice chain with a middle `Failed` at BJ: 0512 extends
  0511 from a dead non-chosen at BJ (the sixty-second choice) in an
  eighty-fifth-choice chain to a middle `Failed` at BJ (the sixty-second
  choice) in an eighty-sixth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI has CI as the leaf and X1–X86 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), and BJ (the
  sixty-second choice) has BK (chosen dead) and X62 (live
  non-chosen); BJ's pad favors BK, not X62; BJ's connect to BK fails,
  so BJ observes `Failed` on BK, penalizes BK's slot, and writes the
  local A..BJ request back. BI observes BJ `Forwarded` (1.0, not
  `Failed`); BI..A observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ
  with `answer: None`; BK/BL/.../CI and X62 are absent; X62 is not contacted.
  Only BJ observes `Failed` on BK; no upstream hop does. The test keeps the
  A..BJ Arc clones outside `serve_on`, snapshots the A..BJ pre-forward pads,
  sends one request, reads the pads after `send` returns, then aborts. BK is
  a dead address, not an engine; there is no BK clone. X62 is a live
  non-chosen answerer; an optional X62 clone can assert no X62 contribution
  and no `Failed` observation for X62, but the response absence is the main
  check. The expected choices are B at A ... BJ at BI, computed with `route`
  from pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. BJ's
  computed choice must be BK, not X62. If `route` says X62 at BJ, the
  pad/fixed source is wrong. The X62 slot is not multiplied (X62 is not
  contacted), though normalization may rescale it; BJ's chosen/other
  ~exp(-0.1); the upstream ~1.0. The response is A..BJ no answer; BK/BL/.../CI
  and X62 absent. The test proves the middle `Failed` at BJ in an 86-choice
  nominal chain, the chosen-slot penalty, the live non-chosen X62
  non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not
  prove an eighty-seventh-choice or longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  non-chosen at BJ (0511 covers the dead non-chosen at BJ in an
  eighty-fifth-choice chain; a dead non-chosen at BJ in an
  eighty-sixth-choice chain would be a different case). The 50ms sleep is
  not a readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Eighty-seventh-choice chain with a dead non-chosen at BK: 0513 extends
  0512 from a middle `Failed` at BJ (the sixty-second choice) in an
  eighty-sixth-choice chain to a dead non-chosen at BK (the sixty-third
  choice) in an eighty-seventh-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ has CJ as the leaf and X1–X87 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), and BK (the sixty-third choice) has BL
  (chosen live) and X63 (dead non-chosen); BK's pad favors BL, not X63;
  BK's connect to BL succeeds, so BK relays to CJ and the answer
  propagates back. X63 is never contacted and leaves no `Failed`
  observation. BK..A observe `Forwarded` (1.0, not `Failed`); no
  `Failed` occurs at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ
  with the leaf answer; X63 is absent. The test keeps the A..CJ Arc clones
  outside `serve_on`, snapshots the A..CI pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X63 is a dead
  address, not an engine; there is no X63 clone. BL..CJ are live
  forwarders/leaf; X63 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X63 clone are the
  checks; there is no X63 observation to read. The expected choices are
  B at A ... CJ at CI, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BK's computed choice must be BL, not
  X63. If `route` says X63 at BK, the pad/fixed source is wrong. The X63
  slot is not multiplied (X63 is not contacted), though normalization may
  rescale it; BK's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CJ with the leaf answer; X63 absent. The test proves the dead
  non-chosen at BK in an 87-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CJ contribution
  sequence; it does not prove a middle `Failed` at BK (a 63rd-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BK (a 63rd-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Eighty-eighth-choice chain with a middle `Failed` at BK: 0514 extends
  0513 from a dead non-chosen at BK (the sixty-third choice) in an
  eighty-seventh-choice chain to a middle `Failed` at BK (the sixty-third
  choice) in an eighty-eighth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK has CK as the leaf and X1–X88 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), and BK (the sixty-third choice) has BL
  (chosen dead) and X63 (live non-chosen); BK's pad favors BL, not X63;
  BK's connect to BL fails, so BK observes `Failed` on BL, penalizes BL's
  slot, and writes the local A..BK request back. BJ observes BK
  `Forwarded` (1.0, not `Failed`); BJ..A observe `Forwarded`. The response
  is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK
  with `answer: None`; BL/BM/.../CK and X63 are absent; X63 is not contacted.
  Only BK observes `Failed` on BL; no upstream hop does. The test keeps the
  A..BK Arc clones outside `serve_on`, snapshots the A..BK pre-forward pads,
  sends one request, reads the pads after `send` returns, then aborts. BL is
  a dead address, not an engine; there is no BL clone. X63 is a live
  non-chosen answerer; an optional X63 clone can assert no X63 contribution
  and no `Failed` observation for X63, but the response absence is the main
  check. The expected choices are B at A ... BK at BJ, computed with `route`
  from pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. BK's
  computed choice must be BL, not X63. If `route` says X63 at BK, the
  pad/fixed source is wrong. The X63 slot is not multiplied (X63 is not
  contacted), though normalization may rescale it; BK's chosen/other
  ~exp(-0.1); the upstream ~1.0. The response is A..BK no answer; BL/BM/.../CK
  and X63 absent. The test proves the middle `Failed` at BK in an 88-choice
  nominal chain, the chosen-slot penalty, the live non-chosen X63
  non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not
  prove an eighty-ninth-choice or longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  non-chosen at BK (0513 covers the dead non-chosen at BK in an
  eighty-seventh-choice chain; a dead non-chosen at BK in an
  eighty-eighth-choice chain would be a different case). The 50ms sleep is
  not a readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Eighty-ninth-choice chain with a dead non-chosen at BL: 0515 extends
  0514 from a middle `Failed` at BK (the sixty-third choice) in an
  eighty-eighth-choice chain to a dead non-chosen at BL (the sixty-fourth
  choice) in an eighty-ninth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL has CL as the leaf and X1–X89 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), and BL (the sixty-fourth choice) has BM (chosen live) and
  X64 (dead non-chosen); BL's pad favors BM, not X64; BL's connect to
  BM succeeds, so BL relays to CL and the answer propagates back. X64
  is never contacted and leaves no `Failed` observation. BL..A observe
  `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The
  response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL
  with the leaf answer; X64 is absent. The test keeps the A..CL Arc clones
  outside `serve_on`, snapshots the A..CK pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X64 is a dead
  address, not an engine; there is no X64 clone. BM..CL are live
  forwarders/leaf; X64 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X64 clone are the
  checks; there is no X64 observation to read. The expected choices are
  B at A ... CL at CK, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BL's computed choice must be BM, not
  X64. If `route` says X64 at BL, the pad/fixed source is wrong. The X64
  slot is not multiplied (X64 is not contacted), though normalization may
  rescale it; BL's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CL with the leaf answer; X64 absent. The test proves the dead
  non-chosen at BL in an 89-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CL contribution
  sequence; it does not prove a middle `Failed` at BL (a 64th-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BL (a 64th-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Ninetieth-choice chain with a middle `Failed` at BL: 0516 extends
  0515 from a dead non-chosen at BL (the sixty-fourth choice) in an
  eighty-ninth-choice chain to a middle `Failed` at BL (the sixty-fourth
  choice) in a ninetieth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM has CM as the leaf and X1–X90 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), and BL (the sixty-fourth choice) has BM (chosen dead) and
  X64 (live non-chosen); BL's pad favors BM, not X64; BL's connect to
  BM fails, so BL observes `Failed` on BM, penalizes BM's slot, and
  writes the local A..BL request back. BK observes BL `Forwarded`
  (1.0, not `Failed`); BK..A observe `Forwarded`. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL
  with `answer: None`; BM/BN/.../CM and X64 are absent; X64 is not contacted.
  Only BL observes `Failed` on BM; no upstream hop does. The test keeps the
  A..BL Arc clones outside `serve_on`, snapshots the A..BL pre-forward pads,
  sends one request, reads the pads after `send` returns, then aborts. BM is
  a dead address, not an engine; there is no BM clone. X64 is a live
  non-chosen answerer; an optional X64 clone can assert no X64 contribution
  and no `Failed` observation for X64, but the response absence is the main
  check. The expected choices are B at A ... BL at BK, computed with `route`
  from pre-forward pads and contribution chain values; fixed `RandomSource`
  or the real source; do not assume the first neighbor is chosen. BL's
  computed choice must be BM, not X64. If `route` says X64 at BL, the
  pad/fixed source is wrong. The X64 slot is not multiplied (X64 is not
  contacted), though normalization may rescale it; BL's chosen/other
  ~exp(-0.1); the upstream ~1.0. The response is A..BL no answer; BM/BN/.../CM
  and X64 absent. The test proves the middle `Failed` at BL in a 90-choice
  nominal chain, the chosen-slot penalty, the live non-chosen X64
  non-contact/non-penalty, and the upstream `Forwarded` no-ops; it does not
  prove a ninety-first-choice or longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  non-chosen at BL (0515 covers the dead non-chosen at BL in an
  eighty-ninth-choice chain; a dead non-chosen at BL in a
  ninetieth-choice chain would be a different case). The 50ms sleep is
  not a readiness barrier; no source readiness API. Proposed, not present;
  the source repo is not modified and no test was run.
- Ninety-first-choice chain with a dead non-chosen at BM: 0517 extends
  0516 from a middle `Failed` at BL (the sixty-fourth choice) in a
  ninetieth-choice chain to a dead non-chosen at BM (the sixty-fifth
  choice) in a ninety-first-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN has CN as the leaf and X1–X91 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), and BM
  (the sixty-fifth choice) has BN (chosen live) and X65 (dead
  non-chosen); BM's pad favors BN, not X65; BM's connect to BN
  succeeds, so BM relays to CN and the answer propagates back. X65
  is never contacted and leaves no `Failed` observation. BM..A observe
  `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The
  response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN
  with the leaf answer; X65 is absent. The test keeps the A..CN Arc clones
  outside `serve_on`, snapshots the A..CM pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X65 is a dead
  address, not an engine; there is no X65 clone. BN..CN are live
  forwarders/leaf; X65 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X65 clone are the
  checks; there is no X65 observation to read. The expected choices are
  B at A ... CN at CM, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BM's computed choice must be BN, not
  X65. If `route` says X65 at BM, the pad/fixed source is wrong. The X65
  slot is not multiplied (X65 is not contacted), though normalization may
  rescale it; BM's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CN with the leaf answer; X65 absent. The test proves the dead
  non-chosen at BM in a 91-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CN contribution
  sequence; it does not prove a middle `Failed` at BM (a 65th-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BM (a 65th-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Ninety-second-choice chain with a middle Failed at BM: 0518 extends
  0517 from a dead non-chosen at BM (the sixty-fifth choice) in a
  ninety-first-choice chain to a middle `Failed` at BM (the
  sixty-fifth choice) in a ninety-second-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO has CO as the leaf and X1–X92 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), and BM
  (the sixty-fifth choice) has BN (chosen dead) and X65 (live
  non-chosen); BM's pad favors BN, not X65. BM's connect to BN
  fails, so BM observes `Failed` on BN, applies `exp(-0.1)` to BN's
  slot, and writes the local A..BM request back unanswered. BL
  observes BM `Forwarded` (1.0, not `Failed`); BL..A observe
  `Forwarded` (1.0). The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM
  with `answer: None`; BN/BO/.../CO and X65 are absent; X65 is not
  contacted. No upstream `Failed` occurs; only BM observes `Failed` on
  BN. The test keeps the A..BM Arc clones outside `serve_on`, snapshots the
  A..BM pre-forward pads, sends one request, reads the pads after
  `send` returns, then aborts. BN is a dead address, not an engine;
  there is no BN clone. X65 is a live non-chosen answerer; an optional
  X65 clone can assert no X65 contribution and no `Failed` observation
  for X65, but the response absence is the main check. The expected
  choices are B at A ... BM at BL, computed with `route` from
  pre-forward pads and contribution chain values; fixed
  `RandomSource` or the real source; do not assume the first neighbor
  is chosen. BM's computed choice must be BN, not X65. If `route` says
  X65 at BM, the pad/fixed source is wrong. The X65 slot is not
  multiplied (X65 is not contacted), though normalization may rescale
  it; BM's chosen/other ~exp(-0.1); the upstream ~1.0. The response
  is A..BM with no answer; BN/BO/.../CO and X65 absent. The test
  proves the chosen `Failed` at BM in a 92-choice nominal chain, the
  chosen-slot penalty at BM, the live non-chosen X65
  non-contact/non-penalty, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at BM, and no answer; it does not
  prove a 93-choice-or-longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at BM (0517 covers the dead non-chosen at BM in a
  ninety-first-choice chain; a dead non-chosen at BM in a
  ninety-second-choice chain would be a different case). The 50ms
  sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test
  was run.
- Ninety-third-choice chain with a dead non-chosen at BN: 0519 extends
  0518 from a middle `Failed` at BM (the sixty-fifth choice) in a
  ninety-second-choice chain to a dead non-chosen at BN (the
  sixty-sixth choice) in a ninety-third-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP has CP as the leaf and X1–X93 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), and BN (the sixty-sixth
  choice) has BO (chosen live) and X66 (dead non-chosen); BN's pad
  favors BO, not X66. BN's connect to BO succeeds, so BN relays to
  CP and the answer propagates back. X66 is never contacted and leaves
  no `Failed` observation. BN..A observe `Forwarded` (1.0, not
  `Failed`); no `Failed` occurs at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP
  with the leaf answer; X66 is absent. The test keeps the A..CP Arc clones
  outside `serve_on`, snapshots the A..CO pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X66 is a dead
  address, not an engine; there is no X66 clone. BO..CP are live
  forwarders/leaf; X66 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X66 clone are the
  checks; there is no X66 observation to read. The expected choices are
  B at A ... CP at CO, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BN's computed choice must be BO, not
  X66. If `route` says X66 at BN, the pad/fixed source is wrong. The X66
  slot is not multiplied (X66 is not contacted), though normalization may
  rescale it; BN's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CP with the leaf answer; X66 absent. The test proves the dead
  non-chosen at BN in a 93-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CP contribution
  sequence; it does not prove a middle `Failed` at BN (a 66th-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BN (a 66th-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Ninety-fourth-choice chain with a middle Failed at BN: 0520 extends
  0519 from a dead non-chosen at BN (the sixty-sixth choice) in a
  ninety-third-choice chain to a middle `Failed` at BN (the
  sixty-sixth choice) in a ninety-fourth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ has CQ as the leaf and X1–X94 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), and BN (the sixty-sixth
  choice) has BO (chosen dead) and X66 (live non-chosen); BN's pad
  favors BO, not X66. BN's connect to BO fails, so BN observes
  `Failed` on BO, applies `exp(-0.1)` to BO's slot, and writes the
  local A..BN request back unanswered. BM observes BN `Forwarded`
  (1.0, not `Failed`); BL..A observe `Forwarded` (1.0). The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN
  with `answer: None`; BO/BP/.../CQ and X66 are absent; X66 is not
  contacted. No upstream `Failed` occurs; only BN observes `Failed` on
  BO. The test keeps the A..BN Arc clones outside `serve_on`, snapshots the
  A..BN pre-forward pads, sends one request, reads the pads after
  `send` returns, then aborts. BO is a dead address, not an engine;
  there is no BO clone. X66 is a live non-chosen answerer; an optional
  X66 clone can assert no X66 contribution and no `Failed` observation
  for X66, but the response absence is the main check. The expected
  choices are B at A ... BN at BM, computed with `route` from
  pre-forward pads and contribution chain values; fixed
  `RandomSource` or the real source; do not assume the first neighbor
  is chosen. BN's computed choice must be BO, not X66. If `route` says
  X66 at BN, the pad/fixed source is wrong. The X66 slot is not
  multiplied (X66 is not contacted), though normalization may rescale
  it; BN's chosen/other ~exp(-0.1); the upstream ~1.0. The response
  is A..BN with no answer; BO/BP/.../CQ and X66 absent. The test
  proves the chosen `Failed` at BN in a 94-choice nominal chain, the
  chosen-slot penalty at BN, the live non-chosen X66
  non-contact/non-penalty, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at BN, and no answer; it does not
  prove a 95-choice-or-longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at BN (0519 covers the dead non-chosen at BN in a
  ninety-third-choice chain; a dead non-chosen at BN in a
  ninety-fourth-choice chain would be a different case). The 50ms
  sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test
  was run.
- Ninety-fifth-choice chain with a dead non-chosen at BO: 0521 extends
  0520 from a middle `Failed` at BN (the sixty-sixth choice) in a
  ninety-fourth-choice chain to a dead non-chosen at BO (the
  sixty-seventh choice) in a ninety-fifth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR has CR as the leaf and X1–X95 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), and BO (the sixty-seventh choice) has BP (chosen live) and X67 (dead non-chosen); BO's pad
  favors BP, not X67. BO's connect to BP succeeds, so BO relays to
  CR and the answer propagates back. X67 is never contacted and leaves
  no `Failed` observation. BN..A observe `Forwarded` (1.0, not
  `Failed`); no `Failed` occurs at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR
  with the leaf answer; X67 is absent. The test keeps the A..CR Arc clones
  outside `serve_on`, snapshots the A..CQ pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X67 is a dead
  address, not an engine; there is no X67 clone. BP..CR are live
  forwarders/leaf; X67 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X67 clone are the
  checks; there is no X67 observation to read. The expected choices are
  B at A ... CR at CQ, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BO's computed choice must be BP, not
  X67. If `route` says X67 at BO, the pad/fixed source is wrong. The X67
  slot is not multiplied (X67 is not contacted), though normalization may
  rescale it; BO's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CR with the leaf answer; X67 absent. The test proves the dead
  non-chosen at BO in a 95-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CR contribution
  sequence; it does not prove a middle `Failed` at BO (a 67th-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BO (a 67th-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Ninety-sixth-choice chain with a middle Failed at BO: 0522 extends
  0521 from a dead non-chosen at BO (the sixty-seventh choice) in a
  ninety-fifth-choice chain to a middle `Failed` at BO (the
  sixty-seventh choice) in a ninety-sixth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS has CS as the leaf and X1–X96 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), and BO (the sixty-seventh choice) has BP (chosen dead) and X67 (live non-chosen); BO's pad
  favors BP, not X67. BO's connect to BP fails, so BO observes
  `Failed` on BP, applies `exp(-0.1)` to BP's slot, and writes the
  local A..BO request back unanswered. BN observes BO `Forwarded`
  (1.0, not `Failed`); BM..A observe `Forwarded` (1.0). The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO
  with `answer: None`; BP/BQ/.../CS and X67 are absent; X67 is not
  contacted. No upstream `Failed` occurs; only BO observes `Failed` on
  BP. The test keeps the A..BO Arc clones outside `serve_on`, snapshots the
  A..BO pre-forward pads, sends one request, reads the pads after
  `send` returns, then aborts. BP is a dead address, not an engine;
  there is no BP clone. X67 is a live non-chosen answerer; an optional
  X67 clone can assert no X67 contribution and no `Failed` observation
  for X67, but the response absence is the main check. The expected
  choices are B at A ... BO at BN, computed with `route` from
  pre-forward pads and contribution chain values; fixed
  `RandomSource` or the real source; do not assume the first neighbor
  is chosen. BO's computed choice must be BP, not X67. If `route` says
  X67 at BO, the pad/fixed source is wrong. The X67 slot is not
  multiplied (X67 is not contacted), though normalization may rescale
  it; BO's chosen/other ~exp(-0.1); the upstream ~1.0. The response
  is A..BO with no answer; BP/BQ/.../CS and X67 absent. The test
  proves the chosen `Failed` at BO in a 96-choice nominal chain, the
  chosen-slot penalty at BO, the live non-chosen X67
  non-contact/non-penalty, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at BO, and no answer; it does not
  prove a 97-choice-or-longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at BO (0521 covers the dead non-chosen at BO in a
  ninety-fifth-choice chain; a dead non-chosen at BO in a
  ninety-sixth-choice chain would be a different case). The 50ms
  sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test
  was run.
- Ninety-seventh-choice chain with a dead non-chosen at BP: 0523 extends
  0522 from a middle `Failed` at BO (the sixty-seventh choice) in a
  ninety-sixth-choice chain to a dead non-chosen at BP (the
  sixty-eighth choice) in a ninety-seventh-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT has CT as the leaf and X1–X97 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), and BP (the sixty-eighth choice) has BQ (chosen live) and X68 (dead non-chosen); BP's pad
  favors BQ, not X68. BP's connect to BQ succeeds, so BP relays to
  CT and the answer propagates back. X68 is never contacted and leaves
  no `Failed` observation. BN..A observe `Forwarded` (1.0, not
  `Failed`); no `Failed` occurs at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT
  with the leaf answer; X68 is absent. The test keeps the A..CT Arc clones
  outside `serve_on`, snapshots the A..CS pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X68 is a dead
  address, not an engine; there is no X68 clone. BQ..CT are live
  forwarders/leaf; X68 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X68 clone are the
  checks; there is no X68 observation to read. The expected choices are
  B at A ... CT at CS, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BP's computed choice must be BQ, not
  X68. If `route` says X68 at BP, the pad/fixed source is wrong. The X68
  slot is not multiplied (X68 is not contacted), though normalization may
  rescale it; BP's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CT with the leaf answer; X68 absent. The test proves the dead
  non-chosen at BP in a 97-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CT contribution
  sequence; it does not prove a middle `Failed` at BP (a 68th-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BP (a 68th-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Ninety-eighth-choice chain with a middle Failed at BP: 0524 extends
  0523 from a dead non-chosen at BP (the sixty-eighth choice) in a
  ninety-seventh-choice chain to a middle `Failed` at BP (the
  sixty-eighth choice) in a ninety-eighth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU has CU as the leaf and X1–X98 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), and BP (the sixty-eighth choice) has BQ (chosen dead) and X68 (live non-chosen); BP's pad
  favors BQ, not X68. BP's connect to BQ fails, so BP observes
  `Failed` on BQ, applies `exp(-0.1)` to BQ's slot, and writes the
  local A..BP request back unanswered. BO observes BP `Forwarded`
  (1.0, not `Failed`); CR..A observe `Forwarded` (1.0). The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP
  with `answer: None`; BQ/BR/.../CU and X68 are absent; X68 is not
  contacted. No upstream `Failed` occurs; only BP observes `Failed` on
  BQ. The test keeps the A..BP Arc clones outside `serve_on`, snapshots the
  A..BP pre-forward pads, sends one request, reads the pads after
  `send` returns, then aborts. BQ is a dead address, not an engine;
  there is no BQ clone. X68 is a live non-chosen answerer; an optional
  X68 clone can assert no X68 contribution and no `Failed` observation
  for X68, but the response absence is the main check. The expected
  choices are B at A ... BP at BO, computed with `route` from
  pre-forward pads and contribution chain values; fixed
  `RandomSource` or the real source; do not assume the first neighbor
  is chosen. BP's computed choice must be BQ, not X68. If `route` says
  X68 at BP, the pad/fixed source is wrong. The X68 slot is not
  multiplied (X68 is not contacted), though normalization may rescale
  it; BP's chosen/other ~exp(-0.1); the upstream ~1.0. The response
  is A..BP with no answer; BQ/BR/.../CU and X68 absent. The test
  proves the chosen `Failed` at BP in a 98-choice nominal chain, the
  chosen-slot penalty at BP, the live non-chosen X68
  non-contact/non-penalty, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at BP, and no answer; it does not
  prove a 99-choice-or-longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at BP (0523 covers the dead non-chosen at BP in a
  ninety-seventh-choice chain; a dead non-chosen at BP in a
  ninety-eighth-choice chain would be a different case). The 50ms
  sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test
  was run.
- Ninety-ninth-choice chain with a dead non-chosen at BQ: 0525 extends
  0524 from a middle `Failed` at BP (the sixty-eighth choice) in a
  ninety-eighth-choice chain to a dead non-chosen at BQ (the
  sixty-ninth choice) in a ninety-ninth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV has CV as the leaf and X1–X99 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), and BQ (the sixty-ninth choice) has BR (chosen live) and X69 (dead non-chosen); BQ's pad
  favors BR, not X69. BQ's connect to BR succeeds, so BQ relays to
  CV and the answer propagates back. X69 is never contacted and leaves
  no `Failed` observation. BO..A observe `Forwarded` (1.0, not
  `Failed`); no `Failed` occurs at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV
  with the leaf answer; X69 is absent. The test keeps the A..CV Arc clones
  outside `serve_on`, snapshots the A..CU pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X69 is a dead
  address, not an engine; there is no X69 clone. BR..CV are live
  forwarders/leaf; X69 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X69 clone are the
  checks; there is no X69 observation to read. The expected choices are
  B at A ... CV at CU, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BQ's computed choice must be BR, not
  X69. If `route` says X69 at BQ, the pad/fixed source is wrong. The X69
  slot is not multiplied (X69 is not contacted), though normalization may
  rescale it; BQ's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CV with the leaf answer; X69 absent. The test proves the dead
  non-chosen at BQ in a 99-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CV contribution
  sequence; it does not prove a middle `Failed` at BQ (a 69th-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BQ (a 69th-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Hundredth-choice chain with a middle Failed at BQ: 0526 extends
  0525 from a dead non-chosen at BQ (the sixty-ninth choice) in a
  ninety-ninth-choice chain to a middle `Failed` at BQ (the
  sixty-ninth choice) in a hundredth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW has CW as the leaf and X1–X100 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), and BQ (the sixty-ninth choice) has BR (chosen dead) and X69 (live non-chosen); BQ's pad
  favors BR, not X69. BQ's connect to BR fails, so BQ observes
  `Failed` on BR, applies `exp(-0.1)` to BR's slot, and writes the
  local A..BQ request back unanswered. BP..A observe `Forwarded`
  (1.0, not `Failed`). The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ
  with `answer: None`; BR/BS/.../CW and X69 are absent; X69 is not
  contacted. No upstream `Failed` occurs; only BQ observes `Failed` on
  BR. The test keeps the A..BQ Arc clones outside `serve_on`, snapshots the
  A..BQ pre-forward pads, sends one request, reads the pads after
  `send` returns, then aborts. BR is a dead address, not an engine;
  there is no BR clone. X69 is a live non-chosen answerer; an optional
  X69 clone can assert no X69 contribution and no `Failed` observation
  for X69, but the response absence is the main check. The expected
  choices are B at A ... BQ at BP, computed with `route` from
  pre-forward pads and contribution chain values; fixed
  `RandomSource` or the real source; do not assume the first neighbor
  is chosen. BQ's computed choice must be BR, not X69. If `route` says
  X69 at BQ, the pad/fixed source is wrong. The X69 slot is not
  multiplied (X69 is not contacted), though normalization may rescale
  it; BQ's chosen/other ~exp(-0.1); the upstream ~1.0. The response
  is A..BQ with no answer; BR/BS/.../CW and X69 absent. The test
  proves the chosen `Failed` at BQ in a 100-choice nominal chain, the
  chosen-slot penalty at BQ, the live non-chosen X69
  non-contact/non-penalty, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at BQ, and no answer; it does not
  prove a 101-choice-or-longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at BQ (0525 covers the dead non-chosen at BQ in a
  ninety-ninth-choice chain; a dead non-chosen at BQ in a
  hundredth-choice chain would be a different case). The 50ms
  sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test
  was run.
- Hundred-and-first-choice chain with a dead non-chosen at BR: 0527 extends
  0526 from a middle `Failed` at BQ (the sixty-ninth choice) in a
  hundredth-choice chain to a dead non-chosen at BR (the seventieth
  choice) in a hundred-and-first-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX has CX as the leaf and X1–X101 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), and BR (the seventieth choice) has BS (chosen live) and X70 (dead non-chosen); BR's pad
  favors BS, not X70. BR's connect to BS succeeds, so BR relays to
  CX and the answer propagates back. X70 is never contacted and leaves
  no `Failed` observation. BP..A observe `Forwarded` (1.0, not
  `Failed`); no `Failed` occurs at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX
  with the leaf answer; X70 is absent. The test keeps the A..CX Arc clones
  outside `serve_on`, snapshots the A..CW pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X70 is a dead
  address, not an engine; there is no X70 clone. BS..CX are live
  forwarders/leaf; X70 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X70 clone are the
  checks; there is no X70 observation to read. The expected choices are
  B at A ... CX at CW, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BR's computed choice must be BS, not
  X70. If `route` says X70 at BR, the pad/fixed source is wrong. The X70
  slot is not multiplied (X70 is not contacted), though normalization may
  rescale it; BR's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CX with the leaf answer; X70 absent. The test proves the dead
  non-chosen at BR in a 101-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CX contribution
  sequence; it does not prove a middle `Failed` at BR (a 70th-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BR (a 70th-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Hundred-and-second-choice chain with a middle Failed at BR: 0528 extends
  0527 from a dead non-chosen at BR (the seventieth choice) in a
  hundred-and-first-choice chain to a middle `Failed` at BR (the
  seventieth choice) in a hundred-and-second-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY has CY as the leaf and X1–X102 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), and BR (the seventieth choice) has BS (chosen dead) and X70 (live non-chosen); BR's pad
  favors BS, not X70. BR's connect to BS fails, so BR observes
  `Failed` on BS, applies `exp(-0.1)` to BS's slot, and writes the
  local A..BR request back unanswered. BQ..A observe `Forwarded`
  (1.0, not `Failed`). The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR
  with `answer: None`; BS/BT/.../CY and X70 are absent; X70 is not
  contacted. No upstream `Failed` occurs; only BR observes `Failed` on
  BS. The test keeps the A..BR Arc clones outside `serve_on`, snapshots the
  A..BR pre-forward pads, sends one request, reads the pads after
  `send` returns, then aborts. BS is a dead address, not an engine;
  there is no BS clone. X70 is a live non-chosen answerer; an optional
  X70 clone can assert no X70 contribution and no `Failed` observation
  for X70, but the response absence is the main check. The expected
  choices are B at A ... BR at BQ, computed with `route` from
  pre-forward pads and contribution chain values; fixed
  `RandomSource` or the real source; do not assume the first neighbor
  is chosen. BR's computed choice must be BS, not X70. If `route` says
  X70 at BR, the pad/fixed source is wrong. The X70 slot is not
  multiplied (X70 is not contacted), though normalization may rescale
  it; BR's chosen/other ~exp(-0.1); the upstream ~1.0. The response
  is A..BR with no answer; BS/BT/.../CY and X70 absent. The test
  proves the chosen `Failed` at BR in a 102-choice nominal chain, the
  chosen-slot penalty at BR, the live non-chosen X70
  non-contact/non-penalty, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at BR, and no answer; it does not
  prove a 103-choice-or-longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at BR (0527 covers the dead non-chosen at BR in a
  hundred-and-first-choice chain; a dead non-chosen at BR in a
  hundred-and-second-choice chain would be a different case). The 50ms
  sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test
  was run.
- Hundred-and-third-choice chain with a dead non-chosen at BS: 0529 extends
  0528 from a middle `Failed` at BR (the seventieth choice) in a
  hundred-and-second-choice chain to a dead non-chosen at BS (the
  seventy-first choice) in a hundred-and-third-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ has CZ as the leaf and X1–X103 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), and BS (the seventy-first choice) has BT (chosen live) and X71 (dead non-chosen); BS's pad
  favors BT, not X71. BS's connect to BT succeeds, so BS relays to
  CZ and the answer propagates back. X71 is never contacted and leaves
  no `Failed` observation. BQ..A observe `Forwarded` (1.0, not
  `Failed`); no `Failed` occurs at any hop. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS/BT/BU/BV/BW/BX/BY/BZ/CA/CB/CC/CD/CE/CF/CG/CH/CI/CJ/CK/CL/CM/CN/CO/CP/CQ/CR/CS/CT/CU/CV/CW/CX/CY/CZ
  with the leaf answer; X71 is absent. The test keeps the A..CZ Arc clones
  outside `serve_on`, snapshots the A..CY pre-forward pads, sends one
  request, reads the pads after `send` returns, then aborts. X71 is a dead
  address, not an engine; there is no X71 clone. BT..CZ are live
  forwarders/leaf; X71 is never contacted. If the test wants to assert
  non-contact, the response absence and the absence of an X71 clone are the
  checks; there is no X71 observation to read. The expected choices are
  B at A ... CZ at CY, computed with `route` from pre-forward pads and
  contribution chain values; fixed `RandomSource` or the real source; do not
  assume the first neighbor is chosen. BS's computed choice must be BT, not
  X71. If `route` says X71 at BS, the pad/fixed source is wrong. The X71
  slot is not multiplied (X71 is not contacted), though normalization may
  rescale it; BS's chosen/other ~exp(0.1); the upstream ~1.0. The response
  is A..CZ with the leaf answer; X71 absent. The test proves the dead
  non-chosen at BS in a 103-choice nominal chain, the live chosen path
  unaffected, no `Failed` observation, and the full A..CZ contribution
  sequence; it does not prove a middle `Failed` at BS (a 71st-position
  chosen Failure would be a different case), convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a dead
  chosen node at BS (a 71st-position chosen Failure would be a different
  case). The 50ms sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test was
  run.
- Hundred-and-fourth-choice chain with a middle Failed at BS: 0530 extends
  0529 from a dead non-chosen at BS (the seventy-first choice) in a
  hundred-and-third-choice chain to a middle `Failed` at BS (the
  seventy-first choice) in a hundred-and-fourth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA has DA as the leaf and X1–X104 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), and BS (the seventy-first choice) has BT (chosen dead) and X71 (live non-chosen); BS's pad
  favors BT, not X71. BS's connect to BT fails, so BS observes
  `Failed` on BT, applies `exp(-0.1)` to BT's slot, and writes the
  local A..BS request back unanswered. BR..A observe `Forwarded`
  (1.0, not `Failed`). The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY/AZ/BA/BB/BC/BD/BE/BF/BG/BH/BI/BJ/BK/BL/BM/BN/BO/BP/BQ/BR/BS
  with `answer: None`; BT/BU/.../DA and X71 are absent; X71 is not
  contacted. No upstream `Failed` occurs; only BS observes `Failed` on
  BT. The test keeps the A..BS Arc clones outside `serve_on`, snapshots the
  A..BS pre-forward pads, sends one request, reads the pads after
  `send` returns, then aborts. BT is a dead address, not an engine;
  there is no BT clone. X71 is a live non-chosen answerer; an optional
  X71 clone can assert no X71 contribution and no `Failed` observation
  for X71, but the response absence is the main check. The expected
  choices are B at A ... BS at BR, computed with `route` from
  pre-forward pads and contribution chain values; fixed
  `RandomSource` or the real source; do not assume the first neighbor
  is chosen. BS's computed choice must be BT, not X71. If `route` says
  X71 at BS, the pad/fixed source is wrong. The X71 slot is not
  multiplied (X71 is not contacted), though normalization may rescale
  it; BS's chosen/other ~exp(-0.1); the upstream ~1.0. The response
  is A..BS with no answer; BT/BU/.../DA and X71 absent. The test
  proves the chosen `Failed` at BS in a 104-choice nominal chain, the
  chosen-slot penalty at BS, the live non-chosen X71
  non-contact/non-penalty, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at BS, and no answer; it does not
  prove a 105-choice-or-longer chain, convergence/recovery (0407),
  pad persistence, client policy (0417/0419/0422/0424/0426), or a
  dead non-chosen at BS (0529 covers the dead non-chosen at BS in a
  hundred-and-third-choice chain; a dead non-chosen at BS in a
  hundred-and-fourth-choice chain would be a different case). The 50ms
  sleep is not a readiness barrier; no source readiness API.
  Proposed, not present; the source repo is not modified and no test
  was run.
- Hundred-and-fifth-choice chain with a dead non-chosen at BT: 0531 extends
  0530 from a middle `Failed` at BS (the seventy-first choice) in a
  hundred-and-fourth-choice chain to a dead non-chosen at BT (the
  seventy-second choice) in a hundred-and-fifth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB has DB as the leaf and X1–X105 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), and BT (the seventy-second choice) has BU (chosen live) and X72 (dead non-chosen); BT's pad favors BU, not X72. BT's connect to BU succeeds, so BT relays the chosen path to DB and the answer propagates back. X72 is never contacted and leaves no `Failed` observation. The response is A..DB with the leaf answer; BR..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The test keeps the A..DB Arc clones outside `serve_on`, snapshots the A..DC pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X72 is a dead address, not an engine; there is no X72 clone. BU..DB are live forwarders/leaf; X72 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X72 clone are the checks; there is no X72 observation to read. The expected choices are B at A ... BT at BS, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BT's computed choice must be BU, not X72. If `route` says X72 at BT, the pad/fixed source is wrong. The X72 slot is not multiplied (X72 is not contacted), though normalization may rescale it; BT's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DB with the leaf answer; X72 absent. The test proves the dead non-chosen classification at BT in a 105-choice nominal chain, the live chosen path unaffected, no `Failed` observation, the full A..DB contribution sequence with the leaf answer, X72 absent, BT's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle `Failed` at BT (a 72nd-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at BT. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-sixth-choice chain with a middle Failed at BT: 0532 extends
  0531 from a dead non-chosen at BT (the seventy-second choice) in a
  hundred-and-fifth-choice chain to a middle `Failed` at BT (the
  seventy-second choice) in a hundred-and-sixth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC has DC as the leaf and X1–X106 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), and BT (the seventy-second choice) has BU (chosen dead) and X72 (live non-chosen); BT's pad favors BU, not X72. BT's connect to BU fails, so BT observes Failed on BU, applies exp(-0.1) to BU's slot, and writes the local A..BT request back unanswered. BS observes BT Forwarded (1.0, not Failed); BR..A observe Forwarded (1.0). The response is A..BT with answer: None; BU/.../DC and X72 are absent; X72 is not contacted. No upstream Failed occurs; only BT observes Failed on BU. The test keeps the A..BT Arc clones outside serve_on, snapshots the A..BU pre-forward pads, sends one request, reads the pads after send returns, then aborts. BU is a dead address, not an engine; there is no BU clone. X72 is a live non-chosen answerer; an optional X72 clone can assert no X72 contribution and no Failed observation for X72, but the response absence is the main check. The expected choices are B at A ... BT at BS, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. BT's computed choice must be BU, not X72. If route says X72 at BT, the pad/fixed source is wrong. The X72 slot is not multiplied (X72 is not contacted), though normalization may rescale it; BT's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BT with no answer; BU/.../DC and X72 absent. The test proves the chosen Failed at BT in a 106-choice nominal chain, the chosen-slot penalty at BT, the live non-chosen X72 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at BT, and no answer; it does not prove a 107-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BT (0531 covers the dead non-chosen at BT in a hundred-and-fifth-choice chain; a dead non-chosen at BT in a hundred-and-sixth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-seventh-choice chain with a dead non-chosen at BU: 0533 extends
  0532 from a middle `Failed` at BT (the seventy-second choice) in a
  hundred-and-sixth-choice chain to a dead non-chosen at BU (the
  seventy-third choice) in a hundred-and-seventh-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD has DD as the leaf and X1–X107 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), and BU (the seventy-third choice) has BV (chosen live) and X73 (dead non-chosen); BU's pad favors BV, not X73. BU's connect to BV succeeds, so BU relays the chosen path to DD and the answer propagates back. X73 is never contacted and leaves no `Failed` observation. The response is A..DD with the leaf answer; BT..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The test keeps the A..DD Arc clones outside `serve_on`, snapshots the A..DE pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X73 is a dead address, not an engine; there is no X73 clone. BV..DD are live forwarders/leaf; X73 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X73 clone are the checks; there is no X73 observation to read. The expected choices are B at A ... BU at BT, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BU's computed choice must be BV, not X73. If `route` says X73 at BU, the pad/fixed source is wrong. The X73 slot is not multiplied (X73 is not contacted), though normalization may rescale it; BU's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DD with the leaf answer; X73 absent. The test proves the dead non-chosen classification at BU in a 107-choice nominal chain, the live chosen path unaffected, no `Failed` observation, the full A..DD contribution sequence with the leaf answer, X73 absent, BU's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle `Failed` at BU (a 73rd-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at BU. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-eighth-choice chain with a middle Failed at BU: 0534 extends
  0533 from a dead non-chosen at BU (the seventy-third choice) in a
  hundred-and-seventh-choice chain to a middle `Failed` at BU (the
  seventy-third choice) in a hundred-and-eighth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE has DE as the leaf and X1–X108 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), and BU (the seventy-third choice) has BV (chosen dead) and X73 (live non-chosen); BU's pad favors BV, not X73. BU's connect to BV fails, so BU observes Failed on BV, applies exp(-0.1) to BV's slot, and writes the local A..BU request back unanswered. BT observes BU Forwarded (1.0, not Failed); BS..A observe Forwarded (1.0). The response is A..BU with answer: None; BV/.../DE and X73 are absent; X73 is not contacted. No upstream Failed occurs; only BU observes Failed on BV. The test keeps the A..BU Arc clones outside serve_on, snapshots the A..BV pre-forward pads, sends one request, reads the pads after send returns, then aborts. BV is a dead address, not an engine; there is no BV clone. X73 is a live non-chosen answerer; an optional X73 clone can assert no X73 contribution and no Failed observation for X73, but the response absence is the main check. The expected choices are B at A ... BU at BT, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. BU's computed choice must be BV, not X73. If route says X73 at BU, the pad/fixed source is wrong. The X73 slot is not multiplied (X73 is not contacted), though normalization may rescale it; BU's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BU with no answer; BV/.../DE and X73 absent. The test proves the chosen Failed at BU in a 108-choice nominal chain, the chosen-slot penalty at BU, the live non-chosen X73 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at BU, and no answer; it does not prove a 109-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BU (0533 covers the dead non-chosen at BU in a hundred-and-seventh-choice chain; a dead non-chosen at BU in a hundred-and-eighth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-ninth-choice chain with a dead non-chosen at BV: 0535 extends
  0534 from a middle `Failed` at BU (the seventy-third choice) in a
  hundred-and-eighth-choice chain to a dead non-chosen at BV (the
  seventy-fourth choice) in a hundred-and-ninth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF has DF as the leaf and X1–X109 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), and BV (the seventy-fourth choice) has BW (chosen live) and X74 (dead non-chosen); BV's pad favors BW, not X74. BV's connect to BW succeeds, so BV relays the chosen path to DF and the answer propagates back. X74 is never contacted and leaves no `Failed` observation. The response is A..DF with the leaf answer; BU..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The test keeps the A..DF Arc clones outside `serve_on`, snapshots the A..DG pre-forward pads, sends one request, reads the pads after `send` returns, then aborts. X74 is a dead address, not an engine; there is no X74 clone. BW..DF are live forwarders/leaf; X74 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X74 clone are the checks; there is no X74 observation to read. The expected choices are B at A ... BV at BU, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BV's computed choice must be BW, not X74. If `route` says X74 at BV, the pad/fixed source is wrong. The X74 slot is not multiplied (X74 is not contacted), though normalization may rescale it; BV's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DF with the leaf answer; X74 absent. The test proves the dead non-chosen classification at BV in a 109-choice nominal chain, the live chosen path unaffected, no `Failed` observation, the full A..DF contribution sequence with the leaf answer, X74 absent, BV's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle `Failed` at BV (a 74th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at BV. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-tenth-choice chain with a middle Failed at BV: 0536 extends
  0535 from a dead non-chosen at BV (the seventy-fourth choice) in a
  hundred-and-ninth-choice chain to a middle `Failed` at BV (the
  seventy-fourth choice) in a hundred-and-tenth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG has DG as the leaf and X1–X110 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), and BV (the seventy-fourth choice) has BW (chosen dead) and X74 (live non-chosen); BV's pad favors BW, not X74. BV's connect to BW fails, so BV observes Failed on BW, applies exp(-0.1) to BW's slot, and writes the local A..BV request back unanswered. BU observes BV Forwarded (1.0, not Failed); BT..A observe Forwarded (1.0). The response is A..BV with answer: None; BW/.../DG and X74 are absent; X74 is not contacted. No upstream Failed occurs; only BV observes Failed on BW. The test keeps the A..BV Arc clones outside serve_on, snapshots the A..BW pre-forward pads, sends one request, reads the pads after send returns, then aborts. BW is a dead address, not an engine; there is no BW clone. X74 is a live non-chosen answerer; an optional X74 clone can assert no X74 contribution and no Failed observation for X74, but the response absence is the main check. The expected choices are B at A ... BV at BU, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. BV's computed choice must be BW, not X74. If route says X74 at BV, the pad/fixed source is wrong. The X74 slot is not multiplied (X74 is not contacted), though normalization may rescale it; BV's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BV with no answer; BW/.../DG and X74 absent. The test proves the chosen Failed at BV in a 110-choice nominal chain, the chosen-slot penalty at BV, the live non-chosen X74 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at BV, and no answer; it does not prove a 111-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BV (0535 covers the dead non-chosen at BV in a hundred-and-ninth-choice chain; a dead non-chosen at BV in a hundred-and-tenth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-eleventh-choice chain with a dead non-chosen at BW: 0537 extends
  0536 from a middle `Failed` at BV (the seventy-fourth choice) in a
  hundred-and-tenth-choice chain to a dead non-chosen at BW (the
  seventy-fifth choice) in a hundred-and-eleventh-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH has DH as the leaf and X1–X111 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), and BW (the seventy-fifth choice) has BX (chosen live) and X75 (dead non-chosen); BW's pad favors BX, not X75. BW's connect to BX succeeds, so BW relays the chosen path to DH and the answer propagates back. X75 is never contacted and leaves no `Failed` observation. The response is A..DH with the leaf answer; BV..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The test keeps the A..DH Arc clones outside serve_on, snapshots the A..DI pre-forward pads, sends one request, reads the pads after send returns, then aborts. X75 is a dead address, not an engine; there is no X75 clone. BX..DH are live forwarders/leaf; X75 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X75 clone are the checks; there is no X75 observation to read. The expected choices are B at A ... BW at BV, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BW's computed choice must be BX, not X75. If `route` says X75 at BW, the pad/fixed source is wrong. The X75 slot is not multiplied (X75 is not contacted), though normalization may rescale it; BW's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DH with the leaf answer; X75 absent. The test proves the dead non-chosen classification at BW in a 111-choice nominal chain, the live chosen path unaffected, no `Failed` observation, the full A..DH contribution sequence with the leaf answer, X75 absent, BW's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle `Failed` at BW (a 75th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at BW. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-twelfth-choice chain with a middle Failed at BW: 0538 extends
  0537 from a dead non-chosen at BW (the seventy-fifth choice) in a
  hundred-and-eleventh-choice chain to a middle `Failed` at BW (the
  seventy-fifth choice) in a hundred-and-twelfth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI has DI as the leaf and X1–X112 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), and BW (the seventy-fifth choice) has BX (chosen dead) and X75 (live non-chosen); BW's pad favors BX, not X75. BW's connect to BX fails, so BW observes Failed on BX, applies exp(-0.1) to BX's slot, and writes the local A..BW request back unanswered. BV observes BW Forwarded (1.0, not Failed); BU..A observe Forwarded (1.0). The response is A..BW with answer: None; BX/.../DI and X75 are absent; X75 is not contacted. No upstream Failed occurs; only BW observes Failed on BX. The test keeps the A..BW Arc clones outside serve_on, snapshots the A..BX pre-forward pads, sends one request, reads the pads after send returns, then aborts. BX is a dead address, not an engine; there is no BX clone. X75 is a live non-chosen answerer; an optional X75 clone can assert no X75 contribution and no Failed observation for X75, but the response absence is the main check. The expected choices are B at A ... BW at BV, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. BW's computed choice must be BX, not X75. If route says X75 at BW, the pad/fixed source is wrong. The X75 slot is not multiplied (X75 is not contacted), though normalization may rescale it; BW's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BW with no answer; BX/.../DI and X75 absent. The test proves the chosen Failed at BW in a 112-choice nominal chain, the chosen-slot penalty at BW, the live non-chosen X75 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at BW, and no answer; it does not prove a 113-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BW (0537 covers the dead non-chosen at BW in a hundred-and-eleventh-choice chain; a dead non-chosen at BW in a hundred-and-twelfth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-thirteenth-choice chain with a dead non-chosen at BX: 0539 extends
  0538 from a middle `Failed` at BW (the seventy-fifth choice) in a
  hundred-and-twelfth-choice chain to a dead non-chosen at BX (the
  seventy-sixth choice) in a hundred-and-thirteenth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ has DJ as the leaf and X1–X113 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), and BX (the seventy-sixth choice) has BY (chosen live) and X76 (dead non-chosen); BX's pad favors BY, not X76. BX's connect to BY succeeds, so BX relays the chosen path to DJ and the answer propagates back. X76 is never contacted and leaves no `Failed` observation. The response is A..DJ with the leaf answer; BW..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The test keeps the A..DJ Arc clones outside serve_on, snapshots the A..DK pre-forward pads, sends one request, reads the pads after send returns, then aborts. X76 is a dead address, not an engine; there is no X76 clone. BY..DJ are live forwarders/leaf; X76 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X76 clone are the checks; there is no X76 observation to read. The expected choices are B at A ... BX at BW, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BX's computed choice must be BY, not X76. If `route` says X76 at BX, the pad/fixed source is wrong. The X76 slot is not multiplied (X76 is not contacted), though normalization may rescale it; BX's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DJ with the leaf answer; X76 absent. The test proves the dead non-chosen classification at BX in a 113-choice nominal chain, the live chosen path unaffected, no `Failed` observation, the full A..DJ contribution sequence with the leaf answer, X76 absent, BX's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle `Failed` at BX (a 76th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at BX. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-fourteenth-choice chain with a middle Failed at BX: 0540 extends
  0539 from a dead non-chosen at BX (the seventy-sixth choice) in a
  hundred-and-thirteenth-choice chain to a middle `Failed` at BX (the
  seventy-sixth choice) in a hundred-and-fourteenth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK has DK as the leaf and X1–X114 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), and BX (the seventy-sixth choice) has BY (chosen dead) and X76 (live non-chosen); BX's pad favors BY, not X76. BX's connect to BY fails, so BX observes Failed on BY, applies exp(-0.1) to BY's slot, and writes the local A..BX request back unanswered. BW observes BX Forwarded (1.0, not Failed); BV..A observe Forwarded (1.0). The response is A..BX with answer: None; BY/.../DK and X76 are absent; X76 is not contacted. No upstream Failed occurs; only BX observes Failed on BY. The test keeps the A..BX Arc clones outside serve_on, snapshots the A..BY pre-forward pads, sends one request, reads the pads after send returns, then aborts. BY is a dead address, not an engine; there is no BY clone. X76 is a live non-chosen answerer; an optional X76 clone can assert no X76 contribution and no Failed observation for X76, but the response absence is the main check. The expected choices are B at A ... BX at BW, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. BX's computed choice must be BY, not X76. If route says X76 at BX, the pad/fixed source is wrong. The X76 slot is not multiplied (X76 is not contacted), though normalization may rescale it; BX's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BX with no answer; BY/.../DK and X76 absent. The test proves the chosen Failed at BX in a 114-choice nominal chain, the chosen-slot penalty at BX, the live non-chosen X76 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at BX, and no answer; it does not prove a 115-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BX (0539 covers the dead non-chosen at BX in a hundred-and-thirteenth-choice chain; a dead non-chosen at BX in a hundred-and-fourteenth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-fifteenth-choice chain with a dead non-chosen at BY: 0541 extends
  0540 from a middle `Failed` at BX (the seventy-sixth choice) in a
  hundred-and-fourteenth-choice chain to a dead non-chosen at BY (the
  seventy-seventh choice) in a hundred-and-fifteenth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL has DL as the leaf and X1–X115 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), and BY (the seventy-seventh choice) has BZ (chosen live) and X77 (dead non-chosen); BY's pad favors BZ, not X77. BY's connect to BZ succeeds, so BY relays the chosen path to DL and the answer propagates back. X77 is never contacted and leaves no `Failed` observation. The response is A..DL with the leaf answer; BX..A observe `Forwarded` (1.0, not `Failed`); no `Failed` occurs at any hop. The test keeps the A..DL Arc clones outside serve_on, snapshots the A..DM pre-forward pads, sends one request, reads the pads after send returns, then aborts. X77 is a dead address, not an engine; there is no X77 clone. BZ..DL are live forwarders/leaf; X77 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X77 clone are the checks; there is no X77 observation to read. The expected choices are B at A ... BY at BX, computed with `route` from pre-forward pads and contribution chain values; fixed `RandomSource` or the real source; do not assume the first neighbor is chosen. BY's computed choice must be BZ, not X77. If `route` says X77 at BY, the pad/fixed source is wrong. The X77 slot is not multiplied (X77 is not contacted), though normalization may rescale it; BY's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DL with the leaf answer; X77 absent. The test proves the dead non-chosen classification at BY in a 115-choice nominal chain, the live chosen path unaffected, no `Failed` observation, the full A..DL contribution sequence with the leaf answer, X77 absent, BY's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle `Failed` at BY (a 77th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at BY. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-sixteenth-choice chain with a middle Failed at BY: 0542 extends
  0541 from a dead non-chosen at BY (the seventy-seventh choice) in a
  hundred-and-fifteenth-choice chain to a middle `Failed` at BY (the
  seventy-seventh choice) in a hundred-and-sixteenth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM has DM as the leaf and X1–X116 non-chosen
  slots; AX (the fiftieth choice) chooses AY (live), AY (the fifty-first
  choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA
  (live), BA (the fifty-third choice) chooses BB (live), BB (the
  fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice)
  chooses BD (live), BD (the fifty-sixth choice) chooses BE (live),
  BE (the fifty-seventh choice) chooses BF (live), BF (the
  fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice)
  chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI
  (the sixty-first choice) chooses BJ (live), BJ (the sixty-second
  choice) chooses BK (live), BK (the sixty-third choice) chooses BL
  (live), BL (the sixty-fourth choice) chooses BM (live), BM (the
  sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice)
  chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), and BY (the seventy-seventh choice) has BZ (chosen dead) and X77 (live non-chosen); BY's pad favors BZ, not X77. BY's connect to BZ fails, so BY observes Failed on BZ, applies exp(-0.1) to BZ's slot, and writes the local A..BY request back unanswered. BX observes BY Forwarded (1.0, not Failed); BW..A observe Forwarded (1.0). The response is A..BY with answer: None; BZ/.../DM and X77 are absent; X77 is not contacted. No upstream Failed occurs; only BY observes Failed on BZ. The test keeps the A..BY Arc clones outside serve_on, snapshots the A..BZ pre-forward pads, sends one request, reads the pads after send returns, then aborts. BZ is a dead address, not an engine; there is no BZ clone. X77 is a live non-chosen answerer; an optional X77 clone can assert no X77 contribution and no Failed observation for X77, but the response absence is the main check. The expected choices are B at A ... BY at BX, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. BY's computed choice must be BZ, not X77. If route says X77 at BY, the pad/fixed source is wrong. The X77 slot is not multiplied (X77 is not contacted), though normalization may rescale it; BY's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BY with no answer; BZ/.../DM and X77 absent. The test proves the chosen Failed at BY in a 116-choice nominal chain, the chosen-slot penalty at BY, the live non-chosen X77 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at BY, and no answer; it does not prove a 117-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BY (0541 covers the dead non-chosen at BY in a hundred-and-fifteenth-choice chain; a dead non-chosen at BY in a hundred-and-sixteenth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-seventeenth-choice chain with a dead non-chosen at BZ: 0543 extends
  0542 from a middle Failed at BY (the seventy-seventh choice) in a
  hundred-and-sixteenth-choice chain to a dead non-chosen at BZ (the
  seventy-eighth choice) in a hundred-and-seventeenth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN has DN as the leaf and X1–X117 non-chosen slots; A=1 ... DN=118, the 117th choice is at DM choosing DN. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), and BZ (the seventy-eighth choice) has CA (chosen live) and X78 (dead non-chosen); BZ's pad favors CA, not X78. BZ's connect to CA succeeds, so BZ relays the chosen path to DN and the answer propagates back. X78 is never contacted and leaves no Failed observation. The response is A..DN with the leaf answer; BY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DN Arc clones outside serve_on, snapshots the A..DN pre-forward pads, sends one request, reads the pads after send returns, then aborts. X78 is a dead address, not an engine; there is no X78 clone. CA..DN are live forwarders/leaf. If the test wants to assert non-contact, the response absence and the absence of an X78 clone are the checks; there is no X78 observation to read. The expected choices are B at A ... DN at DM, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. BZ's computed choice must be CA, not X78. If route says X78 at BZ, the pad/fixed source is wrong. The X78 slot is not multiplied (X78 is not contacted), though normalization may rescale it; BZ's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DN with the leaf answer; X78 absent. The test proves the dead non-chosen at BZ in a 117-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DN contribution sequence with the leaf answer, X78 absent, BZ's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at BZ (a 78th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at BZ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-eighteenth-choice chain with a middle Failed at BZ: 0544 extends
  0543 from a dead non-chosen at BZ (the seventy-eighth choice) in a
  hundred-and-seventeenth-choice chain to a middle Failed at BZ (the
  seventy-eighth choice) in a hundred-and-eighteenth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO has DO as the leaf and X1–X118 non-chosen slots; A=1 ... DO=119, the 118th choice is at DN choosing DO. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), and BZ (the seventy-eighth choice) has CA (chosen dead) and X78 (live non-chosen); BZ's pad favors CA, not X78. BZ's connect to CA fails, so BZ observes Failed on CA, applies exp(-0.1) to CA's slot, and writes the local A..BZ request back unanswered. BY observes BZ Forwarded (1.0, not Failed); BX..A observe Forwarded (1.0). The response is A..BZ with answer: None; CA/.../DO and X78 are absent; X78 is not contacted. No upstream Failed occurs; only BZ observes Failed on CA. The test keeps the A..BZ Arc clones outside serve_on, snapshots the A..CA pre-forward pads, sends one request, reads the pads after send returns, then aborts. CA is a dead address, not an engine; there is no CA clone. X78 is a live non-chosen answerer; an optional X78 clone can assert no X78 contribution and no Failed observation for X78, but the response absence is the main check. BX's non-chosen is X76; BZ's non-chosen is X78. CA..DO are nominal/unstarted because CA is dead. The expected choices are B at A ... BZ at BY, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. BZ's computed choice must be CA, not X78. If route says X78 at BZ, the pad/fixed source is wrong. The X78 slot is not multiplied (X78 is not contacted), though normalization may rescale it; BZ's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..BZ with no answer; CA/.../DO and X78 absent. The test proves the chosen Failed at BZ in a 118-choice nominal chain, the chosen-slot penalty at BZ, the live non-chosen X78 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at BZ, and no answer; it does not prove a 119-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at BZ (0543 covers the dead non-chosen at BZ in a hundred-and-seventeenth-choice chain; a dead non-chosen at BZ in a hundred-and-eighteenth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-nineteenth-choice chain with a dead non-chosen at CA: 0545 extends
  0544 from a middle Failed at BZ (the seventy-eighth choice) in a
  hundred-and-eighteenth-choice chain to a dead non-chosen at CA (the
  seventy-ninth choice) in a hundred-and-nineteenth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP has DP as the leaf and X1–X119 non-chosen slots; A=1 ... DP=120, the 119th choice is at DN choosing DP. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), and CA (the seventy-ninth choice) has CB (chosen live) and X79 (dead non-chosen); CA's pad favors CB, not X79. CA's connect to CB succeeds, so CA relays the chosen path to DP and the answer propagates back. X79 is never contacted and leaves no Failed observation. The response is A..DP with the leaf answer; BY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DP Arc clones outside serve_on, snapshots the A..DQ pre-forward pads, sends one request, reads the pads after send returns, then aborts. X79 is a dead address, not an engine; there is no X79 clone. CB..DP are live forwarders/leaf. If the test wants to assert non-contact, the response absence and the absence of an X79 clone are the checks; there is no X79 observation to read. The expected choices are B at A ... DP at DN, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CA's computed choice must be CB, not X79. If route says X79 at CA, the pad/fixed source is wrong. The X79 slot is not multiplied (X79 is not contacted), though normalization may rescale it; CA's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DP with the leaf answer; X79 absent. The test proves the dead non-chosen at CA in a 119-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DP contribution sequence with the leaf answer, X79 absent, CA's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CA (a 79th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CA. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-twentieth-choice chain with a middle Failed at CA: 0546 extends
  0545 from a dead non-chosen at CA (the seventy-ninth choice) in a
  hundred-and-nineteenth-choice chain to a middle Failed at CA (the
  seventy-ninth choice) in a hundred-and-twentieth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ has DQ as the leaf and X1–X120 non-chosen slots; A=1 ... DQ=121, the 120th choice is at DP choosing DQ. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), and CA (the seventy-ninth choice) has CB (chosen dead) and X79 (live non-chosen); CA's pad favors CB, not X79. CA's connect to CB fails, so CA observes Failed on CB, applies exp(-0.1) to CB's slot, and writes the local A..CA request back unanswered. BZ observes CA Forwarded (1.0, not Failed); BY..A observe Forwarded (1.0). The response is A..CA with answer: None; CB/.../DQ and X79 are absent; X79 is not contacted. No upstream Failed occurs; only CA observes Failed on CB. The test keeps the A..CA Arc clones outside serve_on, snapshots the A..CB pre-forward pads, sends one request, reads the pads after send returns, then aborts. CB is a dead address, not an engine; there is no CB clone. X79 is a live non-chosen answerer; an optional X79 clone can assert no X79 contribution and no Failed observation for X79, but the response absence is the main check. BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79. CB..DQ are nominal/unstarted because CB is dead. The expected choices are B at A ... CA at BZ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CA's computed choice must be CB, not X79. If route says X79 at CA, the pad/fixed source is wrong. The X79 slot is not multiplied (X79 is not contacted), though normalization may rescale it; CA's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..CA with no answer; CB/.../DQ and X79 absent. The test proves the chosen Failed at CA in a 120-choice nominal chain, the chosen-slot penalty at CA, the live non-chosen X79 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CA, and no answer; it does not prove a 121-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CA (0545 covers the dead non-chosen at CA in a hundred-and-nineteenth-choice chain; a dead non-chosen at CA in a hundred-and-twentieth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-twenty-first-choice chain with a dead non-chosen at CB: 0547 extends
  0546 from a middle Failed at CA (the seventy-ninth choice) in a
  hundred-and-twentieth-choice chain to a dead non-chosen at CB (the
  eightieth choice) in a hundred-and-twenty-first-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR has DR as the leaf and X1–X121 non-chosen slots; A=1 ... DR=122, the 121st choice is at DQ choosing DR. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), and CB (the eightieth choice) has CC (chosen live) and X80 (dead non-chosen); CB's pad favors CC, not X80. CB's connect to CC succeeds, so CB relays the chosen path to DR and the answer propagates back. X80 is never contacted and leaves no Failed observation. The response is A..DR with the leaf answer; BY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DR Arc clones outside serve_on, snapshots the A..DS pre-forward pads, sends one request, reads the pads after send returns, then aborts. X80 is a dead address, not an engine; there is no X80 clone. CC..DR are live forwarders/leaf. If the test wants to assert non-contact, the response absence and the absence of an X80 clone are the checks; there is no X80 observation to read. The expected choices are B at A ... DR at DQ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CB's computed choice must be CC, not X80. If route says X80 at CB, the pad/fixed source is wrong. The X80 slot is not multiplied (X80 is not contacted), though normalization may rescale it; CB's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DR with the leaf answer; X80 absent. The test proves the dead non-chosen at CB in a 121-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DR contribution sequence with the leaf answer, X80 absent, CB's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CB (an 80th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CB. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-twenty-second-choice chain with a middle Failed at CB: 0548 extends
  0547 from a dead non-chosen at CB (the eightieth choice) in a
  hundred-and-twenty-first-choice chain to a middle Failed at CB (the
  eightieth choice) in a hundred-and-twenty-second-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS has DS as the leaf and X1–X122 non-chosen slots; A=1 ... DS=123, the 122nd choice is at DR choosing DS. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), and CB (the eightieth choice) has CC (chosen dead) and X80 (live non-chosen); CB's pad favors CC, not X80. CB's connect to CC fails, so CB observes Failed on CC, applies exp(-0.1) to CC's slot, and writes the local A..CB request back unanswered. CA observes CB Forwarded (1.0, not Failed); BZ..A observe Forwarded (1.0). The response is A..CB with answer: None; CC/.../DS and X80 are absent; X80 is not contacted. No upstream Failed occurs; only CB observes Failed on CC. The test keeps the A..CB Arc clones outside serve_on, snapshots the A..CC pre-forward pads, sends one request, reads the pads after send returns, then aborts. CC is a dead address, not an engine; there is no CC clone. X80 is a live non-chosen answerer; an optional X80 clone can assert no X80 contribution and no Failed observation for X80, but the response absence is the main check. BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80. CC..DS are nominal/unstarted because CC is dead. The expected choices are B at A ... CB at CA, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CB's computed choice must be CC, not X80. If route says X80 at CB, the pad/fixed source is wrong. The X80 slot is not multiplied (X80 is not contacted), though normalization may rescale it; CB's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..CB with no answer; CC/.../DS and X80 absent. The test proves the chosen Failed at CB in a 122-choice nominal chain, the chosen-slot penalty at CB, the live non-chosen X80 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CB, and no answer; it does not prove a 123-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CB (0547 covers the dead non-chosen at CB in a hundred-and-twenty-first-choice chain; a dead non-chosen at CB in a hundred-and-twenty-second-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-twenty-third-choice chain with a dead non-chosen at CC: 0549 extends
  0548 from a middle Failed at CB (the eightieth choice) in a
  hundred-and-twenty-second-choice chain to a dead non-chosen at CC (the
  eighty-first choice) in a hundred-and-twenty-third-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT has DT as the leaf and X1–X123 non-chosen slots; A=1 ... DT=124, the 123rd choice is at DR choosing DT. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), and CC (the eighty-first choice) has CD (chosen live) and X81 (dead non-chosen); CC's pad favors CD, not X81. CC's connect to CD succeeds, so CC relays the chosen path to DT and the answer propagates back. X81 is never contacted and leaves no Failed observation. The response is A..DT with the leaf answer; BY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DT Arc clones outside serve_on, snapshots the A..DU pre-forward pads, sends one request, reads the pads after send returns, then aborts. X81 is a dead address, not an engine; there is no X81 clone. CD..DT are live forwarders/leaf. If the test wants to assert non-contact, the response absence and the absence of an X81 clone are the checks; there is no X81 observation to read. The expected choices are B at A ... DT at DR, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CC's computed choice must be CD, not X81. If route says X81 at CC, the pad/fixed source is wrong. The X81 slot is not multiplied (X81 is not contacted), though normalization may rescale it; CC's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DT with the leaf answer; X81 absent. The test proves the dead non-chosen at CC in a 123-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DT contribution sequence with the leaf answer, X81 absent, CC's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CC (an 81st-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CC. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-twenty-fourth-choice chain with a middle Failed at CC: 0550 extends
  0549 from a dead non-chosen at CC (the eighty-first choice) in a
  hundred-and-twenty-third-choice chain to a middle Failed at CC (the
  eighty-first choice) in a hundred-and-twenty-fourth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU has DU as the leaf and X1–X124 non-chosen slots; A=1 ... DU=125, the 124th choice is at DT choosing DU. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), and CC (the eighty-first choice) has CD (chosen dead) and X81 (live non-chosen); CC's pad favors CD, not X81. CC's connect to CD fails, so CC observes Failed on CD, applies exp(-0.1) to CD's slot, and writes the local A..CC request back unanswered. CB observes CC Forwarded (1.0, not Failed); BZ..A observe Forwarded (1.0). The response is A..CC with answer: None; CD/.../DU and X81 are absent; X81 is not contacted. No upstream Failed occurs; only CC observes Failed on CD. The test keeps the A..CC Arc clones outside serve_on, snapshots the A..CD pre-forward pads, sends one request, reads the pads after send returns, then aborts. CD is a dead address, not an engine; there is no CD clone. X81 is a live non-chosen answerer; an optional X81 clone can assert no X81 contribution and no Failed observation for X81, but the response absence is the main check. BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81. CD..DU are nominal/unstarted because CD is dead. The expected choices are B at A ... CC at CB, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CC's computed choice must be CD, not X81. If route says X81 at CC, the pad/fixed source is wrong. The X81 slot is not multiplied (X81 is not contacted), though normalization may rescale it; CC's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..CC with no answer; CD/.../DU and X81 absent. The test proves the chosen Failed at CC in a 124-choice nominal chain, the chosen-slot penalty at CC, the live non-chosen X81 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CC, and no answer; it does not prove a 125-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CC (0549 covers the dead non-chosen at CC in a hundred-and-twenty-third-choice chain; a dead non-chosen at CC in a hundred-and-twenty-fourth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-twenty-fifth-choice chain with a dead non-chosen at CD: 0551 extends
  0550 from a middle Failed at CC (the eighty-first choice) in a
  hundred-and-twenty-fourth-choice chain to a dead non-chosen at CD (the
  eighty-second choice) in a hundred-and-twenty-fifth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV has DV as the leaf and X1–X125 non-chosen slots; A=1 ... DV=126, the 125th choice is at DT choosing DV. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), and CD (the eighty-second choice) has CE (chosen live) and X82 (dead non-chosen); CD's pad favors CE, not X82. CD's connect to CE succeeds, so CD relays the chosen path to DV and the answer propagates back. X82 is never contacted and leaves no Failed observation. The response is A..DV with the leaf answer; BY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DV Arc clones outside serve_on, snapshots the A..DW pre-forward pads, sends one request, reads the pads after send returns, then aborts. X82 is a dead address, not an engine; there is no X82 clone. CE..DV are live forwarders/leaf. If the test wants to assert non-contact, the response absence and the absence of an X82 clone are the checks; there is no X82 observation to read. The expected choices are B at A ... DV at DT, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CD's computed choice must be CE, not X82. If route says X82 at CD, the pad/fixed source is wrong. The X82 slot is not multiplied (X82 is not contacted), though normalization may rescale it; CD's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DV with the leaf answer; X82 absent. The test proves the dead non-chosen at CD in a 125-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DV contribution sequence with the leaf answer, X82 absent, CD's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CD (an 82nd-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CD. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-twenty-sixth-choice chain with a middle Failed at CD: 0552 extends
  0551 from a dead non-chosen at CD (the eighty-second choice) in a
  hundred-and-twenty-fifth-choice chain to a middle Failed at CD (the
  eighty-second choice) in a hundred-and-twenty-sixth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW has DW as the leaf and X1–X126 non-chosen slots; A=1 ... DW=127, the 126th choice is at DV choosing DW. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), and CD (the eighty-second choice) has CE (chosen dead) and X82 (live non-chosen); CD's pad favors CE, not X82. CD's connect to CE fails, so CD observes Failed on CE, applies exp(-0.1) to CE's slot, and writes the local A..CD request back unanswered. CC observes CD Forwarded (1.0, not Failed); BZ..A observe Forwarded (1.0). The response is A..CD with answer: None; CE/.../DW and X82 are absent; X82 is not contacted. No upstream Failed occurs; only CD observes Failed on CE. The test keeps the A..CD Arc clones outside serve_on, snapshots the A..CE pre-forward pads, sends one request, reads the pads after send returns, then aborts. CE is a dead address, not an engine; there is no CE clone. X82 is a live non-chosen answerer; an optional X82 clone can assert no X82 contribution and no Failed observation for X82, but the response absence is the main check. BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82. CE..DW are nominal/unstarted because CE is dead. The expected choices are B at A ... CD at CC, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CD's computed choice must be CE, not X82. If route says X82 at CD, the pad/fixed source is wrong. The X82 slot is not multiplied (X82 is not contacted), though normalization may rescale it; CD's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..CD with no answer; CE/.../DW and X82 absent. The test proves the chosen Failed at CD in a 126-choice nominal chain, the chosen-slot penalty at CD, the live non-chosen X82 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CD, and no answer; it does not prove a 127-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CD (0551 covers the dead non-chosen at CD in a hundred-and-twenty-fifth-choice chain; a dead non-chosen at CD in a hundred-and-twenty-sixth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-twenty-seventh-choice chain with a dead non-chosen at CE: 0553 extends
  0552 from a middle Failed at CE (the eighty-third choice) in a
  hundred-and-twenty-sixth-choice chain to a dead non-chosen at CE (the
  eighty-third choice) in a hundred-and-twenty-seventh-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX has DX as the leaf and X1–X127 non-chosen slots; A=1 ... DX=128, the 127th choice is at DW choosing DX. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), and CE (the eighty-third choice) has CF (chosen live) and X83 (dead non-chosen); CE's pad favors CF, not X83. CE's connect to CF succeeds, so CE relays the chosen path to DX and the answer propagates back. X83 is never contacted and leaves no Failed observation. The response is A..DX with the leaf answer; BY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DX Arc clones outside serve_on, snapshots the A..DY pre-forward pads, sends one request, reads the pads after send returns, then aborts. X83 is a dead address, not an engine; there is no X83 clone. CE's non-chosen is X83; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82. If the test wants to assert non-contact, the response absence and the absence of an X83 clone are the checks; there is no X83 observation to read. The expected choices are B at A ... DX at DW, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CE's computed choice must be CF, not X83. If route says X83 at CE, the pad/fixed source is wrong. The X83 slot is not multiplied (X83 is not contacted), though normalization may rescale it; CE's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DX with the leaf answer; X83 absent. The test proves the dead non-chosen at CE in a 127-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DX contribution sequence with the leaf answer, X83 absent, CE's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CE (an 83rd-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CE. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-eighth-choice chain with a middle Failed at CE: 0554 extends
  0553 from a dead non-chosen at CE (the eighty-third choice) in a
  hundred-and-twenty-seventh-choice chain to a middle Failed at CE (the
  eighty-third choice) in a hundred-and-eighth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY has DY as the leaf and X1–X128 non-chosen slots; A=1 ... DY=129, the 128th choice is at DX choosing DY. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), and CE (the eighty-third choice) has CF (chosen dead) and X83 (live non-chosen); CE's pad favors CF, not X83. CE's connect to CF fails, so CE observes Failed on CF, applies exp(-0.1) to CF's slot, and writes the local A..CE request back unanswered. BD observes CE Forwarded (1.0, not Failed); BZ..A observe Forwarded (1.0). The response is A..CE with answer: None; CF/.../DY and X83 are absent; X83 is not contacted. No upstream Failed occurs; only CE observes Failed on CF. The test keeps the A..CE Arc clones outside serve_on, snapshots the A..CF pre-forward pads, sends one request, reads the pads after send returns, then aborts. CF is a dead address, not an engine; there is no CF clone. X83 is a live non-chosen answerer/leaf; an optional X83 clone can assert no X83 contribution and no Failed observation for X83, but the response absence is the main check. BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83. CF..DY are nominal/unstarted because CF is dead. The expected choices are B at A ... CE at CD, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CE's computed choice must be CF, not X83. If route says X83 at CE, the pad/fixed source is wrong. The X83 slot is not multiplied (X83 is not contacted), though normalization may rescale it; CE's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..CE with no answer; CF/.../DY and X83 absent. The test proves the chosen Failed at CE in a 128-choice nominal chain, the chosen-slot penalty at CE, the live non-chosen X83 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CE, and no answer; it does not prove a 129-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CE (0553 covers the dead non-chosen at CE in a hundred-and-twenty-seventh-choice chain; a dead non-chosen at CE in a hundred-and-eighth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-ninth-choice chain with a dead non-chosen at CF: 0555 extends
  0554 from a middle Failed at CE (the eighty-third choice) in a
  hundred-and-eighth-choice chain to a dead non-chosen at CF (the
  eighty-fourth choice) in a hundred-and-ninth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ has DZ as the leaf and X1–X129 non-chosen slots; A=1 ... DZ=130, the 129th choice is at DY choosing DZ. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), CE (the eighty-third choice) chooses CF (live), and CF (the eighty-fourth choice) has CG (chosen live) and X84 (dead non-chosen); CF's pad favors CG, not X84. CF's connect to CG succeeds, so CF relays the chosen path to DZ and the answer propagates back. X84 is never contacted and leaves no Failed observation. The response is A..DZ with the leaf answer; BY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DZ Arc clones outside serve_on, snapshots the A..EA pre-forward pads, sends one request, reads the pads after send returns, then aborts. X84 is a dead address, not an engine; there is no X84 clone. CF's non-chosen is X84; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83. If the test wants to assert non-contact, the response absence and the absence of an X84 clone are the checks; there is no X84 observation to read. The expected choices are B at A ... DZ at DY, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CF's computed choice must be CG, not X84. If route says X84 at CF, the pad/fixed source is wrong. The X84 slot is not multiplied (X84 is not contacted), though normalization may rescale it; CF's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DZ with the leaf answer; X84 absent. The test proves the dead non-chosen at CF in a 129-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DZ contribution sequence with the leaf answer, X84 absent, CF's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CF (an 84th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CF. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-tenth-choice chain with a middle Failed at CF: 0556 extends
  0555 from a dead non-chosen at CF (the eighty-fourth choice) in a
  hundred-and-ninth-choice chain to a middle Failed at CF (the
  eighty-fourth choice) in a hundred-and-tenth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA has DA as the leaf and X1–X130 non-chosen slots; A=1 ... DA=131, the 130th choice is at DZ choosing DA. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), CE (the eighty-third choice) chooses CF (live), and CF (the eighty-fourth choice) has CG (chosen dead) and X84 (live non-chosen); CF's pad favors CG, not X84. CF's connect to CG fails, so CF observes Failed on CG, applies exp(-0.1) to CG's slot, and writes the local A..CF request back unanswered. BD observes CF Forwarded (1.0, not Failed); BZ..A observe Forwarded (1.0). The response is A..CF with answer: None; CG/.../DA and X84 are absent; X84 is not contacted. No upstream Failed occurs; only CF observes Failed on CG. The test keeps the A..CF Arc clones outside serve_on, snapshots the A..CG pre-forward pads, sends one request, reads the pads after send returns, then aborts. CG is a dead address, not an engine; there is no CG clone. X84 is a live non-chosen answerer/leaf; an optional X84 clone can assert no X84 contribution and no Failed observation for X84, but the response absence is the main check. BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84. CG..DA are nominal/unstarted because CG is dead. The expected choices are B at A ... CF at CE, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CF's computed choice must be CG, not X84. If route says X84 at CF, the pad/fixed source is wrong. The X84 slot is not multiplied (X84 is not contacted), though normalization may rescale it; CF's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..CF with no answer; CG/.../DA and X84 absent. The test proves the chosen Failed at CF in a 130-choice nominal chain, the chosen-slot penalty at CF, the live non-chosen X84 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CF, and no answer; it does not prove a 131-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CF (0555 covers the dead non-chosen at CF in a hundred-and-ninth-choice chain; a dead non-chosen at CF in a hundred-and-tenth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-first-choice chain with a dead non-chosen at CG: 0557 extends
  0556 from a middle Failed at CG (the eighty-fifth choice) in a
  hundred-and-tenth-choice chain to a dead non-chosen at CG (the
  eighty-fifth choice) in a hundred-and-first-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB has DB as the leaf and X1–X131 non-chosen slots; A=1 ... DB=132, the 131st choice is at DA choosing DB. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), CE (the eighty-third choice) chooses CF (live), CF (the eighty-fourth choice) chooses CG (live), and CG (the eighty-fifth choice) has CH (chosen live) and X85 (dead non-chosen); CG's pad favors CH, not X85. CG's connect to CH succeeds, so CG relays the chosen path to DB and the answer propagates back. X85 is never contacted and leaves no Failed observation. The response is A..DB with the leaf answer; BY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DB Arc clones outside serve_on, snapshots the A..EC pre-forward pads, sends one request, reads the pads after send returns, then aborts. X85 is a dead address, not an engine; there is no X85 clone. CG's non-chosen is X85; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84. If the test wants to assert non-contact, the response absence and the absence of an X85 clone are the checks; there is no X85 observation to read. The expected choices are B at A ... DB at DA, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CG's computed choice must be CH, not X85. If route says X85 at CG, the pad/fixed source is wrong. The X85 slot is not multiplied (X85 is not contacted), though normalization may rescale it; CG's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DB with the leaf answer; X85 absent. The test proves the dead non-chosen at CG in a 131-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DB contribution sequence with the leaf answer, X85 absent, CG's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CG (an 85th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CG. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-second-choice chain with a middle Failed at CG: 0558 extends
  0557 from a dead non-chosen at CG (the eighty-fifth choice) in a
  hundred-and-first-choice chain to a middle Failed at CG (the
  eighty-fifth choice) in a hundred-and-second-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC has DC as the leaf and X1–X132 non-chosen slots; A=1 ... DC=133, the 132nd choice is at DB choosing DC. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), CE (the eighty-third choice) chooses CF (live), CF (the eighty-fourth choice) chooses CG (live), and CG (the eighty-fifth choice) has CH (chosen dead) and X85 (live non-chosen); CG's pad favors CH, not X85. CG's connect to CH fails, so CG observes Failed on CH, applies exp(-0.1) to CH's slot, and writes the local A..CG request back unanswered. CF observes CG Forwarded (1.0, not Failed); BZ..A observe Forwarded (1.0). The response is A..CG with answer: None; CH/.../DC and X85 are absent; X85 is not contacted. No upstream Failed occurs; only CG observes Failed on CH. The test keeps the A..CG Arc clones outside serve_on, snapshots the A..CH pre-forward pads, sends one request, reads the pads after send returns, then aborts. CH is a dead address, not an engine; there is no CH clone. X85 is a live non-chosen answerer/leaf; an optional X85 clone can assert no X85 contribution and no Failed observation for X85, but the response absence is the main check. BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85. CH..DC are nominal/unstarted because CH is dead. The expected choices are B at A ... CG at CF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CG's computed choice must be CH, not X85. If route says X85 at CG, the pad/fixed source is wrong. The X85 slot is not multiplied (X85 is not contacted), though normalization may rescale it; CG's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..CG with no answer; CH/.../DC and X85 absent. The test proves the chosen Failed at CG in a 132-choice nominal chain, the chosen-slot penalty at CG, the live non-chosen X85 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CG, and no answer; it does not prove a 133-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CG (0557 covers the dead non-chosen at CG in a hundred-and-first-choice chain; a dead non-chosen at CG in a hundred-and-second-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-third-choice chain with a dead non-chosen at CH: 0559 extends
  0558 from a middle Failed at CH (the eighty-sixth choice) in a
  hundred-and-second-choice chain to a dead non-chosen at CH (the
  eighty-sixth choice) in a hundred-and-third-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD has DD as the leaf and X1–X133 non-chosen slots; A=1 ... DD=134, the 133rd choice is at DC choosing DD. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), CE (the eighty-third choice) chooses CF (live), CF (the eighty-fourth choice) chooses CG (live), CG (the eighty-fifth choice) chooses CH (live), and CH (the eighty-sixth choice) has CI (chosen live) and X86 (dead non-chosen); CH's pad favors CI, not X86. CH's connect to CI succeeds, so CH relays the chosen path to DD and the answer propagates back. X86 is never contacted and leaves no Failed observation. The response is A..DD with the leaf answer; BY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DD Arc clones outside serve_on, snapshots the A..EE pre-forward pads, sends one request, reads the pads after send returns, then aborts. X86 is a dead address, not an engine; there is no X86 clone. CH's non-chosen is X86; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85. If the test wants to assert non-contact, the response absence and the absence of an X86 clone are the checks; there is no X86 observation to read. The expected choices are B at A ... DD at DC, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CH's computed choice must be CI, not X86. If route says X86 at CH, the pad/fixed source is wrong. The X86 slot is not multiplied (X86 is not contacted), though normalization may rescale it; CH's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DD with the leaf answer; X86 absent. The test proves the dead non-chosen at CH in a 133-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DD contribution sequence with the leaf answer, X86 absent, CH's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CH (an 86th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CH. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-fourth-choice chain with a middle Failed at CH: 0560 extends
  0559 from a dead non-chosen at CH (the eighty-sixth choice) in a
  hundred-and-third-choice chain to a middle Failed at CH (the
  eighty-sixth choice) in a hundred-and-fourth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE has DE as the leaf and X1–X134 non-chosen slots; A=1 ... DE=135, the 134th choice is at DD choosing DE. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), CE (the eighty-third choice) chooses CF (live), CF (the eighty-fourth choice) chooses CG (live), CG (the eighty-fifth choice) chooses CH (live), and CH (the eighty-sixth choice) has CI (chosen dead) and X86 (live non-chosen); CH's pad favors CI, not X86. CH's connect to CI fails, so CH observes Failed on CI, applies exp(-0.1) to CI's slot, and writes the local A..CH request back unanswered. CG observes CH Forwarded (1.0, not Failed); BZ..A observe Forwarded (1.0). The response is A..CH with answer: None; CI/.../DE and X86 are absent; X86 is not contacted. No upstream Failed occurs; only CH observes Failed on CI. The test keeps the A..CH Arc clones outside serve_on, snapshots the A..CI pre-forward pads, sends one request, reads the pads after send returns, then aborts. CI is a dead address, not an engine; there is no CI clone. X86 is a live non-chosen answerer/leaf; an optional X86 clone can assert no X86 contribution and no Failed observation for X86, but the response absence is the main check. BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86. CI..DE are nominal/unstarted because CI is dead. The expected choices are B at A ... CH at CG, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CH's computed choice must be CI, not X86. If route says X86 at CH, the pad/fixed source is wrong. The X86 slot is not multiplied (X86 is not contacted), though normalization may rescale it; CH's chosen/other ~exp(-0.1); the upstream ~1.0. The response is A..CH with no answer; CI/.../DE and X86 absent. The test proves the chosen Failed at CH in a 134-choice nominal chain, the chosen-slot penalty at CH, the live non-chosen X86 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CH, and no answer; it does not prove a 135-choice-or-longer chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CH (0559 covers the dead non-chosen at CH in a hundred-and-third-choice chain; a dead non-chosen at CH in a hundred-and-fourth-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-fifth-choice chain with a dead non-chosen at CI: 0561 extends
  0560 from a middle Failed at CI (the eighty-seventh choice) in a
  hundred-and-fourth-choice chain to a dead non-chosen at CI (the
  eighty-seventh choice) in a hundred-and-fifth-choice chain. The nominal chain
  A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF has DF as the leaf and X1–X135 non-chosen slots; A=1 ... DF=136, the 135th choice is at DE choosing DF. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), CE (the eighty-third choice) chooses CF (live), CF (the eighty-fourth choice) chooses CG (live), CG (the eighty-fifth choice) chooses CH (live), CH (the eighty-sixth choice) chooses CI (live), and CI (the eighty-seventh choice) has CJ (chosen live) and X87 (dead non-chosen); CI's pad favors CJ, not X87. CI's connect to CJ succeeds, so CI relays the chosen path to DF and the answer propagates back. X87 is never contacted and leaves no Failed observation. The response is A..DF with the leaf answer; BY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DF Arc clones outside serve_on, snapshots the A..DG pre-forward pads, sends one request, reads the pads after send returns, then aborts. X87 is a dead address, not an engine; there is no X87 clone. CI's non-chosen is X87; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86. If the test wants to assert non-contact, the response absence and the absence of an X87 clone are the checks; there is no X87 observation to read. The expected choices are B at A ... DF at DE, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CI's computed choice must be CJ, not X87. If route says X87 at CI, the pad/fixed source is wrong. The X87 slot is not multiplied (X87 is not contacted), though normalization may rescale it; CI's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DF with the leaf answer; X87 absent. The test proves the dead non-chosen at CI in a 135-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DF contribution sequence with the leaf answer, X87 absent, CI's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CI (an 87th-position chosen Failure would be a different case), the convergence/recovery horizon (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CI. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Hundred-and-sixth-choice chain with a middle Failed at CI: 0562 extends 0561 from a dead non-chosen X87 at CI (the eighty-seventh choice) in a hundred-and-fifth-choice chain to a middle Failed at CI with a live non-chosen X87 in a hundred-and-sixth-choice chain. The nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG has DG as the leaf and X1–X136 non-chosen slots; A=1 ... DG=137, the 136th choice is at DF choosing DG. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), CE (the eighty-third choice) chooses CF (live), CF (the eighty-fourth choice) chooses CG (live), CG (the eighty-fifth choice) chooses CH (live), CH (the eighty-sixth choice) chooses CI (live), and CI (the eighty-seventh choice) has CJ (chosen dead) and X87 (live non-chosen); CI's pad favors CJ, the chosen dead, not X87. CI's connect to CJ fails, so CI observes Failed on CJ, applies exp(-0.1) to CJ's slot, and writes the local A..CI request back unanswered. CH observes CI Forwarded (1.0, not Failed); BZ..A observe Forwarded (1.0). The response is A..CI with answer None; CJ/.../DG and X87 are absent; X87 is not contacted. No upstream Failed occurs; only CI observes Failed on CJ. The test keeps the A..CI Arc clones outside serve_on, snapshots the A..CJ pre-forward pads, sends one request, reads the pads after send returns, then aborts. CJ is a dead address, not an engine; there is no CJ clone. X87 is a live non-chosen answerer/leaf; an optional X87 clone can assert no X87 contribution and no Failed observation for X87, but the response absence is the main check. CI's non-chosen is X87; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86. CJ..DG are nominal/unstarted because CJ is dead. The expected choices are B at A ... CI at CH, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CI's computed choice must be CJ, the chosen dead forwarder, not X87. If route says X87 at CI, the pad/fixed source is wrong. The X87 slot is not multiplied (X87 is not contacted), though normalization may rescale it; CI's chosen/other ~exp(-0.1); CH..A ~1.0. The response is A..CI with answer None; CJ/CK/.../DG and X87 absent. The test proves the chosen Failed at CI in a 136-choice nominal chain, the chosen-slot penalty at CI, the live non-chosen X87 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CI, and no answer; it does not prove a 137th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CI (0561 covers the dead non-chosen at CI in a 135-choice chain). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run.
- Correction of 0561's response sequence, hop count, and one-beyond snapshot ranges: 0563 records that 0561's finding lines 438 and 473 (and the 0561 journal bullet at JOURNAL.md:14273) append DG..DY after DF, which is not in the 135-choice chain, and that the response is A..DF with 136 contributions and 135 hops, not 134 hops. 0561's substantive mechanism is unchanged: dead non-chosen X87 at CI (the eighty-seventh choice), live chosen CJ, CI relays to DF, no Failed, CI chosen/other ~exp(0.1), upstream ~1.0. 0561 line 460 says snapshot A..DG while only A..DF engines exist; the correct range is A..DF unless DG is deliberately started as a decoy. 0562 does not contain the extra tail; its response ends at CI. 0560 and 0562 use the same one-beyond snapshot phrasing; if that is a convention, state it once. 0563 is a correction finding, not a rewrite: 0561 stays committed and the correction records the affected line numbers. No source change and no test run.
- Hundred-and-seventh-choice chain with a dead non-chosen at CJ: 0564 extends 0562 from a middle Failed at CI (the eighty-seventh choice) in a 136-choice chain to a dead non-chosen at CJ (the eighty-eighth choice) in a 137-choice chain. The nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH has DH as the leaf and X1–X137 non-chosen slots; A=1 ... DH=138, the 137th choice is at DG choosing DH. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), CE (the eighty-third choice) chooses CF (live), CF (the eighty-fourth choice) chooses CG (live), CG (the eighty-fifth choice) chooses CH (live), CH (the eighty-sixth choice) chooses CI (live), CI (the eighty-seventh choice) chooses CJ (live), and CJ (the eighty-eighth choice) has CK (chosen live) and X88 (dead non-chosen); CJ's pad favors CK. CJ's connect to CK succeeds, so CJ relays the chosen path to DH and the answer propagates back. X88 is never contacted and leaves no Failed observation. The response is A..DH with the leaf answer; BK..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DH Arc clones outside serve_on, snapshots the A..DH pre-forward pads, sends one request, reads the pads after send returns, then aborts. X88 is a dead address, not an engine; there is no X88 clone. CJ's non-chosen is X88; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87. The expected choices are B at A ... DH at DG, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CJ's computed choice must be CK, not X88. If route says X88 at CJ, the pad/fixed source is wrong. The X88 slot is not multiplied (X88 is not contacted), though normalization may rescale it; CJ's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DH with the leaf answer; X88 absent. The test proves the dead non-chosen at CJ in a 137-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DH contribution sequence with the leaf answer, X88 absent, CJ's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CJ (an 88th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CJ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. 0563 corrected 0561's response sequence, hop count, and snapshot range; 0564 uses the correct live set A..DH and snapshots A..DH, not one engine beyond the live set.
- Hundred-and-eighth-choice chain with a middle Failed at CJ: 0565 extends 0564 from a dead non-chosen at CJ (the eighty-eighth choice) in a 137-choice chain to a middle Failed at CJ with a live non-chosen X88 in a 138-choice chain. The nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI has DI as the leaf and X1–X138 non-chosen slots; A=1 ... DI=139, the 138th choice is at DH choosing DI. AX (the fiftieth choice) chooses AY (live), AY (the fifty-first choice) chooses AZ (live), AZ (the fifty-second choice) chooses BA (live), BA (the fifty-third choice) chooses BB (live), BB (the fifty-fourth choice) chooses BC (live), BC (the fifty-fifth choice) chooses BD (live), BD (the fifty-sixth choice) chooses BE (live), BE (the fifty-seventh choice) chooses BF (live), BF (the fifty-eighth choice) chooses BG (live), BG (the fifty-ninth choice) chooses BH (live), BH (the sixtieth choice) chooses BI (live), BI (the sixty-first choice) chooses BJ (live), BJ (the sixty-second choice) chooses BK (live), BK (the sixty-third choice) chooses BL (live), BL (the sixty-fourth choice) chooses BM (live), BM (the sixty-fifth choice) chooses BN (live), BN (the sixty-sixth choice) chooses BO (live), BO (the sixty-seventh choice) chooses BP (live), BP (the sixty-eighth choice) chooses BQ (live), BQ (the sixty-ninth choice) chooses BR (live), BR (the seventieth choice) chooses BS (live), BS (the seventy-first choice) chooses BT (live), BT (the seventy-second choice) chooses BU (live), BU (the seventy-third choice) chooses BV (live), BV (the seventy-fourth choice) chooses BW (live), BW (the seventy-fifth choice) chooses BX (live), BX (the seventy-sixth choice) chooses BY (live), BY (the seventy-seventh choice) chooses BZ (live), BZ (the seventy-eighth choice) chooses CA (live), CA (the seventy-ninth choice) chooses CB (live), CB (the eightieth choice) chooses CC (live), CC (the eighty-first choice) chooses CD (live), CD (the eighty-second choice) chooses CE (live), CE (the eighty-third choice) chooses CF (live), CF (the eighty-fourth choice) chooses CG (live), CG (the eighty-fifth choice) chooses CH (live), CH (the eighty-sixth choice) chooses CI (live), CI (the eighty-seventh choice) chooses CJ (live), and CJ (the eighty-eighth choice) has CK (chosen dead) and X88 (live non-chosen); CJ's pad favors CK, the chosen dead. CJ's connect to CK fails, so CJ observes Failed on CK, applies exp(-0.1) to CK's slot, and writes the local A..CJ request back unanswered. CI observes CJ Forwarded (1.0, not Failed); CH..A observe Forwarded (1.0). The response is A..CJ with answer None; CK/.../DI and X88 are absent; X88 is not contacted. No upstream Failed occurs; only CJ observes Failed on CK. The test keeps the A..CJ Arc clones outside serve_on, snapshots the A..CJ pre-forward pads, sends one request, reads the pads after send returns, then aborts. CK is a dead address, not an engine; there is no CK clone. X88 is a live non-chosen answerer/leaf; an optional X88 clone can assert no X88 contribution and no Failed observation for X88, but the response absence is the main check. CJ's non-chosen is X88; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87. CK..DI are nominal/unstarted because CK is dead. The expected choices are B at A ... CJ at CI, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CJ's computed choice must be CK, the chosen dead forwarder, not X88. If route says X88 at CJ, the pad/fixed source is wrong. The X88 slot is not multiplied (X88 is not contacted), though normalization may rescale it; CJ's chosen/other ~exp(-0.1); CI..A ~1.0. The response is A..CJ with answer None; CK/CL/.../DI and X88 absent. The test proves the chosen Failed at CJ in a 138-choice nominal chain, the chosen-slot penalty at CJ, the live non-chosen X88 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CJ, and no answer; it does not prove a 139th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CJ (0564 covers the dead non-chosen at CJ in a 137-choice chain). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. 0563 corrected 0561's response sequence, hop count, and snapshot range; 0565 uses the correct live set A..CJ and snapshots A..CJ, not one engine beyond the live set.
- Hundred-and-ninth-choice chain with a dead non-chosen at CK: 0566 extends 0565 from a middle Failed at CJ (the eighty-eighth choice) in a 138-choice chain to a dead non-chosen at CK (the eighty-ninth choice) in a 139-choice chain. The nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ has DJ as the leaf and X1–X139 non-chosen slots; A=1 ... DJ=140, the 139th choice is at DI choosing DJ. The critical segment is BZ (the seventy-eighth choice) chooses CA (live), CA (79th) CB (live), CB (80th) CC (live), CC (81st) CD (live), CD (82nd) CE (live), CE (83rd) CF (live), CF (84th) CG (live), CG (85th) CH (live), CH (86th) CI (live), CI (87th) CJ (live), CJ (88th) CK (live), and CK (89th) has CL (chosen live) and X89 (dead non-chosen); CK's pad favors CL. CK's connect to CL succeeds, so CK relays the chosen path to DJ and the answer propagates back. X89 is never contacted and leaves no Failed observation. The response is A..DJ with the leaf answer; CL..DJ and DL..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DJ Arc clones outside serve_on, snapshots the A..DJ pre-forward pads, sends one request, reads the pads after send returns, then aborts. X89 is a dead address, not an engine; there is no X89 clone. CK's non-chosen is X89; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88. The expected choices are B at A ... DJ at DI, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CK's computed choice must be CL, not X89. If route says X89 at CK, the pad/fixed source is wrong. The X89 slot is not multiplied (X89 is not contacted), though normalization may rescale it; CK's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DJ with the leaf answer; X89 absent. The test proves the dead non-chosen at CK in a 139-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DJ contribution sequence with the leaf answer, X89 absent, CK's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CK (an 89th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CK. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. 0563 corrected 0561's response sequence, hop count, and snapshot range; 0566 uses the correct live set A..DJ and snapshots A..DJ, not one engine beyond the live set.
- Hundred-and-tenth-choice chain with a middle Failed at CK: 0567 extends 0566 from a dead non-chosen at CK (the eighty-ninth choice) in a 139-choice chain to a middle Failed at CK with a live non-chosen X89 in a 140-choice chain. The nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM has DM as the leaf and X1–X140 non-chosen slots; A=1 ... DM=141, the 140th choice is at DJ choosing DM. The critical segment is BZ (78th) CA (live), CA (79th) CB (live), CB (80th) CC (live), CC (81st) CD (live), CD (82nd) CE (live), CE (83rd) CF (live), CF (84th) CG (live), CG (85th) CH (live), CH (86th) CI (live), CI (87th) CJ (live), CJ (88th) CK (live), and CK (89th) has CL (chosen dead) and X89 (live non-chosen); CK's pad favors CL, the chosen dead. CK's connect to CL fails, so CK observes Failed on CL, applies exp(-0.1) to CL's slot, and writes the local A..CK request back unanswered. CJ observes CK Forwarded (1.0, not Failed); CI..A observe Forwarded (1.0). The response is A..CK with answer None; CL/.../DM and X89 are absent; X89 is not contacted. No upstream Failed occurs; only CK observes Failed on CL. The test keeps the A..CK Arc clones outside serve_on, snapshots the A..CK pre-forward pads, sends one request, reads the pads after send returns, then aborts. CL is a dead address, not an engine; there is no CL clone. X89 is a live non-chosen answerer/leaf; an optional X89 clone can assert no X89 contribution and no Failed observation for X89, but the response absence is the main check. CK's non-chosen is X89; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88. CL..DM are nominal/unstarted because CL is dead. The expected choices are B at A ... CK at CJ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CK's computed choice must be CL, the chosen dead forwarder, not X89. If route says X89 at CK, the pad/fixed source is wrong. The X89 slot is not multiplied (X89 is not contacted), though normalization may rescale it; CK's chosen/other ~exp(-0.1); CJ..A ~1.0. The response is A..CK with answer None; CL/CM/.../DM and X89 absent. The test proves the chosen Failed at CK in a 140-choice nominal chain, the chosen-slot penalty at CK, the live non-chosen X89 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CK, and no answer; it does not prove a 141st+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CK (0566 covers the dead non-chosen at CK in a 139-choice chain). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. 0563 corrected 0561's response sequence, hop count, and snapshot range; 0567 uses the correct live set A..CK and snapshots A..CK, not one engine beyond the live set.
- Hundred-and-eleventh-choice chain with a dead non-chosen at CL: 0568 extends 0567 from a middle Failed at CK (the eighty-ninth choice) in a 140-choice chain to a dead non-chosen at CL (the ninetieth choice) in a 141-choice chain. The nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN has DN as the leaf and X1–X141 non-chosen slots; A=1 ... DN=142, the 141st choice is at DM choosing DN. The critical segment is BZ (78th) CA (live), CA (79th) CB (live), CB (80th) CC (live), CC (81st) CD (live), CD (82nd) CE (live), CE (83rd) CF (live), CF (84th) CG (live), CG (85th) CH (live), CH (86th) CI (live), CI (87th) CJ (live), CJ (88th) CK (live), CK (89th) CL (live), and CL (90th) has CM (chosen live) and X90 (dead non-chosen); CL's pad favors CM. CL's connect to CM succeeds, so CL relays the chosen path to DN and the answer propagates back. X90 is never contacted and leaves no Failed observation. The response is A..DN with the leaf answer; CM..DN and DM..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DN Arc clones outside serve_on, snapshots the A..DN pre-forward pads, sends one request, reads the pads after send returns, then aborts. X90 is a dead address, not an engine; there is no X90 clone. CL's non-chosen is X90; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89. The expected choices are B at A ... DN at DM, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CL's computed choice must be CM, not X90. If route says X90 at CL, the pad/fixed source is wrong. The X90 slot is not multiplied (X90 is not contacted), though normalization may rescale it; CL's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DN with the leaf answer; X90 absent. The test proves the dead non-chosen at CL in a 141-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DN contribution sequence with the leaf answer, X90 absent, CL's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CL (a 90th-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CL. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. 0563 corrected 0561's response sequence, hop count, and snapshot range; 0568 uses the correct live set A..DN and snapshots A..DN, not one engine beyond the live set.
- Hundred-and-twelfth-choice chain with a middle Failed at CL: 0569 extends 0568 from a dead non-chosen at CL (the ninetieth choice) in a 141-choice chain to a middle Failed at CL with a live non-chosen X90 in a 142-choice chain. The nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO has DO as the leaf and X1–X142 non-chosen slots; A=1 ... DO=143, the 142nd choice is at DN choosing DO. The critical segment is BZ (78th) CA (live), CA (79th) CB (live), CB (80th) CC (live), CC (81st) CD (live), CD (82nd) CE (live), CE (83rd) CF (live), CF (84th) CG (live), CG (85th) CH (live), CH (86th) CI (live), CI (87th) CJ (live), CJ (88th) CK (live), CK (89th) CL (live), and CL (90th) has CM (chosen dead) and X90 (live non-chosen); CL's pad favors CM, the chosen dead. CL's connect to CM fails, so CL observes Failed on CM, applies exp(-0.1) to CM's slot, and writes the local A..CL request back unanswered. CK observes CL Forwarded (1.0, not Failed); CI..A observe Forwarded (1.0). The response is A..CL with answer None; CM/.../DO and X90 are absent; X90 is not contacted. No upstream Failed occurs; only CL observes Failed on CM. The test keeps the A..CL Arc clones outside serve_on, snapshots the A..CL pre-forward pads, sends one request, reads the pads after send returns, then aborts. CM is a dead address, not an engine; there is no CM clone. X90 is a live non-chosen answerer/leaf; an optional X90 clone can assert no X90 contribution and no Failed observation for X90, but the response absence is the main check. CL's non-chosen is X90; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89. CM..DO are nominal/unstarted because CM is dead. The expected choices are B at A ... CL at CK, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CL's computed choice must be CM, the chosen dead forwarder, not X90. If route says X90 at CL, the pad/fixed source is wrong. The X90 slot is not multiplied (X90 is not contacted), though normalization may rescale it; CL's chosen/other ~exp(-0.1); CK..A ~1.0. The response is A..CL with answer None; CM/CN/.../DO and X90 absent. The test proves the chosen Failed at CL in a 142-choice nominal chain, the chosen-slot penalty at CL, the live non-chosen X90 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CL, and no answer; it does not prove a 143rd+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CL (0568 covers the dead non-chosen at CL in a 141-choice chain). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. 0563 corrected 0561's response sequence, hop count, and snapshot range; 0569 uses the correct live set A..CL and snapshots A..CL, not one engine beyond the live set.
- Corrected 236th-choice chain with a middle Failed at IR: 0664 extends 0663's corrected 235th chain A..PU with a dead non-chosen X172 at IQ (172nd), chosen IR live, to the corrected 236th chain A..PV (237 nodes, 236th at PU -> PV), with a middle Failed at IR (173rd), chosen IS (174th) dead, and X173 (173rd) live non-chosen. IQ (172nd) chooses IR (live); IR's pad favors IS; IR's connect to IS fails, so IR observes Failed on IS, applies exp(-0.1) to IS's slot, and writes the local A..IR request back unanswered. A..HT observe Forwarded (1.0, not Failed); IS/IS's chain and X173 are absent; X173 is never contacted. Only IR observes Failed on IS. The response is A..IR with answer: None — IR is the engine that observed Failed, so IR is the endpoint and IS is absent, per the 0616 correction. The test keeps the A..PV Arc clones outside serve_on, snapshots the A..PV pre-forward pads, sends one request, reads the pads after send returns, then aborts. X173 is a dead address, not an engine; there is no X173 clone. PV is the leaf and may be started as an answerer. IR's non-chosen is X173; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163; HI's non-chosen is X164; HJ's non-chosen is X165; HK's non-chosen is X166; HL's non-chosen is X167; HM's non-chosen is X168; HN's non-chosen is X169; HO's non-chosen is X170; IP's non-chosen is X171; IQ's non-chosen is X172. The expected choices are B at A ... PV at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. IQ's computed choice must be IR, the chosen live forwarder, not X172; IR's computed choice must be IS, the chosen dead forwarder, not X173; if route says X173 at IR, pad/fixed source wrong. The X173 slot is not multiplied (X173 is not contacted), though normalization may rescale it; IR chosen/other ~exp(-0.1); IT..A ~1.0. The response is A..IR with answer: None; IS/IS's chain and X173 absent. The test proves the chosen Failed at IR (the one hundred seventy-third choice), the chosen-slot penalty at IR, the live non-chosen X173 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at IR, and no answer; it does not prove a corrected 237th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at IR. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 236th chain uses the corrected 145th–236th counts from 0572–0664.
- Corrected 235th-choice chain with a dead non-chosen at IQ: 0663 extends 0662's corrected 234th chain A..PT with a middle Failed at IP (171st), chosen IQ (172nd) dead, to the corrected 235th chain A..PU (236 nodes, 235th at PT -> PU), with a dead non-chosen X172 at IQ (172nd) and a live chosen IR (173rd). IP (171st) chooses IQ (live); IQ's pad favors IR; IQ's connect to IR succeeds, so IQ relays the chosen path to PU and the answer propagates back. X172 is never contacted and leaves no Failed observation. The response is A..PU with the leaf answer; IR..PU and IP..A observe Forwarded (1.0, not Failed); no Failed at any hop. IQ's non-chosen is X172; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163; HI's non-chosen is X164; HJ's non-chosen is X165; HK's non-chosen is X166; HL's non-chosen is X167; HM's non-chosen is X168; HN's non-chosen is X169; HO's non-chosen is X170; IP's non-chosen is X171. The expected choices are B at A ... PU at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. IP's computed choice must be IQ, the chosen live forwarder, not X171; IQ's computed choice must be IR, the chosen live forwarder, not X172; if route says X172 at IQ, pad/fixed source wrong. The X172 slot is not multiplied (X172 is not contacted), though normalization may rescale it; IQ chosen/other ~exp(0.1); IS..A ~1.0. The response is A..PU with the leaf answer; X172 absent. The test proves the dead non-chosen at IQ (the one hundred seventy-second choice), the live chosen path unaffected, no Failed observation, the full A..PU contribution sequence with the leaf answer, X172 absent, IQ chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at IQ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at IQ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 235th chain uses the corrected 145th–235th counts from 0572–0663.
- Corrected 234th-choice chain with a middle Failed at IP: 0662 extends 0661's corrected 233rd chain A..PS with a dead non-chosen X170 at HO (170th), chosen IP live, to the corrected 234th chain A..PT (235 nodes, 234th at PS -> PT), with a middle Failed at IP (171st), chosen IQ (172nd) dead, and X171 (171st) live non-chosen. HO (170th) chooses IP (live); IP's pad favors IQ; IP's connect to IQ fails, so IP observes Failed on IQ, applies exp(-0.1) to IQ's slot, and writes the local A..IP request back unanswered. A..HR observe Forwarded (1.0, not Failed); IQ/IQ's chain and X171 are absent; X171 is never contacted. Only IP observes Failed on IQ. The response is A..IP with answer: None — IP is the engine that observed Failed, so IP is the endpoint and IQ is absent, per the 0616 correction. The test keeps the A..PT Arc clones outside serve_on, snapshots the A..PT pre-forward pads, sends one request, reads the pads after send returns, then aborts. X171 is a dead address, not an engine; there is no X171 clone. PT is the leaf and may be started as an answerer. IP's non-chosen is X171; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163; HI's non-chosen is X164; HJ's non-chosen is X165; HK's non-chosen is X166; HL's non-chosen is X167; HM's non-chosen is X168; HN's non-chosen is X169; HO's non-chosen is X170. The expected choices are B at A ... PT at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HO's computed choice must be IP, the chosen live forwarder, not X170; IP's computed choice must be IQ, the chosen dead forwarder, not X171; if route says X171 at IP, pad/fixed source wrong. The X171 slot is not multiplied (X171 is not contacted), though normalization may rescale it; IP chosen/other ~exp(-0.1); IR..A ~1.0. The response is A..IP with answer: None; IQ/IQ's chain and X171 absent. The test proves the chosen Failed at IP (the one hundred seventy-first choice), the chosen-slot penalty at IP, the live non-chosen X171 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at IP, and no answer; it does not prove a corrected 235th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at IP. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 234th chain uses the corrected 145th–234th counts from 0572–0662.
- Corrected 233rd-choice chain with a dead non-chosen at HO: 0661 extends 0660's corrected 232nd chain A..PR with a middle Failed at HN (169th), chosen HO (170th) dead, to the corrected 233rd chain A..PS (234 nodes, 233rd at PR -> PS), with a dead non-chosen X170 at HO (170th) and a live chosen IP (171st). HN (169th) chooses HO (live); HO's pad favors IP; HO's connect to IP succeeds, so HO relays the chosen path to PS and the answer propagates back. X170 is never contacted and leaves no Failed observation. The response is A..PS with the leaf answer; IP..PS and HN..A observe Forwarded (1.0, not Failed); no Failed at any hop. HO's non-chosen is X170; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163; HI's non-chosen is X164; HJ's non-chosen is X165; HK's non-chosen is X166; HL's non-chosen is X167; HM's non-chosen is X168; HN's non-chosen is X169. The expected choices are B at A ... PS at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HN's computed choice must be HO, the chosen live forwarder, not X169; HO's computed choice must be IP, the chosen live forwarder, not X170; if route says X170 at HO, pad/fixed source wrong. The X170 slot is not multiplied (X170 is not contacted), though normalization may rescale it; HO chosen/other ~exp(0.1); IQ..A ~1.0. The response is A..PS with the leaf answer; X170 absent. The test proves the dead non-chosen at HO (the one hundred seventieth choice), the live chosen path unaffected, no Failed observation, the full A..PS contribution sequence with the leaf answer, X170 absent, HO chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at HO, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at HO. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 233rd chain uses the corrected 145th–233rd counts from 0572–0661.
- Corrected 232nd-choice chain with a middle Failed at HN: 0660 extends 0659's corrected 231st chain A..PQ with a dead non-chosen X168 at HM (168th), chosen HN live, to the corrected 232nd chain A..PR (233 nodes, 232nd at PQ -> PR), with a middle Failed at HN (169th), chosen HO (170th) dead, and X169 (169th) live non-chosen. HM (168th) chooses HN (live); HN's pad favors HO; HN's connect to HO fails, so HN observes Failed on HO, applies exp(-0.1) to HO's slot, and writes the local A..HN request back unanswered. A..IO observe Forwarded (1.0, not Failed); HO/HO's chain and X169 are absent; X169 is never contacted. Only HN observes Failed on HO. The response is A..HN with answer: None — HN is the engine that observed Failed, so HN is the endpoint and HO is absent, per the 0616 correction. The test keeps the A..PR Arc clones outside serve_on, snapshots the A..PR pre-forward pads, sends one request, reads the pads after send returns, then aborts. X169 is a dead address, not an engine; there is no X169 clone. PR is the leaf and may be started as an answerer. HN's non-chosen is X169; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163; HI's non-chosen is X164; HJ's non-chosen is X165; HK's non-chosen is X166; HL's non-chosen is X167; HM's non-chosen is X168. The expected choices are B at A ... PR at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HM's computed choice must be HN, the chosen live forwarder, not X168; HN's computed choice must be HO, the chosen dead forwarder, not X169; if route says X169 at HN, pad/fixed source wrong. The X169 slot is not multiplied (X169 is not contacted), though normalization may rescale it; HN chosen/other ~exp(-0.1); IP..A ~1.0. The response is A..HN with answer: None; HO/HO's chain and X169 absent. The test proves the chosen Failed at HN (the one hundred sixty-ninth choice), the chosen-slot penalty at HN, the live non-chosen X169 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at HN, and no answer; it does not prove a corrected 233rd+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at HN. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 232nd chain uses the corrected 145th–232nd counts from 0572–0660.
- Corrected 231st-choice chain with a dead non-chosen at HM: 0659 extends 0658's corrected 230th chain A..PP with a middle Failed at HL (167th), chosen HM (168th) dead, to the corrected 231st chain A..PQ (232 nodes, 231st at PP -> PQ), with a dead non-chosen X168 at HM (168th) and a live chosen HN (169th). HL (167th) chooses HM (live); HM's pad favors HN; HM's connect to HN succeeds, so HM relays the chosen path to PQ and the answer propagates back. X168 is never contacted and leaves no Failed observation. The response is A..PQ with the leaf answer; HN..PQ and HL..A observe Forwarded (1.0, not Failed); no Failed at any hop. HM's non-chosen is X168; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163; HI's non-chosen is X164; HJ's non-chosen is X165; HK's non-chosen is X166; HL's non-chosen is X167. The expected choices are B at A ... PQ at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HL's computed choice must be HM, the chosen live forwarder, not X167; HM's computed choice must be HN, the chosen live forwarder, not X168; if route says X168 at HM, pad/fixed source wrong. The X168 slot is not multiplied (X168 is not contacted), though normalization may rescale it; HM chosen/other ~exp(0.1); IO..A ~1.0. The response is A..PQ with the leaf answer; X168 absent. The test proves the dead non-chosen at HM (the one hundred sixty-eighth choice), the live chosen path unaffected, no Failed observation, the full A..PQ contribution sequence with the leaf answer, X168 absent, HM chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at HM, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at HM. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 231st chain uses the corrected 145th–231st counts from 0572–0659.
- Corrected 230th-choice chain with a middle Failed at HL: 0658 extends 0657's corrected 229th chain A..PO with a dead non-chosen X166 at HK (166th), chosen HL live, to the corrected 230th chain A..PP (231 nodes, 230th at PO -> PP), with a middle Failed at HL (167th), chosen HM (168th) dead, and X167 (167th) live non-chosen. HK (166th) chooses HL (live); HL's pad favors HM; HL's connect to HM fails, so HL observes Failed on HM, applies exp(-0.1) to HM's slot, and writes the local A..HL request back unanswered. A..IL observe Forwarded (1.0, not Failed); HM/HM's chain and X167 are absent; X167 is never contacted. Only HL observes Failed on HM. The response is A..HL with answer: None — HL is the engine that observed Failed, so HL is the endpoint and HM is absent, per the 0616 correction. The test keeps the A..PP Arc clones outside serve_on, snapshots the A..PP pre-forward pads, sends one request, reads the pads after send returns, then aborts. X167 is a dead address, not an engine; there is no X167 clone. PP is the leaf and may be started as an answerer. HL's non-chosen is X167; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163; HI's non-chosen is X164; HJ's non-chosen is X165; HK's non-chosen is X166. The expected choices are B at A ... PP at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HK's computed choice must be HL, the chosen live forwarder, not X166; HL's computed choice must be HM, the chosen dead forwarder, not X167; if route says X167 at HL, pad/fixed source wrong. The X167 slot is not multiplied (X167 is not contacted), though normalization may rescale it; HL chosen/other ~exp(-0.1); IM..A ~1.0. The response is A..HL with answer: None; HM/HM's chain and X167 absent. The test proves the chosen Failed at HL (the one hundred sixty-seventh choice), the chosen-slot penalty at HL, the live non-chosen X167 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at HL, and no answer; it does not prove a corrected 231st+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at HL. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 230th chain uses the corrected 145th–230th counts from 0572–0658.
- Corrected 229th-choice chain with a dead non-chosen at HK: 0657 extends 0656's corrected 228th chain A..PN with a middle Failed at HJ (165th), chosen HK (166th) dead, to the corrected 229th chain A..PO (230 nodes, 229th at PN -> PO), with a dead non-chosen X166 at HK (166th) and a live chosen HL (167th). HJ (165th) chooses HK (live); HK's pad favors HL; HK's connect to HL succeeds, so HK relays the chosen path to PO and the answer propagates back. X166 is never contacted and leaves no Failed observation. The response is A..PO with the leaf answer; HL..PO and HJ..A observe Forwarded (1.0, not Failed); no Failed at any hop. The response ends at the leaf PO, not at a dead chosen next. HK's non-chosen is X166; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163; HI's non-chosen is X164; HJ's non-chosen is X165. The expected choices are B at A ... PO at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HJ's computed choice must be HK, the chosen live forwarder, not X165; HK's computed choice must be HL, the chosen live forwarder, not X166; if route says X166 at HK, pad/fixed source wrong. The X166 slot is not multiplied (X166 is not contacted), though normalization may rescale it; HK chosen/other ~exp(0.1); IL..A ~1.0. The response is A..PO with the leaf answer; X166 absent. The test proves the dead non-chosen at HK (the one hundred sixty-sixth choice), the live chosen path unaffected, no Failed observation, the full A..PO contribution sequence with the leaf answer, X166 absent, HK chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at HK, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at HK. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 229th chain uses the corrected 145th–229th counts from 0572–0657.
- Corrected 228th-choice chain with a middle Failed at HJ: 0656 extends 0655's corrected 227th chain A..PM with a dead non-chosen X164 at HI (164th), chosen HJ live, to the corrected 228th chain A..PN (229 nodes, 228th at PM -> PN), with a middle Failed at HJ (165th), chosen HK (166th) dead, and X165 (165th) live non-chosen. HI (164th) chooses HJ (live); HJ's pad favors HK; HJ's connect to HK fails, so HJ observes Failed on HK, applies exp(-0.1) to HK's slot, and writes the local A..HJ request back unanswered. A..GF observe Forwarded (1.0, not Failed); HK/HK's chain and X165 are absent; X165 is never contacted. Only HJ observes Failed on HK. The response is A..HJ with answer: None — HJ is the engine that observed Failed, so HJ is the endpoint and HK is absent, per the 0616 correction. The test keeps the A..PN Arc clones outside serve_on, snapshots the A..PN pre-forward pads, sends one request, reads the pads after send returns, then aborts. X165 is a dead address, not an engine; there is no X165 clone. PN is the leaf and may be started as an answerer. HJ's non-chosen is X165; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163; HI's non-chosen is X164. The expected choices are B at A ... PN at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HI's computed choice must be HJ, the chosen live forwarder, not X164; HJ's computed choice must be HK, the chosen dead forwarder, not X165; if route says X165 at HJ, pad/fixed source wrong. The X165 slot is not multiplied (X165 is not contacted), though normalization may rescale it; HJ chosen/other ~exp(-0.1); IK..A ~1.0. The response is A..HJ with answer: None; HK/HK's chain and X165 absent. The test proves the chosen Failed at HJ (the one hundred sixty-fifth choice), the chosen-slot penalty at HJ, the live non-chosen X165 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at HJ, and no answer; it does not prove a corrected 229th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at HJ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 228th chain uses the corrected 145th–228th counts from 0572–0656.
- Corrected 227th-choice chain with a dead non-chosen at HI: 0655 extends 0654's corrected 226th chain A..PL with a middle Failed at HG (163rd), chosen HI dead, live X163, to the corrected 227th chain A..PM (228 nodes, 227th at PL -> PM), with a dead non-chosen X164 at HI (164th), chosen HJ (165th) live. HG (163rd) chooses HI (live); HI's pad favors HJ; HI's connect to HJ succeeds, so HI relays the chosen path to PM and the answer propagates back. X164 is never contacted and leaves no Failed observation. HJ..PM and HI..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A..PM with the leaf answer; X164 is not in the contributions. The test keeps the A..PM Arc clones outside serve_on, snapshots the A..PM pre-forward pads, sends one request, reads the pads after send returns, then aborts. X164 is a dead address, not an engine; there is no X164 clone. PM is the leaf and may be started as an answerer. HI's non-chosen is X164; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162; HG's non-chosen is X163. The expected choices are B at A ... PM at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HG's computed choice must be HI, the chosen live forwarder, not X163; HI's computed choice must be HJ, the chosen live forwarder, not X164; if route says X164 at HI, pad/fixed source wrong. The X164 slot is not multiplied (X164 is not contacted), though normalization may rescale it; HI chosen/other ~exp(0.1); II..A ~1.0. The response is A..PM with the leaf answer; X164 absent. The test proves the dead non-chosen at HI (the one hundred sixty-fourth choice), the live chosen path unaffected, no Failed observation, the full A..PM contribution sequence with the leaf answer, X164 absent, HI chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at HI, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at HI. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 227th chain uses the corrected 145th–227th counts from 0572–0655.
- Corrected 226th-choice chain with a middle Failed at HG: 0654 extends 0653's corrected 225th chain A..PK with a dead non-chosen X162 at HF (162nd), chosen HG live, to the corrected 226th chain A..PL (227 nodes, 226th at PK -> PL), with a middle Failed at HG (163rd), chosen HI (164th) dead, and X163 (163rd) live non-chosen. HF (162nd) chooses HG (live); HG's pad favors HI; HG's connect to HI fails, so HG observes Failed on HI, applies exp(-0.1) to HI's slot, and writes the local A..HG request back unanswered. A..GF observe Forwarded (1.0, not Failed); HI/HI's chain and X163 are absent; X163 is never contacted. Only HG observes Failed on HI. The response is A..HG with answer: None — HG is the engine that observed Failed, so HG is the endpoint and HI is absent, per the 0616 correction. The test keeps the A..PL Arc clones outside serve_on, snapshots the A..PL pre-forward pads, sends one request, reads the pads after send returns, then aborts. X163 is a dead address, not an engine; there is no X163 clone. PL is the leaf and may be started as an answerer. HG's non-chosen is X163; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161; HF's non-chosen is X162. The expected choices are B at A ... PL at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HF's computed choice must be HG, the chosen live forwarder, not X162; HG's computed choice must be HI, the chosen dead forwarder, not X163; if route says X163 at HG, pad/fixed source wrong. The X163 slot is not multiplied (X163 is not contacted), though normalization may rescale it; HG chosen/other ~exp(-0.1); II..A ~1.0. The response is A..HG with answer: None; HI/HI's chain and X163 absent. The test proves the chosen Failed at HG (the one hundred sixty-third choice), the chosen-slot penalty at HG, the live non-chosen X163 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at HG, and no answer; it does not prove a corrected 227th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at HG. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 226th chain uses the corrected 145th–226th counts from 0572–0654.
- Corrected 225th-choice chain with a dead non-chosen at HF: 0653 extends 0652's corrected 224th chain A..PJ with a middle Failed at HE (161st), chosen HF dead, live X161, to the corrected 225th chain A..PK (226 nodes, 225th at PJ -> PK), with a dead non-chosen X162 at HF (162nd), chosen HG (163rd) live. HE (161st) chooses HF (live); HF's pad favors HG; HF's connect to HG succeeds, so HF relays the chosen path to PK and the answer propagates back. X162 is never contacted and leaves no Failed observation. HG..PK and HE..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A..PK with the leaf answer; X162 is not in the contributions. The test keeps the A..PK Arc clones outside serve_on, snapshots the A..PK pre-forward pads, sends one request, reads the pads after send returns, then aborts. X162 is a dead address, not an engine; there is no X162 clone. PK is the leaf and may be started as an answerer. HF's non-chosen is X162; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160; HE's non-chosen is X161. The expected choices are B at A ... PK at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HE's computed choice must be HF, the chosen live forwarder, not X161; HF's computed choice must be HG, the chosen live forwarder, not X162; if route says X162 at HF, pad/fixed source wrong. The X162 slot is not multiplied (X162 is not contacted), though normalization may rescale it; HF chosen/other ~exp(0.1); IG..A ~1.0. The response is A..PK with the leaf answer; X162 absent. The test proves the dead non-chosen at HF (the one hundred sixty-second choice), the live chosen path unaffected, no Failed observation, the full A..PK contribution sequence with the leaf answer, X162 absent, HF chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at HF, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at HF. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 225th chain uses the corrected 145th–225th counts from 0572–0653.
- Corrected 224th-choice chain with a middle Failed at HE: 0652 extends 0651's corrected 223rd chain A..PI with a dead non-chosen X160 at HD (160th), chosen HE live, to the corrected 224th chain A..PJ (225 nodes, 224th at PI -> PJ), with a middle Failed at HE (161st), chosen HF (162nd) dead, and X161 (161st) live non-chosen. HD (160th) chooses HE (live); HE's pad favors HF; HE's connect to HF fails, so HE observes Failed on HF, applies exp(-0.1) to HF's slot, and writes the local A..HE request back unanswered. A..GF observe Forwarded (1.0, not Failed); HF/HF's chain and X161 are absent; X161 is never contacted. Only HE observes Failed on HF. The response is A..HE with answer: None — HE is the engine that observed Failed, so HE is the endpoint and HF is absent, per the 0616 correction. The test keeps the A..PJ Arc clones outside serve_on, snapshots the A..PJ pre-forward pads, sends one request, reads the pads after send returns, then aborts. X161 is a dead address, not an engine; there is no X161 clone. PJ is the leaf and may be started as an answerer. HE's non-chosen is X161; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159; HD's non-chosen is X160. The expected choices are B at A ... PJ at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HD's computed choice must be HE, the chosen live forwarder, not X160; HE's computed choice must be HF, the chosen dead forwarder, not X161; if route says X161 at HE, pad/fixed source wrong. The X161 slot is not multiplied (X161 is not contacted), though normalization may rescale it; HE chosen/other ~exp(-0.1); IG..A ~1.0. The response is A..HE with answer: None; HF/HF's chain and X161 absent. The test proves the chosen Failed at HE (the one hundred sixty-first choice), the chosen-slot penalty at HE, the live non-chosen X161 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at HE, and no answer; it does not prove a corrected 225th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at HE. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 224th chain uses the corrected 145th–224th counts from 0572–0652.
- Corrected 223rd-choice chain with a dead non-chosen at HD: 0651 extends 0650's corrected 222nd chain A..OO with a middle Failed at HC (159th), chosen HD dead, live X159, to the corrected 223rd chain A..PI (224 nodes, 223rd at OO -> PI), with a dead non-chosen X160 at HD (160th), chosen HE (161st) live. HC (159th) chooses HD (live); HD's pad favors HE; HD's connect to HE succeeds, so HD relays the chosen path to PI and the answer propagates back. X160 is never contacted and leaves no Failed observation. HE..PI and HD..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A..PI with the leaf answer; X160 is not in the contributions. The test keeps the A..PI Arc clones outside serve_on, snapshots the A..PI pre-forward pads, sends one request, reads the pads after send returns, then aborts. X160 is a dead address, not an engine; there is no X160 clone. PI is the leaf and may be started as an answerer. HD's non-chosen is X160; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158; HC's non-chosen is X159. The expected choices are B at A ... PI at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. HC's computed choice must be HD, the chosen live forwarder, not X159; HD's computed choice must be HE, the chosen live forwarder, not X160; if route says X160 at HD, pad/fixed source wrong. The X160 slot is not multiplied (X160 is not contacted), though normalization may rescale it; HD chosen/other ~exp(0.1); GC..A ~1.0. The response is A..PI with the leaf answer; X160 absent. The test proves the dead non-chosen at HD (the one hundred sixtieth choice), the live chosen path unaffected, no Failed observation, the full A..PI contribution sequence with the leaf answer, X160 absent, HD chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at HD, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at HD. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 223rd chain uses the corrected 145th–223rd counts from 0572–0651.
- Corrected 222nd-choice chain with a middle Failed at HC: 0650 extends 0649's corrected 221st chain A..NN with a dead non-chosen X158 at GB (158th), chosen HC live, to the corrected 222nd chain A..OO (223 nodes, 222nd at NN -> OO), with a middle Failed at HC (159th), chosen HD (160th) dead, and X159 (159th) live non-chosen. GB (158th) chooses HC (live); HC's pad favors HD; HC's connect to HD fails, so HC observes Failed on HD, applies exp(-0.1) to HD's slot, and writes the local A..HC request back unanswered. A..GF observe Forwarded (1.0, not Failed); HD/HD's chain and X159 are absent; X159 is never contacted. Only HC observes Failed on HD. The response is A..HC with answer: None — HC is the engine that observed Failed, so HC is the endpoint and HD is absent, per the 0616 correction. The test keeps the A..OO Arc clones outside serve_on, snapshots the A..OO pre-forward pads, sends one request, reads the pads after send returns, then aborts. X159 is a dead address, not an engine; there is no X159 clone. OO is the leaf and may be started as an answerer. HC's non-chosen is X159; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157; GB's non-chosen is X158. The expected choices are B at A ... OO at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. GB's computed choice must be HC, the chosen live forwarder, not X158; HC's computed choice must be HD, the chosen dead forwarder, not X159; if route says X159 at HC, pad/fixed source wrong. The X159 slot is not multiplied (X159 is not contacted), though normalization may rescale it; HC chosen/other ~exp(-0.1); A..GF ~1.0. The response is A..HC with answer: None; HD/HD's chain and X159 absent. The test proves the chosen Failed at HC (the one hundred fifty-ninth choice), the chosen-slot penalty at HC, the live non-chosen X159 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at HC, and no answer; it does not prove a corrected 223rd+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at HC. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 222nd chain uses the corrected 145th–222nd counts from 0572–0650.
- Corrected 221st-choice chain with a dead non-chosen at GB: 0649 extends 0648's corrected 220th chain A..MM with a middle Failed at GA (157th), chosen GB dead, live X157, to the corrected 221st chain A..NN (222 nodes, 221st at MM -> NN), with a dead non-chosen X158 at GB (158th), chosen HC (159th) live. GA (157th) chooses GB (live); GB's pad favors HC; GB's connect to HC succeeds, so GB relays the chosen path to NN and the answer propagates back. X158 is never contacted and leaves no Failed observation. HC..NN and GB..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A..NN with the leaf answer; X158 is not in the contributions. The test keeps the A..NN Arc clones outside serve_on, snapshots the A..NN pre-forward pads, sends one request, reads the pads after send returns, then aborts. X158 is a dead address, not an engine; there is no X158 clone. NN is the leaf and may be started as an answerer. GB's non-chosen is X158; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156; GA's non-chosen is X157. The expected choices are B at A ... NN at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. GA's computed choice must be GB, the chosen live forwarder, not X157; GB's computed choice must be HC, the chosen live forwarder, not X158; if route says X158 at GB, pad/fixed source wrong. The X158 slot is not multiplied (X158 is not contacted), though normalization may rescale it; GB chosen/other ~exp(0.1); GA..A ~1.0. The response is A..NN with the leaf answer; X158 absent. The test proves the dead non-chosen at GB (the one hundred fifty-eighth choice), the live chosen path unaffected, no Failed observation, the full A..NN contribution sequence with the leaf answer, X158 absent, GB chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at GB, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at GB. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 221st chain uses the corrected 145th–221st counts from 0572–0649.
- Corrected 220th-choice chain with a middle Failed at GA: 0648 extends 0647's corrected 219th chain A..LL with a dead non-chosen X156 at FZ (156th), chosen GA live, to the corrected 220th chain A..MM (221 nodes, 220th at LL -> MM), with a middle Failed at GA (157th), chosen GB (158th) dead, and X157 (157th) live non-chosen. FZ (156th) chooses GA (live); GA's pad favors GB; GA's connect to GB fails, so GA observes Failed on GB, applies exp(-0.1) to GB's slot, and writes the local A..GA request back unanswered. A..FZ observe Forwarded (1.0, not Failed); GB/GB's chain and X157 are absent; X157 is never contacted. Only GA observes Failed on GB. The response is A..GA with answer: None — GA is the engine that observed Failed, so GA is the endpoint and GB is absent, per the 0616 correction. The test keeps the A..GA Arc clones outside serve_on, snapshots the A..GA pre-forward pads, sends one request, reads the pads after send returns, then aborts. GB is a dead address, not an engine; there is no GB clone. The nominal tail HC..MM are live engines in the topology but are never reached through the dead GB; they are not in the response and are not contacted. MM is the leaf and may be started as an answerer. GA's non-chosen is X157; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155; FZ's non-chosen is X156. The expected choices are B at A ... MM at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. GA's computed choice must be GB, the chosen dead forwarder, not X157; if route says X157 at GA, pad/fixed source wrong. The GB slot is not multiplied (GB is not contacted), though normalization may rescale it; GA chosen/other ~exp(-0.1); A..FZ ~1.0. The response is A..GA with answer: None; GB/GB's chain and X157 absent. The test proves the chosen Failed at GA (the one hundred fifty-seventh choice), the chosen-slot penalty at GA, the live non-chosen X157 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at GA, and no answer; it does not prove a corrected 221st+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at GA. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 220th chain uses the corrected 145th–220th counts from 0572–0648.
- Corrected 219th-choice chain with a dead non-chosen at FZ: 0647 extends 0646's corrected 218th chain A..KK with a middle Failed at FY (155th), chosen FZ dead, live X155, to the corrected 219th chain A..LL (220 nodes, 219th at KK -> LL), with a dead non-chosen X156 at FZ (156th), chosen GA (157th) live. FY (155th) chooses FZ (live); FZ's pad favors GA; FZ's connect to GA succeeds, so FZ relays the chosen path to LL and the answer propagates back. X156 is never contacted and leaves no Failed observation. GA..LL and FZ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A..LL with the leaf answer; X156 is not in the contributions. The test keeps the A..LL Arc clones outside serve_on, snapshots the A..LL pre-forward pads, sends one request, reads the pads after send returns, then aborts. X156 is a dead address, not an engine; there is no X156 clone. LL is the leaf and may be started as an answerer. FZ's non-chosen is X156; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154; FY's non-chosen is X155. The expected choices are B at A ... LL at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FZ's computed choice must be GA, the chosen live forwarder, not X156; if route says X156 at FZ, pad/fixed source wrong. The X156 slot is not multiplied (X156 is not contacted), though normalization may rescale it; FZ chosen/other ~exp(0.1); FY..A ~1.0. The response is A..LL with the leaf answer; X156 absent. The test proves the dead non-chosen at FZ (the one hundred fifty-sixth choice), the live chosen path unaffected, no Failed observation, the full A..LL contribution sequence with the leaf answer, X156 absent, FZ chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at FZ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at FZ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 219th chain uses the corrected 145th–219th counts from 0572–0647.
- Corrected 218th-choice chain with a middle Failed at FY: 0646 extends 0645's corrected 217th chain A..JJ with a dead non-chosen X154 at FX (154th), chosen FY live, to the corrected 218th chain A..KK (219 nodes, 218th at JJ -> KK), with a middle Failed at FY (155th), chosen FZ (156th) dead, and X155 (155th) live non-chosen. FX (154th) chooses FY (live); FY's pad favors FZ; FY's connect to FZ fails, so FY observes Failed on FZ, applies exp(-0.1) to FZ's slot, and writes the local A..FY request back unanswered. A..FW observe Forwarded (1.0, not Failed); FZ/FZ's chain and X155 are absent; X155 is never contacted. Only FY observes Failed on FZ. The response is A..FY with answer: None — FY is the engine that observed Failed, so FY is the endpoint and FZ is absent, per the 0616 correction. The test keeps the A..FY Arc clones outside serve_on, snapshots the A..FY pre-forward pads, sends one request, reads the pads after send returns, then aborts. FZ is a dead address, not an engine; there is no FZ clone. The nominal tail GA..KK are live engines in the topology but are never reached through the dead FZ; they are not in the response and are not contacted. KK is the leaf and may be started as an answerer. FY's non-chosen is X155; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153; FX's non-chosen is X154. The expected choices are B at A ... KK at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FY's computed choice must be FZ, the chosen dead forwarder, not X155; if route says X155 at FY, pad/fixed source wrong. The FZ slot is not multiplied (FZ is not contacted), though normalization may rescale it; FY chosen/other ~exp(-0.1); A..FW ~1.0. The response is A..FY with answer: None; FZ/FZ's chain and X155 absent. The test proves the chosen Failed at FY (the one hundred fifty-fifth choice), the chosen-slot penalty at FY, the live non-chosen X155 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at FY, and no answer; it does not prove a corrected 219th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at FY. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 218th chain uses the corrected 145th–218th counts from 0572–0646.
- Corrected 217th-choice chain with a dead non-chosen at FX: 0645 extends 0644's corrected 216th chain A..II with a middle Failed at FW (153rd), chosen FX dead, live X153, to the corrected 217th chain A..JJ (218 nodes, 217th at II -> JJ), with a dead non-chosen X154 at FX (154th), chosen FY (155th) live. FW (153rd) chooses FX (live); FX's pad favors FY; FX's connect to FY succeeds, so FX relays the chosen path to JJ and the answer propagates back. X154 is never contacted and leaves no Failed observation. FY..JJ and FX..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A..JJ with the leaf answer; X154 is not in the contributions. The test keeps the A..JJ Arc clones outside serve_on, snapshots the A..JJ pre-forward pads, sends one request, reads the pads after send returns, then aborts. X154 is a dead address, not an engine; there is no X154 clone. JJ is the leaf and may be started as an answerer. FX's non-chosen is X154; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152; FW's non-chosen is X153. The expected choices are B at A ... JJ at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FX's computed choice must be FY, the chosen live forwarder, not X154; if route says X154 at FX, pad/fixed source wrong. The X154 slot is not multiplied (X154 is not contacted), though normalization may rescale it; FX chosen/other ~exp(0.1); FW..A ~1.0. The response is A..JJ with the leaf answer; X154 absent. The test proves the dead non-chosen at FX (the one hundred fifty-fourth choice), the live chosen path unaffected, no Failed observation, the full A..JJ contribution sequence with the leaf answer, X154 absent, FX chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at FX, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at FX. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 217th chain uses the corrected 145th–217th counts from 0572–0645.
- Corrected 216th-choice chain with a middle Failed at FW: 0644 extends 0643's corrected 215th chain A..HH with a dead non-chosen X152 at FV (152nd), chosen FW live, to the corrected 216th chain A..II (217 nodes, 216th at HH -> II), with a middle Failed at FW (153rd), chosen FX (154th) dead, and X153 (153rd) live non-chosen. FV (152nd) chooses FW (live); FW's pad favors FX; FW's connect to FX fails, so FW observes Failed on FX, applies exp(-0.1) to FX's slot, and writes the local A..FW request back unanswered. A..FU observe Forwarded (1.0, not Failed); FX/FX's chain and X153 are absent; X153 is never contacted. Only FW observes Failed on FX. The response is A..FW with answer: None — FW is the engine that observed Failed, so FW is the endpoint and FX is absent, per the 0616 correction. The test keeps the A..FW Arc clones outside serve_on, snapshots the A..FW pre-forward pads, sends one request, reads the pads after send returns, then aborts. FX is a dead address, not an engine; there is no FX clone. The nominal tail FY..II are live engines in the topology but are never reached through the dead FX; they are not in the response and are not contacted. II is the leaf and may be started as an answerer. FW's non-chosen is X153; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151; FV's non-chosen is X152. The expected choices are B at A ... II at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FW's computed choice must be FX, the chosen dead forwarder, not X153; if route says X153 at FW, pad/fixed source wrong. The FX slot is not multiplied (FX is not contacted), though normalization may rescale it; FW chosen/other ~exp(-0.1); A..FU ~1.0. The response is A..FW with answer: None; FX/FX's chain and X153 absent. The test proves the chosen Failed at FW (the one hundred fifty-third choice), the chosen-slot penalty at FW, the live non-chosen X153 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at FW, and no answer; it does not prove a corrected 217th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at FW. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 216th chain uses the corrected 145th–216th counts from 0572–0644.
- Corrected 215th-choice chain with a dead non-chosen at FV: 0643 extends 0642's corrected 214th chain A..HG with a middle Failed at FU (151st), chosen FV dead, live X151, to the corrected 215th chain A..HH (216 nodes, 215th at HG -> HH), with a dead non-chosen X152 at FV (152nd), chosen FW (153rd) live. FU (151st) chooses FV (live); FV's pad favors FW; FV's connect to FW succeeds, so FV relays the chosen path to HH and the answer propagates back. X152 is never contacted and leaves no Failed observation. FW..HH and FV..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A..HH with the leaf answer; X152 is not in the contributions. The test keeps the A..HH Arc clones outside serve_on, snapshots the A..HH pre-forward pads, sends one request, reads the pads after send returns, then aborts. X152 is a dead address, not an engine; there is no X152 clone. HH is the leaf and may be started as an answerer. FV's non-chosen is X152; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150; FU's non-chosen is X151. The expected choices are B at A ... HH at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FV's computed choice must be FW, the chosen live forwarder, not X152; if route says X152 at FV, pad/fixed source wrong. The X152 slot is not multiplied (X152 is not contacted), though normalization may rescale it; FV chosen/other ~exp(0.1); FU..A ~1.0. The response is A..HH with the leaf answer; X152 absent. The test proves the dead non-chosen at FV (the one hundred fifty-second choice), the live chosen path unaffected, no Failed observation, the full A..HH contribution sequence with the leaf answer, X152 absent, FV chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at FV, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at FV. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 215th chain uses the corrected 145th–215th counts from 0572–0643.
- Corrected 214th-choice chain with a middle Failed at FU: 0642 extends 0641's corrected 213th chain A..HF with a dead non-chosen X150 at FT (150th), chosen FU live, to the corrected 214th chain A..HG (215 nodes, 214th at HF -> HG), with a middle Failed at FU (151st), chosen FV (152nd) dead, and X151 (151st) live non-chosen. FT (150th) chooses FU (live); FU's pad favors FV; FU's connect to FV fails, so FU observes Failed on FV, applies exp(-0.1) to FV's slot, and writes the local A..FU request back unanswered. A..FT observe Forwarded (1.0, not Failed); FV/FV's chain and X151 are absent; X151 is never contacted. Only FU observes Failed on FV. The response is A..FU with answer: None — FU is the engine that observed Failed, so FU is the endpoint and FV is absent, per the 0616 correction. The test keeps the A..FU Arc clones outside serve_on, snapshots the A..FU pre-forward pads, sends one request, reads the pads after send returns, then aborts. FV is a dead address, not an engine; there is no FV clone. The nominal tail FW..HG are live engines in the topology but are never reached through the dead FV; they are not in the response and are not contacted. HG is the leaf and may be started as an answerer. FU's non-chosen is X151; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149; FT's non-chosen is X150. The expected choices are B at A ... HG at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FU's computed choice must be FV, the chosen dead forwarder, not X151; if route says X151 at FU, pad/fixed source wrong. The FV slot is not multiplied (FV is not contacted), though normalization may rescale it; FU chosen/other ~exp(-0.1); A..FT ~1.0. The response is A..FU with answer: None; FV/FV's chain and X151 absent. The test proves the chosen Failed at FU (the one hundred fifty-first choice), the chosen-slot penalty at FU, the live non-chosen X151 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at FU, and no answer; it does not prove a corrected 215th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at FU. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 214th chain uses the corrected 145th–214th counts from 0572–0642.
- Corrected 213th-choice chain with a dead non-chosen at FT: 0641 extends 0640's corrected 212th chain A..HE with a middle Failed at FS (149th), chosen FT dead, live X149, to the corrected 213th chain A..HF (214 nodes, 213th at HE -> HF), with a dead non-chosen X150 at FT (150th), chosen FU (151st) live. FS (149th) chooses FT (live); FT's pad favors FU; FT's connect to FU succeeds, so FT relays the chosen path to HF and the answer propagates back. X150 is never contacted and leaves no Failed observation. FU..HF and FT..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The response is A..HF with the leaf answer; X150 is not in the contributions. The test keeps the A..HF Arc clones outside serve_on, snapshots the A..HF pre-forward pads, sends one request, reads the pads after send returns, then aborts. X150 is a dead address, not an engine; there is no X150 clone. HF is the leaf and may be started as an answerer. FT's non-chosen is X150; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148; FS's non-chosen is X149. The expected choices are B at A ... HF at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FT's computed choice must be FU, the chosen live forwarder, not X150; if route says X150 at FT, pad/fixed source wrong. The X150 slot is not multiplied (X150 is not contacted), though normalization may rescale it; FT chosen/other ~exp(0.1); FS..A ~1.0. The response is A..HF with the leaf answer; X150 absent. The test proves the dead non-chosen at FT (the one hundred fiftieth choice), the live chosen path unaffected, no Failed observation, the full A..HF contribution sequence with the leaf answer, X150 absent, FT chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at FT, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at FT. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 213th chain uses the corrected 145th–213th counts from 0572–0641.
- Corrected 212th-choice chain with a middle Failed at FS: 0640 extends 0639's corrected 211th chain A..HD with a dead non-chosen X148 at FR (148th), chosen FS live, to the corrected 212th chain A..HE (213 nodes, 212th at HD -> HE), with a middle Failed at FS (149th), chosen FT (150th) dead, and X149 (149th) live non-chosen. FR (148th) chooses FS (live); FS's pad favors FT; FS's connect to FT fails, so FS observes Failed on FT, applies exp(-0.1) to FT's slot, and writes the local A..FS request back unanswered. A..FR observe Forwarded (1.0, not Failed); FT/FU/.../HE and X149 are absent; X149 is never contacted. Only FS observes Failed on FT. The response is A..FT with answer: None — FS is the engine that observed Failed, so FS is the endpoint and FT is absent, per the 0616 correction. The test keeps the A..FS Arc clones outside serve_on, snapshots the A..FS pre-forward pads, sends one request, reads the pads after send returns, then aborts. FT is a dead address, not an engine; there is no FT clone. The nominal tail FU..HE are live engines in the topology but are never reached through the dead FT; they are not in the response and are not contacted. HE is the leaf and may be started as an answerer. FS's non-chosen is X149; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147; FR's non-chosen is X148. The expected choices are B at A ... FT at FS, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FS's computed choice must be FT, the chosen dead forwarder, not X149; if route says X149 at FS, pad/fixed source wrong. The FT slot is not multiplied (FT is not contacted), though normalization may rescale it; FS chosen/other ~exp(-0.1); A..FR ~1.0. The response is A..FT with answer: None; FT/FU/.../HE and X149 absent. The test proves the chosen Failed at FS (the one hundred forty-ninth choice), the chosen-slot penalty at FS, the live non-chosen X149 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at FS, and no answer; it does not prove a corrected 213th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at FS. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 212th chain uses the corrected 145th–212th counts from 0572–0640.
- Corrected 211th-choice chain with a dead non-chosen at FR: 0639 extends 0638's corrected 210th chain A..HC with a middle Failed at FQ (147th), chosen FR dead, to the corrected 211th chain A..HD (212 nodes, 211th at HC -> HD), with a dead non-chosen X148 at FR (148th) and a live chosen FS (149th). FQ (147th) chooses FR (live); FR's pad favors FS; FR's connect to FS succeeds, so FR relays the chosen path to HD and the answer propagates back. X148 is never contacted and leaves no Failed observation. Response is A..HD with the leaf answer; FS..HD and FR..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..HD Arc clones outside serve_on, snapshots the A..HD pre-forward pads, sends one request, reads the pads after send returns, then aborts. X148 is a dead address, not an engine; there is no X148 clone. HD is the leaf and may be started as an answerer. FR's non-chosen is X148; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146; FQ's non-chosen is X147. The expected choices are B at A ... HD at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FR's computed choice must be FS, not X148; if route says X148 at FR, pad/fixed source wrong. The X148 slot is not multiplied (X148 is not contacted), though normalization may rescale it; FR chosen/other ~exp(0.1); FQ..A ~1.0. The response is A..HD with the leaf answer; X148 absent. The test proves the dead non-chosen at FR (the one hundred forty-eighth choice), the live chosen path unaffected, no Failed observation, the full A..HD contribution sequence with the leaf answer, X148 absent, FR's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at FR, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at FR. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 211th chain uses the corrected 145th–211th counts from 0572–0639.
- Corrected 210th-choice chain with a middle Failed at FQ: 0638 extends 0637's corrected 209th chain A..HB with a dead non-chosen X146 at FP (146th), chosen FQ live, to the corrected 210th chain A..HC (211 nodes, 210th at HB -> HC), with a middle Failed at FQ (147th), chosen FR (148th) dead, and X147 (147th) live non-chosen. FP (146th) chooses FQ (live); FQ's pad favors FR; FQ's connect to FR fails, so FQ observes Failed on FR, applies exp(-0.1) to FR's slot, and writes the local A..FQ request back unanswered. A..FP observe Forwarded (1.0, not Failed); FR/FS/.../HC and X147 are absent; X147 is never contacted. Only FQ observes Failed on FR. The response is A..FR with answer: None — FQ is the engine that observed Failed, so FQ is the endpoint and FR is absent, per the 0616 correction. The test keeps the A..FQ Arc clones outside serve_on, snapshots the A..FQ pre-forward pads, sends one request, reads the pads after send returns, then aborts. FR is a dead address, not an engine; there is no FR clone. The nominal tail FS..HC are live engines in the topology but are never reached through the dead FR; they are not in the response and are not contacted. HC is the leaf and may be started as an answerer. FQ's non-chosen is X147; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145; FP's non-chosen is X146. The expected choices are B at A ... FR at FQ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FQ's computed choice must be FR, the chosen dead forwarder, not X147; if route says X147 at FQ, pad/fixed source wrong. The FR slot is not multiplied (FR is not contacted), though normalization may rescale it; FQ chosen/other ~exp(-0.1); A..FP ~1.0. The response is A..FR with answer: None; FR/FS/.../HC and X147 absent. The test proves the chosen Failed at FQ (the one hundred forty-seventh choice), the chosen-slot penalty at FQ, the live non-chosen X147 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at FQ, and no answer; it does not prove a corrected 211th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at FQ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 210th chain uses the corrected 145th–210th counts from 0572–0638.
- Corrected 209th-choice chain with a dead non-chosen at FP: 0637 extends 0636's corrected 208th chain A..HA with a middle Failed at FO (145th), chosen FP dead, to the corrected 209th chain A..HB (210 nodes, 209th at HA -> HB), with a dead non-chosen X146 at FP (146th) and a live chosen FQ (147th). FO (145th) chooses FP (live); FP's pad favors FQ; FP's connect to FQ succeeds, so FP relays the chosen path to HB and the answer propagates back. X146 is never contacted and leaves no Failed observation. Response is A..HB with the leaf answer; FQ..HB and FP..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..HB Arc clones outside serve_on, snapshots the A..HB pre-forward pads, sends one request, reads the pads after send returns, then aborts. X146 is a dead address, not an engine; there is no X146 clone. HB is the leaf and may be started as an answerer. FP's non-chosen is X146; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144; FO's non-chosen is X145. The expected choices are B at A ... HB at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FP's computed choice must be FQ, not X146; if route says X146 at FP, pad/fixed source wrong. The X146 slot is not multiplied (X146 is not contacted), though normalization may rescale it; FP chosen/other ~exp(0.1); FO..A ~1.0. The response is A..HB with the leaf answer; X146 absent. The test proves the dead non-chosen at FP (the one hundred forty-sixth choice), the live chosen path unaffected, no Failed observation, the full A..HB contribution sequence with the leaf answer, X146 absent, FP's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at FP, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at FP. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 209th chain uses the corrected 145th–209th counts from 0572–0637.
- Corrected 208th-choice chain with a middle Failed at FO: 0636 extends 0635's corrected 207th chain A..GZ with a dead non-chosen X144 at FN (144th), chosen FO live, to the corrected 208th chain A..HA (209 nodes, 208th at GZ -> HA), with a middle Failed at FO (145th), chosen FP (146th) dead, and X145 (145th) live non-chosen. FN (144th) chooses FO (live); FO's pad favors FP; FO's connect to FP fails, so FO observes Failed on FP, applies exp(-0.1) to FP's slot, and writes the local A..FO request back unanswered. A..EN observe Forwarded (1.0, not Failed); FP/FQ/.../HA and X145 are absent; X145 is never contacted. Only FO observes Failed on FP. The response is A..FP with answer: None — FO is the engine that observed Failed, so FO is the endpoint and FP is absent, per the 0616 correction. The test keeps the A..FO Arc clones outside serve_on, snapshots the A..FO pre-forward pads, sends one request, reads the pads after send returns, then aborts. FP is a dead address, not an engine; there is no FP clone. The nominal tail FQ..HA are live engines in the topology but are never reached through the dead FP; they are not in the response and are not contacted. HA is the leaf and may be started as an answerer. FO's non-chosen is X145; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143; FN's non-chosen is X144. The expected choices are B at A ... FP at FO, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FO's computed choice must be FP, the chosen dead forwarder, not X145; if route says X145 at FO, pad/fixed source wrong. The FP slot is not multiplied (FP is not contacted), though normalization may rescale it; FO chosen/other ~exp(-0.1); A..EN ~1.0. The response is A..FP with answer: None; FP/FQ/.../HA and X145 absent. The test proves the chosen Failed at FO (the one hundred forty-fifth choice), the chosen-slot penalty at FO, the live non-chosen X145 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at FO, and no answer; it does not prove a corrected 209th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at FO. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 208th chain uses the corrected 145th–208th counts from 0572–0636.
- Corrected 207th-choice chain with a dead non-chosen at FN: 0635 extends 0634's corrected 206th chain A..GY with a middle Failed at FM (143rd), chosen FN dead, to the corrected 207th chain A..GZ (208 nodes, 207th at GY -> GZ), with a dead non-chosen X144 at FN (144th) and a live chosen FO (145th). FM (143rd) chooses FN (live); FN's pad favors FO; FN's connect to FO succeeds, so FN relays the chosen path to GZ and the answer propagates back. X144 is never contacted and leaves no Failed observation. Response is A..GZ with the leaf answer; FO..GZ and FN..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..GZ Arc clones outside serve_on, snapshots the A..GZ pre-forward pads, sends one request, reads the pads after send returns, then aborts. X144 is a dead address, not an engine; there is no X144 clone. GZ is the leaf and may be started as an answerer. FN's non-chosen is X144; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142; FM's non-chosen is X143. The expected choices are B at A ... GZ at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FN's computed choice must be FO, not X144; if route says X144 at FN, pad/fixed source wrong. The X144 slot is not multiplied (X144 is not contacted), though normalization may rescale it; FN chosen/other ~exp(0.1); FM..A ~1.0. The response is A..GZ with the leaf answer; X144 absent. The test proves the dead non-chosen at FN (the one hundred forty-fourth choice), the live chosen path unaffected, no Failed observation, the full A..GZ contribution sequence with the leaf answer, X144 absent, FN's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at FN, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at FN. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 207th chain uses the corrected 145th–207th counts from 0572–0635.
- Corrected 206th-choice chain with a middle Failed at FM: 0634 extends 0633's corrected 205th chain A..GX with a dead non-chosen X142 at FL (142nd), chosen FM live, to the corrected 206th chain A..GY (207 nodes, 206th at GX -> GY), with a middle Failed at FM (143rd), chosen FN (144th) dead, and X143 (143rd) live non-chosen. FL (142nd) chooses FM (live); FM's pad favors FN; FM's connect to FN fails, so FM observes Failed on FN, applies exp(-0.1) to FN's slot, and writes the local A..FM request back unanswered. A..FL observe Forwarded (1.0, not Failed); FN/GO/.../GY and X143 are absent; X143 is never contacted. Only FM observes Failed on FN. The response is A..FN with answer: None — FM is the engine that observed Failed, so FM is the endpoint and FN is absent, per the 0616 correction. The test keeps the A..FM Arc clones outside serve_on, snapshots the A..FM pre-forward pads, sends one request, reads the pads after send returns, then aborts. FN is a dead address, not an engine; there is no FN clone. The nominal tail GO..GY are live engines in the topology but are never reached through the dead FN; they are not in the response and are not contacted. GY is the leaf and may be started as an answerer. FM's non-chosen is X143; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141; FL's non-chosen is X142. The expected choices are B at A ... FN at FM, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FM's computed choice must be FN, the chosen dead forwarder, not X143; if route says X143 at FM, pad/fixed source wrong. The FN slot is not multiplied (FN is not contacted), though normalization may rescale it; FM chosen/other ~exp(-0.1); A..FL ~1.0. The response is A..FN with answer: None; FN/GO/.../GY and X143 absent. The test proves the chosen Failed at FM (the one hundred forty-third choice), the chosen-slot penalty at FM, the live non-chosen X143 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at FM, and no answer; it does not prove a corrected 207th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at FM. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 206th chain uses the corrected 145th–206th counts from 0572–0634.
- Corrected 205th-choice chain with a dead non-chosen at FL: 0633 extends 0632's corrected 204th chain A..GW with a middle Failed at FK (141st), chosen FL dead, to the corrected 205th chain A..GX (206 nodes, 205th at GW -> GX), with a dead non-chosen X142 at FL (142nd) and a live chosen FM (143rd). FK (141st) chooses FL (live); FL's pad favors FM; FL's connect to FM succeeds, so FL relays the chosen path to GX and the answer propagates back. X142 is never contacted and leaves no Failed observation. Response is A..GX with the leaf answer; FM..GX and FL..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..GX Arc clones outside serve_on, snapshots the A..GX pre-forward pads, sends one request, reads the pads after send returns, then aborts. X142 is a dead address, not an engine; there is no X142 clone. GX is the leaf and may be started as an answerer. FL's non-chosen is X142; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140; FK's non-chosen is X141. The expected choices are B at A ... GX at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FL's computed choice must be FM, not X142; if route says X142 at FL, pad/fixed source wrong. The X142 slot is not multiplied (X142 is not contacted), though normalization may rescale it; FL chosen/other ~exp(0.1); FK..A ~1.0. The response is A..GX with the leaf answer; X142 absent. The test proves the dead non-chosen at FL (the one hundred forty-second choice), the live chosen path unaffected, no Failed observation, the full A..GX contribution sequence with the leaf answer, X142 absent, FL's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at FL, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at FL. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 205th chain uses the corrected 145th–205th counts from 0572–0633.
- Corrected 204th-choice chain with a middle Failed at FK: 0632 extends 0631's corrected 203rd chain A..GV with a dead non-chosen X140 at FJ (140th), chosen FK live, to the corrected 204th chain A..GW (205 nodes, 204th at GV -> GW), with a middle Failed at FK (141st), chosen FL (142nd) dead, and X141 (141st) live non-chosen. FJ (140th) chooses FK (live); FK's pad favors FL; FK's connect to FL fails, so FK observes Failed on FL, applies exp(-0.1) to FL's slot, and writes the local A..FK request back unanswered. A..FJ observe Forwarded (1.0, not Failed); FL/FM/.../GW and X141 are absent; X141 is never contacted. Only FK observes Failed on FL. The response is A..FK with answer: None — FK is the engine that observed Failed, so FK is the endpoint and FL is absent, per the 0616 correction. The test keeps the A..FK Arc clones outside serve_on, snapshots the A..FK pre-forward pads, sends one request, reads the pads after send returns, then aborts. FL is a dead address, not an engine; there is no FL clone. The nominal tail FM..GW are live engines in the topology but are never reached through the dead FL; they are not in the response and are not contacted. GW is the leaf and may be started as an answerer. FK's non-chosen is X141; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139; FJ's non-chosen is X140. The expected choices are B at A ... FL at FK, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FK's computed choice must be FL, the chosen dead forwarder, not X141; if route says X141 at FK, pad/fixed source wrong. The FL slot is not multiplied (FL is not contacted), though normalization may rescale it; FK chosen/other ~exp(-0.1); A..FJ ~1.0. The response is A..FK with answer: None; FL/FM/.../GW and X141 absent. The test proves the chosen Failed at FK (the one hundred forty-first choice), the chosen-slot penalty at FK, the live non-chosen X141 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at FK, and no answer; it does not prove a corrected 205th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at FK. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 204th chain uses the corrected 145th–204th counts from 0572–0632.
- Corrected 203rd-choice chain with a dead non-chosen at FJ: 0631 extends 0630's corrected 202nd chain A..GU with a middle Failed at FI (139th), chosen FJ dead, to the corrected 203rd chain A..GV (204 nodes, 203rd at GU -> GV), with a dead non-chosen X140 at FJ (140th) and a live chosen FK (141st). FI (139th) chooses FJ (live); FJ's pad favors FK; FJ's connect to FK succeeds, so FJ relays the chosen path to GV and the answer propagates back. X140 is never contacted and leaves no Failed observation. Response is A..GV with the leaf answer; FK..GV and FJ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..GV Arc clones outside serve_on, snapshots the A..GV pre-forward pads, sends one request, reads the pads after send returns, then aborts. X140 is a dead address, not an engine; there is no X140 clone. GV is the leaf and may be started as an answerer. FJ's non-chosen is X140; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138; FI's non-chosen is X139. The expected choices are B at A ... GV at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FJ's computed choice must be FK, not X140. If route says X140 at FJ, the pad/fixed source is wrong. The X140 slot is not multiplied (X140 is not contacted), though normalization may rescale it; FJ's chosen/other ~exp(0.1); EG..A ~1.0. The response is A..GV with the leaf answer; X140 absent. The test proves the dead non-chosen at FJ (the one hundred fortieth choice), the live chosen path unaffected, no Failed observation, the full A..GV contribution sequence with the leaf answer, X140 absent, FJ's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at FJ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at FJ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 203rd chain uses the corrected 145th–203rd counts from 0572–0631.
- Corrected 202nd-choice chain with a middle Failed at FI: 0630 extends 0629's corrected 201st chain A..GT with a dead non-chosen X138 at FH (138th) and live chosen FI to the corrected 202nd chain A..GU (203 nodes, 202nd at GT -> GU), with a middle Failed at FI (139th), chosen FJ (140th) dead, and X139 (139th non-chosen) live. FH (138th) chooses FI (live); FI's pad favors FJ; FI's connect to FJ fails, so FI observes Failed on FJ, applies exp(-0.1) to FJ's slot, and writes the local A..FI request back unanswered. A..FH observe Forwarded (1.0, not Failed); FJ/FK/.../GU and X139 are absent; X139 is never contacted. Only FI observes Failed on FJ. Response is A..FI with answer: None; FI is the engine that observed Failed and is the endpoint; FJ is absent, per the 0616 correction. The test keeps the A..FI Arc clones outside serve_on, snapshots the A..FI pre-forward pads, sends one request, reads the pads after send returns, then aborts. FJ is a dead address, not an engine; there is no FJ clone. The nominal tail FK..GU are live engines in the topology but are never reached through the dead FJ; they are not in the response and are not contacted. GU is the leaf and may be started as an answerer. FI's non-chosen is X139; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137; FH's non-chosen is X138. The expected choices are B at A ... FJ at FI, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FI's computed choice must be FJ, the chosen dead forwarder, not X139. If route says X139 at FI, the pad/fixed source is wrong. The FJ slot at FI is not multiplied (FJ is not contacted), though normalization may rescale it; FI's chosen/other ~exp(-0.1); A..FH ~1.0. The response is A..FI with answer: None; FJ/FK/.../GU and X139 absent. The test proves the chosen Failed at FI (the one hundred thirty-ninth choice), the chosen-slot penalty at FI, the live non-chosen X139 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at FI, and no answer; it does not prove a corrected 203rd+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at FI. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 202nd chain uses the corrected 145th–202nd counts from 0572–0630.
- Corrected 201st-choice chain with a dead non-chosen at FH: 0629 extends 0628's corrected 200th chain A..GS with a middle Failed at FG (137th), chosen FH dead, to the corrected 201st chain A..GT (202 nodes, 201st at GS -> GT), with a dead non-chosen X138 at FH (138th) and a live chosen FI (139th). FG (137th) chooses FH (live); FH's pad favors FI; FH's connect to FI succeeds, so FH relays the chosen path to GT and the answer propagates back. X138 is never contacted and leaves no Failed observation. Response is A..GT with the leaf answer; FI..GT and FH..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..GT Arc clones outside serve_on, snapshots the A..GT pre-forward pads, sends one request, reads the pads after send returns, then aborts. X138 is a dead address, not an engine; there is no X138 clone. GT is the leaf and may be started as an answerer. FH's non-chosen is X138; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136; FG's non-chosen is X137. The expected choices are B at A ... GT at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FH's computed choice must be FI, not X138. If route says X138 at FH, the pad/fixed source is wrong. The X138 slot is not multiplied (X138 is not contacted), though normalization may rescale it; FH's chosen/other ~exp(0.1); FG..A ~1.0. The response is A..GT with the leaf answer; X138 absent. The test proves the dead non-chosen at FH (the one hundred thirty-eighth choice), the live chosen path unaffected, no Failed observation, the full A..GT contribution sequence with the leaf answer, X138 absent, FH's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at FH, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at FH. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 201st chain uses the corrected 145th–201st counts from 0572–0629.
- Corrected 200th-choice chain with a middle Failed at FG: 0628 extends 0627's corrected 199th chain A..GR with a dead non-chosen X136 at EF (136th) and live chosen FG to the corrected 200th chain A..GS (201 nodes, 200th at GR -> GS), with a middle Failed at FG (137th), chosen FH (138th) dead, and X137 (137th non-chosen) live. EF (136th) chooses FG (live); FG's pad favors FH; FG's connect to FH fails, so FG observes Failed on FH, applies exp(-0.1) to FH's slot, and writes the local A..FG request back unanswered. A..EG observe Forwarded (1.0, not Failed); FH/FI/.../GS and X137 are absent; X137 is never contacted. Only FG observes Failed on FH. Response is A..FG with answer: None; FG is the engine that observed Failed and is the endpoint; FH is absent, per the 0616 correction. The test keeps the A..FG Arc clones outside serve_on, snapshots the A..FG pre-forward pads, sends one request, reads the pads after send returns, then aborts. FH is a dead address, not an engine; there is no FH clone. The nominal tail FI..GS are live engines in the topology but are never reached through the dead FH; they are not in the response and are not contacted. GS is the leaf and may be started as an answerer. FG's non-chosen is X137; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135; EF's non-chosen is X136. The expected choices are B at A ... FH at FG, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. FG's computed choice must be FH, the chosen dead forwarder, not X137. If route says X137 at FG, the pad/fixed source is wrong. The FH slot at FG is not multiplied (FH is not contacted), though normalization may rescale it; FG's chosen/other ~exp(-0.1); A..EG ~1.0. The response is A..FG with answer: None; FH/FI/.../GS and X137 absent. The test proves the chosen Failed at FG (the one hundred thirty-seventh choice), the chosen-slot penalty at FG, the live non-chosen X137 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at FG, and no answer; it does not prove a corrected 201st+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at FG. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 200th chain uses the corrected 145th–200th counts from 0572–0628.
- Corrected 199th-choice chain with a dead non-chosen at EF: 0627 extends 0626's corrected 198th chain A..GQ with a middle Failed at EE (135th), chosen EF dead, to the corrected 199th chain A..GR (200 nodes, 199th at GQ -> GR), with a dead non-chosen X136 at EF (136th) and a live chosen FG (137th). EE (135th) chooses EF (live); EF's pad favors FG; EF's connect to FG succeeds, so EF relays the chosen path to GR and the answer propagates back. X136 is never contacted and leaves no Failed observation. Response is A..GR with the leaf answer; FG..GR and EF..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..GR Arc clones outside serve_on, snapshots the A..GR pre-forward pads, sends one request, reads the pads after send returns, then aborts. X136 is a dead address, not an engine; there is no X136 clone. GR is the leaf and may be started as an answerer. EF's non-chosen is X136; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134; EE's non-chosen is X135. The expected choices are B at A ... GR at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. EF's computed choice must be FG, not X136. If route says X136 at EF, the pad/fixed source is wrong. The X136 slot is not multiplied (X136 is not contacted), though normalization may rescale it; EF's chosen/other ~exp(0.1); FR..A ~1.0. The response is A..GR with the leaf answer; X136 absent. The test proves the dead non-chosen at EF (the one hundred thirty-sixth choice), the live chosen path unaffected, no Failed observation, the full A..GR contribution sequence with the leaf answer, X136 absent, EF's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at EF, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at EF. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 199th chain uses the corrected 145th–199th counts from 0572–0627.
- Corrected 198th-choice chain with a middle Failed at EE: 0626 extends 0625's corrected 197th chain A..GP with a dead non-chosen X134 at ED (134th) and live chosen EE to the corrected 198th chain A..GQ (199 nodes, 198th at GP -> GQ), with a middle Failed at EE (135th), chosen EF (136th) dead, and X135 (135th non-chosen) live. ED (134th) chooses EE (live); EE's pad favors EF; EE's connect to EF fails, so EE observes Failed on EF, applies exp(-0.1) to EF's slot, and writes the local A..EE request back unanswered. A..ED observe Forwarded (1.0, not Failed); EF/FG/.../GQ and X135 are absent; X135 is never contacted. Only EE observes Failed on EF. Response is A..EE with answer: None; EE is the engine that observed Failed and is the endpoint; EF is absent, per the 0616 correction. The test keeps the A..EE Arc clones outside serve_on, snapshots the A..EE pre-forward pads, sends one request, reads the pads after send returns, then aborts. EF is a dead address, not an engine; there is no EF clone. The nominal tail FG..GQ are live engines in the topology but are never reached through the dead EF; they are not in the response and are not contacted. GQ is the leaf and may be started as an answerer. EE's non-chosen is X135; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133; ED's non-chosen is X134. The expected choices are B at A ... EF at EE, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. EE's computed choice must be EF, the chosen dead forwarder, not X135. If route says X135 at EE, the pad/fixed source is wrong. The EF slot at EE is not multiplied (EF is not contacted), though normalization may rescale it; EE's chosen/other ~exp(-0.1); A..ED ~1.0. The response is A..EE with answer: None; EF/FG/.../GQ and X135 absent. The test proves the chosen Failed at EE (the one hundred thirty-fifth choice), the chosen-slot penalty at EE, the live non-chosen X135 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at EE, and no answer; it does not prove a corrected 199th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at EE. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 198th chain uses the corrected 145th–198th counts from 0572–0626.
- Corrected 197th-choice chain with a dead non-chosen at ED: 0625 extends 0624's corrected 196th chain A..GO with a middle Failed at EC (133rd), chosen ED dead, to the corrected 197th chain A..GP (198 nodes, 197th at GO -> GP), with a dead non-chosen X134 at ED (134th) and a live chosen EE (135th). EC (133rd) chooses ED (live); ED's pad favors EE; ED's connect to EE succeeds, so ED relays the chosen path to GP and the answer propagates back. X134 is never contacted and leaves no Failed observation. Response is A..GP with the leaf answer; EE..GP and ED..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..GP Arc clones outside serve_on, snapshots the A..GP pre-forward pads, sends one request, reads the pads after send returns, then aborts. X134 is a dead address, not an engine; there is no X134 clone. GP is the leaf and may be started as an answerer. ED's non-chosen is X134; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132; EC's non-chosen is X133. The expected choices are B at A ... GP at GO, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. ED's computed choice must be EE, not X134. If route says X134 at ED, the pad/fixed source is wrong. The X134 slot is not multiplied (X134 is not contacted), though normalization may rescale it; ED's chosen/other ~exp(0.1); FP..A ~1.0. The response is A..GP with the leaf answer; X134 absent. The test proves the dead non-chosen at ED (the one hundred thirty-fourth choice), the live chosen path unaffected, no Failed observation, the full A..GP contribution sequence with the leaf answer, X134 absent, ED's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at ED, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at ED. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 197th chain uses the corrected 145th–197th counts from 0572–0625.
- Corrected 196th-choice chain with a middle Failed at EC: 0624 extends 0623's corrected 195th chain A..GN with a dead non-chosen X132 at EB (132nd) and live chosen EC to the corrected 196th chain A..GO (197 nodes, 196th at GN -> GO), with a middle Failed at EC (133rd), chosen ED (134th) dead, and X133 (133rd non-chosen) live. EB (132nd) chooses EC (live); EC's pad favors ED; EC's connect to ED fails, so EC observes Failed on ED, applies exp(-0.1) to ED's slot, and writes the local A..EC request back unanswered. A..EB observe Forwarded (1.0, not Failed); ED/EE/.../GO and X133 are absent; X133 is never contacted. Only EC observes Failed on ED. Response is A..EC with answer: None; EC is the engine that observed Failed and is the endpoint; ED is absent, per the 0616 correction. The test keeps the A..EC Arc clones outside serve_on, snapshots the A..EC pre-forward pads, sends one request, reads the pads after send returns, then aborts. ED is a dead address, not an engine; there is no ED clone. The nominal tail EE..GO are live engines in the topology but are never reached through the dead ED; they are not in the response and are not contacted. GO is the leaf and may be started as an answerer. EC's non-chosen is X133; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131; EB's non-chosen is X132. The expected choices are B at A ... ED at EC, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. EC's computed choice must be ED, the chosen dead forwarder, not X133. If route says X133 at EC, the pad/fixed source is wrong. The ED slot at EC is not multiplied (ED is not contacted), though normalization may rescale it; EC's chosen/other ~exp(-0.1); A..EB ~1.0. The response is A..EC with answer: None; ED/EE/.../GO and X133 absent. The test proves the chosen Failed at EC (the one hundred thirty-third choice), the chosen-slot penalty at EC, the live non-chosen X133 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at EC, and no answer; it does not prove a corrected 197th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at EC. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 196th chain uses the corrected 145th–196th counts from 0572–0624.
- Corrected 195th-choice chain with a dead non-chosen at EB: 0623 extends 0622's corrected 194th chain A..GM with a middle Failed at EA (131st), chosen EB dead, to the corrected 195th chain A..GN (196 nodes, 195th at GM -> GN), with a dead non-chosen X132 at EB (132nd) and a live chosen EC (133rd). EA (131st) chooses EB (live); EB's pad favors EC; EB's connect to EC succeeds, so EB relays the chosen path to GN and the answer propagates back. X132 is never contacted and leaves no Failed observation. Response is A..GN with the leaf answer; EC..GN and FD..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..EA Arc clones outside serve_on, snapshots the A..EA pre-forward pads, sends one request, reads the pads after send returns, then aborts. X132 is a dead address, not an engine; there is no X132 clone. GN is the leaf and may be started as an answerer. EB's non-chosen is X132; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130; EA's non-chosen is X131. The expected choices are B at A ... GN at GM, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. EB's computed choice must be EC, not X132. If route says X132 at EB, the pad/fixed source is wrong. The X132 slot is not multiplied (X132 is not contacted), though normalization may rescale it; EB's chosen/other ~exp(0.1); EC..GN and FD..A ~1.0. The response is A..GN with the leaf answer; X132 absent. The test proves the dead non-chosen at EB (the one hundred thirty-second choice), the live chosen path unaffected, no Failed observation, the full A..GN contribution sequence with the leaf answer, X132 absent, EB's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at EB, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at EB. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 195th chain uses the corrected 145th–195th counts from 0572–0623.
- Corrected 194th-choice chain with a middle Failed at EA: 0622 extends 0621's corrected 193rd chain A..GL with a dead non-chosen X130 at DZ (130th) and live chosen EA to the corrected 194th chain A..GM (195 nodes, 194th at GL -> GM), with a middle Failed at EA (131st), chosen EB (132nd) dead, and X131 (131st non-chosen) live. DZ (130th) chooses EA (live); EA's pad favors EB; EA's connect to EB fails, so EA observes Failed on EB, applies exp(-0.1) to EB's slot, and writes the local A..EA request back unanswered. FB observes EA Forwarded (1.0, not Failed); EB..A observe Forwarded (1.0). Response is A..EA with answer: None; EA is the engine that observed Failed and is the endpoint; EB/.../GM and X131 are absent; X131 is not contacted. The test keeps the A..EA Arc clones outside serve_on, snapshots the A..EA pre-forward pads, sends one request, reads the pads after send returns, then aborts. X131 is a live non-chosen answerer/leaf; an optional X131 clone can assert no X131 contribution and no Failed observation for X131, but the response absence is the main check. GM is the leaf and may be started as an answerer. EA's non-chosen is X131; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129; DZ's non-chosen is X130. The expected choices are B at A ... GM at GL, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. EA's computed choice must be EB, the chosen dead forwarder, not X131. If route says X131 at EA, the pad/fixed source is wrong. The X131 slot is not multiplied (X131 is not contacted), though normalization may rescale it; EA's chosen/other ~exp(-0.1); EB..A ~1.0. The response is A..EA with answer: None; EB/.../GM and X131 absent. The test proves the chosen Failed at EA (the one hundred thirty-first choice), the chosen-slot penalty at EA, the live non-chosen X131 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at EA, and no answer; it does not prove a corrected 195th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at EA. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 194th chain uses the corrected 145th–194th counts from 0572–0622.
- Corrected 193rd-choice chain with a dead non-chosen at DZ: 0621 extends 0620's corrected 192nd chain A..GK with a middle Failed at DY (129th), chosen DZ dead, to the corrected 193rd chain A..GL (194 nodes, 193rd at GK -> GL), with a dead non-chosen X130 at DZ (130th) and a live chosen EA (131st). DY (129th) chooses DZ (live); DZ's pad favors EA; DZ's connect to EA succeeds, so DZ relays the chosen path to GL and the answer propagates back. X130 is never contacted and leaves no Failed observation. Response is A..GL with the leaf answer; EA..GL and FB..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DY Arc clones outside serve_on, snapshots the A..DY pre-forward pads, sends one request, reads the pads after send returns, then aborts. X130 is a dead address, not an engine; there is no X130 clone. GL is the leaf and may be started as an answerer. DZ's non-chosen is X130; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128; DY's non-chosen is X129. The expected choices are B at A ... GL at GK, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DZ's computed choice must be EA, not X130. If route says X130 at DZ, the pad/fixed source is wrong. The X130 slot is not multiplied (X130 is not contacted), though normalization may rescale it; DZ's chosen/other ~exp(0.1); EA..GL and FB..A ~1.0. The response is A..GL with the leaf answer; X130 absent. The test proves the dead non-chosen at DZ (the one hundred thirtieth choice), the live chosen path unaffected, no Failed observation, the full A..GL contribution sequence with the leaf answer, X130 absent, DZ's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DZ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DZ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 193rd chain uses the corrected 145th–193rd counts from 0572–0621.
- Corrected 192nd-choice chain with a middle Failed at DY: 0620 extends 0619's corrected 191st chain A..GJ with a dead non-chosen X128 at DX (128th) and live chosen DY to the corrected 192nd chain A..GK (193 nodes, 192nd at GJ -> GK), with a middle Failed at DY (129th), chosen DZ (130th) dead, and X129 (129th non-chosen) live. DX (128th) chooses DY (live); DY's pad favors DZ; DY's connect to DZ fails, so DY observes Failed on DZ, applies exp(-0.1) to DZ's slot, and writes the local A..DY request back unanswered. EZ observes DY Forwarded (1.0, not Failed); DZ..A observe Forwarded (1.0). Response is A..DY with answer: None; DY is the engine that observed Failed and is the endpoint; DZ/EA/.../GK and X129 are absent; X129 is not contacted. The test keeps the A..DY Arc clones outside serve_on, snapshots the A..DY pre-forward pads, sends one request, reads the pads after send returns, then aborts. X129 is a live non-chosen answerer/leaf; an optional X129 clone can assert no X129 contribution and no Failed observation for X129, but the response absence is the main check. GK is the leaf and may be started as an answerer. DY's non-chosen is X129; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127; DX's non-chosen is X128. The expected choices are B at A ... GK at GJ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DY's computed choice must be DZ, the chosen dead forwarder, not X129. If route says X129 at DY, the pad/fixed source is wrong. The X129 slot is not multiplied (X129 is not contacted), though normalization may rescale it; DY's chosen/other ~exp(-0.1); DZ..A ~1.0. The response is A..DY with answer: None; DZ/.../GK and X129 absent. The test proves the chosen Failed at DY (the one hundred twenty-ninth choice), the chosen-slot penalty at DY, the live non-chosen X129 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DY, and no answer; it does not prove a corrected 193rd+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DY. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 192nd chain uses the corrected 145th–192nd counts from 0572–0620.
- Corrected 191st-choice chain with a dead non-chosen at DX: 0619 extends 0618's corrected 190th chain A..GI with a middle Failed at DW (127th), chosen DX dead, to the corrected 191st chain A..GJ (192 nodes, 191st at GI -> GJ), with a dead non-chosen X128 at DX (128th) and a live chosen DY (129th). DW (127th) chooses DX (live); DX's pad favors DY; DX's connect to DY succeeds, so DX relays the chosen path to GJ and the answer propagates back. X128 is never contacted and leaves no Failed observation. Response is A..GJ with the leaf answer; DY..GJ and EZ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DV Arc clones outside serve_on, snapshots the A..DV pre-forward pads, sends one request, reads the pads after send returns, then aborts. X128 is a dead address, not an engine; there is no X128 clone. GJ is the leaf and may be started as an answerer. DX's non-chosen is X128; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126; DW's non-chosen is X127. The expected choices are B at A ... GJ at GI, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DX's computed choice must be DY, not X128. If route says X128 at DX, the pad/fixed source is wrong. The X128 slot is not multiplied (X128 is not contacted), though normalization may rescale it; DX's chosen/other ~exp(0.1); DY..GJ and EZ..A ~1.0. The response is A..GJ with the leaf answer; X128 absent. The test proves the dead non-chosen at DX (the one hundred twenty-eighth choice), the live chosen path unaffected, no Failed observation, the full A..GJ contribution sequence with the leaf answer, X128 absent, DX's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DX, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DX. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 191st chain uses the corrected 145th–191st counts from 0572–0619.
- Corrected 190th-choice chain with a middle Failed at DW: 0618 extends 0617's corrected 189th chain A..GH with a dead non-chosen X126 at DV (126th) and live chosen DW to the corrected 190th chain A..GI (191 nodes, 190th at GH -> GI), with a middle Failed at DW (127th), chosen DX (128th) dead, and X127 (127th non-chosen) live. DV (126th) chooses DW (live); DW's pad favors DX; DW's connect to DX fails, so DW observes Failed on DX, applies exp(-0.1) to DX's slot, and writes the local A..DW request back unanswered. EY observes DW Forwarded (1.0, not Failed); DX..A observe Forwarded (1.0). Response is A..DW with answer: None; DW is the engine that observed Failed and is the endpoint; DX/DY/.../GI and X127 are absent; X127 is not contacted. The test keeps the A..DW Arc clones outside serve_on, snapshots the A..DW pre-forward pads, sends one request, reads the pads after send returns, then aborts. X127 is a live non-chosen answerer/leaf; an optional X127 clone can assert no X127 contribution and no Failed observation for X127, but the response absence is the main check. GI is the leaf and may be started as an answerer. DW's non-chosen is X127; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125; DV's non-chosen is X126. The expected choices are B at A ... GI at GH, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DW's computed choice must be DX, the chosen dead forwarder, not X127. If route says X127 at DW, the pad/fixed source is wrong. The X127 slot is not multiplied (X127 is not contacted), though normalization may rescale it; DW's chosen/other ~exp(-0.1); DX..A ~1.0. The response is A..DW with answer: None; DX/.../GI and X127 absent. The test proves the chosen Failed at DW (the one hundred twenty-seventh choice), the chosen-slot penalty at DW, the live non-chosen X127 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DW, and no answer; it does not prove a corrected 191st+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DW. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 190th chain uses the corrected 145th–190th counts from 0572–0618.
- Corrected 189th-choice chain with a dead non-chosen at DV: 0617 extends 0616's correction of the 0595–0615 middle-Failed response endpoints and follows 0615's corrected 188th chain A..GG with a middle Failed at DU (125th), chosen DV dead, to the corrected 189th chain A..GH (190 nodes, 189th at GG -> GH), with a dead non-chosen X126 at DV (126th) and a live chosen DW (127th). DU (125th) chooses DV (live); DV's pad favors DW; DV's connect to DW succeeds, so DV relays the chosen path to GH and the answer propagates back. X126 is never contacted and leaves no Failed observation. Response is A..GH with the leaf answer; DW..GH and EW..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DV Arc clones outside serve_on, snapshots the A..DV pre-forward pads, sends one request, reads the pads after send returns, then aborts. X126 is a dead address, not an engine; there is no X126 clone. GH is the leaf and may be started as an answerer. DV's non-chosen is X126; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124; DU's non-chosen is X125. The expected choices are B at A ... GH at GG, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DV's computed choice must be DW, not X126. If route says X126 at DV, the pad/fixed source is wrong. The X126 slot is not multiplied (X126 is not contacted), though normalization may rescale it; DV's chosen/other ~exp(0.1); DW..GH and EW..A ~1.0. The response is A..GH with the leaf answer; X126 absent. The test proves the dead non-chosen at DV (the one hundred twenty-sixth choice), the live chosen path unaffected, no Failed observation, the full A..GH contribution sequence with the leaf answer, X126 absent, DV's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DV, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DV. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 189th chain uses the corrected 145th–189th counts from 0572–0617.
- Correction 0595–0615 middle-Failed response endpoint: 0616 corrects 0595, 0597, 0599, 0601, 0603, 0605, 0607, 0609, 0611, 0613, and 0615, each of which named the dead chosen next D as the client response endpoint and then said D was absent. When engine E observes Failed on D, D never receives the request and never contributes; E writes its own local request (with E's contribution) back unanswered, so the response ends at E. Corrected responses: 0595 A..DA (not A..DB), 0597 A..DC (not A..DD), 0599 A..DE (not A..DF), 0601 A..DG (not A..DH), 0603 A..DI (not A..DJ), 0605 A..DK (not A..DL), 0607 A..DM (not A..DN), 0609 A..DO (not A..DP), 0611 A..DQ (not A..DR), 0613 A..DS (not A..DT), 0615 A..DU (not A..DV). The printed hop/contribution counts (104/105 through 124/125) already belong to A..E; only the endpoint name was off by one node. 0593 is the in-range control: its endpoint CY, the engine that observed Failed on CZ, is correct. The protocol citation is oag-imagination origin/master 73fadb3ccdc6249fb21d0410e1b5a794be70fe40: socket.rs:523-540 writes the original request back when forward_and_observe returns None; engine.rs:517-558 adds this engine's contribution before routing; socket.rs:617-654 returns None without relaying and calls observe_hop(next, Failed); engine.rs:571-584 penalizes the chosen slot without adding a contribution. The upstreams record Forwarded (1.0) because the answer-less response has no answer; only E observes Failed. The defect is confined to the middle-Failed Scenario 4 endpoint; the base scenarios (last-choice Failed at the leaf, ending at the leaf's predecessor) are unaffected. The findings remain committed unchanged; this correction records the correct endpoint. It does not change chain topologies, expected choices, pad arithmetic, or classification. It is a documentation correction, not a new mechanism; no test/engine/server/client/database was run. The source repo is not modified. The corrected 145th–188th counts from 0572–0615 remain as stated.
- Corrected 188th-choice chain with a middle Failed at DU: 0615 extends 0614's corrected 187th chain A..GF with a dead non-chosen X124 at DT (124th) and live chosen DU to the corrected 188th chain A..GG (189 nodes, 188th at GF -> GG), with a middle Failed at DU (125th), chosen DV (126th) dead, and X125 (125th non-chosen) live. DT (124th) chooses DU (live); DU's pad favors DV; DU's connect to DV fails, so DU observes Failed on DV, applies exp(-0.1) to DV's slot, and writes the local A..DU request back unanswered. EW observes DU Forwarded (1.0, not Failed); DV..A observe Forwarded (1.0). Response is A..DV with answer: None; DV/.../GG and X125 are absent; X125 is not contacted. The test keeps the A..DU Arc clones outside serve_on, snapshots the A..DU pre-forward pads, sends one request, reads the pads after send returns, then aborts. X125 is a live non-chosen answerer/leaf; an optional X125 clone can assert no X125 contribution and no Failed observation for X125, but the response absence is the main check. DV/GG are nominal/unstarted because DV is dead. DU's non-chosen is X125; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123; DT's non-chosen is X124. The expected choices are B at A ... GG at GF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DU's computed choice must be DV, the chosen dead forwarder, not X125. If route says X125 at DU, the pad/fixed source is wrong. The X125 slot is not multiplied (X125 is not contacted), though normalization may rescale it; DU's chosen/other ~exp(-0.1); DV..A ~1.0. The response is A..DV with answer: None; DV/.../GG and X125 absent. The test proves the chosen Failed at DU (the one hundred twenty-fifth choice), the chosen-slot penalty at DU, the live non-chosen X125 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DU, and no answer; it does not prove a corrected 189th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DU. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 188th chain uses the corrected 145th–188th counts from 0572–0614.
- Corrected 187th-choice chain with a dead non-chosen at DT: 0614 extends 0613's corrected 186th chain A..GE with a middle Failed at DS (123rd), chosen DT (124th) dead and X123 (live) non-chosen, to the corrected 187th chain A..GF (188 nodes, 187th at GE -> GF), with a dead non-chosen X124 at DT (124th) and a live chosen DU (125th). DS (123rd) chooses DT (live); DT's pad favors DU; DT's connect to DU succeeds, so DT relays the chosen path to GF and the answer propagates back. X124 is never contacted and leaves no Failed observation. Response is A..GF with the leaf answer; DU..GF and EU..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DT Arc clones outside serve_on, snapshots the A..DT pre-forward pads, sends one request, reads the pads after send returns, then aborts. X124 is a dead address, not an engine; there is no X124 clone. DT's non-chosen is X124; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122; DS's non-chosen is X123. The expected choices are B at A ... GF at GE, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DT's computed choice must be DU, not X124. If route says X124 at DT, the pad/fixed source is wrong. The X124 slot is not multiplied (X124 is not contacted), though normalization may rescale it; DT's chosen/other ~exp(0.1); DU..GF and EU..A ~1.0. The response is A..GF with the leaf answer; X124 absent. The test proves the dead non-chosen at DT (the one hundred twenty-fourth choice), the live chosen path unaffected, no Failed observation, the full A..GF contribution sequence with the leaf answer, X124 absent, DT's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DT, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DT. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 187th chain uses the corrected 145th–187th counts from 0572–0613.
- Corrected 186th-choice chain with a middle Failed at DS: 0613 extends 0612's corrected 185th chain A..GD with a dead non-chosen X122 at DR (122nd) and live chosen DS to the corrected 186th chain A..GE (187 nodes, 186th at GD -> GE), with a middle Failed at DS (123rd), chosen DT (124th) dead, and X123 (123rd non-chosen) live. DR (122nd) chooses DS (live); DS's pad favors DT; DS's connect to DT fails, so DS observes Failed on DT, applies exp(-0.1) to DT's slot, and writes the local A..DS request back unanswered. EU observes DS Forwarded (1.0, not Failed); DT..A observe Forwarded (1.0). Response is A..DT with answer: None; DT/.../GE and X123 are absent; X123 is not contacted. The test keeps the A..DS Arc clones outside serve_on, snapshots the A..DS pre-forward pads, sends one request, reads the pads after send returns, then aborts. X123 is a live non-chosen answerer/leaf; an optional X123 clone can assert no X123 contribution and no Failed observation for X123, but the response absence is the main check. DT/GE are nominal/unstarted because DT is dead. DS's non-chosen is X123; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121; DR's non-chosen is X122. The expected choices are B at A ... GE at GD, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DS's computed choice must be DT, the chosen dead forwarder, not X123. If route says X123 at DS, the pad/fixed source is wrong. The X123 slot is not multiplied (X123 is not contacted), though normalization may rescale it; DS's chosen/other ~exp(-0.1); DT..A ~1.0. The response is A..DT with answer: None; DT/.../GE and X123 absent. The test proves the chosen Failed at DS (the one hundred twenty-third choice), the chosen-slot penalty at DS, the live non-chosen X123 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DS, and no answer; it does not prove a corrected 187th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DS. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 186th chain uses the corrected 145th–186th counts from 0572–0612.
- Corrected 185th-choice chain with a dead non-chosen at DR: 0612 extends 0611's corrected 184th chain A..GC with a middle Failed at DQ (121st), chosen DR (122nd) dead and X121 (live) non-chosen, to the corrected 185th chain A..GD (186 nodes, 185th at GC -> GD), with a dead non-chosen X122 at DR (122nd) and a live chosen DS (123rd). DQ (121st) chooses DR (live); DR's pad favors DS; DR's connect to DS succeeds, so DR relays the chosen path to GD and the answer propagates back. X122 is never contacted and leaves no Failed observation. Response is A..GD with the leaf answer; DS..GD and ES..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DR Arc clones outside serve_on, snapshots the A..DR pre-forward pads, sends one request, reads the pads after send returns, then aborts. X122 is a dead address, not an engine; there is no X122 clone. DR's non-chosen is X122; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120; DQ's non-chosen is X121. The expected choices are B at A ... GD at GC, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DR's computed choice must be DS, not X122. If route says X122 at DR, the pad/fixed source is wrong. The X122 slot is not multiplied (X122 is not contacted), though normalization may rescale it; DR's chosen/other ~exp(0.1); DS..GD and ES..A ~1.0. The response is A..GD with the leaf answer; X122 absent. The test proves the dead non-chosen at DR (the one hundred twenty-second choice), the live chosen path unaffected, no Failed observation, the full A..GD contribution sequence with the leaf answer, X122 absent, DR's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DR, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DR. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 185th chain uses the corrected 145th–185th counts from 0572–0611.
- Corrected 184th-choice chain with a middle Failed at DQ: 0611 extends 0610's corrected 183rd chain A..GB with a dead non-chosen X120 at DP (120th) and live chosen DQ to the corrected 184th chain A..GC (185 nodes, 184th at GB -> GC), with a middle Failed at DQ (121st), chosen DR (122nd) dead, and X121 (121st non-chosen) live. DP (120th) chooses DQ (live); DQ's pad favors DR; DQ's connect to DR fails, so DQ observes Failed on DR, applies exp(-0.1) to DR's slot, and writes the local A..DQ request back unanswered. ES observes DQ Forwarded (1.0, not Failed); DR..A observe Forwarded (1.0). Response is A..DR with answer: None; DR/.../GC and X121 are absent; X121 is not contacted. The test keeps the A..DQ Arc clones outside serve_on, snapshots the A..DQ pre-forward pads, sends one request, reads the pads after send returns, then aborts. X121 is a live non-chosen answerer/leaf; an optional X121 clone can assert no X121 contribution and no Failed observation for X121, but the response absence is the main check. DR/GC are nominal/unstarted because DR is dead. DQ's non-chosen is X121; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119; DP's non-chosen is X120. The expected choices are B at A ... GC at GB, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DQ's computed choice must be DR, the chosen dead forwarder, not X121. If route says X121 at DQ, the pad/fixed source is wrong. The X121 slot is not multiplied (X121 is not contacted), though normalization may rescale it; DQ's chosen/other ~exp(-0.1); DR..A ~1.0. The response is A..DR with answer: None; DR/.../GC and X121 absent. The test proves the chosen Failed at DQ (the one hundred twenty-first choice), the chosen-slot penalty at DQ, the live non-chosen X121 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DQ, and no answer; it does not prove a corrected 185th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DQ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 184th chain uses the corrected 145th–184th counts from 0572–0610.
- Corrected 183rd-choice chain with a dead non-chosen at DP: 0610 extends 0609's corrected 182nd chain A..GA with a middle Failed at DO (119th), chosen DP (120th) dead and X119 (live) non-chosen, to the corrected 183rd chain A..GB (184 nodes, 183rd at GA -> GB), with a dead non-chosen X120 at DP (120th) and a live chosen DQ (121st). DO (119th) chooses DP (live); DP's pad favors DQ; DP's connect to DQ succeeds, so DP relays the chosen path to GB and the answer propagates back. X120 is never contacted and leaves no Failed observation. Response is A..GB with the leaf answer; DQ..GB and EP..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DP Arc clones outside serve_on, snapshots the A..DP pre-forward pads, sends one request, reads the pads after send returns, then aborts. X120 is a dead address, not an engine; there is no X120 clone. DP's non-chosen is X120; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118; DO's non-chosen is X119. The expected choices are B at A ... GB at GA, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DP's computed choice must be DQ, not X120. If route says X120 at DP, the pad/fixed source is wrong. The X120 slot is not multiplied (X120 is not contacted), though normalization may rescale it; DP's chosen/other ~exp(0.1); DQ..GB and EP..A ~1.0. The response is A..GB with the leaf answer; X120 absent. The test proves the dead non-chosen at DP (the one hundred twentieth choice), the live chosen path unaffected, no Failed observation, the full A..GB contribution sequence with the leaf answer, X120 absent, DP's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DP, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DP. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 183rd chain uses the corrected 145th–183rd counts from 0572–0609.
- Corrected 182nd-choice chain with a middle Failed at DO: 0609 extends 0608's corrected 181st chain A..FZ with a dead non-chosen X118 at DN (118th) and live chosen DO to the corrected 182nd chain A..GA (183 nodes, 182nd at FZ -> GA), with a middle Failed at DO (119th), chosen DP (120th) dead, and X119 (119th non-chosen) live. DN (118th) chooses DO (live); DO's pad favors DP; DO's connect to DP fails, so DO observes Failed on DP, applies exp(-0.1) to DP's slot, and writes the local A..DO request back unanswered. EP observes DO Forwarded (1.0, not Failed); DP..A observe Forwarded (1.0). Response is A..DP with answer: None; DP/.../GA and X119 are absent; X119 is not contacted. The test keeps the A..DO Arc clones outside serve_on, snapshots the A..DO pre-forward pads, sends one request, reads the pads after send returns, then aborts. X119 is a live non-chosen answerer/leaf; an optional X119 clone can assert no X119 contribution and no Failed observation for X119, but the response absence is the main check. DP/GA are nominal/unstarted because DP is dead. DO's non-chosen is X119; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117; DN's non-chosen is X118. The expected choices are B at A ... GA at FZ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DO's computed choice must be DP, the chosen dead forwarder, not X119. If route says X119 at DO, the pad/fixed source is wrong. The X119 slot is not multiplied (X119 is not contacted), though normalization may rescale it; DO's chosen/other ~exp(-0.1); DP..A ~1.0. The response is A..DP with answer: None; DP/.../GA and X119 absent. The test proves the chosen Failed at DO (the one hundred nineteenth choice), the chosen-slot penalty at DO, the live non-chosen X119 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DO, and no answer; it does not prove a corrected 183rd+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DO. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 182nd chain uses the corrected 145th–182nd counts from 0572–0608.
- Corrected 181st-choice chain with a dead non-chosen at DN: 0608 extends 0607's corrected 180th chain A..FY with a middle Failed at DM (117th), chosen DN (118th) dead and X117 (live) non-chosen, to the corrected 181st chain A..FZ (182 nodes, 181st at FY -> FZ), with a dead non-chosen X118 at DN (118th) and a live chosen DO (119th). DM (117th) chooses DN (live); DN's pad favors DO; DN's connect to DO succeeds, so DN relays the chosen path to FZ and the answer propagates back. X118 is never contacted and leaves no Failed observation. Response is A..FZ with the leaf answer; DO..FZ and EO..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DN Arc clones outside serve_on, snapshots the A..DN pre-forward pads, sends one request, reads the pads after send returns, then aborts. X118 is a dead address, not an engine; there is no X118 clone. DN's non-chosen is X118; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116; DM's non-chosen is X117. The expected choices are B at A ... FZ at FY, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DN's computed choice must be DO, not X118. If route says X118 at DN, the pad/fixed source is wrong. The X118 slot is not multiplied (X118 is not contacted), though normalization may rescale it; DN's chosen/other ~exp(0.1); DO..FZ and EO..A ~1.0. The response is A..FZ with the leaf answer; X118 absent. The test proves the dead non-chosen at DN (the one hundred eighteenth choice), the live chosen path unaffected, no Failed observation, the full A..FZ contribution sequence with the leaf answer, X118 absent, DN's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DN, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DN. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 181st chain uses the corrected 145th–181st counts from 0572–0607.
- Corrected 180th-choice chain with a middle Failed at DM: 0607 extends 0606's corrected 179th chain A..FX with a dead non-chosen X116 at DL (116th) and live chosen DM to the corrected 180th chain A..FY (181 nodes, 180th at FX -> FY), with a middle Failed at DM (117th), chosen DN (118th) dead, and X117 (117th non-chosen) live. DL (116th) chooses DM (live); DM's pad favors DN; DM's connect to DN fails, so DM observes Failed on DN, applies exp(-0.1) to DN's slot, and writes the local A..DM request back unanswered. EO observes DM Forwarded (1.0, not Failed); DN..A observe Forwarded (1.0). Response is A..DN with answer: None; DN/.../FY and X117 are absent; X117 is not contacted. The test keeps the A..DM Arc clones outside serve_on, snapshots the A..DM pre-forward pads, sends one request, reads the pads after send returns, then aborts. X117 is a live non-chosen answerer/leaf; an optional X117 clone can assert no X117 contribution and no Failed observation for X117, but the response absence is the main check. DN/FY are nominal/unstarted because DN is dead. DM's non-chosen is X117; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115; DL's non-chosen is X116. The expected choices are B at A ... FY at FX, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DM's computed choice must be DN, the chosen dead forwarder, not X117. If route says X117 at DM, the pad/fixed source is wrong. The X117 slot is not multiplied (X117 is not contacted), though normalization may rescale it; DM's chosen/other ~exp(-0.1); DN..A ~1.0. The response is A..DN with answer: None; DN/.../FY and X117 absent. The test proves the chosen Failed at DM (the one hundred seventeenth choice), the chosen-slot penalty at DM, the live non-chosen X117 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DM, and no answer; it does not prove a corrected 181st+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DM. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 180th chain uses the corrected 145th–180th counts from 0572–0606.
- Corrected 179th-choice chain with a dead non-chosen at DL: 0606 extends 0605's corrected 178th chain A..FW with a middle Failed at DK (115th), chosen DL (116th) dead and X115 (live) non-chosen, to the corrected 179th chain A..FX (180 nodes, 179th at FW -> FX), with a dead non-chosen X116 at DL (116th) and a live chosen DM (117th). DK (115th) chooses DL (live); DL's pad favors DM; DL's connect to DM succeeds, so DL relays the chosen path to FX and the answer propagates back. X116 is never contacted and leaves no Failed observation. Response is A..FX with the leaf answer; DM..FX and EM..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DL Arc clones outside serve_on, snapshots the A..DL pre-forward pads, sends one request, reads the pads after send returns, then aborts. X116 is a dead address, not an engine; there is no X116 clone. DL's non-chosen is X116; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114; DK's non-chosen is X115. The expected choices are B at A ... FX at FW, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DL's computed choice must be DM, not X116. If route says X116 at DL, the pad/fixed source is wrong. The X116 slot is not multiplied (X116 is not contacted), though normalization may rescale it; DL's chosen/other ~exp(0.1); DM..FX and EM..A ~1.0. The response is A..FX with the leaf answer; X116 absent. The test proves the dead non-chosen at DL (the one hundred sixteenth choice), the live chosen path unaffected, no Failed observation, the full A..FX contribution sequence with the leaf answer, X116 absent, DL's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DL, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DL. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 179th chain uses the corrected 145th–179th counts from 0572–0605.
- Corrected 178th-choice chain with a middle Failed at DK: 0605 extends 0604's corrected 177th chain A..FV with a dead non-chosen X114 at DJ (114th) and live chosen DK to the corrected 178th chain A..FW (179 nodes, 178th at FV -> FW), with a middle Failed at DK (115th), chosen DL (116th) dead, and X115 (115th non-chosen) live. DJ (114th) chooses DK (live); DK's pad favors DL; DK's connect to DL fails, so DK observes Failed on DL, applies exp(-0.1) to DL's slot, and writes the local A..DK request back unanswered. EM observes DK Forwarded (1.0, not Failed); DL..A observe Forwarded (1.0). Response is A..DL with answer: None; DL/.../FW and X115 are absent; X115 is not contacted. The test keeps the A..DK Arc clones outside serve_on, snapshots the A..DK pre-forward pads, sends one request, reads the pads after send returns, then aborts. X115 is a live non-chosen answerer/leaf; an optional X115 clone can assert no X115 contribution and no Failed observation for X115, but the response absence is the main check. DL/FW are nominal/unstarted because DL is dead. DK's non-chosen is X115; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113; DJ's non-chosen is X114. The expected choices are B at A ... FW at FV, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DK's computed choice must be DL, the chosen dead forwarder, not X115. If route says X115 at DK, the pad/fixed source is wrong. The X115 slot is not multiplied (X115 is not contacted), though normalization may rescale it; DK's chosen/other ~exp(-0.1); DL..A ~1.0. The response is A..DL with answer: None; DL/.../FW and X115 absent. The test proves the chosen Failed at DK (the one hundred fifteenth choice), the chosen-slot penalty at DK, the live non-chosen X115 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DK, and no answer; it does not prove a corrected 179th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DK. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 178th chain uses the corrected 145th–178th counts from 0572–0604.
- Corrected 177th-choice chain with a dead non-chosen at DJ: 0604 extends 0603's corrected 176th chain A..FU with a middle Failed at DI (113th), chosen DJ (114th) dead and X113 (live) non-chosen, to the corrected 177th chain A..FV (178 nodes, 177th at FU -> FV), with a dead non-chosen X114 at DJ (114th) and a live chosen DK (115th). DI (113th) chooses DJ (live); DJ's pad favors DK; DJ's connect to DK succeeds, so DJ relays the chosen path to FV and the answer propagates back. X114 is never contacted and leaves no Failed observation. Response is A..FV with the leaf answer; DK..FV and DI..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..FV Arc clones outside serve_on, snapshots the A..FV pre-forward pads, sends one request, reads the pads after send returns, then aborts. X114 is a dead address, not an engine; there is no X114 clone. DJ's non-chosen is X114; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112; DI's non-chosen is X113. The expected choices are B at A ... FV at FU, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DJ's computed choice must be DK, not X114. If route says X114 at DJ, the pad/fixed source is wrong. The X114 slot is not multiplied (X114 is not contacted), though normalization may rescale it; DJ's chosen/other ~exp(0.1); DK..FV and DI..A ~1.0. The response is A..FV with the leaf answer; X114 absent. The test proves the dead non-chosen at DJ (the one hundred fourteenth choice), the live chosen path unaffected, no Failed observation, the full A..FV contribution sequence with the leaf answer, X114 absent, DJ's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DJ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DJ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 177th chain uses the corrected 145th–177th counts from 0572–0603.
- Corrected 176th-choice chain with a middle Failed at DI: 0603 extends 0602's corrected 175th chain A..FT with a dead non-chosen X112 at DH (112th) and live chosen DI to the corrected 176th chain A..FU (177 nodes, 176th at FT -> FU), with a middle Failed at DI (113th), chosen DJ (114th) dead, and X113 (113th non-chosen) live. DH (112th) chooses DI (live); DI's pad favors DJ; DI's connect to DJ fails, so DI observes Failed on DJ, applies exp(-0.1) to DJ's slot, and writes the local A..DI request back unanswered. DK observes DI Forwarded (1.0, not Failed); DJ..A observe Forwarded (1.0). Response is A..DJ with answer: None; DJ/.../FU and X113 are absent; X113 is not contacted. The test keeps the A..DI Arc clones outside serve_on, snapshots the A..DI pre-forward pads, sends one request, reads the pads after send returns, then aborts. X113 is a live non-chosen answerer/leaf; an optional X113 clone can assert no X113 contribution and no Failed observation for X113, but the response absence is the main check. DJ/FU are nominal/unstarted because DJ is dead. DI's non-chosen is X113; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111; DH's non-chosen is X112. The expected choices are B at A ... FU at FT, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DI's computed choice must be DJ, the chosen dead forwarder, not X113. If route says X113 at DI, the pad/fixed source is wrong. The X113 slot is not multiplied (X113 is not contacted), though normalization may rescale it; DI's chosen/other ~exp(-0.1); DJ..A ~1.0. The response is A..DJ with answer: None; DJ/.../FU and X113 absent. The test proves the chosen Failed at DI (the one hundred thirteenth choice), the chosen-slot penalty at DI, the live non-chosen X113 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DI, and no answer; it does not prove a corrected 177th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DI. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 176th chain uses the corrected 145th–176th counts from 0572–0602.
- Corrected 175th-choice chain with a dead non-chosen at DH: 0602 extends 0601's corrected 174th chain A..FS with a middle Failed at DG (111th) and live chosen DH to the corrected 175th chain A..FT (176 nodes, 175th at FS -> FT), with a dead non-chosen X112 at DH (112th) and a live chosen DI (113th). DG (111th) chooses DH (live); DH's pad favors DI; DH's connect to DI succeeds, so DH relays the chosen path to FT and the answer propagates back. X112 is never contacted and leaves no Failed observation. Response is A..FT with the leaf answer; DI..FT and DG..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..FT Arc clones outside serve_on, snapshots the A..FT pre-forward pads, sends one request, reads the pads after send returns, then aborts. X112 is a dead address, not an engine; there is no X112 clone. DH's non-chosen is X112; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110; DG's non-chosen is X111. The expected choices are B at A ... FT at FS, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DH's computed choice must be DI, not X112. If route says X112 at DH, the pad/fixed source is wrong. The X112 slot is not multiplied (X112 is not contacted), though normalization may rescale it; DH's chosen/other ~exp(0.1); DI..FT and DG..A ~1.0. The response is A..FT with the leaf answer; X112 absent. The test proves the dead non-chosen at DH (the one hundred twelfth choice), the live chosen path unaffected, no Failed observation, the full A..FT contribution sequence with the leaf answer, X112 absent, DH ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DH, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DH. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 175th chain uses the corrected 145th–175th counts from 0572–0601.
- Corrected 174th-choice chain with a middle Failed at DG: 0601 extends 0600's corrected 173rd chain A..FR with a dead non-chosen X110 at DF (110th) and live chosen DG to the corrected 174th chain A..FS (175 nodes, 174th at FR -> FS), with a middle Failed at DG (111th), chosen DH (112th) dead, and X111 (111th non-chosen) live. DF (110th) chooses DG (live); DG's pad favors DH; DG's connect to DH fails, so DG observes Failed on DH, applies exp(-0.1) to DH's slot, and writes the local A..DG request back unanswered. DI observes DG Forwarded (1.0, not Failed); DH..A observe Forwarded (1.0). Response is A..DH with answer: None; DH/.../FS and X111 are absent; X111 is not contacted. The test keeps the A..DG Arc clones outside serve_on, snapshots the A..DG pre-forward pads, sends one request, reads the pads after send returns, then aborts. X111 is a live non-chosen answerer/leaf; an optional X111 clone can assert no X111 contribution and no Failed observation for X111, but the response absence is the main check. DH/FS are nominal/unstarted because DH is dead. DG's non-chosen is X111; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109; DF's non-chosen is X110. The expected choices are B at A ... FS at FR, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DG's computed choice must be DH, the chosen dead forwarder, not X111. If route says X111 at DG, the pad/fixed source is wrong. The X111 slot is not multiplied (X111 is not contacted), though normalization may rescale it; DG's chosen/other ~exp(-0.1); DH..A ~1.0. The response is A..DH with answer: None; DH/.../FS and X111 absent. The test proves the chosen Failed at DG (the one hundred eleventh choice), the chosen-slot penalty at DG, the live non-chosen X111 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DG, and no answer; it does not prove a corrected 175th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DG. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 174th chain uses the corrected 145th–174th counts from 0572–0600.
- Corrected 173rd-choice chain with a dead non-chosen at DF: 0600 extends 0599's corrected 172nd chain A..FQ with a middle Failed at DE (109th) and live chosen DF to the corrected 173rd chain A..FR (174 nodes, 173rd at FQ -> FR), with a dead non-chosen X110 at DF (110th) and a live chosen DG (111th). DE (109th) chooses DF (live); DF's pad favors DG; DF's connect to DG succeeds, so DF relays the chosen path to FR and the answer propagates back. X110 is never contacted and leaves no Failed observation. Response is A..FR with the leaf answer; DG..FR and DE..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..FR Arc clones outside serve_on, snapshots the A..FR pre-forward pads, sends one request, reads the pads after send returns, then aborts. X110 is a dead address, not an engine; there is no X110 clone. DF's non-chosen is X110; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108; DE's non-chosen is X109. The expected choices are B at A ... FR at FQ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DF's computed choice must be DG, not X110. If route says X110 at DF, the pad/fixed source is wrong. The X110 slot is not multiplied (X110 is not contacted), though normalization may rescale it; DF's chosen/other ~exp(0.1); DG..FR and DE..A ~1.0. The response is A..FR with the leaf answer; X110 absent. The test proves the dead non-chosen at DF (the one hundred tenth choice), the live chosen path unaffected, no Failed observation, the full A..FR contribution sequence with the leaf answer, X110 absent, DF ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DF, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DF. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 173rd chain uses the corrected 145th–173rd counts from 0572–0599.
- Corrected 172nd-choice chain with a middle Failed at DE: 0599 extends 0598's corrected 171st chain A..FP with a dead non-chosen X108 at DD (108th) and live chosen DE to the corrected 172nd chain A..FQ (173 nodes, 172nd at FP -> FQ), with a middle Failed at DE (109th), chosen DF (110th) dead, and X109 (109th non-chosen) live. DD (108th) chooses DE (live); DE's pad favors DF; DE's connect to DF fails, so DE observes Failed on DF, applies exp(-0.1) to DF's slot, and writes the local A..DE request back unanswered. DG observes DE Forwarded (1.0, not Failed); DF..A observe Forwarded (1.0). Response is A..DF with answer: None; DF/.../FQ and X109 are absent; X109 is not contacted. The test keeps the A..DE Arc clones outside serve_on, snapshots the A..DE pre-forward pads, sends one request, reads the pads after send returns, then aborts. X109 is a live non-chosen answerer/leaf; an optional X109 clone can assert no X109 contribution and no Failed observation for X109, but the response absence is the main check. DF/FQ are nominal/unstarted because DF is dead. DE's non-chosen is X109; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107; DD's non-chosen is X108. The expected choices are B at A ... FQ at FP, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DE's computed choice must be DF, the chosen dead forwarder, not X109. If route says X109 at DE, the pad/fixed source is wrong. The X109 slot is not multiplied (X109 is not contacted), though normalization may rescale it; DE's chosen/other ~exp(-0.1); DF..A ~1.0. The response is A..DF with answer: None; DF/.../FQ and X109 absent. The test proves the chosen Failed at DE (the one hundred ninth choice), the chosen-slot penalty at DE, the live non-chosen X109 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DE, and no answer; it does not prove a corrected 173rd+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DE. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 172nd chain uses the corrected 145th–172nd counts from 0572–0598.
- Corrected 171st-choice chain with a dead non-chosen at DD: 0598 extends 0597's corrected 170th chain A..FO with a middle Failed at DC (107th) and live chosen DD to the corrected 171st chain A..FP (172 nodes, 171st at FO -> FP), with a dead non-chosen X108 at DD (108th) and a live chosen DE (109th). DC (107th) chooses DD (live); DD's pad favors DE; DD's connect to DE succeeds, so DD relays the chosen path to FP and the answer propagates back. X108 is never contacted and leaves no Failed observation. Response is A..FP with the leaf answer; DE..FP and DC..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..FP Arc clones outside serve_on, snapshots the A..FP pre-forward pads, sends one request, reads the pads after send returns, then aborts. X108 is a dead address, not an engine; there is no X108 clone. DD's non-chosen is X108; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106; DC's non-chosen is X107. The expected choices are B at A ... FP at FO, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DD's computed choice must be DE, not X108. If route says X108 at DD, the pad/fixed source is wrong. The X108 slot is not multiplied (X108 is not contacted), though normalization may rescale it; DD's chosen/other ~exp(0.1); DE..FP and DC..A ~1.0. The response is A..FP with the leaf answer; X108 absent. The test proves the dead non-chosen at DD (the one hundred eighth choice), the live chosen path unaffected, no Failed observation, the full A..FP contribution sequence with the leaf answer, X108 absent, DD ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DD, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DD. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 171st chain uses the corrected 145th–171st counts from 0572–0597.
- Corrected 170th-choice chain with a middle Failed at DC: 0597 extends 0596's corrected 169th chain A..FN with a dead non-chosen X106 at DB (106th) and live chosen DC to the corrected 170th chain A..FO (171 nodes, 170th at FN -> FO), with a middle Failed at DC (107th), chosen DD (108th) dead, and X107 (107th non-chosen) live. DB (106th) chooses DC (live); DC's pad favors DD; DC's connect to DD fails, so DC observes Failed on DD, applies exp(-0.1) to DD's slot, and writes the local A..DC request back unanswered. DE observes DC Forwarded (1.0, not Failed); DD..A observe Forwarded (1.0). Response is A..DD with answer: None; DD/.../FO and X107 are absent; X107 is not contacted. The test keeps the A..DC Arc clones outside serve_on, snapshots the A..DC pre-forward pads, sends one request, reads the pads after send returns, then aborts. X107 is a live non-chosen answerer/leaf; an optional X107 clone can assert no X107 contribution and no Failed observation for X107, but the response absence is the main check. DD/FO are nominal/unstarted because DD is dead. DC's non-chosen is X107; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105; DB's non-chosen is X106. The expected choices are B at A ... FO at FN, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DC's computed choice must be DD, the chosen dead forwarder, not X107. If route says X107 at DC, the pad/fixed source is wrong. The X107 slot is not multiplied (X107 is not contacted), though normalization may rescale it; DC's chosen/other ~exp(-0.1); DD..A ~1.0. The response is A..DD with answer: None; DD/.../FO and X107 absent. The test proves the chosen Failed at DC (the one hundred seventh choice), the chosen-slot penalty at DC, the live non-chosen X107 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DC, and no answer; it does not prove a corrected 171st+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DC. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 170th chain uses the corrected 145th–170th counts from 0572–0596.
- Corrected 169th-choice chain with a dead non-chosen at DB: 0596 extends 0595's corrected 168th chain A..FM with a middle Failed at DA (105th) and live chosen DB to the corrected 169th chain A..FN (170 nodes, 169th at FM -> FN), with a dead non-chosen X106 at DB (106th) and a live chosen DC (107th). DA (105th) chooses DB (live); DB's pad favors DC; DB's connect to DC succeeds, so DB relays the chosen path to FN and the answer propagates back. X106 is never contacted and leaves no Failed observation. Response is A..FN with the leaf answer; DC..FN and DA..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..FN Arc clones outside serve_on, snapshots the A..FN pre-forward pads, sends one request, reads the pads after send returns, then aborts. X106 is a dead address, not an engine; there is no X106 clone. DB's non-chosen is X106; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104; DA's non-chosen is X105. The expected choices are B at A ... FN at FM, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DB's computed choice must be DC, not X106. If route says X106 at DB, the pad/fixed source is wrong. The X106 slot is not multiplied (X106 is not contacted), though normalization may rescale it; DB's chosen/other ~exp(0.1); DC..FN and DA..A ~1.0. The response is A..FN with the leaf answer; X106 absent. The test proves the dead non-chosen at DB (the one hundred sixth choice), the live chosen path unaffected, no Failed observation, the full A..FN contribution sequence with the leaf answer, X106 absent, DB ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at DB, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at DB. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 169th chain uses the corrected 145th–169th counts from 0572–0595.
- Corrected 168th-choice chain with a middle Failed at DA: 0595 extends 0594's corrected 167th chain A..FL with a dead non-chosen X104 at CZ (104th) and live chosen DA to the corrected 168th chain A..FM (169 nodes, 168th at FL -> FM), with a middle Failed at DA (105th), chosen DB (106th) dead, and X105 (105th non-chosen) live. CZ (104th) chooses DA (live); DA's pad favors DB; DA's connect to DB fails, so DA observes Failed on DB, applies exp(-0.1) to DB's slot, and writes the local A..DA request back unanswered. DC observes DA Forwarded (1.0, not Failed); DB..A observe Forwarded (1.0). Response is A..DB with answer: None; DB/.../FM and X105 are absent; X105 is not contacted. The test keeps the A..DA Arc clones outside serve_on, snapshots the A..DA pre-forward pads, sends one request, reads the pads after send returns, then aborts. X105 is a live non-chosen answerer/leaf; an optional X105 clone can assert no X105 contribution and no Failed observation for X105, but the response absence is the main check. DB/FM are nominal/unstarted because DB is dead. DA's non-chosen is X105; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103; CZ's non-chosen is X104. The expected choices are B at A ... FM at FL, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. DA's computed choice must be DB, the chosen dead forwarder, not X105. If route says X105 at DA, the pad/fixed source is wrong. The X105 slot is not multiplied (X105 is not contacted), though normalization may rescale it; DA's chosen/other ~exp(-0.1); DB..A ~1.0. The response is A..DB with answer: None; DB/.../FM and X105 absent. The test proves the chosen Failed at DA (the one hundred fifth choice), the chosen-slot penalty at DA, the live non-chosen X105 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at DA, and no answer; it does not prove a corrected 169th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at DA. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 168th chain uses the corrected 145th–168th counts from 0572–0594.
- Corrected 167th-choice chain with a dead non-chosen at CZ: 0594 extends 0593's corrected 166th chain A..FK with a middle Failed at CY (103rd) and live chosen CZ to the corrected 167th chain A..FL (168 nodes, 167th at FK -> FL), with a dead non-chosen X104 at CZ (104th) and a live chosen DA (105th). CY (103rd) chooses CZ (live); CZ's pad favors DA; CZ's connect to DA succeeds, so CZ relays the chosen path to FL and the answer propagates back. X104 is never contacted and leaves no Failed observation. Response is A..FL with the leaf answer; DA..FL and CY..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..FL Arc clones outside serve_on, snapshots the A..FL pre-forward pads, sends one request, reads the pads after send returns, then aborts. X104 is a dead address, not an engine; there is no X104 clone. CZ's non-chosen is X104; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102; CY's non-chosen is X103. The expected choices are B at A ... FL at FK, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CZ's computed choice must be DA, not X104. If route says X104 at CZ, the pad/fixed source is wrong. The X104 slot is not multiplied (X104 is not contacted), though normalization may rescale it; CZ's chosen/other ~exp(0.1); DA..FL and CY..A ~1.0. The response is A..FL with the leaf answer; X104 absent. The test proves the dead non-chosen at CZ (the one hundred fourth choice), the live chosen path unaffected, no Failed observation, the full A..FL contribution sequence with the leaf answer, X104 absent, CZ ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CZ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CZ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 167th chain uses the corrected 145th–167th counts from 0572–0593.
- Corrected 166th-choice chain with a middle Failed at CY: 0593 extends 0592's corrected 165th chain A..FJ with a dead non-chosen X102 at CX (102nd) and live chosen CY to the corrected 166th chain A..FK (167 nodes, 166th at FJ -> FK), with a middle Failed at CY (103rd), chosen CZ (104th) dead, and X103 (103rd non-chosen) live. CX (102nd) chooses CY (live); CY's pad favors CZ; CY's connect to CZ fails, so CY observes Failed on CZ, applies exp(-0.1) to CZ's slot, and writes the local A..CY request back unanswered. DX observes CY Forwarded (1.0, not Failed); DW..A observe Forwarded (1.0). Response is A..CY with answer: None; CZ/.../FK and X103 are absent; X103 is not contacted. The test keeps the A..CY Arc clones outside serve_on, snapshots the A..CY pre-forward pads, sends one request, reads the pads after send returns, then aborts. X103 is a live non-chosen answerer/leaf; an optional X103 clone can assert no X103 contribution and no Failed observation for X103, but the response absence is the main check. CZ/FK are nominal/unstarted because CZ is dead. CY's non-chosen is X103; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101; CX's non-chosen is X102. The expected choices are B at A ... FK at FJ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CY's computed choice must be CZ, the chosen dead forwarder, not X103. If route says X103 at CY, the pad/fixed source is wrong. The X103 slot is not multiplied (X103 is not contacted), though normalization may rescale it; CY's chosen/other ~exp(-0.1); DX..A ~1.0. The response is A..CY with answer: None; CZ/.../FK and X103 absent. The test proves the chosen Failed at CY (the one hundred third choice), the chosen-slot penalty at CY, the live non-chosen X103 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CY, and no answer; it does not prove a corrected 167th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CY. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 166th chain uses the corrected 145th–166th counts from 0572–0592.
- Corrected 165th-choice chain with a dead non-chosen at CX: 0592 extends 0591's corrected 164th chain A..FI with a middle Failed at CW (101st) and live chosen CX to the corrected 165th chain A..FJ (166 nodes, 165th at FI -> FJ), with a dead non-chosen X102 at CX (102nd) and a live chosen CY (103rd). CW (101st) chooses CX (live); CX's pad favors CY; CX's connect to CY succeeds, so CX relays the chosen path to FJ and the answer propagates back. X102 is never contacted and leaves no Failed observation. Response is A..FJ with the leaf answer; CY..FJ and CW..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..FJ Arc clones outside serve_on, snapshots the A..FJ pre-forward pads, sends one request, reads the pads after send returns, then aborts. X102 is a dead address, not an engine; there is no X102 clone. CX's non-chosen is X102; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100; CW's non-chosen is X101. The expected choices are B at A ... FJ at FI, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CX's computed choice must be CY, not X102. If route says X102 at CX, the pad/fixed source is wrong. The X102 slot is not multiplied (X102 is not contacted), though normalization may rescale it; CX's chosen/other ~exp(0.1); CY..FJ and CW..A ~1.0. The response is A..FJ with the leaf answer; X102 absent. The test proves the dead non-chosen at CX (the one hundred second choice), the live chosen path unaffected, no Failed observation, the full A..FJ contribution sequence with the leaf answer, X102 absent, CX ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CX, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CX. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 165th chain uses the corrected 145th–165th counts from 0572–0591.
- Corrected 164th-choice chain with a middle Failed at CW: 0591 extends 0590's corrected 163rd chain A..FH with a dead non-chosen X101 at CW (101st) and live chosen CX to the corrected 164th chain A..FI (165 nodes, 164th at FH -> FI), with a middle Failed at CW (101st), chosen CX (102nd) dead, and X101 (101st non-chosen) live. CV (100th) chooses CW (live); CW's pad favors CX; CW's connect to CX fails, so CW observes Failed on CX, applies exp(-0.1) to CX's slot, and writes the local A..CW request back unanswered. CV observes CW Forwarded (1.0, not Failed); CU..A observe Forwarded (1.0). Response is A..CW with answer: None; CX/.../FI and X101 are absent; X101 is not contacted. The test keeps the A..CW Arc clones outside serve_on, snapshots the A..CW pre-forward pads, sends one request, reads the pads after send returns, then aborts. X101 is a live non-chosen answerer/leaf; an optional X101 clone can assert no X101 contribution and no Failed observation for X101, but the response absence is the main check. CX/FI are nominal/unstarted because CX is dead. CW's non-chosen is X101; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100. The expected choices are B at A ... FI at FH, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CW's computed choice must be CX, the chosen dead forwarder, not X101. If route says X101 at CW, the pad/fixed source is wrong. The X101 slot is not multiplied (X101 is not contacted), though normalization may rescale it; CW's chosen/other ~exp(-0.1); CV..A ~1.0. The response is A..CW with answer: None; CX/.../FI and X101 absent. The test proves the chosen Failed at CW (the one hundred first choice), the chosen-slot penalty at CW, the live non-chosen X101 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CW, and no answer; it does not prove a corrected 165th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CW (0590 covers the dead non-chosen at CW in the corrected 163rd chain; a dead non-chosen at CW in the corrected 164th chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 164th chain uses the corrected 145th–164th counts from 0572–0590.
- Corrected 163rd-choice chain with a dead non-chosen at CW: 0590 extends 0589's corrected 162nd chain A..FG with a middle Failed at CV (100th), chosen CW dead, and X100 live non-chosen to the corrected 163rd chain A..FH (164 nodes, 163rd at FG -> FH), with a dead non-chosen X101 at CW (101st) and a live chosen CX (102nd). CV (100th) chooses CW (live); CW's pad favors CX, not X101; CW's connect to CX succeeds, so CW relays the chosen path to FH and the answer propagates back. X101 is never contacted and leaves no Failed observation. CX..FH and CU..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. Response is A..FH with the leaf answer. The test keeps the A..FH Arc clones outside serve_on, snapshots the A..FH pre-forward pads, sends one request, reads the pads after send returns, then aborts. X101 is a dead address, not an engine; there is no X101 clone. CW's non-chosen is X101; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99; CV's non-chosen is X100. The expected choices are B at A ... FH at FG, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CW's computed choice must be CX, not X101. If route says X101 at CW, the pad/fixed source is wrong. The X101 slot is not multiplied (X101 is not contacted), though normalization may rescale it; CW's chosen/other ~exp(0.1); CX..FH and CU..A ~1.0. The response is A..FH with the leaf answer; X101 absent. The test proves the dead non-chosen at CW (the one hundred first choice), the live chosen path unaffected, no Failed observation, the full A..FH contribution sequence with the leaf answer, X101 absent, CW's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CW, a corrected 164th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CW. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 163rd chain uses the corrected 145th–163rd counts from 0572–0589.
- Corrected 162nd-choice chain with a middle Failed at CV: 0589 extends 0588's corrected 161st chain A..FF with a dead non-chosen X100 at CV (100th) and live chosen CW to the corrected 162nd chain A..FG (163 nodes, 162nd at FF -> FG), with a middle Failed at CV (100th), chosen CW (101st) dead, and X100 (100th non-chosen) live. CU (99th) chooses CV (live); CV's pad favors CW; CV's connect to CW fails, so CV observes Failed on CW, applies exp(-0.1) to CW's slot, and writes the local A..CV request back unanswered. CU observes CV Forwarded (1.0, not Failed); CU..A observe Forwarded (1.0). Response is A..CV with answer: None; CW/.../FG and X100 are absent; X100 is not contacted. The test keeps the A..CV Arc clones outside serve_on, snapshots the A..CV pre-forward pads, sends one request, reads the pads after send returns, then aborts. X100 is a live non-chosen answerer/leaf; an optional X100 clone can assert no X100 contribution and no Failed observation for X100, but the response absence is the main check. CW/FG are nominal/unstarted because CW is dead. CV's non-chosen is X100; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99. The expected choices are B at A ... FG at FF, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CV's computed choice must be CW, the chosen dead forwarder, not X100. If route says X100 at CV, the pad/fixed source is wrong. The X100 slot is not multiplied (X100 is not contacted), though normalization may rescale it; CV's chosen/other ~exp(-0.1); CU..A ~1.0. The response is A..CV with answer: None; CW/.../FG and X100 absent. The test proves the chosen Failed at CV (the one hundredth choice), the chosen-slot penalty at CV, the live non-chosen X100 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CV, and no answer; it does not prove a corrected 163rd+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CV (0588 covers the dead non-chosen at CV in the corrected 161st chain; a dead non-chosen at CV in the corrected 162nd chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 162nd chain uses the corrected 145th–162nd counts from 0572–0588.
- Corrected 161st-choice chain with a dead non-chosen at CV: 0588 extends 0587's corrected 160th chain A..FE with a middle Failed at CU (99th), chosen CV dead, and X99 live non-chosen to the corrected 161st chain A..FF (162 nodes, 161st at FE -> FF), with a dead non-chosen X100 at CV (100th) and a live chosen CW (101st). CU (99th) chooses CV (live); CV's pad favors CW, not X100; CV's connect to CW succeeds, so CV relays the chosen path to FF and the answer propagates back. X100 is never contacted and leaves no Failed observation. CW..FF and CU..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. Response is A..FF with the leaf answer. The test keeps the A..FF Arc clones outside serve_on, snapshots the A..FF pre-forward pads, sends one request, reads the pads after send returns, then aborts. X100 is a dead address, not an engine; there is no X100 clone. CV's non-chosen is X100; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98; CU's non-chosen is X99. The expected choices are B at A ... FF at FE, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CV's computed choice must be CW, not X100. If route says X100 at CV, the pad/fixed source is wrong. The X100 slot is not multiplied (X100 is not contacted), though normalization may rescale it; CV's chosen/other ~exp(0.1); CW..FF and CU..A ~1.0. The response is A..FF with the leaf answer; X100 absent. The test proves the dead non-chosen at CV (the one hundredth choice), the live chosen path unaffected, no Failed observation, the full A..FF contribution sequence with the leaf answer, X100 absent, CV's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CV, a corrected 162nd+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CV. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 161st chain uses the corrected 145th–161st counts from 0572–0587.
- Corrected 160th-choice chain with a middle Failed at CU: 0587 extends 0586's corrected 159th chain A..FD with a dead non-chosen X99 at CU (99th) and live chosen CV to the corrected 160th chain A..FE (161 nodes, 160th at FD -> FE), with a middle Failed at CU (99th), chosen CV (100th) dead, and X99 (99th non-chosen) live. CT (98th) chooses CU (live); CU's pad favors CV; CU's connect to CV fails, so CU observes Failed on CV, applies exp(-0.1) to CV's slot, and writes the local A..CU request back unanswered. CT observes CU Forwarded (1.0, not Failed); CS..A observe Forwarded (1.0). Response is A..CU with answer: None; CV/.../FE and X99 are absent; X99 is not contacted. The test keeps the A..CU Arc clones outside serve_on, snapshots the A..CU pre-forward pads, sends one request, reads the pads after send returns, then aborts. X99 is a live non-chosen answerer/leaf; an optional X99 clone can assert no X99 contribution and no Failed observation for X99, but the response absence is the main check. CV/FE are nominal/unstarted because CV is dead. CU's non-chosen is X99; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98. The expected choices are B at A ... FE at FD, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CU's computed choice must be CV, the chosen dead forwarder, not X99. If route says X99 at CU, the pad/fixed source is wrong. The X99 slot is not multiplied (X99 is not contacted), though normalization may rescale it; CU's chosen/other ~exp(-0.1); CT..A ~1.0. The response is A..CU with answer: None; CV/.../FE and X99 absent. The test proves the chosen Failed at CU (the ninety-ninth choice), the chosen-slot penalty at CU, the live non-chosen X99 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CU, and no answer; it does not prove a corrected 161st+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CU (0586 covers the dead non-chosen at CU in the corrected 159th chain; a dead non-chosen at CU in the corrected 160th chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 160th chain uses the corrected 145th–160th counts from 0572–0586.
- Corrected 159th-choice chain with a dead non-chosen at CU: 0586 extends 0585's corrected 158th chain A..FC with a middle Failed at CT (98th), chosen CU dead, and X98 live non-chosen to the corrected 159th chain A..FD (160 nodes, 159th at FC -> FD), with a dead non-chosen X99 at CU (99th) and a live chosen CV (100th). CT (98th) chooses CU (live); CU's pad favors CV, not X99; CU's connect to CV succeeds, so CU relays the chosen path to FD and the answer propagates back. X99 is never contacted and leaves no Failed observation. CV..FD and CS..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. Response is A..FD with the leaf answer. The test keeps the A..FD Arc clones outside serve_on, snapshots the A..FD pre-forward pads, sends one request, reads the pads after send returns, then aborts. X99 is a dead address, not an engine; there is no X99 clone. CU's non-chosen is X99; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97; CT's non-chosen is X98. The expected choices are B at A ... FD at FC, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CU's computed choice must be CV, not X99. If route says X99 at CU, the pad/fixed source is wrong. The X99 slot is not multiplied (X99 is not contacted), though normalization may rescale it; CU's chosen/other ~exp(0.1); CV..FD and CS..A ~1.0. The response is A..FD with the leaf answer; X99 absent. The test proves the dead non-chosen at CU (the ninety-ninth choice), the live chosen path unaffected, no Failed observation, the full A..FD contribution sequence with the leaf answer, X99 absent, CU's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CU, a corrected 160th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CU. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 159th chain uses the corrected 145th–159th counts from 0572–0585.
- Corrected 158th-choice chain with a middle Failed at CT: 0585 extends 0584's corrected 157th chain A..FB with a dead non-chosen X98 at CT (98th) and live chosen CU to the corrected 158th chain A..FC (159 nodes, 158th at FB -> FC), with a middle Failed at CT (98th), chosen CU (99th) dead, and X98 (98th non-chosen) live. CS (97th) chooses CT (live); CT's pad favors CU; CT's connect to CU fails, so CT observes Failed on CU, applies exp(-0.1) to CU's slot, and writes the local A..CT request back unanswered. CS observes CT Forwarded (1.0, not Failed); CR..A observe Forwarded (1.0). Response is A..CT with answer: None; CU/.../FC and X98 are absent; X98 is not contacted. The test keeps the A..CT Arc clones outside serve_on, snapshots the A..CT pre-forward pads, sends one request, reads the pads after send returns, then aborts. X98 is a live non-chosen answerer/leaf; an optional X98 clone can assert no X98 contribution and no Failed observation for X98, but the response absence is the main check. CU/FC are nominal/unstarted because CU is dead. CT's non-chosen is X98; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97. The expected choices are B at A ... FC at FB, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CT's computed choice must be CU, the chosen dead forwarder, not X98. If route says X98 at CT, the pad/fixed source is wrong. The X98 slot is not multiplied (X98 is not contacted), though normalization may rescale it; CT's chosen/other ~exp(-0.1); CS..A ~1.0. The response is A..CT with answer: None; CU/.../FC and X98 absent. The test proves the chosen Failed at CT (the ninety-eighth choice), the chosen-slot penalty at CT, the live non-chosen X98 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CT, and no answer; it does not prove a corrected 159th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CT (0584 covers the dead non-chosen at CT in the corrected 157th chain; a dead non-chosen at CT in the corrected 158th chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 158th chain uses the corrected 145th–158th counts from 0572–0584.
- Corrected 157th-choice chain with a dead non-chosen at CT: 0584 extends 0583's corrected 156th chain A..FA with a middle Failed at CS (97th), chosen CT dead, and X97 live non-chosen to the corrected 157th chain A..FB (158 nodes, 157th at FA -> FB), with a dead non-chosen X98 at CT (98th) and a live chosen CU (99th). CS (97th) chooses CT (live); CT's pad favors CU, not X98; CT's connect to CU succeeds, so CT relays the chosen path to FB and the answer propagates back. X98 is never contacted and leaves no Failed observation. CU..FB and CR..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. Response is A..FB with the leaf answer. The test keeps the A..FB Arc clones outside serve_on, snapshots the A..FB pre-forward pads, sends one request, reads the pads after send returns, then aborts. X98 is a dead address, not an engine; there is no X98 clone. CT's non-chosen is X98; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96; CS's non-chosen is X97. The expected choices are B at A ... FB at FA, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CT's computed choice must be CU, not X98. If route says X98 at CT, the pad/fixed source is wrong. The X98 slot is not multiplied (X98 is not contacted), though normalization may rescale it; CT's chosen/other ~exp(0.1); CU..FB and CR..A ~1.0. The response is A..FB with the leaf answer; X98 absent. The test proves the dead non-chosen at CT (the ninety-eighth choice), the live chosen path unaffected, no Failed observation, the full A..FB contribution sequence with the leaf answer, X98 absent, CT's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CT, a corrected 158th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CT. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 157th chain uses the corrected 145th–157th counts from 0572–0583.
- Corrected 156th-choice chain with a middle Failed at CS: 0583 extends 0582's corrected 155th chain A..EZ with a dead non-chosen X97 at CS (97th) and live chosen CT to the corrected 156th chain A..FA (157 nodes, 156th at EZ -> FA), with a middle Failed at CS (97th), chosen CT (98th) dead, and X97 (97th non-chosen) live. CR (96th) chooses CS (live); CS's pad favors CT; CS's connect to CT fails, so CS observes Failed on CT, applies exp(-0.1) to CT's slot, and writes the local A..CS request back unanswered. CR observes CS Forwarded (1.0, not Failed); CQ..A observe Forwarded (1.0). Response is A..CS with answer: None; CT/.../FA and X97 are absent; X97 is not contacted. The test keeps the A..CS Arc clones outside serve_on, snapshots the A..CS pre-forward pads, sends one request, reads the pads after send returns, then aborts. X97 is a live non-chosen answerer/leaf; an optional X97 clone can assert no X97 contribution and no Failed observation for X97, but the response absence is the main check. CT/FA are nominal/unstarted because CT is dead. CS's non-chosen is X97; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96. The expected choices are B at A ... FA at EZ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CS's computed choice must be CT, the chosen dead forwarder, not X97. If route says X97 at CS, the pad/fixed source is wrong. The X97 slot is not multiplied (X97 is not contacted), though normalization may rescale it; CS's chosen/other ~exp(-0.1); CR..A ~1.0. The response is A..CS with answer: None; CT/.../FA and X97 absent. The test proves the chosen Failed at CS (the ninety-seventh choice), the chosen-slot penalty at CS, the live non-chosen X97 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CS, and no answer; it does not prove a corrected 157th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CS (0582 covers the dead non-chosen at CS in the corrected 155th chain; a dead non-chosen at CS in the corrected 156th chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 156th chain uses the corrected 145th–156th counts from 0572–0582.
- Corrected 155th-choice chain with a dead non-chosen at CS: 0582 extends 0581's corrected 154th chain A..EY with a middle Failed at CR (96th), chosen CS dead, and X96 live non-chosen to the corrected 155th chain A..EZ (156 nodes, 155th at EY -> EZ), with a dead non-chosen X97 at CS (97th) and a live chosen CT (98th). CR (96th) chooses CS (live); CS's pad favors CT, not X97; CS's connect to CT succeeds, so CS relays the chosen path to EZ and the answer propagates back. X97 is never contacted and leaves no Failed observation. CT..EZ and CR..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. Response is A..EZ with the leaf answer. The test keeps the A..EZ Arc clones outside serve_on, snapshots the A..EZ pre-forward pads, sends one request, reads the pads after send returns, then aborts. X97 is a dead address, not an engine; there is no X97 clone. CS's non-chosen is X97; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95; CR's non-chosen is X96. The expected choices are B at A ... EZ at EY, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CS's computed choice must be CT, not X97. If route says X97 at CS, the pad/fixed source is wrong. The X97 slot is not multiplied (X97 is not contacted), though normalization may rescale it; CS's chosen/other ~exp(0.1); CT..EZ and CR..A ~1.0. The response is A..EZ with the leaf answer; X97 absent. The test proves the dead non-chosen at CS (the ninety-seventh choice), the live chosen path unaffected, no Failed observation, the full A..EZ contribution sequence with the leaf answer, X97 absent, CS's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CS, a corrected 156th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CS. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 155th chain uses the corrected 145th–155th counts from 0572–0581.
- Corrected 154th-choice chain with a middle Failed at CR: 0581 extends 0580's corrected 153rd chain A..EX with a dead non-chosen X96 at CR (96th) and live chosen CS to the corrected 154th chain A..EY (155 nodes, 154th at EW -> EY), with a middle Failed at CR (96th), chosen CS (97th) dead, and X96 (96th non-chosen) live. CQ (95th) chooses CR (live); CR's pad favors CS; CR's connect to CS fails, so CR observes Failed on CS, applies exp(-0.1) to CS's slot, and writes the local A..CR request back unanswered. CQ observes CR Forwarded (1.0, not Failed); CO..A observe Forwarded (1.0). Response is A..CR with answer: None; CS/.../EY and X96 are absent; X96 is not contacted. The test keeps the A..CR Arc clones outside serve_on, snapshots the A..CR pre-forward pads, sends one request, reads the pads after send returns, then aborts. X96 is a live non-chosen answerer/leaf; an optional X96 clone can assert no X96 contribution and no Failed observation for X96, but the response absence is the main check. CS/EY are nominal/unstarted because CS is dead. CR's non-chosen is X96; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95. The expected choices are B at A ... EY at EW, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CR's computed choice must be CS, the chosen dead forwarder, not X96. If route says X96 at CR, the pad/fixed source is wrong. The X96 slot is not multiplied (X96 is not contacted), though normalization may rescale it; CR's chosen/other ~exp(-0.1); CQ..A ~1.0. The response is A..CR with answer: None; CS/.../EY and X96 absent. The test proves the chosen Failed at CR (the ninety-sixth choice), the chosen-slot penalty at CR, the live non-chosen X96 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CR, and no answer; it does not prove a corrected 155th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CR (0580 covers the dead non-chosen at CR in the corrected 153rd chain; a dead non-chosen at CR in the corrected 154th chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 154th chain uses the corrected 145th–154th counts from 0572–0580.
- Corrected 153rd-choice chain with a dead non-chosen at CR: 0580 extends 0579's corrected 152nd chain A..EW with a middle Failed at CQ (95th), chosen CR dead, and X95 live non-chosen to the corrected 153rd chain A..EX (154 nodes, 153rd at EW -> EX), with a dead non-chosen X96 at CR (96th) and a live chosen CS (97th). CQ (95th) chooses CR (live); CR's pad favors CS, not X96; CR's connect to CS succeeds, so CR relays the chosen path to EX and the answer propagates back. X96 is never contacted and leaves no Failed observation. CS..EX and CQ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. Response is A..EX with the leaf answer. The test keeps the A..EX Arc clones outside serve_on, snapshots the A..EX pre-forward pads, sends one request, reads the pads after send returns, then aborts. X96 is a dead address, not an engine; there is no X96 clone. CR's non-chosen is X96; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94; CQ's non-chosen is X95. The expected choices are B at A ... EX at EW, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CR's computed choice must be CS, not X96. If route says X96 at CR, the pad/fixed source is wrong. The X96 slot is not multiplied (X96 is not contacted), though normalization may rescale it; CR's chosen/other ~exp(0.1); CS..EX and CQ..A ~1.0. The response is A..EX with the leaf answer; X96 absent. The test proves the dead non-chosen at CR (the ninety-sixth choice), the live chosen path unaffected, no Failed observation, the full A..EX contribution sequence with the leaf answer, X96 absent, CR's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CR, a corrected 154th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CR. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 153rd chain uses the corrected 145th–153rd counts from 0572–0579.
- Corrected 152nd-choice chain with a middle Failed at CQ: 0579 extends 0578's corrected 151st chain A..EV with a dead non-chosen X95 at CQ (95th) and live chosen CR to the corrected 152nd chain A..EW (153 nodes, 152nd at EV -> EW), with a middle Failed at CQ (95th), chosen CR (96th) dead, and X95 (95th non-chosen) live. CP chooses CQ (live); CQ's pad favors CR; CQ's connect to CR fails, so CQ observes Failed on CR, applies exp(-0.1) to CR's slot, and writes the local A..CQ request back unanswered. CO..A observe CQ Forwarded (1.0, not Failed); only CQ observes Failed on CR. Response is A..CQ with answer: None; CR/.../EW and X95 are absent; X95 is not contacted. The test keeps the A..CQ Arc clones outside serve_on, snapshots the A..CQ pre-forward pads, sends one request, reads the pads after send returns, then aborts. CR is a dead address, not an engine; there is no CR clone. X95 is a live non-chosen answerer/leaf; an optional X95 clone can assert no X95 contribution and no Failed observation for X95, but the response absence is the main check. CR/EW are nominal/unstarted because CR is dead. CQ's non-chosen is X95; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94. The expected choices are B at A ... EW at EV, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CQ's computed choice must be CR, the chosen dead forwarder, not X95. If route says X95 at CQ, the pad/fixed source is wrong. The X95 slot is not multiplied (X95 is not contacted), though normalization may rescale it; CQ's chosen/other ~exp(-0.1); CP..A ~1.0. The response is A..CQ with answer: None; CR/.../EW and X95 absent. The test proves the chosen Failed at CQ (the ninety-fifth choice), the chosen-slot penalty at CQ, the live non-chosen X95 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CQ, and no answer; it does not prove a corrected 153rd+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CQ (0578 covers the dead non-chosen at CQ in the corrected 151st chain; a dead non-chosen at CQ in the corrected 152nd chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 152nd chain uses the corrected 145th–152nd counts from 0572–0578.
- Corrected 151st-choice chain with a dead non-chosen at CQ: 0578 extends 0577's corrected 150th chain A..EU with a middle Failed at CP (94th), chosen CQ dead, and X94 live to the corrected 151st chain A..EV (152 nodes, 151st at EU -> EV), with a dead non-chosen X95 at CQ (95th) and a live chosen CR (96th). CP chooses CQ (live); CQ's pad favors CR; CQ's connect to CR succeeds, so CQ relays the chosen path to EV and the answer propagates back. X95 is never contacted and leaves no Failed observation. The response is A..EV with the leaf answer; CR..EV and CP..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The design keeps the A..EV Arc clones outside serve_on, snapshots the A..EV pre-forward pads, sends one request, reads the pads after send returns, then aborts. X95 is a dead address, not an engine; there is no X95 clone. X95 is a dead non-chosen answerer/leaf. CQ's non-chosen is X95; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93; CP's non-chosen is X94. The expected choices are B at A ... EV at EU, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CQ's computed choice must be CR, not X95. If route says X95 at CQ, the pad/fixed source is wrong. The X95 slot is not multiplied (X95 is not contacted), though normalization may rescale it; CQ's chosen/other ~exp(0.1); CR..EV and CP..A ~1.0. The response is A..EV with the leaf answer; X95 absent. The test proves the dead non-chosen at CQ (the ninety-fifth choice) in the corrected 151-choice chain, the live chosen path unaffected, no Failed observation, the full A..EV contribution sequence with the leaf answer, X95 absent, CQ's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CQ, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CQ. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 151st chain uses the corrected 145th–151st counts from 0572–0577.
- Corrected 150th-choice chain with a middle Failed at CP: 0577 extends 0576's corrected 149th chain A..ET with a dead non-chosen X94 at CP (94th) and live chosen CQ to the corrected 150th chain A..EU (151 nodes, 150th at ET -> EU), with a middle Failed at CP (94th), chosen CQ (95th) dead, and X94 (94th non-chosen) live. CO chooses CP (live); CP's pad favors CQ; CP's connect to CQ fails, so CP observes Failed on CQ, applies exp(-0.1) to CQ's slot, and writes the local A..CP request back unanswered. CN..A observe CP Forwarded (1.0, not Failed); only CP observes Failed on CQ. Response is A..CP with answer: None; CQ/.../EU and X94 are absent; X94 is not contacted. The test keeps the A..CP Arc clones outside serve_on, snapshots the A..CP pre-forward pads, sends one request, reads the pads after send returns, then aborts. CQ is a dead address, not an engine; there is no CQ clone. X94 is a live non-chosen answerer/leaf; an optional X94 clone can assert no X94 contribution and no Failed observation for X94, but the response absence is the main check. CQ/EU are nominal/unstarted because CQ is dead. CP's non-chosen is X94; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93. The expected choices are B at A ... EU at ET, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CP's computed choice must be CQ, the chosen dead forwarder, not X94. If route says X94 at CP, the pad/fixed source is wrong. The X94 slot is not multiplied (X94 is not contacted), though normalization may rescale it; CP's chosen/other ~exp(-0.1); CO..A ~1.0. The response is A..CP with answer: None; CQ/.../EU and X94 absent. The test proves the chosen Failed at CP (the ninety-fourth choice), the chosen-slot penalty at CP, the live non-chosen X94 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CP, and no answer; it does not prove a corrected 151st+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CP (0576 covers the dead non-chosen at CP in the corrected 149th chain; a dead non-chosen at CP in the corrected 150th chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 150th chain uses the corrected 145th–150th counts from 0572–0576.
- Corrected 149th-choice chain with a dead non-chosen at CP: 0576 extends 0575's corrected 148th chain A..ES with a middle Failed at CO (93rd), chosen CP dead, and X93 live to the corrected 149th chain A..ET (150 nodes, 149th at ES -> ET), with a dead non-chosen X94 at CP (94th) and a live chosen CQ (95th). CO chooses CP (live); CP's pad favors CQ; CP's connect to CQ succeeds, so CP relays the chosen path to ET and the answer propagates back. X94 is never contacted and leaves no Failed observation. The response is A..ET with the leaf answer; CQ..ET and CO..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The design keeps the A..ET Arc clones outside serve_on, snapshots the A..ET pre-forward pads, sends one request, reads the pads after send returns, then aborts. X94 is a dead address, not an engine; there is no X94 clone. X94 is a dead non-chosen answerer/leaf. CP's non-chosen is X94; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92; CO's non-chosen is X93. The expected choices are B at A ... ET at ES, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CP's computed choice must be CQ, not X94. If route says X94 at CP, the pad/fixed source is wrong. The X94 slot is not multiplied (X94 is not contacted), though normalization may rescale it; CP's chosen/other ~exp(0.1); CQ..ET and CO..A ~1.0. The response is A..ET with the leaf answer; X94 absent. The test proves the dead non-chosen at CP (the ninety-fourth choice) in the corrected 149-choice chain, the live chosen path unaffected, no Failed observation, the full A..ET contribution sequence with the leaf answer, X94 absent, CP's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CP, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CP. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 149th chain uses the corrected 145th–149th counts from 0572–0575.
- Corrected 148th-choice chain with a middle Failed at CO: 0575 extends 0574's corrected 147th chain A..ER with a dead non-chosen X93 at CO (93rd) and live chosen CP to the corrected 148th chain A..ES (149 nodes, 148th at ER -> ES), with a middle Failed at CO (93rd), chosen CP (94th) dead, and X93 (93rd non-chosen) live. CN chooses CO (live); CO's pad favors CP; CO's connect to CP fails, so CO observes Failed on CP, applies exp(-0.1) to CP's slot, and writes the local A..CO request back unanswered. CN..A observe CO Forwarded (1.0, not Failed); only CO observes Failed on CP. Response is A..CO with answer: None; CP/.../ES and X93 are absent; X93 is not contacted. The test keeps the A..CO Arc clones outside serve_on, snapshots the A..CO pre-forward pads, sends one request, reads the pads after send returns, then aborts. CP is a dead address, not an engine; there is no CP clone. X93 is a live non-chosen answerer/leaf; an optional X93 clone can assert no X93 contribution and no Failed observation for X93, but the response absence is the main check. CP/ES are nominal/unstarted because CP is dead. CO's non-chosen is X93; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92. The expected choices are B at A ... ES at ER, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CO's computed choice must be CP, the chosen dead forwarder, not X93. If route says X93 at CO, the pad/fixed source is wrong. The X93 slot is not multiplied (X93 is not contacted), though normalization may rescale it; CO's chosen/other ~exp(-0.1); CN..A ~1.0. The response is A..CO with answer: None; CP/.../ES and X93 absent. The test proves the chosen Failed at CO (the ninety-third choice), the chosen-slot penalty at CO, the live non-chosen X93 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CO, and no answer; it does not prove a corrected 149th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CO (0574 covers the dead non-chosen at CO in the corrected 147th chain; a dead non-chosen at CO in the corrected 148th chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 148th chain uses the corrected 145th–148th counts from 0572–0574.
- Corrected 147th-choice chain with a dead non-chosen at CO: 0574 extends 0573's corrected 146th chain A..EQ with a middle Failed at CN (92nd), chosen CO dead, and X92 live to the corrected 147th chain A..ER (148 nodes, 147th at EQ -> ER), with a dead non-chosen X93 at CO (93rd) and a live chosen CP (94th). CN chooses CO (live); CO's pad favors CP; CO's connect to CP succeeds, so CO relays the chosen path to ER and the answer propagates back. X93 is never contacted and leaves no Failed observation. The response is A..ER with the leaf answer; CP..ER and CN..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The design keeps the A..ER Arc clones outside serve_on, snapshots the A..ER pre-forward pads, sends one request, reads the pads after send returns, then aborts. X93 is a dead address, not an engine; there is no X93 clone. X93 is a dead non-chosen answerer/leaf. CO's non-chosen is X93; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91; CN's non-chosen is X92. The expected choices are B at A ... ER at EQ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CO's computed choice must be CP, not X93. If route says X93 at CO, the pad/fixed source is wrong. The X93 slot is not multiplied (X93 is not contacted), though normalization may rescale it; CO's chosen/other ~exp(0.1); CP..ER and CN..A ~1.0. The response is A..ER with the leaf answer; X93 absent. The test proves the dead non-chosen at CO (the ninety-third choice) in the corrected 147-choice chain, the live chosen path unaffected, no Failed observation, the full A..ER contribution sequence with the leaf answer, X93 absent, CO's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CO, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CO. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 147th chain uses the corrected 145th/146th/147th counts from 0572–0573.
- Corrected 146th-choice chain with a middle Failed at CN: 0573 extends 0572's corrected 145th chain A..EP with a dead non-chosen X92 at CN (92nd) and live chosen CO to the corrected 146th chain A..EQ (147 nodes, 146th at EP -> EQ), with a middle Failed at CN (92nd), chosen CO (93rd) dead, and X92 (92nd non-chosen) live. CN's pad favors CO; CN's connect to CO fails, so CN observes Failed on CO, applies exp(-0.1) to CO's slot, and writes the local A..CN request back unanswered. CM..A observe CN Forwarded (1.0, not Failed); only CN observes Failed on CO. Response is A..CN with answer: None; CO/.../EQ and X92 are absent; X92 is not contacted. The test keeps the A..CN Arc clones outside serve_on, snapshots the A..CN pre-forward pads, sends one request, reads the pads after send returns, then aborts. CO is a dead address, not an engine; there is no CO clone. X92 is a live non-chosen answerer/leaf; an optional X92 clone can assert no X92 contribution and no Failed observation for X92, but the response absence is the main check. CO/EQ are nominal/unstarted because CO is dead. CN's non-chosen is X92; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91. The expected choices are B at A ... EQ at EP, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CN's computed choice must be CO, the chosen dead forwarder, not X92. If route says X92 at CN, the pad/fixed source is wrong. The X92 slot is not multiplied (X92 is not contacted), though normalization may rescale it; CN's chosen/other ~exp(-0.1); CM..A ~1.0. The response is A..CN with answer: None; CO/.../EQ and X92 absent. The test proves the chosen Failed at CN (the ninety-second choice), the chosen-slot penalty at CN, the live non-chosen X92 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CN, and no answer; it does not prove a corrected 147th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CN (0572 covers the dead non-chosen at CN in the corrected 145th chain; a dead non-chosen at CN in the corrected 146th chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The corrected 146th chain uses the corrected 145th/146th count from 0572.
- Correction of the 0569–0571 chain counts and a corrected 145th-choice dead non-chosen at CN: 0572 records that 0569 is called the 142nd choice but ends at DO (119th node), 0570 is called the 143rd but ends at DP (120th), and 0571 is called the 144th but ends at DQ (122nd). The correct chains are A..EM for 142 choices, A..EN for 143, and A..EO for 144. The 0569 CL (90th) middle-Failed response A..CL and the 0571 CM (91st) middle-Failed response A..CM are unchanged because those chains stop before the leaf; 0570's CM (91st) dead non-chosen full-chain response must end at EN with the leaf answer, not at DP. The corrected 145th chain is A..EP (146 nodes, 145 choices), with the 145th choice at EO -> EP; it has a dead non-chosen X92 at CN (92nd) and a live chosen CO (93rd). CN's pad favors CO; CN's connect to CO succeeds, so CN relays the chosen path to EP and the answer propagates back. X92 is never contacted and leaves no Failed observation. The response is A..EP with the leaf answer; CO..EP and CM..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The design keeps the A..EP Arc clones outside serve_on, snapshots the A..EP pre-forward pads, sends one request, reads the pads after send returns, then aborts. X92 is a dead address, not an engine; there is no X92 clone. CN's non-chosen is X92; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90; CM's non-chosen is X91. The expected choices are B at A ... EO at EP, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CN's computed choice must be CO, not X92. If route says X92 at CN, the pad/fixed source is wrong. The X92 slot is not multiplied (X92 is not contacted), though normalization may rescale it; CN's chosen/other ~exp(0.1); CO..EP and CM..A ~1.0. The response is A..EP with the leaf answer; X92 absent. The test proves the dead non-chosen at CN (the ninety-second choice) in the corrected 145-choice chain, the live chosen path unaffected, no Failed observation, the full A..EP contribution sequence with the leaf answer, X92 absent, CN's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CN, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CN. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. The 0569–0571 corrections are to proposed documentation, not observations; those findings remain committed unchanged.
- Hundred-and-fourteenth-choice chain with a middle Failed at CM: 0571 extends 0570 from a dead non-chosen at CM (the ninety-first choice) in a 143-choice chain to a middle Failed at CM (the ninety-first choice) in a 144-choice chain. The nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ has DQ as the leaf and X1–X144 non-chosen slots; A=1 ... DQ=145, the 144th choice is at DP choosing DQ. The critical segment is BZ (78th) CA (live), CA (79th) CB (live), CB (80th) CC (live), CC (81st) CD (live), CD (82nd) CE (live), CE (83rd) CF (live), CF (84th) CG (live), CG (85th) CH (live), CH (86th) CI (live), CI (87th) CJ (live), CJ (88th) CK (live), CK (89th) CL (live), CL (90th) CM (live), and CM (91st) has CN (chosen dead) and X91 (live non-chosen); CM's pad favors CN. CM's connect to CN fails, so CM observes Failed on CN, applies exp(-0.1) to CN's slot, and writes the local A..CM request back unanswered. CL observes CM Forwarded (1.0, not Failed); CK..A observe Forwarded (1.0). The response is A..CM with answer: None; CN/CO/.../DQ and X91 are absent; X91 is not contacted. No upstream Failed occurs; only CM observes Failed on CN. The test keeps the A..CM Arc clones outside serve_on, snapshots the A..CM pre-forward pads, sends one request, reads the pads after send returns, then aborts. CN is a dead address, not an engine; there is no CN clone. X91 is a live non-chosen answerer/leaf; an optional X91 clone can assert no X91 contribution and no Failed observation for X91, but the response absence is the main check. CN..DQ are nominal/unstarted because CN is dead. CM's non-chosen is X91; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90. The expected choices are B at A ... DP at DQ, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CM's computed choice must be CN, the chosen dead forwarder, not X91. If route says X91 at CM, the pad/fixed source is wrong. The X91 slot is not multiplied (X91 is not contacted), though normalization may rescale it; CM's chosen/other ~exp(-0.1); CL..A ~1.0. The response is A..CM with answer: None; CN/CO/.../DQ and X91 absent. The test proves the chosen Failed at CM (the ninety-first choice), the chosen-slot penalty at CM, the live non-chosen X91 non-contact/non-penalty, the upstream Forwarded no-ops, the contribution sequence stopping at CM, and no answer; it does not prove a 145th+ chain, convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead non-chosen at CM (0570 covers the dead non-chosen at CM in a 143-choice chain; a dead non-chosen at CM in a 144-choice chain would be a different case). The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. 0563 corrected 0561's response sequence, hop count, and snapshot range; 0571 uses the correct live set A..CM and snapshots A..CM, not one engine beyond the live set.
- Hundred-and-thirteenth-choice chain with a dead non-chosen at CM: 0570 extends 0569 from a middle Failed at CL (the ninetieth choice) in a 142-choice chain to a dead non-chosen at CM (the ninety-first choice) in a 143-choice chain. The nominal chain A->B->...->BV->BW->BX->BY->BZ->CA->CB->CC->CD->CE->CF->CG->CH->CI->CJ->CK->CL->CM->CN->CO->CP->CQ->CR->CS->CT->CU->CV->CW->CX->CY->CZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP->DQ->DR->DS->DT->DU->DV->DW->DX->DY->DZ->DA->DB->DC->DD->DE->DF->DG->DH->DI->DJ->DK->DL->DM->DN->DO->DP has DP as the leaf and X1–X143 non-chosen slots; A=1 ... DP=144, the 143rd choice is at DO choosing DP. The critical segment is BZ (78th) CA (live), CA (79th) CB (live), CB (80th) CC (live), CC (81st) CD (live), CD (82nd) CE (live), CE (83rd) CF (live), CF (84th) CG (live), CG (85th) CH (live), CH (86th) CI (live), CI (87th) CJ (live), CJ (88th) CK (live), CK (89th) CL (live), CL (90th) CM (live), and CM (91st) has CN (chosen live) and X91 (dead non-chosen); CM's pad favors CN. CM's connect to CN succeeds, so CM relays the chosen path to DP and the answer propagates back. X91 is never contacted and leaves no Failed observation. The response is A..DP with the leaf answer; CN..DP and DN..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. The test keeps the A..DP Arc clones outside serve_on, snapshots the A..DP pre-forward pads, sends one request, reads the pads after send returns, then aborts. X91 is a dead address, not an engine; there is no X91 clone. CM's non-chosen is X91; BX's non-chosen is X76; BZ's non-chosen is X78; CA's non-chosen is X79; CB's non-chosen is X80; CC's non-chosen is X81; CD's non-chosen is X82; CE's non-chosen is X83; CF's non-chosen is X84; CG's non-chosen is X85; CH's non-chosen is X86; CI's non-chosen is X87; CJ's non-chosen is X88; CK's non-chosen is X89; CL's non-chosen is X90. The expected choices are B at A ... DP at DO, computed with route from pre-forward pads and contribution chain values; fixed RandomSource or the real source; do not assume the first neighbor is chosen. CM's computed choice must be CN, not X91. If route says X91 at CM, the pad/fixed source is wrong. The X91 slot is not multiplied (X91 is not contacted), though normalization may rescale it; CM's chosen/other ~exp(0.1); the upstream ~1.0. The response is A..DP with the leaf answer; X91 absent. The test proves the dead non-chosen at CM in a 143-choice nominal chain, the live chosen path unaffected, no Failed observation, the full A..DP contribution sequence with the leaf answer, X91 absent, CM's chosen/other ~exp(0.1), and the upstream ~1.0; it does not prove a middle Failed at CM (a 91st-position chosen Failure would be a different case), convergence/recovery (0407), pad persistence, client policy (0417/0419/0422/0424/0426), or a dead chosen node at CM. The 50ms sleep is not a readiness barrier; no source readiness API. Proposed, not present; the source repo is not modified and no test was run. 0563 corrected 0561's response sequence, hop count, and snapshot range; 0570 uses the correct live set A..DP and snapshots A..DP, not one engine beyond the live set.
- The cross-repository dependency boundaries: oag-mesh and oag-imagination build
  from base core/crypto/storage at locked git revisions and their adapters read
  base peers/tensor pads through one-shot `open_pool` paths, with no event-log
  read and no inspected graph-row write (though `open_pool` can run base
  migrations); oag-listend and oag-collisions have no OAG dependency or import;
  data-roads has no implementation; and the oag-listend HTTP CONNECT tunnel is a
  test-only proxy, not a daemon carrier. No inspected repo reads another's event
  log at runtime.
- Data Roads proposal boundaries and unresolved requirements.

No target tests or services were executed. Coverage is not complete.

## Evidence labels

- **Observed:** exercised under recorded conditions. None yet.
- **Implemented:** supported by inspected code.
- **Documented intent:** stated by docs or comments.
- **Inferred:** reasoned interpretation with uncertainty.
- **Proposed:** future behavior, not current behavior.
- **Unknown:** insufficient evidence.

No target tests, services, migrations, or deployments have been run.
