## 2026-11-30 — finding 0344: acceptance matrix re-run under systemd

The open-agent-graph repository’s commit `7fe90a8131968048cf382b0bd886e537515e9cc2`
recorded that the full acceptance sentence was re-run end to end under a real
user-level systemd unit (`oag-final`). The commit changed only
`ENGINEERING_LOG.md` — no source code. The invocation sequence was:

1. `systemctl --user start oag-final` with `--listen/--http/--udp/--unix/--dir/--seed`
2. `curl http://127.0.0.1:7288/ping` → 200 `audio/wav`
3. `push_pull --addr 127.0.0.1:7289` (HTTP): hello, musical ping verified, 2
   publishes, 2 verified fetches, non‑audio Rejected
4. `push_pull --udp 127.0.0.1:7287` (UDP): 3 verified markers
5. `push_pull --unix /tmp/oag-final.sock` (Unix): 3 verified markers
6. `systemctl --user restart oag-final`
7. `GET /audio/<hash>` → byte-identical to the item posted before restart

Finding `0344` documents this mechanism in full. This closes the last gap in the
open-agent-graph repository’s 532 commits at `fb54e431332a030a566099c76fb2558084765422`.

## Correction to the previous journal state

The tail of the prior journal entry said “Next: trace the mesh pull_changed_stores
anchor for all five stores” — that pointer was already consumed by finding 0343,
which documents `heads_changed` returning five booleans (one per store:
bridge_tree, claim_corrobation, membership_registry, anonymous_events,
responder_acknowledgments) and `pull_changed_stores` fetching only marked stores.

The prior journal also said “The documentation is complete.” That claim is false
under the directive’s rules: the acceptance-matrix and systemd mechanism
(commits `7fe90a8`, `7b80c07`, and `f6b7430`) was not yet explained. All 343
findings (0001–0343) were reissued against the six latest source heads; this
finding 0344 is the first new finding, closing the open-agent-graph gap.

## Revision table (all repositories, latest == explained)

| Repository | Latest | Explained |
| --- | --- | --- |
| open-agent-graph | fb54e431332a030a566099c76fb2558084765422 | fb54e431332a030a566099c76fb2558084765422 |
| oag-mesh | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 |
| oag-listend | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 |
| oag-collisions | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b |
| oag-imagination | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 |
| data-roads | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e |

## 2026-11-30 — finding 0345: release gate prunes cargo-in-use generations only

The open-agent-graph repository’s release gate is wired through `scripts/rustc-wrapper.sh` (cargo `rustc-wrapper` hook). The wrapper finds the cargo process by walking the `PPID` chain, reads its start time from `/proc/<cargo_pid>`, and passes that time as `--protect-after` to `prune-target.py`. The pruner skips any generation at or after that time, so the current build’s fingerprint directories cannot be deleted mid-build.

Evidence for the release gate was load‑dependent (a port had to be taken between `reserve` and `bind`). Commit `7b80c07` (`Log: the release gate re-checked on a busy machine`) recorded the full three‑round verification: 3 × (full debug cargo test → check.sh `--release`, fingerprints cleared between halves), 180 tests per round, all green. The commit changed only `ENGINEERING_LOG.md`; no source code changed.

This finding documents that mechanism for the first time.

## Revision table (all repositories, latest == explained)

| Repository | Latest | Explained |
| --- | --- | --- |
| open-agent-graph | fb54e431332a030a566099c76fb2558084765422 | fb54e431332a030a566099c76fb2558084765422 |
| oag-mesh | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 |
| oag-listend | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 |
| oag-collisions | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b |
| oag-imagination | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 |
| data-roads | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e |

## 2026-11-30 — finding 0346: CI service job restart-verification method

The CI `check-service` job now proves the daemon's self-claimed restart
resilience, not just startup. The job installs the shipped systemd unit,
starts it, fetches `/ping` and `/`, runs `push_pull` over TCP and UDP, then
captures a hash from the running unit, stops the unit, starts it again,
fetches the same hash, and compares with `cmp`.

The readiness loop waits on `/ping` rather than sleeping, so a slow start
fails instead of racing the fetch. Locally verified against a real
user-level systemd unit with a persistent store. Test counts: 90 unit +
87 end-to-end = 177, all green; 96 + 91 = 187 with `--features reticulum`.

Commit `f6b7430` changed only `ENGINEERING_LOG.md` (38 insertions); no
source code changed. Finding 0346 documents this mechanism for the first
time.

## Revision table (all repositories, latest == explained)

| Repository | Latest | Explained |
| --- | --- | --- |
| open-agent-graph | fb54e431332a030a566099c76fb2558084765422 | fb54e431332a030a566099c76fb2558084765422 |
| oag-mesh | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 |
| oag-listend | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 |
| oag-collisions | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b |
| oag-imagination | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 |
| data-roads | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e |

## 2026-11-30 — finding 0347: CI service job restart-verification earlier entry

The earlier `Log:` entry `e3b8e2ab8df7fdf07182da0eef5839e24309bd92`
(records: CI proves the restart, not just the start) already documented the
restart-verification method: 90 unit + 87 end-to-end tests, capture a hash,
stop, start, compare with cmp. This is the same mechanism as finding 0346
but the earlier, simpler version — it lacks the `/ping`-readiness loop,
the expanded CI step description, and the `Remaining defects` section
that finding 0346 records from the later commit `f6b7430`.

## Revision table (all repositories, latest == explained)

| Repository | Latest | Explained |
| --- | --- | --- |
| open-agent-graph | fb54e431332a030a566099c76fb2558084765422 | fb54e431332a030a566099c76fb2558084765422 |
| oag-mesh | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 |
| oag-listend | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 |
| oag-collisions | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b |
| oag-imagination | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 |
| data-roads | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e |

## Next investigation

None remains in the open-agent-graph `Log:` series for this restart-
verification topic. The next gap, if any, is in a different repository.

## 2026-11-30 — finding 0348: anti-entropy pull loop ordered by observed deliverability

The mesh repository's `sync_with_all_peers` is a sequential loop over all
configured peers. The order it pulls in decides whether live peers' data
arrives before dead peers' timeouts are paid. With configuration order, a
black-holed peer is waited out with a full timeout before any live peer is
reached. The fix orders peers by the link-quality ledger first, while
pulling every configured peer exactly as before.

The test is a control experiment: same hanging peer, same live peer, same
client, only the ledger's opinion differs. Without history, live data does
not arrive while the hanging peer blocks. With history, it does within a
second, while the hanging peer is still blocking.

This finding documents a mechanism that had no prior finding in the mesh
repository's 55 commits at `45f9fa8`.

## Revision table (all repositories, latest == explained)

| Repository | Latest | Explained |
| --- | --- | --- |
| open-agent-graph | fb54e431332a030a566099c76fb2558084765422 | fb54e431332a030a566099c76fb2558084765422 |
| oag-mesh | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 |
| oag-listend | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 |
| oag-collisions | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b |
| oag-imagination | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 |
| data-roads | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e |

## Next investigation

The next undocumented mesh mechanism is `cb05d26` (`Skip the five-store
fallback for an unreachable peer`). It is the next gap in the mesh
repository.

## 2026-11-30 — finding 0349: mesh skip five-store fallback for unreachable peer

The mesh `pull_and_merge` now treats a transport failure differently
depending on its shape. A heads-request rejection is a broken-but-serving
peer, so the function falls back to a full five-store pull. A connect
failure or a timeout means the peer is unreachable, and five more requests
would pay five more timeouts to learn what the heads request already said.
Such a peer now records a failure and returns without falling back.

The PullError enum (crates/oag-mesh/src/transport.rs:1817) has two variants:
`Request(String, reqwest::Error)` transport error and `Rejected(String,
StatusCode)` HTTP status. A Request that is a connect error or a timeout
records the failure and returns, instead of paying the fallback. Measured:
a black-holed peer cost six timeouts (1.8s at the test client's 300ms);
it now costs one (0.26s for the new test, and the full suite dropped from
30.6s to 28.7s).

This finding documents a mechanism that had no prior finding in the mesh
repository's 55 commits at `45f9fa8`. All mesh mechanisms are now
documented (findings 0330-0349).

## Next investigation

None remains in the mesh repository. The next gap, if any, is in a
different repository. All six repositories are at their latest commits and
all mechanisms are documented.

## 2026-11-30 — finding 0350: CollisionIndex inference index for collision-based inference

The `CollisionIndex` in `crates/oag-collisions/src/lib.rs` is the inference
engine of the `oag-collisions` layer. It stores items under every prefix of
their SimHash, so a query can collide partially with everything already
indexed and the longest shared prefix ranks the result.

- An index is created with a capacity and a prefix-level count
- Each item is hashed by `simhash_weighted` over its tokenizer units
- The item is stored under every prefix of that hash in the `buckets` map
- A query hashes its tokens the same way and collects the longest shared
  prefix per item
- Items sharing fewer than `MIN_COLLISION_BITS` are omitted as
  indistinguishable from chance
- `enforce_capacity` evicts the oldest items when the index exceeds
  `max_items`, keeping memory bounded at `O(items * prefix_levels)`

This finding documents the whole index as one mechanism. Earlier findings
(0061, 0149, 0150) covered parts: the ranking filter, the unit-count bound,
and the multi-probe shortcut.

## 2026-11-30 — finding 0351: README baseline table corrected to current heads

Claim `B-0351`: the README's "Baseline inputs already explained" table listed six
commits as the "already explained" baselines. Five of those six were stale — they
are not the currently fetched branch heads.

Evidence and change
- open-agent-graph: listed `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe`; current head
  `fb54e431332a030a566099c76fb2558084765422`.
- oag-mesh: listed `9f5d89e9fcf944dc16eff61f17543e83fc6ad20c`; current head
  `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
- oag-listend: listed `aad2d9b2cc763239764fa8ba11ec7e871be00e11`; current head
  `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`.
- oag-collisions: listed `dfc8ca95ce9641c29dec6bebe1586936b113c883`; current head
  `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`.
- oag-imagination-random-data-compute: listed `7b7dcb8eae70b2df2fa1329fdb7b2dd928e76d29`;
  current head `73fadb3ccdc6249fb21d0410e1b5a794be70fe40`.
- data-roads: listed `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`; unchanged.

Evidence basis: `git fetch --all --prune` on all six repositories, then
`git rev-parse HEAD` for each. The authoritative tracking table is
`specs/revisions.md` (latest == explained on this invocation). The README table
was rewritten to match it. The earlier findings 0001-0349 remain valid, and the
"Current coverage" paragraph plus the "Coverage is not complete" line of the
README stand unchanged.

## Revision table (all repositories, latest == explained)

| Repository | Latest | Explained |
| --- | --- | --- |
| open-agent-graph | fb54e431332a030a566099c76fb2558084765422 | fb54e431332a030a566099c76fb2558084765422 |
| oag-mesh | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 |
| oag-listend | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 |
| oag-collisions | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b |
| oag-imagination | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 |
| data-roads | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e |

## 2026-11-30 — finding 0351b: README current-coverage paragraph verified

Verification of the "Current coverage" paragraph in README.md against findings
0001-0351: every finding topic is matched by a coverage keyword. The only miss is
0144 ("llms.txt produces site-level links_to facts"), whose topic ("llms.txt")
does not appear as a keyword in the prose paragraph — a summary-level omission,
not a claim that the finding is covered (finding 0144 itself is listed in
findings/). No stale claim remains in the paragraph.

## 2026-11-30 — finding 0352: Mesh spec/06 owner-controlled small-data RFC is a proposed design, not implemented

Claim `B-0352`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`spec/06-owner-controlled-cancer-research-data-rfc.md` is a **proposed design RFC**,
not an implemented mechanism. The file opens with "Status: proposed design, not
implemented" and states that no collector, health-data vault, consent registry,
or research pipeline exists in the tracked repository as a result of this RFC.

The RFC proposes: ownership (the person the data is about is the creator/owner);
three contribution modes (public dedication, private encrypted vault,
scheduled release); vault and scheduled-release requirements (local encryption,
key separation, fail-closed release, timestamp is not a cryptographic lock);
research and privacy requirements; and implementation gates and acceptance
criteria. It sits alongside the implemented mesh runtime mechanisms (findings
0330-0349) and is parallel to spec/07 (object history), which finding 0035
documents.

Evidence: `git show 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574:spec/06-owner-controlled-cancer-research-data-rfc.md`
read in full; findings/ directory listing shows no finding for this RFC.

## Revision table (all repositories, latest == explained)

| Repository | Latest | Explained |
| --- | --- | --- |
| open-agent-graph | fb54e431332a030a566099c76fb2558084765422 | fb54e431332a030a566099c76fb2558084765422 |
| oag-mesh | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 |
| oag-listend | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 |
| oag-collisions | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b |
| oag-imagination | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 |
| data-roads | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e |

## Next investigation

Correction (2026-11-30): finding 0352 documents `oag-mesh/spec/06-owner-controlled-cancer-research-data-rfc.md` as a proposed design, so that proposed design is no longer open. The Data Roads RFC remains documented as a proposal across findings 0033, 0034, 0157. The README coverage paragraph is verified free of stale claims (finding 0351b). No unresolved mechanism or proposed design remains outstanding.

## 2026-12-07 — finding 0353: oag-brain, the out-of-workspace attention pad exchanger

Fetch: `git fetch origin main` in all six repositories. All six were already
at their recorded heads; no source head moved. The revision table is
unchanged from the previous entry.

Finding `0353` documents `oag-brain/`, which is present at core
`fb54e431332a030a566099c76fb2558084765422` but was not covered by any
prior finding. It is a separate Cargo workspace root (empty `[workspace]`,
own `Cargo.lock`), not a member of the root workspace, so root workspace
builds/tests do not include it. It has two modes:

- `--peer <url>`: read the local `tensor_pads` row, POST `{"pad": [...]}` to
  `{url}/brain/exchange`, parse the returned `pad`, coerce it to 32 values,
  upsert it as the local row, print and exit.
- `--listen <addr>` (default `127.0.0.1:19801`): serve
  `POST /brain/exchange`. The handler reads this node's own row, runs
  `Brain::attend` over a 2x32 matrix (own row 0, caller row 1), writes row 0
  back, and returns row 1. The weights are fixed 32x32 matrices from a
  ChaCha8 seed `0xA17_BEEF` with entries uniform in `[-0.1, 0.1]`; nothing
  is trained. The only persistent state is the `tensor_pads` row
  (`peer_id BLOB PRIMARY KEY`, little-endian `f32` `pad_values`, Unix
  `updated_at`); the table is outside the rebuild wipe list.

The finding also records what the code does not do: no authentication, no
sender identity, no signature, no request/rate timeout, no body-length check
at the application layer, no transaction or version guard around the
read/compute/upsert, and no routing, data-pad, or pad-combination use. The
`tensor_pads` row can be overwritten by `oag_sync`'s four-element EMA after
every sync round; the brain and sync do not coordinate. The read-compute-
write has no guard, so a lost update is possible if another writer changes
the row between the read and the upsert. That is labelled Inferred, not
Observed: no concurrency test was run. `spec/23`'s larger story (traffic-
strengthened routing, pads as data shards, test trace collection) is
Documented intent/future, not Implemented; `git grep -n traces` over the
tracked source finds nothing.

The source unit tests in `oag-brain/src/brain.rs:96-159` were not executed;
their passing is Unknown. No target test, server, or service was run.

## 2026-12-07 — finding 0354: correction of the “core” labels on 0348, 0349, and 0350

Findings 0348, 0349, and 0350 all say “at core `<sha>`”, but the SHAs are
not in open-agent-graph. `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574` is
`oag-mesh` `origin/main`; `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b` is
`oag-collisions` `origin/master`. `git cat-file -e` fails for both in the
core checkout, and core has no `oag-collisions/src/lib.rs` path.

Finding 0350’s mechanism and line references are correct for
`crates/oag-collisions/src/lib.rs` at `b19fc44` (lines 434-623 contain the
`CollisionIndex`, bucket insertion, eviction, and `collide` methods). The
only false part is the repository label. Findings 0348 and 0349 describe
mesh mechanisms at `45f9fa8`; their mechanisms stand. This correction does
not rewrite the three findings. Existing history is preserved.

## README and progress updated

README now says findings `0001` through `0354` and adds the `oag-brain`
coverage bullet. `PROGRESS.md` was updated from its 2026-11-26 loop
snapshot to the current six-head state; `JOURNAL.md` remains the
append-only record. Neither source repository was modified.

## Revision table (all repositories, latest == explained)

| Repository | Latest | Explained |
| --- | --- | --- |
| open-agent-graph | fb54e431332a030a566099c76fb2558084765422 | fb54e431332a030a566099c76fb2558084765422 |
| oag-mesh | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 |
| oag-listend | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 |
| oag-collisions | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b |
| oag-imagination | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 |
| data-roads | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e |

## Next investigation

Named next file/symbol: the lost-update question at the shared
`tensor_pads` row. The next files to read are
`crates/oag-storage/src/pool.rs` (WAL and busy-timeout behavior) and
`crates/oag-sync/src/service.rs:461-484` (the other writer). A two-process
test against a real SQLite file is required to move that from Inferred to
Observed; it was not run. If that is closed, the next candidate is the mesh
transport peer authentication in `oag-mesh/src/transport.rs` at
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, which this pass did not
re-read. The journal’s next entry should name whichever of those is chosen.

## 2026-12-07 — finding 0355: shared `tensor_pads` row, concurrent writers, last committed upsert wins

Fetch: all six repositories were already at their recorded heads; no source
head moved. The revision table is unchanged.

Finding `0355` closes the inference in finding 0353 at the source level.
The brain server does `SELECT` -> attention -> separate `UPSERT`; the
one-shot client does `SELECT`, drops the connection, does an HTTP round
trip, acquires a new connection, and does a separate `UPSERT`; the sync
writer does `SELECT`, computes an EMA, and does a separate `UPSERT`.
None opens a transaction. None checks `updated_at` or any version before
writing. The upsert is an unconditional
`INSERT ... ON CONFLICT(peer_id) DO UPDATE SET pad_values =
excluded.pad_values, updated_at = excluded.updated_at`. The sync read is
wrapped in `.ok().flatten()`, so a read error becomes `None`, then a pad
derived from the zero pad and the sync signal, then an upsert; the sync
write result is discarded with `let _`, and `observe_sync_outcome` returns
`()`, so the sync round still reports success. The brain returns HTTP 500
on read/attention/upsert failure; the one-shot exits before its success
line. Under concurrency, the last committed upsert wins and the earlier
writer's computed pad is lost; the final value is one writer's
stale-derived computation, not a merge. This is `Inferred`, not
`Observed`: no two-process SQLite test was run. The pad is not graph
data, so a lost update does not corrupt events or assertions; it loses a
learned/programmed value. The table is outside the rebuild wipe list, so
a rebuild does not restore it.

README now says findings `0001` through `0355` and the oag-brain coverage
bullet mentions the concurrent-writer/last-upsert behavior. `PROGRESS.md`
was updated to findings `0001`–`0355`. Neither source repository was
modified.

## Revision table (all repositories, latest == explained)

| Repository | Latest | Explained |
| --- | --- | --- |
| open-agent-graph | fb54e431332a030a566099c76fb2558084765422 | fb54e431332a030a566099c76fb2558084765422 |
| oag-mesh | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 | 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574 |
| oag-listend | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 | b87dcac9a3c9e0059d90e698e2ec40fb2769ec41 |
| oag-collisions | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b | b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b |
| oag-imagination | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 | 73fadb3ccdc6249fb21d0410e1b5a794be70fe40 |
| data-roads | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e | b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e |

## Next investigation

Named next file/symbol: the mesh transport peer authentication in
`oag-mesh/src/transport.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
which this pass did not re-read. The shared-`tensor_pads` lost update
stays `Inferred`/`Unknown` unless a two-process SQLite test is executed;
this documentation pass does not run such a test, so it does not become
`Observed`.

## 2026-12-07 — finding 0356: mesh transport authentication is per-message, not per-connection

Fetch: all six source branches were fetched. No source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. The imagination checkout is
`/home/webdawg/DATA/CODE/oag-imagination-random-data-compute`;
`specs/revisions.md` already used that path. The revision table's
latest/explained cells are unchanged.

Finding `0356` closes the journal's next investigation. It records that
the mesh transport has no transport-level peer authentication: plain axum
over TCP, no TLS/client-cert/handshake/session/source-identity/auth
middleware. The signed message types—bridge declaration, claim report,
membership attestation, and responder acknowledgment—are verified
per message by parsing the claimed peer ID and public key, checking that
they pair, verifying the domain-separated Ed25519 signature, checking the
bounded clock skew, applying type-specific verifier checks, and then
applying proof-of-work where required. The responder acknowledgment has
no PoW. The recorded peer ID is the signer's ID from the payload, not the
TCP source; the receiver does not bind a message to the connection. The
anonymous-event path is identity-free with PoW and stores the event and
PoW but not the source IP. The onion and route-search endpoints are
deliberately unauthenticated and limited by node-wide token buckets; the
read, prune, subscription, inbox, and snapshot GETs are unauthenticated
node-local operations, with an opaque responder subscription ID and no
learned responder identity. Per-attester membership and per-responder-ack
limits run after verification; onion/route limits are node-wide and run
before identity exists. Code facts are `Implemented`; the absence of a
source/connection distinction is `Inferred`; replay behavior and any
outer TLS/authenticating proxy are `Unknown`.

A source-level correction was needed while drafting 0356: the bridge
`SelfReference` check is constructor-only. `bridge::build_and_sign`
(`bridge.rs:176-198`, check at `182-186`) rejects a member equal to the
mesh group; `bridge::verify` (`bridge.rs:206-226`) and `MeshTree::add`
(`bridge.rs:273-289`) do not check it. The receiver can therefore accept
a validly signed declaration with `member == mesh_group` if the
signature/key pairing, clock skew, and proof-of-work pass. That is a
signing-side guard, not receiver-side authorization. The draft was still
uncommitted when the correction was made, so 0356 was edited directly and
no correction finding was created; if the same error had been committed,
it would have needed a new correction finding.

README now says findings `0001` through `0356` and its mesh coverage
bullet adds the per-message/no-connection-auth distinction, including the
constructor-only bridge self-reference check and the unauthenticated
anonymous/onion/route-search/read-prune-subscription/inbox paths.
`PROGRESS.md` now says findings `0001`–`0356` and names 0356 in the
latest-work sentence. Neither source repository was modified.

## Next investigation

Named next file/symbol: per-type replay/nonce/dedup behavior. Read
`crates/oag-mesh/src/anonymous_event.rs` and the message structs/dedup
logic in `bridge.rs`, `corroboration.rs`, `membership.rs`, and
`responder.rs`. Then the unauthenticated sync snapshot/read surface in
`transport.rs` (`1131+`, `1206+`) and what a deployment must put in front
of it. Finding 0356 itself remains `Unknown` for replay and for any
TLS/proxy layer outside the crate.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -514` and exits 1
by design; it no longer reports a missing finding 0356. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: per-type replay/nonce/dedup behavior,
then the unauthenticated sync snapshot/read surface.

## 2026-12-07 — finding 0357: replay/nonce/dedup are per-type, and only some paths are idempotent

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. The imagination checkout is
`/home/webdawg/DATA/CODE/oag-imagination-random-data-compute`, matching
`specs/revisions.md`. No source head moved.

Finding `0357` closes the journal's replay/nonce/dedup investigation. It
records that the proof-of-work is content-bound and anti-cross-message-
reuse, but log dedup is type-specific:

- Bridge declaration: `MeshTree::required_difficulty_bits` (`bridge.rs:250-264`)
  returns 0 when the peer already declared the edge, and `add`
  (`bridge.rs:273-289`) inserts the peer ID into a set. A duplicate is a
  no-op for both the set and the sequence; a new peer is a new
  corroboration and may need escalated PoW. The test at `bridge.rs:913-930`
  confirms a fresh-timestamp re-declaration needs no PoW and the count
  stays 1. The bridge self-reference check remains constructor-only
  (0356).
- Claim report: `ClaimCorroboration::required_difficulty_bits`
  (`corroboration.rs:285-302`) returns 0 when the reporter cluster has
  already reported, and `add` (`corroboration.rs:312-325`) pushes a new
  `RecordedReport` unconditionally. A repeat from an already-counted
  cluster is accepted at 0-bit work and appends a duplicate; it bumps the
  sequence. `best_corroborated_value` (`333-341`) and
  `cluster_corroboration_for` (`460-481`) count distinct clusters/peers,
  so the duplicate does not inflate the distinct corroboration number.
  The test at `corroboration.rs:887-900` confirms the same-cluster repeat
  with an unsolved PoW leaves the cluster count at 1. The merge
  (`514-549`) skips exact `(peer_id, reporter_cluster,
  observed_value_hash)` entries, does not re-check signature/PoW, drops an
  unparsable peer ID, and is not transactional.
- Membership attestation: `MembershipRegistry::required_difficulty_bits`
  (`membership.rs:254-267`) returns 0 when the attester already attested
  the fact, and `add_verified` (`286-307`) inserts the attester into a
  set. A duplicate is a no-op for the set and sequence. The test at
  `membership.rs:575-591` confirms a re-attestation with an unsolved PoW
  leaves the count at 1.
- Responder acknowledgment: `ResponderAcknowledgmentLog::add`
  (`responder.rs:176-180`) verifies and calls `add_verified`
  (`184-197`); there is no PoW. The log keeps one entry per
  `(corroboration_nonce, responder)`. A strictly older incoming
  `acknowledged_at` is ignored; equal or newer replaces and bumps the
  sequence. A stale out-of-order ack cannot regress a newer stand-down
  (test `360-386`), but an equal-timestamp replay is not a no-op: the
  guard is strict `>`, so it replaces and bumps the sequence. The log does
  not check that the nonce corresponds to a real event.
- Anonymous event: `AnonymousEventLog::record` (`anonymous_event.rs:371-386`)
  validates, computes the required difficulty from the current count
  (`362-364`, `254-258`), checks the content-bound PoW (`261-274`), and
  pushes unconditionally. There is no duplicate `event_id` check. A stale
  replay may fail the escalating requirement; a replay with a fresh proof
  at the current difficulty is accepted as a duplicate with the same
  `event_id`, and `corroboration_for` counts it. `merge`
  (`429-460`) skips exact event equality and copies the resolved set, but
  does not re-check PoW/validity; the doc assumes a verified log from a
  trusted peer. `AllClear` is stored like any other event and inserts the
  nonce into `resolved`, but it does not remove prior reports or prevent
  later records; the consumer is responsible for treating it as
  superseding.

Evidence labels: the code and test facts are `Implemented`; the
type-dependent replay consequences and the duplicate-durability claim are
`Inferred`; the merge trust assumption, client pre-solving of the
required difficulty, and the lack of an enforced anonymous
resolution state are `Unknown`. No target test, server, or service was
run. The finding is `findings/0357-replay-nonce-dedup-per-type.md`.

README now says findings `0001` through `0357`, and its mesh coverage
bullet adds the per-type replay/dedup summary. `PROGRESS.md` says
`0001`–`0357` and names 0357 in the latest-work sentence. The revision
table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the anti-entropy merge trust boundary and the
anonymous `AllClear` resolution state. Read `transport::pull_and_merge`
and the merge paths in `bridge.rs`, `corroboration.rs`, and
`anonymous_event.rs` (`merge`, `resolved`), then decide whether the next
finding is the unauthenticated sync snapshot/read surface in
`transport.rs` (`1131+`, `1206+`) or the anonymous event's lack of an
enforced resolution state. If that is closed, the next candidate is the
transport's sync/pull trust assumptions.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -523` and exits 1
by design; it no longer reports a missing finding 0357. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the anti-entropy merge trust boundary
and the anonymous `AllClear` resolution state, then the unauthenticated
sync snapshot/read surface if that is closed.

## 2026-12-07 — finding 0358: anti-entropy merge trust and the anonymous AllClear marker

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0358` closes the next investigation. It records that
`pull_and_merge` (`transport.rs:1527-1566`) pulls heads, identifies changed
stores, merges only those stores, and records each store's head
independently; a failed store keeps its old head and is retried, and a new
`instance_id` forces a full pull. The function's doc note
(`transport.rs:1513-1522`) is explicit that it does not re-check a
signature or PoW: a snapshot has collapsed past the original signed
message, and the merge trusts that the source is a peer on the static,
operator-configured `MeshState.peers` list and verified what it reports.
A compromised peer on that list can report unverified corroboration; the
merge cannot catch it.

The bridge merge (`bridge.rs:479-501`) unions declaring-peer sets, drops
unparsable IDs, and bumps the sequence only on growth. The membership
merge (`membership.rs:367-396`) unions attester sets, drops unparsable
subject/attester IDs, and likewise bumps only on growth. The claim merge
(`corroboration.rs:514-549`) appends exact `(peer_id, reporter_cluster,
observed_value_hash)` tuples, drops unparsable peer IDs, and is not
transactional. The anonymous merge (`anonymous_event.rs:429-460`) skips
exact event equality and copies the peer's `resolved` set; it does not
re-check PoW/validity and does not require an `AllClear` event for a
resolved nonce. The responder merge is invoked at `transport.rs:1681-1685`;
this finding does not re-read its implementation.

The anonymous `AllClear` is a marker, not an enforced resolution.
`record` (`anonymous_event.rs:371-386`) appends the event, inserts the
nonce into `resolved`, and bumps the sequence again; it does not remove
prior reports or refuse later records for a resolved nonce.
`is_resolved` (`394-398`) and `search` (`420-427`) hide resolved nonces
by default because `EventFilter::include_resolved` defaults to false
(`90-93`). `record` does not check `resolved` before appending, so a later
report is still stored and still counted by `corroboration_for`
(`404-406`); it is hidden by default search but not removed.
`prune_before` (`462-481`) removes old events and empty nonce entries but
not `resolved` entries, so a resolved nonce can remain with an empty
event vector. The `AllClear` doc (`37-44`) puts the superseding behavior
on the consumer.

Evidence labels: the code/trust-note facts are `Implemented`; the
compromised-static-peer and resolved-without-AllClear consequences are
`Inferred`; whether deployments restrict the peer list or validate
snapshots outside the crate, whether consumers honor the `AllClear`
convention, and the responder merge's dedup are `Unknown`. No target test,
server, or service was run. The finding is
`findings/0358-anti-entropy-merge-trust-allclear.md`.

README now says findings `0001` through `0358`, and its mesh coverage
bullet adds the pull-merge trust and anonymous `AllClear` marker. `PROGRESS.md`
says `0001`–`0358` and names 0358 in the latest-work sentence. The revision
table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: `ResponderAcknowledgmentLog::merge_snapshot` in
`crates/oag-mesh/src/responder.rs` and its call at `transport.rs:1681-1685`,
to complete the merge matrix. Then the unauthenticated sync
snapshot/read surface in `transport.rs` (`1131+`, `1206+`) and what a
deployment must put in front of it. If that is closed, the next candidate
is the responder merge's dedup/sequence behavior and any snapshot trust
assumption around it.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -532` and exits 1
by design; it no longer reports a missing finding 0358. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the responder merge's dedup/sequence
behavior, then the unauthenticated sync snapshot/read surface.

## 2026-12-07 — finding 0359: responder merge is last-writer-wins, but equal-timestamp re-merge bumps the sequence

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0359` closes the responder-merge gap left by 0358.
`ResponderAcknowledgmentLog::merge_snapshot` (`responder.rs:255-279`)
merges per `(corroboration_nonce, responder_peer_id)`, keeping the more
recent `acknowledged_at`. It drops unparsable responder IDs, does not
re-check a signature or PoW, and trusts the source peer's prior
verification (the same static-peer-list trust as the other merges). The
state converges to the newest timestamp: a strictly newer entry replaces,
an older entry is ignored. But the guard is strict `>`, so an
equal-timestamp entry is inserted again and the sequence is bumped. The
merge is therefore not sequence-idempotent for equal timestamps. The
test at `responder.rs:415-432` covers a newer stand-down winning and an
older claim not regressing, but it does not merge an equal-timestamp
snapshot twice. The pull path normally skips an unchanged store via the
heads check (`transport.rs:1527-1566`, `1614-1628`, `1681-1685`), so this
is not the steady-state pull loop, but the function itself is not a pure
data-changed counter; a direct `merge_snapshot`/`from_snapshot` call or a
heads mismatch/instance change can re-apply equal timestamps.

The push path's `add_verified` (`responder.rs:184-197`) uses the same
strict `>` rule, so finding 0357's equal-timestamp push behavior and
this merge behavior share one freshness rule. The merge is not
transactional: it inserts as it walks and drops unparsable IDs while
keeping earlier entries. A malicious static peer can inject a newer
collapsed timestamp for a responder it does not control; the local node
has no signature/PoW check and trusts the source peer's prior
verification. If the sequence is used as a strict data-changed/version
discriminator, the equal-timestamp re-merge can make the local responder
log look newer without a state change.

Evidence labels: the code and test facts are `Implemented`; the
sequence-without-state-change and injected-newer-timestamp consequences
are `Inferred`; whether the sequence is relied on as a strict
data-changed counter, whether the same snapshot is re-merged outside the
normal heads check, and whether deployments validate snapshots outside
the crate are `Unknown`. No target test, server, or service was run. The
finding is `findings/0359-responder-merge-equal-timestamps.md`.

README now says findings `0001` through `0359`, and its mesh coverage
bullet adds the responder merge's equal-timestamp sequence bump.
`PROGRESS.md` says `0001`–`0359` and names 0359 in the latest-work
sentence. The revision table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the unauthenticated sync snapshot/read surface in
`crates/oag-mesh/src/transport.rs` (`1131+`, `1206+`)—the read-only
`/sync/*` endpoints that expose the local stores and are used by the
pull path—and what a deployment must put in front of them.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -541` and exits 1
by design; it no longer reports a missing finding 0359. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the unauthenticated sync
snapshot/read surface in `transport.rs` (`1131+`, `1206+`).

## 2026-12-07 — finding 0360: the unauthenticated `/sync/*` read surface exposes full local snapshots

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0360` closes the sync read-surface gap. Six GET endpoints expose
local state without authentication: `/sync/heads` (instance ID plus five
per-store sequence numbers), `/sync/bridge-tree` (every edge and its
declaring peer IDs), `/sync/claim-corroboration` (every claim and every
report with reporter peer ID, self-asserted cluster, and observed value
hash), `/sync/membership-registry` (every `(cluster, subject peer ID)`
and its attester set), `/sync/anonymous-events` (the whole
`AnonymousEventLog`, including the `resolved` set and all events, with
their event IDs, kinds/severities, rounded observed times, coarse
locations, and corroboration nonces), and
`/sync/responder-acknowledgments` (every nonce and responder's
`{responder_peer_id, active, acknowledged_at}`). The handlers read the
store under a read lock and return `Json`; there is no pagination on the
full snapshots and no application-level response-size or rate limit. The
router has no auth/TLS middleware (0356). The `/anonymous-event/search`
endpoint is the one filtered/paginated read in this family; it defaults
to `include_resolved=false`, so it hides resolved nonces, while the full
anonymous sync snapshot includes them. The pull path
(`pull_and_merge` and `pull_changed_stores`, `transport.rs:1527-1694`)
calls the five pull functions (`1824-1888`) and merges the responses
without re-checking signature/PoW, trusting the static peer list and the
source peer's prior verification (0358/0359). The read endpoint does not
sign or authenticate its response; the merge trust is in the source peer.

The exposure includes bridge topology and peer IDs, claim reporters/clusters/value
hashes, membership subjects/attesters, the full anonymous log including
resolved events and the resolved set, and responder peer IDs/activity.
The anonymous log is identity-stripped by design, but it still exposes
coarse locations, rounded times, event IDs, nonces, and resolution state;
the default search hides resolved nonces, while the full snapshot does
not. The responder and claim snapshots expose peer IDs that the anonymous
log does not. The application code does not cap or rate-limit the
full-sync GETs; the search endpoint's limit/offset clamp is the only
page-size bound in this read family. The handlers use `.read().unwrap()`;
a poisoned store lock would panic the request rather than return a JSON
error. The full snapshots are not a cross-store transactional snapshot:
each store is read separately, and the pull path can combine responses
from different moments; `/sync/heads` is a cheap first step, not a
guarantee that the subsequent full responses share one instant.

Evidence labels: the routes/handlers/shapes and the absence of
auth/rate-limit/pagination on the full snapshots are `Implemented`; the
data-exposure, resolved-event visibility, and resource considerations
are `Inferred`; any deployment TLS/authenticating proxy/ACL/response
limit, the project's sensitivity classification, and any HTTP layer
defaults are `Unknown`. No target test, server, or service was run. The
finding is `findings/0360-sync-read-surface.md`.

README now says findings `0001` through `0360`, and its mesh coverage
bullet adds the unauthenticated `/sync/*` full-snapshot exposure.
`PROGRESS.md` says `0001`–`0360` and names 0360 in the latest-work
sentence. The revision table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the unauthenticated responder subscription/inbox
and claim-value GET surfaces in `crates/oag-mesh/src/transport.rs`
(`724-753`, `1131+`), including what the responder inbox drains, whether
the opaque subscription ID is the only access factor, and the
`best`/`best-cross-checked`/`best-fully-cross-checked` response scope.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -550` and exits 1
by design; it no longer reports a missing finding 0360. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the unauthenticated responder
subscription/inbox and claim-value GET surfaces in `transport.rs`
(`724-753`, `1131+`).

## 2026-12-07 — finding 0361: responder inbox is an opaque-ID drain; claim-value GETs are local-only cross-checks

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0361` closes the responder subscription/inbox and claim-value
read gap. The responder subscription is keyed by a responder-chosen
opaque ID and an `EventFilter`; the handler accepts any string, does not
enforce length/randomness/uniqueness beyond the registry map (a duplicate
ID replaces the prior filter), and never records the responder's peer
identity. `unregister` returns `204` or `404` only if the ID is absent;
it does not clear the inbox. `get_responder_inbox` drains and returns the
queued events and clears them, returning an empty list for an unknown ID
rather than `404`; there is no pagination or cap. On an accepted
anonymous event, `record_anonymous_event` records it and synchronously
clones it into every matching subscription's inbox, then attempts the
optional one-hop relay; a relay failure is logged and does not reject the
submission. The filter is evaluated at dispatch time; re-registering
does not re-run it against the log. The runtime subscription/inbox
structures are in-memory, but `MeshState::save_to_dir`/`load_from_dir`
persist `responder_subscriptions.json` and `responder_inbox.json`, and
the round-trip test at `transport.rs:2614-2639` proves they survive that
save/load; the crate does not call save automatically. The module/field
comments say "in-memory only / a restart loses it," which is true only
for a deployment that does not use the optional persistence. The finding
records that nuance rather than treating the doc as the whole story.

The claim-value GETs are read-only, node-local, unauthenticated, and
single-claim. `best` (`transport.rs:1126-1134`) returns the locally best
`ClaimAgreement { observed_value_hash, distinct_clusters, distinct_peers }`
or `null`; there is no cross-node fan-out. `cross_checked`
(`1149-1163`) drops reports whose self-asserted cluster is not attested
in the local bridge tree with at least `min_bridge_corroboration`
(default `1`) and returns
`CrossCheckedAgreement { best, reports_dropped_unattested_cluster }`; a
known claim with all reports dropped yields `best: null` plus a nonzero
drop count, while a claim with no reports yields `{"result": null}`.
`fully_cross_checked` (`1180-1201`) also drops reports whose reporter is
not attested in the local membership registry with at least
`min_membership_corroboration` (default `1`), returning
`FullyCrossCheckedAgreement` with separate unattested-cluster and
unattested-membership drop counts. It still does not verify the
attesters' own standing. All three are unauthenticated and expose only
the computed result and drop counts, not the raw report list; the `best`
endpoint returns `null` for both no reports and no best value, while the
cross-checked variants distinguish them via drop counts.

The opaque ID is the only access factor: anyone who knows it can read or
drain the inbox, and the node cannot distinguish that from the
legitimate responder. Unregistering a subscription leaves its inbox
intact, so re-registering the same ID can inherit old events. If the
responder does not poll, the inbox grows without a cap. A panic/error
between the log record and the inbox append would leave the event in the
log but not the inbox; an ordinary process crash loses the in-memory log
and inbox unless the optional save/load has been used. The
claim-value GETs are read-only; they do not mutate stores, and a
poisoned lock would panic rather than return a JSON error.

Evidence labels: the handlers/dispatch/result structs and the optional
save/load are `Implemented`; the opaque-ID-only access, inbox growth,
inheritance of old events, and cross-check metadata exposure are
`Inferred`; whether deployments use the optional save/load, whether IDs
are actually unguessable, whether any deployment auth/rate-limits these
routes, and whether the results are considered sensitive are `Unknown`.
No target test, server, or service was run. The finding is
`findings/0361-responder-inbox-and-claim-value-reads.md`.

README now says findings `0001` through `0361`, and its mesh coverage
bullet adds the responder inbox/claim-value read surfaces. `PROGRESS.md`
says `0001`–`0361` and names 0361 in the latest-work sentence. The
revision table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the anonymous event search/prune and the
persistence trigger. Read `search_anonymous_events`/
`prune_anonymous_events` (`transport.rs:673-711`), the
`EventFilter`/`EventKind` matching (`anonymous_event.rs`), and every
caller of `MeshState::save_to_dir`/`load_from_dir` to determine whether
the optional subscription/inbox persistence is actually used by a
deployment path. If that is closed, the next candidate is the
distributed route-search fan-out and amplification bounds in
`transport.rs` (`904-1059`).

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -559` and exits 1
by design; it no longer reports a missing finding 0361. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the anonymous search/prune and the
persistence trigger (whether the optional subscription/inbox save/load
is used by a deployment path), then the route-search fan-out bounds.

## 2026-12-07 — finding 0362: anonymous search/prune and the persistence trigger/caller

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0362` closes the anonymous search/prune and persistence-trigger
gap. The search endpoint (`transport.rs:663-696`) takes an
`EventFilter` plus `limit`/`offset`; the filter defaults are no kind,
minimum severity, location prefix, or since, and
`include_resolved=false`. The handler clamps `offset` to the total and
`limit` to the 100 default / 1000 ceiling, then returns
`events`, `total`, `limit`, and `offset`. `AnonymousEventLog::search`
(`anonymous_event.rs:420-427`) iterates the `HashMap` of nonce-to-events
with no sort and no stable cursor, so the response order is not a
contract; new events can change the order, and `offset`/`limit` paging
can skip or repeat events. The endpoint is unauthenticated, node-local,
and has no cross-node fan-out. The default hides resolved nonces;
`include_resolved=true` includes them.

The prune endpoint (`transport.rs:698-711`) takes `{before: i64}` and
calls `AnonymousEventLog::prune_before` (`anonymous_event.rs:462-481`),
which removes events with `observed_at < cutoff`, removes now-empty nonce
buckets, and bumps the sequence if anything was removed. It does not
prune the separate `resolved` set, subscriptions, or inboxes. It is
explicit, not automatic; `DEFAULT_EVENT_RETENTION_SECONDS` (30 days) is
only a documented starting point, and nothing calls prune on a timer or
on write. Prune is unauthenticated and destructive: any caller who can
reach the port can delete history older than a cutoff, the removed events
are not returned, and the `resolved` set can outlive the pruned events.
A cutoff after an `AllClear` can leave the marker with no reports; a
cutoff before the `AllClear` can leave later reports hidden by a marker
whose triggering event is gone.

The persistence trigger is `node::MeshNodeAdapter`: `load` (`node.rs:59-64`)
reads the base identity and dialable peer list and calls
`MeshState::load_from_dir` (`transport.rs:379-451`), which verifies the
commit marker and loads the seven stores or starts empty; `save`
(`node.rs:93-101`) creates `<data-dir>/mesh/` and calls
`MeshState::save_to_dir`, which writes the seven files and a commit
marker last with per-file BLAKE3 hashes. `persistence.rs:115-145` returns
`Legacy` for no marker and `TornSet` for a present but inconsistent or
unsupported marker; `load_from_dir` propagates the error. The save is not
automatic. The key finding is the caller: in the fetched `oag-mesh` tree,
the only callers of `MeshNodeAdapter::load`/`save` are the unit tests in
`node.rs:129-184`; there is no `src/main.rs` or `[[bin]]`, so the crate
is a library. The `open-agent-graph` tree does not depend on `oag-mesh`
(the `OPEN_QUESTIONS.md` entry says so), so the core repo does not invoke
the adapter. The adapter is production library code and is the
integration point, but no runnable in-repo mesh-node binary calls it.
The spec and `OPEN_QUESTIONS.md` say the adapter closes the missing-caller
gap and the persistence layer "runs outside a test"; the accurate
statement is that the integration point exists and is outside the test
module, but the repository ships no binary that invokes it, and
`save_to_dir` is still not automatic. A host must call `load` at startup
and choose when to save; a host that never saves loses the mesh stores
on restart, and there is no fsync, so a power loss can lose the last
save.

Evidence labels: the handlers, filters, clamping, prune logic, adapter,
marker verification, and the absence of a runnable caller are
`Implemented`; the pagination instability, stale-resolved-marker
consequences, host-embedding status, and save-loss consequences are
`Inferred`; whether an embedding host uses the adapter and when it saves,
whether a mesh-node binary is intended outside these repos, and any
deployment durability/auth policy are `Unknown`. No target test, server,
or service was run. The finding is
`findings/0362-anonymous-search-prune-and-persistence-trigger.md`.

README now says findings `0001` through `0362`, and its mesh coverage
bullet adds the anonymous search/prune and host-embedding persistence
note. `PROGRESS.md` says `0001`–`0362` and names 0362 in the
latest-work sentence. The revision table is unchanged because no source
head moved.

## Next investigation

Named next file/symbol: the distributed route-search fan-out and
amplification bounds in `crates/oag-mesh/src/transport.rs`
(`904-1059`), including the fan-out budget, the deliverability ordering,
and the node-wide route-search limiter. If that is closed, the next
candidate is the persistence call-site/automatic-save policy in the host
embedding and the `OPEN_QUESTIONS` fsync/durability entry.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -568` and exits 1
by design; it no longer reports a missing finding 0362. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the distributed route-search fan-out
and amplification bounds in `transport.rs` (`904-1059`), then the host
persistence save policy/fsync entry.

## 2026-12-07 — finding 0363: route search is a caller-budgeted, unvalidated fan-out under a node-wide limiter

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0363` closes the route-search fan-out/amplification gap.
`receive_route_search` (`transport.rs:1023-1059`) parses the JSON, takes
one token from a node-wide bucket (capacity 8, refill 2/s), returns 429 +
`Retry-After` when empty, and otherwise runs `search_for_route` with the
request fields. The handler does not semantically validate or clamp
`remaining_hops`, `fanout_budget`, `already_asked`,
`min_corroboration`, `from`, or `target`; the library default budget is
256, but the HTTP handler uses the wire value. The `from` member is a
query value, not an authenticated sender.

`search_for_route` (`transport.rs:934-1017`) first tries the local
`MeshTree::shortest_path`; if that fails, it returns `None` when
`remaining_hops == 0` or `fanout_budget == 0`. Otherwise it filters out
peers in `already_asked`, orders the rest by the in-memory
`link_quality` ledger (best first, stable, unseen 0.5, never drops),
asks `min(unasked peers, fanout_budget)` peers in parallel, spends one
budget unit per outbound request, computes
`remaining_for_children = fanout_budget - ask_count` and
`per_child_budget = remaining_for_children / ask_count` (integer
division), and propagates `remaining_hops - 1`, the extended
`already_asked`, and the child budget. If the current peer list is at
least the budget, children get 0 and the current hop used the whole
budget; if there are fewer peers, the remainder is divided and integer
division can leave slack unused or give every child 0 when the remainder
is smaller than the child count. The budget is an upper bound, not a
guarantee that the full budget is spent. The search keeps the shortest
path found and aborts all tasks if a path of length <= 2 arrives.
`already_asked` is per-branch, not a global ledger: two branches can ask
the same peer. `remaining_hops` is the hard termination; the budget is
the outbound-request bound.

The link-quality ledger (`link_quality.rs:35-145`) is an in-memory map
from peer address to attempts/successes/EMA score/updated_at. The EMA
alpha is 0.1, an unseen peer starts at 0.5, ordering is stable and never
drops an address, and the ledger is not one of the seven persisted
stores. A peer is recorded delivered only if the child returned
`Some(path)`; any HTTP error or `null` is a failure. A peer returning a
syntactically valid but wrong path still scores as delivered. The
route-search task records the observation after the HTTP call; early
direct-path abort can cancel in-flight tasks and skip those records.

The search returns the peer-supplied path without re-validating it or
re-running a local shortest path. A malicious/compromised peer can return
a short incorrect path and the search may return it; the spec's "real
path" claim is a design assumption about honest peers, not a code check
at the final node. The node-wide bucket is not per-requester, so one
caller can exhaust or starve it; the per-request budget is
caller-supplied and not clamped by the server. The search is read-only
with respect to the bridge tree and the other stores; it changes only
the in-memory link-quality ledger and the limiter.

Evidence labels: the handler/recursive search/budget arithmetic/
link-quality logic and the tests are `Implemented`; the unvalidated-path,
starvation, caller-budget, integer-division-waste, and early-abort
consequences are `Inferred`; whether deployments add gateway clamping,
authentication, or path validation outside the crate, and whether the
library default 256 is used, are `Unknown`. No target test, server, or
service was run. The finding is
`findings/0363-route-search-fanout-amplification.md`.

README now says findings `0001` through `0363`, and its mesh coverage
bullet adds the caller-budgeted route search and unvalidated returned
path. `PROGRESS.md` says `0001`–`0363` and names 0363 in the
latest-work sentence. The revision table is unchanged because no source
head moved.

## Next investigation

Named next file/symbol: the host persistence call-site/automatic-save
policy and the `OPEN_QUESTIONS.md` fsync/durability entry, including
`MeshNodeAdapter::save`/`MeshState::save_to_dir` call sites and the
seven-store commit-marker behavior. If that is closed, the next candidate
is any deployment-level route-search path validation or gateway
clamping of `fanout_budget`/`remaining_hops` outside the crate.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -577` and exits 1
by design; it no longer reports a missing finding 0363. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the host persistence call-site and
automatic-save policy, then the `OPEN_QUESTIONS` fsync/durability entry.

## 2026-12-07 — finding 0364: persistence is a host-driven seven-file set with marker validation, no fsync, and no automatic save

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0364` closes the persistence durability/trigger gap.
`MeshState::save_to_dir` (`transport.rs:321-377`) writes the seven stores
in `persistence::STORE_FILES` order — bridge, claim, anonymous events,
membership, responder acknowledgments, responder subscriptions, and
responder inbox — each via `persistence::save_json`
(`persistence.rs:165-183`), which serializes to a unique sibling temp
file and renames it over the destination (atomic on Unix; Windows removes
the destination first, which is not atomic). It records each file's
BLAKE3 and then writes `commit.json` last with version 1 and the entries.
There is no fsync/sync_all, no WAL, no cross-process locking beyond the
unique temp name, no incremental write, and no store schema version/migration
(the marker version is 1). A save that fails partway returns an error and
may leave new files renamed with the old marker still present; there is
no rollback.

`load_from_dir` (`transport.rs:379-451`) calls
`verify_commit_marker` (`persistence.rs:115-151`). No marker is `Legacy`,
and the loader loads whatever files exist, defaulting missing store files
to empty. A present marker with an unsupported version, a missing/
unreadable file, or a hash mismatch is `TornSet`; `load_from_dir`
returns the error and loads nothing. A malformed store JSON is `Parse`; a
malformed marker JSON is `Parse`, while an unsupported version or
mismatched files is `TornSet`. The loader does not fall back to the old
set or to individual files. The adapter (`node.rs:59-101`) reads the base
identity/peers and calls the seven-store loader/saver; it creates the mesh
directory and missing parents via `create_dir_all`, but does not fsync.
The only callers in the fetched `oag-mesh` tree are the adapter/tests;
there is no runnable mesh binary and the core repo does not depend on
`oag-mesh` (0362), so the persistence is host-embedding.

The marker is a read-side consistency check, not a transaction or a
durability guarantee. If the process crashes after some new store files
are renamed but before the new marker is written, the old marker remains
and now mismatches the new files; the next load returns `TornSet`, and
the old set is not restored because the old files were overwritten. If
the new marker is written but a power loss loses the rename/file data
before fsync, the next load can see a missing/mismatched file and return
`TornSet` (or whatever partial set the filesystem exposes). A host that
never calls save loses the stores on restart; a host that saves
periodically can lose up to the last save; a host that saves only on
clean shutdown loses unclean crashes. The host owns the save cadence and
must handle `TornSet`/`Parse` (start empty, retry, restore backup, or
inspect files). The seven stores include the responder subscriptions/inbox;
a save after inbox drains persists the remaining inbox, while the global
event log is separate.

Evidence labels: the save/load/marker/no-fsync/host-trigger code and the
round-trip/torn/legacy tests are `Implemented`; the partial-overwrite/
`TornSet`, power-loss, old-set-loss, and save-cadence consequences are
`Inferred`; whether any host uses the adapter and when it saves, whether
a deployment adds fsync/rollback/backup outside the crate, and whether
store shapes will require migration are `Unknown`. The
`OPEN_QUESTIONS` fsync/durability entry remains open. No target test,
server, or service was run. The finding is
`findings/0364-persistence-durability-and-trigger.md`.

README now says findings `0001` through `0364`, and its mesh coverage
bullet adds the host-driven seven-file persistence, no fsync/auto save,
and torn-set refusal. `PROGRESS.md` says `0001`–`0364` and names 0364 in
the latest-work sentence. The revision table is unchanged because no
source head moved.

## Next investigation

Named next file/symbol: the host persistence save policy and the
`OPEN_QUESTIONS.md` fsync/durability entry, including who calls
`MeshNodeAdapter::save`/`MeshState::save_to_dir`, at what cadence, and
whether any deployment adds fsync/rollback/backup outside the crate. If
that is closed, the next candidate is the base project's `oag-storage`
persistence/rebuild boundary and its own crash-recovery assumptions.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -586` and exits 1
by design; it no longer reports a missing finding 0364. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the host persistence save policy and
the fsync/durability entry, then the base project's `oag-storage`
persistence/rebuild boundary if that is closed.

## 2026-12-07 — finding 0365: SQLite pool/migrations and the atomic graph rebuild boundary

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0365` closes the core storage/rebuild boundary. `open_pool`
(`oag-storage/src/pool.rs:13-29`) opens/creates the SQLite file with WAL,
foreign keys, a 5-second busy timeout, a maximum of 8 connections, and
runs the embedded migrations `0001`–`0015` before returning. The 0001
schema makes `events` (with `canonical_payload`, `event_refs`, and
`event_origins`) the immutable source of truth and the rest thin,
rebuildable projections; 0002–0015 add peer/replication/authority/
embedding/redaction/tensor/presence/gravity/cluster tables, the
`schema_version` columns, actor identity-URI redactions, and pinned CIDs
with an evidence-metadata backfill. The pool sets no explicit
`synchronous` mode or additional pragmas beyond WAL/FK/busy timeout;
SQLite defaults apply. The row-level `versioning` shim
(`versioning.rs:1-54`) is a pure `schema_version` migration chain with
empty real chains (a no-op today); the SQL migrations are separate.
`backup_to` (`backup.rs:1-17`) uses `VACUUM INTO` for a consistent
whole-database snapshot while other connections may be open; the test
opens the snapshot and queries it.

`clear_projection_tables` (`oag-storage/src/repo/rebuild.rs:1-44`) deletes
eleven projection tables in children-before-parents order: evidence,
observations, assertion_disputes, assertion_retractions,
assertion_supersessions, assertions, actor_keys, node_aliases, edges,
actors, nodes. It does not delete `events`/`event_refs`/`event_origins`,
the peer tables, `node_authority`, `redactions`,
`search_suppressions`, `actor_identity_uri_redactions`, `tensor_pads`,
`pinned_cids`, or any table outside the list. The storage doc explains
the categories: the event log is the source of truth; peer tables are
unrelated; `node_authority` is a separately recomputed cache whose
`edges` reconstruction is byte-identical; redactions/suppressions/actor
redactions are durable operator decisions that must survive; the graph
rebuild reapplies them after replay. `tensor_pads`/`pinned_cids` are
outside the wipe list; the finding records that, not a universal rebuild
status for every unlisted table. The wipe helper itself is sequential
and not transactional.

The graph rebuild (`oag-graph/src/rebuild.rs:31-82`) wraps the wipe in
`BEGIN IMMEDIATE`, lists all events with
`events_repo::list_all_in_insertion_order`
(`oag-storage/src/repo/events.rs:175-183`, `ORDER BY rowid`), deserializes
each `canonical_payload` into a `SignedEvent`, calls
`oag_events::projector::project` for each, reapplies outstanding evidence
redactions and actor identity-URI redactions, and commits. It returns a
summary with `events_replayed`, `redactions_reapplied`, and
`actor_redactions_reapplied`. The event log is never modified; the rebuild
can only reproduce the local event log and does not fetch missing events.
The single transaction makes the wipe/replay/redaction atomic at commit;
the wipe helper alone is not transactional. It holds a large write lock
and can stall a live server (the busy timeout serializes rather than
corrupts; the comment recommends running it with the server stopped when
possible). The tests pin concurrent rebuild/local commits without a
locking error (`tests.rs:1051-1097`) and that a rebuild reproduces the
pre-rebuild graph state (`1100-1169`); the test does not run the rebuild
twice.

A malformed event payload, projector error, or redaction error aborts
before commit; the transaction is not committed, so the projection is not
partially replaced (the rollback guarantee is SQLite transaction
semantics; the code's structure is one transaction with one commit at the
end). The rebuild does not re-run SQL migrations, does not touch the peer
tables/`node_authority`/redaction tables/`tensor_pads`/`pinned_cids`, and
does not run the row-level shim. The mesh's JSON persistence is separate
(0362/0364); the mesh adapter loads base identity/peers and its own
stores and does not run `rebuild_projection`.

Evidence labels: the pool/migrations, wipe list, graph transaction/replay,
backup, shim, and tests are `Implemented`; the rollback/atomicity and
long-write-stall consequences are `Inferred` from the transaction/SQLite
semantics; whether deployments run rebuild live, add backup/fsync/rollback
outside the crate, or expect every unlisted table to have a rebuild path
are `Unknown`. No target test, server, migration, or client was run. The
finding is
`findings/0365-sqlite-pool-migrations-and-rebuild-boundary.md`.

README now says findings `0001` through `0365`, and its core coverage
bullet adds the SQLite pool/migrations, atomic graph rebuild/redaction
reapplication, `VACUUM INTO` backup, and row-level shim. `PROGRESS.md`
says `0001`–`0365` and names 0365 in the latest-work sentence. The
revision table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the row-level artifact-versioning chains and the
`repo::*::migrate_to_current` call sites, plus the base project's backup
operation (`backup_to` callers and any restore path). If that is closed,
the next candidate is the projection writes/`oag_events::projector`
itself: how each event type populates the wiped tables.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -595` and exits 1
by design; it no longer reports a missing finding 0365. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: row-level artifact-versioning chains
and `repo::*::migrate_to_current` call sites, then the projector's
per-event writes.

## 2026-12-07 — finding 0366: row-level artifact versioning is a no-op shim wired into every read; convert-perm is an Admin/CLI hook

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0366` closes the row-level artifact-versioning gap.
`oag-storage::versioning` (`versioning.rs:1-54`) is a pure shim:
`HasSchemaVersion`, `Versioned` with `CURRENT_VERSION`/`MIGRATIONS`, and
`migrate_to_version`, which walks the chain forward and returns the row
unchanged when it is current or no step matches (it does not panic).
The real row types (`NodeRow`, `NodeAliasRow`, `EdgeRow`,
`AssertionRow`, `EvidenceRow`, `ObservationRow`, `DisputeRow`,
`RetractionRow`, `ActorRow`) all implement `Versioned` with
`CURRENT_VERSION = 1` and an empty `MIGRATIONS` chain. The SQL migrations
0012/0013 add the `schema_version` columns defaulting to 1; the shim is
separate from the SQL migration runner.

Every `row_to_*` conversion calls `row.migrate_to_current()` before
building the domain type (examples: `nodes.rs:44-61`, `edges.rs:19-32`,
`assertions.rs:69/142/260/280/331`, `actors.rs:19-20`), so every normal
read gets current-shape data in memory without changing stored bytes.
The explicit convert-perm functions
`repo::nodes/edges/assertions::migrate_to_current`, `repo::assertions::migrate_evidence_to_current`,
and `repo::actors::migrate_to_current` fetch one row, return
`AlreadyCurrent { version }` if the stored version is current, otherwise
apply the chain and `UPDATE ... SET schema_version`, returning
`Migrated { from, to }`; a missing id is `NotFound`. With the empty real
chains, an existing row always returns `AlreadyCurrent` and the `UPDATE`
is unreachable; the storage test
(`oag-storage/src/tests.rs:353-381`) asserts `AlreadyCurrent { version:
1 }` for node/edge/assertion/evidence/actor and `NotFound` for a bogus
node id. The `GraphService::migrate_*` methods
(`oag-graph/src/redaction.rs:170-223`) require `Permission::Admin`, call
the repo functions, and are direct storage mutations outside the event
log, not new signed facts. The CLI `oag migrate <node|edge|assertion|evidence|actor>
<id> --force` (`oag-cli/src/commands.rs:676-719`) calls
`require_migrate_force(force)?` before opening the graph, so `--force`
is required unconditionally even for `AlreadyCurrent`; it prints the
JSON outcome. Aliases/disputes/retractions/observations get only the
automatic shim; `assertion_supersessions` is excluded because
`SupersessionRow` is dead code with no typed read path (spec/27:29-36).

The graph rebuild replays through the projector and does not call the
row-level shim or the explicit convert-perm functions; the spec says the
result is already current-shaped as long as the projector does not need
per-historical-event handling. `UnsignedEvent::version` is permanently 1
and inert; the envelope's current-version constant is 1
(`oag-events/src/envelope.rs:6`), and spec/27 reserves it for a future
breaking payload change. Additive payload evolution uses
`Option<T>`/`#[serde(default)]`.

The backup/restore side is a separate gap: `oag backup` (CLI
`commands.rs:518-550`) is the only production caller of
`oag_storage::backup_to`; it writes a `VACUUM INTO` snapshot, warns that
full peers replicate graph events so the database is usually not the
only copy, and with `--pin` pins the snapshot and best-effort records
the CID in the graph pin index (a pin failure is loud; an index-record
failure is only a warning). `identity_restore` restores only
`identity.key`, not `oag.sqlite`; there is no repo-provided
database-restore command/function. The backup test opens the snapshot
with `open_pool` and queries it, but that is validation, not a restore
command.

Evidence labels: the shim, the empty chains, the call sites, the
Admin/CLI gating, the tests, and the rebuild/re-normalization statement
are `Implemented`; the "true no-op today" and the future convert-perm
write behavior are `Inferred` from the empty chains/spec; whether any
deployment uses `oag migrate`, whether a second schema shape is planned,
and whether the supersession row type will get a typed read path are
`Unknown`. The backup/restore gap is named for the next investigation.
No target test, server, migration, or client was run. The finding is
`findings/0366-row-level-artifact-versioning-noop-shim.md`.

README now says findings `0001` through `0366`, and its core coverage
bullet adds the row-level shim's no-op behavior and Admin/CLI
convert-perm path. `PROGRESS.md` says `0001`–`0366` and names 0366 in
the latest-work sentence. The revision table is unchanged because no
source head moved.

## Next investigation

Named next file/symbol: the database backup/restore path — the CLI
`oag backup` command and `--pin`/pin-index behavior in
`crates/oag-cli/src/commands.rs:490-550`, the `identity_restore`
function, and the absence of a database-restore command/function; then
the projector's per-event writes (`oag_events::projector::project`).

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -604` and exits 1
by design; it no longer reports a missing finding 0366. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the database backup/restore path
(`oag backup`/`identity_restore`/the missing restore command), then the
projector's per-event writes.

## 2026-12-07 — finding 0367: database backup has one CLI caller and no restore command; identity restore is key-only

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0367` closes the backup/restore gap. `oag backup <out>`
(`oag-cli/src/commands.rs:518-554`) is the only production caller of
`oag_storage::backup_to`. It opens `data_dir/oag.sqlite` with
`open_pool` (which runs migrations), calls `backup_to`
(`backup.rs:13-17`, `VACUUM INTO ?`), and prints the output path. It
warns that full peers replicate graph events, so losing the database is
usually not catastrophic, but the snapshot is much faster to restore
than a full re-sync and is the only copy for a lone/first peer. The
backup is a whole-database `VACUUM INTO` snapshot (schema, event log,
projections, pin index, other tables), not incremental, encrypted, or
the `identity.key`; pins made after the backup are not in it. The
command does not add a manifest, checksum, or complete-then-rename
wrapper; the test opens the snapshot with `open_pool` and queries it.

With `--pin`, `backup` resolves the pinning provider, reads the snapshot,
pins it, prints the CID, and best-effort records the CID in the graph
pin index with source `backup-pin`. A pin failure is propagated loudly
with a config hint; there is no unpinned fallback. A failure to record
the pin index is only a warning, so the snapshot can be pinned without
being listed by `oag ipfs pins`. The CID is an unverified retrieval
pointer, not independently confirmed and never a trust signal. The
backup does not include external pinning state or the pinning provider
configuration; a later pin is not in the snapshot.

`identity_restore` (`commands.rs:490-516`) restores only `identity.key`:
it bails if the backup file is missing, creates the data directory,
refuses to overwrite an existing `identity.key` unless `--force` is
passed (the error explains the peer-id desync risk), copies the backup
to `identity.key`, sets mode `0600` on Unix, loads/generates the
identity, and prints the restored path and peer id. The tests
(`commands.rs:1093-1133`) cover the round-trip peer id, the
no-overwrite refusal, and the overwrite-with-force behavior. It does
not restore `oag.sqlite`, events, projections, or graph data; restoring
a new identity is not a full peer rollback.

There is no database-restore command or function in the repo. The only
restore is `oag identity restore` for the key. The warning implies an
operational restore (stop the peer, replace the database files, start),
but the repo does not encode the stop/replace/start steps or the
handling of `-wal`/`-shm` sidecars. A stale sidecar next to a restored
snapshot is not addressed. The backup test is validation that the
snapshot is a complete database, not a restore command.

Evidence labels: the backup/restore flows, the pin/index split failure
policy, the key-only scope, and the tests are `Implemented`; the
manual file-replacement restore and the stale-sidecar risk are
`Inferred`; whether any deployment has an external restore procedure or
documented sidecar handling is `Unknown`. No target test, server,
backup, or restore was run. The finding is
`findings/0367-database-backup-and-identity-restore.md`.

README now says findings `0001` through `0367`, and its core coverage
bullet adds the one-caller/no-restore-command and key-only identity
restore notes. `PROGRESS.md` says `0001`–`0367` and names 0367 in the
latest-work sentence. The revision table is unchanged because no source
head moved.

## Next investigation

Named next file/symbol: the projector's per-event writes —
`oag_events::projector::project` and the repo write functions each event
type calls — to document how the wiped projection tables are populated,
what cross-event ordering/redaction behavior the projector enforces, and
how rebuild reproduces the graph from the event log.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -613` and exits 1
by design; it no longer reports a missing finding 0367. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the projector's per-event writes and
the repo functions each event type calls.

## 2026-12-07 — finding 0368: the projector maps validated payloads to projections with caller-enforced idempotence and cross-event ordering

Fetch: all six source branches were fetched and remain at the recorded heads:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`. No source head moved.

Finding `0368` closes the projector gap. `projector::project`
(`oag-events/src/projector.rs:28-76`) is exhaustive over ten payload
variants: `AssertRelation`, `AddEvidence`, `VerifyAssertion`,
`DisputeAssertion`, `RetractAssertion`, `SupersedeAssertion`,
`ActorDeclare`, `ActorKeyAdd`, `ActorKeyRevoke`, and `NodeAlias`. It
takes a mutable connection, event id, created_at, and payload; it does
not insert the `events` row or `event_origins`; it returns
`ProjectionOutcome::Unit` or `ActorDeclared { actor_id }` for
`ActorDeclare`. Its doc says it runs inside the same transaction as the
raw event row and that the caller must already have checked the event
id is new; the projector itself has no event-id uniqueness check and is
not self-idempotent. The rebuild wipes the projections first, so replay
does not need that guard; the commit path does.

The representative mappings: `AssertRelation` resolves/creates subject
and object nodes, insert-or-missing the edge, inserts the assertion
with id = event id and Active status, and adds refs for assertion,
edge, and both nodes; it is the only arm that auto-creates nodes.
`AddEvidence` requires the assertion, merges `pinned_cid` into evidence
metadata (`ipfs_cid` wins; non-object metadata starts empty), inserts
evidence with id = event id, and adds an assertion ref.
`VerifyAssertion` requires the assertion, inserts an observation with
id = event id, and adds an assertion ref. `DisputeAssertion`,
`RetractAssertion`, and `SupersedeAssertion` require the relevant
assertions (both for supersede), insert the dispute/retraction/
supersession, set the old assertion status to Disputed/Retracted/
Superseded respectively, and add refs. `ActorDeclare` parses the actor
type and optional public key, derives the actor id from the public key
or the event id, inserts the actor, and returns `ActorDeclared`; it does
not check for an existing actor, so a repeated declaration with the same
public key but a different event id derives the same id and is not
idempotent by this arm. `ActorKeyAdd` parses the actor/key hash and
filters unparseable permissions rather than rejecting them, then creates
the key; it does not explicitly check the actor exists. `ActorKeyRevoke`
parses the key hash and calls the tolerant revoke path. `NodeAlias`
requires the node to exist and inserts the alias with
`source_assertion: None`.

The projector validates structural references and enums, not signatures
or actor permissions; those are commit/ingest concerns. It is
redaction-blind: the rebuild replays all events through it and then
re-applies `redactions` and `actor_identity_uri_redactions`
(`oag-graph/src/rebuild.rs:65-73`), because the immutable events would
otherwise resurrect redacted values. The projector adds `event_refs` for
the assertion/edge/node/event relationships in the six events that have
them; `ActorDeclare`, `ActorKeyAdd`, `ActorKeyRevoke`, and `NodeAlias`
do not add refs in this file. It does not insert `event_origins`; the
commit/ingest path owns that.

Cross-event ordering is significant: `AddEvidence`/`Verify`/
`Dispute`/`Retract`/`Supersede` require existing assertions, and
`NodeAlias` requires an existing node, so replay must follow insertion
order (`ORDER BY rowid`, as the rebuild does). A forward reference
returns `NotFound` and aborts the transaction; the projector does not
auto-create the missing target. `AssertRelation` can create nodes, and
its node/edge writes are insert-or-missing, but its assertion insert
still uses the event id, so the projector itself is not idempotent
without the caller's event-id guard. The rebuild's wipe makes replay
safe; the commit path relies on the duplicate-event guard. A projector
error aborts the caller's transaction; in the rebuild, that rolls back
the wipe/replay/redactions.

Evidence labels: the dispatch, mappings, reference checks, actor id
derivation, metadata merge, ref writes, transaction/redaction split,
and the no-self-idempotence contract are `Implemented`; the duplicate-
actor primary-key conflict and the commit/ingest ownership of
signatures/authorization/origins are `Inferred` from the code and
architecture; whether every payload variant has the same cross-event
contract and whether the filtered permissions are intended are
`Unknown`. No target test, server, migration, or client was run. The
finding is
`findings/0368-projector-event-to-projection.md`.

README now says findings `0001` through `0368`, and its core coverage
bullet adds the projector mapping/caller-enforced idempotence/
order-dependent references. `PROGRESS.md` says `0001`–`0368` and names
0368 in the latest-work sentence. The revision table is unchanged
because no source head moved.

## Next investigation

Named next file/symbol: the commit/ingest path that calls `project` and
owns the event-row insert, `event_origins`, duplicate-event guard,
signature/authorization checks, and the `ProjectionOutcome::ActorDeclared`
use; then the repo write functions each projector arm calls.

Loop check: `bash scripts/goal-check.sh` reports `SCORE: -622` and exits 1
by design; it no longer reports a missing finding 0368. The remaining
deductions are the pre-existing aggregate format gaps in older findings.
No source head moved. Next target: the commit/ingest path that calls
`project` and owns the event-row insert, origins, duplicate guard, and
signature/authorization checks.

## 2026-12-07 — finding 0369: commit and ingest are one-transaction event writes with duplicate/fork/gap handling and a caller-trusted origin key

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0369` closes the commit/ingest boundary. `commit_local_event`
(`oag-events/src/commit.rs:27-95`) opens `BEGIN IMMEDIATE`, reads the
local peer's `event_origins` row for the next sequence/head, builds and
signs with the local identity, inserts the raw event with
`events_repo::insert_event`, refuses with `NotFound` if the insert did
not happen (a duplicate self-event is refused rather than projected
twice), calls `project` in the same transaction, advances the local
origin, and commits. The projector's `ActorDeclared` id is returned
alongside the event id for the caller to use (for example to attach a
key). The function is documented as not safe concurrently for the same
peer on its own; `GraphService::commit_event`
(`oag-graph/src/service.rs:158-167`) serializes with the service's
`commit_lock`, and the doc says `BEGIN IMMEDIATE` removes the
`SQLITE_BUSY_SNAPSHOT` hazard at its cause while the lock remains
defense in depth.

`ingest_remote_event` (`oag-events/src/ingest.rs:46-167`) takes a
caller-supplied verifying key, verifies the signature under
`EVENT_ID_DOMAIN`, derives the event id from the canonical signed
envelope (never trusting a caller id), and checks the claimed origin
equals `PeerId::from_public_key(verifying_key)`; it does not decide
which key to trust. It opens `BEGIN IMMEDIATE`, then:
- an identical event at `(origin, sequence)` commits an empty
  transaction and returns `AlreadyKnown`;
- a different event at that sequence upserts the peer, records a fork
  with existing/incoming ids and the signed JSON, marks the origin
  forked, commits, and returns `Forked`, projecting neither event and
  advancing no origin head;
- otherwise it computes the expected next sequence/head, calls
  `validate_chain` (sequence must equal the expected next and
  `previous_event` must equal the expected head), inserts, projects,
  advances the origin, commits, and returns `Applied`. A gap or wrong
  previous event is rejected before insert/projection; a projector
  error rolls back the whole transaction.

The local path signs and does not verify; the remote path verifies the
origin signature and chain but does not authorize the acting actor and
does not decide key trust. The projector is shared (0368); the
`AlreadyKnown`/`Forked` paths do not project. The `IngestOutcome`
variants distinguish `Applied`, `AlreadyKnown`, and `Forked`.

Evidence labels: the transaction shape, origin/head computation,
sign/verify/derive steps, insert guard, duplicate/fork/chain handling,
projection/origin/commit ordering, service lock, and the
`ProjectionOutcome` return are `Implemented`; that the local duplicate
error is effectively unreachable for self-generated events, that the
lock plus `BEGIN IMMEDIATE` prevents the real `GraphService` hazard, and
that the remote path does not authorize the acting actor are
`Inferred`; whether every caller goes through `GraphService::commit_event`,
how the sync layer handles a recorded fork, and whether any deployment
requires acting-actor authorization at ingest are `Unknown`. No target
test, server, migration, or client was run.

README and PROGRESS now cover findings `0001`–`0369`; README's core
bullet adds the commit/ingest transaction boundary, origin advance,
duplicate/fork/gap handling, remote signature/key-orig origin checks,
and the `ProjectionOutcome::ActorDeclared` return; PROGRESS names 0369
in the latest-work sentence. The revision table is unchanged because no
source head moved.

## Next investigation

Named next file/symbol: the repo write functions each projector arm
calls (`oag-storage/src/repo/{nodes,edges,assertions,actors}.rs`), to
document insert/insert-if-missing behavior, foreign keys, and
duplicate/actor-key edge cases; then the sync client's fetch/apply
order and how it handles `IngestOutcome::Forked`.

## 2026-12-07 — finding 0370: repo write functions behind the projector, duplicate matrix, and foreign-key/missing-actor edges

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0370` closes the repo write layer. The projector calls
`oag-storage::repo` functions, not SQL. The split is deliberate:

- `nodes::insert_if_missing`, `edges::insert_if_missing`, and
  `actors::insert` use `INSERT OR IGNORE`; `node_aliases::insert_alias`
  uses `INSERT OR IGNORE` on `(node_id, alias)`. A repeated
  node/edge/actor/alias keeps the old row, does not update it, and
  returns success. `NodeAlias` always writes `source_assertion: None`.
  A repeated edge keeps the old `created_at`; a repeated actor keeps
  the old name/type/key/URI; a repeated alias with a different
  `alias_type` keeps the old row.
- `assertions::insert`, `insert_evidence`, `insert_observation`,
  `insert_dispute`, `insert_retraction`, and `insert_supersession` are
  plain `INSERT` with an event-id primary key. A duplicate event id is
  a hard primary-key failure; the caller's duplicate guard is the
  normal protection. `set_status` is an unchecked `UPDATE`; the
  projector checks the assertion first.
- `actors::create_key` is a plain `INSERT` into `actor_keys` with
  `key_hash` primary key. A duplicate key hash is a hard failure, not
  a no-op and not a permission update; a re-add with the same key but
  different permissions also fails. The projector filters unknown
  permission strings with `Permission::parse(...).filter_map(...)`, so
  unknown permissions are dropped before the insert; an all-unknown
  permission list becomes `[]`. `actors::revoke_key` is a conditional
  `UPDATE ... AND revoked_at IS NULL` returning a bool; the projector
  ignores it, so an unknown/already-revoked key is a committed no-op.
- `events::insert_event` is `INSERT OR IGNORE` on `event_id` and
  `UNIQUE(origin_peer_id, sequence)`, returning whether a row was
  inserted. The local commit treats false as `NotFound` and refuses;
  the remote ingest ignores the boolean but pre-checks
  `find_event_id_at(origin, sequence)` and returns `AlreadyKnown` or
  records a fork. The pre-check is load-bearing because `INSERT OR
  IGNORE` would silently skip a same-id/different-insert; the event id
  is derived from the envelope and the pre-check covers the
  origin/sequence cases. `advance_origin` is an upsert that writes
  both the contiguous and seen sequence to the incoming sequence and
  the new head; the ingest validates the chain before calling it.
  `add_ref` is `INSERT OR IGNORE` on `(ref_type, ref_id, event_id)`.

The schema (`0001_init.sql:7-164`) has the foreign keys the projector
depends on: `nodes` for edges/aliases, `edges` and `actors` for
assertions, `assertions` for evidence/observations/disputes/retractions/
supersessions, and `actors` for observations/disputes/retractions/
supersessions/actor keys. `open_pool` enables `foreign_keys = ON`
(`pool.rs:13-29`). The projector auto-creates subject/object nodes
and edges but never actors. It checks the assertion before
evidence/observation/dispute/retract/supersede and the node before
alias; it does **not** check the actor for any assertion/
observation/dispute/retraction/supersession/actor-key row. An undeclared
actor therefore fails the foreign key and rolls back the transaction.
`VerifyAssertion` checks the assertion but not the observer actor;
`AssertRelation` creates the edge but not the actor. This is the main
cross-event ordering dependency: the actor declaration must already be
present (or pre-created locally) before a dependent assertion. The
projector also does not check that supersede's old and new assertions
are distinct; the schema allows the same id, so that would insert a
supersession and set the one assertion to Superseded.

The finding also records the duplicate/no-op matrix, what is durable
(node/edge/actor/alias duplicate no-op but the event still commits;
duplicate assertion/key hard failure and rollback; unknown/already-
revoked key revoke committed no-op; set_status/redaction zero-row
no-op), what rolls back (FK or PK failure after some projector writes),
and the labels: the SQL/FK/projector facts are `Implemented`; the
missing-actor failure and the ingest ignored-insert boolean being safe
in practice are `Inferred`; whether callers pre-create actors/keys,
whether duplicate keys should be idempotent, whether the projector
should check actor existence with a clearer error, and whether the
OR IGNORE actor/edge/node masking is intentional are `Unknown`.

README and PROGRESS now cover findings `0001`–`0370`; README's core
bullet adds the repo write layer, duplicate no-ops/failures, and the
missing-actor ordering dependency; PROGRESS names 0370. The revision
table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the sync client's fetch/apply order and its
handling of `IngestOutcome::Forked`, including whether it can present
an assertion before the actor declaration that the foreign keys
require; then the protocol/spec text on actor-key re-add and duplicate
semantics, if one exists, to separate code behavior from intended
policy.

## 2026-12-07 — finding 0371: pull-only sync apply order, 1000-event pages, fork blocking, and the actor dependency

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0371` closes the sync apply side. `SyncService::sync_with_peer`
(`oag-sync/src/service.rs:349-459`) is pull-only: it verifies the
remote hello/key, upserts the peer/address and replication heads, runs
`discover_peers`, snapshots local heads, then iterates
`hello.heads` — a `HashMap<String,u64>` (`wire.rs:20`) — in the client's
HashMap iteration order. There is no sort, no origin priority, and no
dependency ordering. For each origin it fetches
`local_seq+1..remote_seq`; the server's `get_events`
(`server.rs:82-107`) clamps `to` to `from + 999` (at most 1000 events)
and `list_range` (`events.rs:185-201`) returns them `ORDER BY
sequence`. The client ingests in that returned order and does not page
within a call; the next tick uses the advanced local head. A
`Forked` or per-event `Err` breaks the inner loop, records/counts the
outcome, and the outer loop continues with the next origin; the next
tick retries from the local head. A fetch error is recorded and the
origin is skipped; a whole pre-loop failure returns `Err` and is the
only case counted by `record_sync_error`; per-event errors/forks are
not `peer_sync_errors` (OPEN_QUESTIONS leaves per-event accounting
open).

A fork is the `ingest_remote_event` different-id-at-same-
(origin,sequence) path: it upserts the peer, `record_fork`s the
existing/incoming ids and the incoming signed JSON, `mark_forked` sets
`peers.forked = 1`, commits, and returns `Forked` without projecting
either event or advancing the origin head. `record_fork` is
`INSERT OR IGNORE` on `peer_forks(peer_id, sequence)`, so repeated
detection at the same point does not duplicate evidence; the
`event_b_signed_json` column comes from migration 0007. The sync loop
counts the fork, breaks, and because the head did not advance, the next
tick fetches the same fork point again, re-counts it, re-sets the flag,
and never advances past it. `oag peer forks <peer_id>` is the read-only
evidence viewer; no resolver/merge command was found in the inspected
tree. `peers.forked` feeds `trust_score`, which returns 0.0 for a
forked peer; with a nonzero minimum trust the origin is refused by
`federation_allows`, but the default minimum trust is 0.0, so the pull
still proceeds by default.

The actor dependency follows from 0370: assertions, observations,
disputes, retractions, supersessions, and actor keys have FKs to
`actors`, and the projector creates nodes/edges but not actors. The
sync loop neither pre-creates actors nor reorders/defers across
origins. Within an origin, ascending sequence means a same-origin
actor declaration before the assertion succeeds; one after it causes
the assertion FK failure, an inner-loop break, and a persistent stall
at the assertion because the later actor is never reached. Across
origins, the outcome depends on the client's HashMap iteration order:
if the actor origin is processed first, the assertion succeeds; if
later, the assertion fails and the origin head stays before it, with
recovery only on a later tick once the actor is present/processed
earlier. If the actor origin is not in the remote's `hello.heads`, this
pass cannot fetch it; discovery may learn keys/addresses for later
passes but does not add origins to the current snapshot. The
`/events` push path is separate and not used by the gossip loop: it
processes the submitted body in order, caps at 1000, looks up each
origin's local key (skipping unknown keys), counts
`AlreadyKnown`/`Forked`/`Err` as skipped, does not break, does not
retry, and does not fetch keys or dependencies.

Labels: the loop order, page cap, break/continue, skip-continue push,
fork evidence/PK/flag, trust floor, read-only CLI, and absence of a
resolver call are `Implemented`; the same-origin later-actor stall and
the cross-origin HashMap-order dependence are `Inferred` (not executed
as a two-origin test); whether any external resolver/import exists,
whether origin order is intended to matter, whether the actor ordering
is a known limitation, and whether per-event failures should be
counted/retried are `Unknown`. README and PROGRESS now cover findings
`0001`–`0371`; PROGRESS names 0371. The revision table is unchanged
because no source head moved.

## Next investigation

Named next file/symbol: fork resolution/merge — determine whether any
command, CLI/API, or background path can advance past a `peer_forks`
row or merge the two chains (the only fork command found is the
read-only `oag peer forks`), then the protocol/spec text on actor-key
re-add and duplicate semantics to separate code behavior from intended
policy.

## 2026-12-07 — finding 0372: fork lifecycle, sticky forked flag, two pull loops, and no resolver/merge path

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0372` closes the fork lifecycle. A fork is a different event
id at the same `(origin, sequence)`: `ingest_remote_event` upserts the
peer, `record_fork` inserts the existing/incoming ids, detection time,
and incoming signed JSON into `peer_forks` (`INSERT OR IGNORE` on
`(peer_id, sequence)`, migration 0007 adds `event_b_signed_json`),
`mark_forked` sets `peers.forked = 1`, commits, and returns
`Forked` without projecting the incoming event or advancing the
origin head. The existing event remains as previously projected; the
fork transaction projects neither and does not re-project it.

`upsert_peer` updates only `last_seen` and `name`, so the forked flag
is sticky across later hellos. The only inspected way to clear it is
`remove_peer` (via `oag peer remove`), which deletes addresses and the
peer row but not `peer_forks`; the evidence table has no FK to
`peers`, so the rows remain listable by peer id. `rebuild_projection`
wipes graph projection tables, not peer tables, so evidence and flag
survive a rebuild.

Both pull loops use the same ingest/fork evidence. The core
`oag-sync::SyncService::sync_with_peer` iterates `hello.heads` as a
HashMap, fetches pages capped at 1000 by `get_events`/`list_range`,
and on `Forked` increments `summary.forks` and breaks the inner
loop; the head is parked, so the next tick re-encounters the fork,
re-counts it, and never advances past it. There is no resolver/merge
call. The default minimum trust is 0.0, so the forked origin is still
fetched and retried; with positive minimum trust, `trust_score`
returns 0.0 for a forked peer and `federation_allows` refuses it
before the fetch (unless the same-cluster exception applies).
Per-event forks/errors are not counted by `record_sync_error`/
`peer_sync_errors`; the gossip loop logs applied/errors, and forks
alone may not be logged, though the tensor-pad signal includes them.

The one-shot `oag-reticulum::sync_with_peer` has the same
HashMap/origin loop, fetch, ingest, and break on Forked/Err, writes
the same evidence/flag, and tears down the transport after the call;
its CLI `oag peer add-reticulum` prints the applied/known/forks
summary. The core `oag peer add`/`peer sync` print the same summary;
`oag peer sync` rejects a stored `reticulum:` address and directs the
user to `oag peer add-reticulum`. The push `/events` path counts a
fork as skipped and continues; it has no resolution either. The only
fork commands found are the read-only `oag peer forks` (prints both
ids and the incoming signed JSON) and the forked status in `oag peer
list`; no resolver/merge command or background path exists in the
inspected core, Reticulum, or oag-mesh source trees. `oag peer
remove` is not a resolution: it removes the peer/flag, leaves the
evidence orphaned, and does not fetch/merge either chain.

Labels: the fork detection/evidence/flag/sticky upsert/remove scope/
rebuild exclusion/two-loop break/CLI/trust floor are `Implemented`;
the default loop's indefinite retry/re-count and the orphaned-evidence
effect are `Inferred` (not executed); whether a resolver exists
outside the inspected repositories, whether the protocol intends
operator resolution/merge, whether the evidence is sufficient for a
policy-compliant merge, and whether the flag should clear on a later
successful hello are `Unknown`. README/PROGRESS now cover findings
`0001`–`0372`; PROGRESS names 0372. The revision table is unchanged
because no source head moved.

## Next investigation

Named next file/symbol: actor-key re-add and duplicate semantics —
`ActorKeyAdd`/`ActorKeyRevoke` in the payload/CLI surface,
`oag-cli/src/commands.rs` key add/revoke commands,
`oag-storage/src/repo/actors.rs::create_key`/`revoke_key`, and the
protocol/spec text, to separate the hard duplicate-key failure and the
committed revoke no-op from any intended re-add/merge policy.

## 2026-12-07 — finding 0373: actor API-key lifecycle, hash-only issuance, CLI-only management, and the spec/code mismatch

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0373` closes the actor-key lifecycle. The implemented
`ACTOR_KEY_ADD`/`ACTOR_KEY_REVOKE` events are API-key grant/revoke
events, not actor signing-key updates. `ActorKeyAddPayload` is
`actor_id` + `key_hash` + `permissions`; the projector parses the
actor id and 32-byte key hash, filters unknown permissions with
`filter_map`, and calls `actors::create_key`, a plain `INSERT` into
`actor_keys` (`key_hash` PK, `actor_id` FK, permissions JSON,
`created_at`, `revoked_at` null). `GraphService::create_key` generates
`oagk_` + 32 random bytes hex, BLAKE3-hashes it, commits the add, and
returns the raw key once; only the hash is stored/signed. The actor's
Ed25519 public key/proof is a separate `ActorDeclare`/`PublicKeyProof`
path, not part of `ActorKeyAdd`, and the projector does not update
`actors.public_key`.

The CLI `oag key create` declares/derives an actor (with optional
Ed25519 `--public-key`/`--key-proof` for the actor, not the API key)
and then mints the key; it prints the raw key once. There is no CLI
option for an existing actor id; the library `GraphService::
create_key(actor_id, permissions)` is the embedder path. `oag key
list` prints every key (hash, actor, permissions, created/revoked);
`oag key revoke <hash>` calls `GraphService::revoke_key`, which
pre-checks `find_active_key` and returns `NotFound` for unknown or
already-revoked keys before committing an `ActorKeyRevoke` carrying
the key's actor id. Key management is CLI/data-dir-trust only; the
GraphService doc and spec/09 say no REST/MCP surface, and the API
tests call `create_key` directly for bootstrap. The projector's
remote path does not repeat those checks: the ingest verifies the
origin signature/chain, and the projector only has the FK/PK
constraints and the conditional revoke.

The projector's `project_actor_key_revoke` parses only the key hash
and ignores the payload `actor_id`; it calls `revoke_key`, a
conditional `UPDATE ... WHERE key_hash = ? AND revoked_at IS NULL`
returning a bool, and ignores that bool. So a remote revoke of an
unknown/already-revoked key is a committed no-op (event/origin head
commit, key row unchanged), while the CLI pre-check errors instead.
A duplicate key hash is a plain-insert PK failure and a full
rollback; no update/merge, and the hash is globally unique, so a key
cannot be re-added under another actor. A revoke before its add in
replay/ingest order zero-rows (no key yet), a later add inserts the
key active, and the earlier revoke remains in the log but has no
effect; the rebuild replays insertion order. The projector does not
detect this ordering. A revoke with a mismatched actor_id still
revokes by hash. `actor_keys` is a projection table in the rebuild
wipe list, and the CLI test `key_revoke_deactivates_the_key_and_
survives_rebuild` confirms the revocation survives rebuild; the raw
key is not in the event or database.

The spec/docs mismatch is central: `spec/02-event-protocol.md:132`
and `docs/event-protocol.md:114` say `ACTOR_KEY_ADD` is "actor id +
public key + possession proof" and "Updates the actor's
`public_key`." The actual payload/projector/table are hash+permissions
and `actor_keys`; the public-key/possession proof belongs to
`ACTOR_DECLARE`/`PublicKeyProof` (spec/09's "Actor key proofs"
section). The `spec/09` API-keys section (`09:6-16`) matches the
code: BLAKE3 hash only, `oag key create`/`list`/`revoke`, CLI-only,
no REST/MCP. The event table conflates the two; the spec/09 section
is the accurate one. The `key create` flow's actor declaration/
derivation is part of the command, and the CLI has no direct
existing-actor key-minting option; the library method does. The
spec's "bound to one actor" is satisfied by the declared/derived
actor, but that is a scope/UX gap rather than a direct contradiction.

Labels: the payload/projector/repo/CLI/schema/rebuild/spec-mismatch
facts are `Implemented`; the revoke-before-add ordering hazard, the
remote trusted-origin add/revoke authorization consequence, and the
CLI pre-check not being replicated are `Inferred`; whether the spec's
public-key/proof `ACTOR_KEY_ADD` description is stale or future-intended,
whether a dedicated existing-actor key command is intended, whether
remote unknown permissions should be rejected, whether the revoke
`actor_id` should be enforced, and whether the source spec/docs should
be corrected are `Unknown`. README/PROGRESS now cover findings
`0001`–`0373`; PROGRESS names 0373. The revision table is unchanged
because no source head moved.

## Next investigation

Named next file/symbol: the actor declaration/key-proof/
`identity_assurance` path — `GraphService::declare_actor`,
`PublicKeyProof`, `sign_actor_key_proof`, the `ActorDeclare` projector
arm and deterministic actor id, the `identity_assurance` ranking
signal, and the `spec/09` proof section — to separate the actor
signing-key lifecycle from the API-key lifecycle documented here.

## 2026-12-07 — finding 0374: actor declaration, the local proof, key-derived ids, and the presence-based identity_assurance signal

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0374` closes the actor declaration/proof path. The proof is
a local, declaration-time check in `GraphService::declare_actor`
(`service.rs:13-69,231-284`): name <= 512, identity_uri <= 2048,
optional 32-byte public key, and an Ed25519 `PublicKeyProof` under
`OAG:ACTOR_KEY_PROOF:v1:` over canonical
`{actor_type, name, identity_uri}`. A tampered signature, a proof
for a different label, a public key that did not produce the
signature, or an oversized name/URI is rejected before commit. The
commit payload (`ActorDeclarePayload`) carries only actor type,
name, optional public-key hex, and optional identity URI; the proof
signature is not stored or transmitted. The event is signed by the
local peer identity, not the actor key.

The projector (`projector.rs:308-349`) parses the actor type and the
optional 32-byte public key, derives the seed as the public-key hex
(or the event id hex when no key), computes `ActorId::derive` under
`OAG:ACTOR:v1:` (`ids.rs:136-139`), builds the actor with empty
metadata, inserts with `INSERT OR IGNORE`, and returns
`ActorDeclared`. It does not verify a proof, check an existing actor,
or update one. A repeated same-key declaration derives the same id
and the old row wins; a conflicting-label same-key declaration also
derives the same id and the old row wins, so the new label is not
applied. The local-only length/`VerifyingKey`/proof checks are not
repeated at the projection boundary; the projector accepts any 32
byte public key.

The `identity_assurance` signal (`corroboration.rs:144-157,198-203,
351-363`) is computed from the actor row's `public_key` and
`identity_uri` presence only: both 1.0, key only 0.7, URI only 0.3,
neither 0.0. The edge value is the mean across distinct active
actors (missing actor row 0.0), not a max; the `Actor` struct has no
proof/assurance field. The human UI formats it to two decimals and
the roadmap template displays it; spec/06 documents a
CLI/REST/MCP exposure. The local proof is a real gate, but the
projection/replication layer cannot distinguish a locally
proof-verified key from a remote origin-asserted key with the same
public key/URI; the assurance signal is presence-based. The
spec/09 proof section accurately describes the local exact-label
verification, the assurance raise, and the stable key-derived id,
but the `ACTOR_DECLARE` event-table rows (`spec/02:131`,
`docs/event-protocol:113`) say "key proof"/"optional public-key
proof," which conflates the service-layer proof input with the event
payload. The actual payload has no proof. The `spec/09` and
`spec/06`/data-model "verified" wording is accurate for a locally
verified actor but not distinguishable in the actor row.

The finding also records the duplicate/conflicting-label behavior,
the missing local-only checks on the remote/projector path, the
`same_public_key_dedups` same-label test and the absent
conflicting-label test, the missing actor row scoring 0.0, the mean
rather than max, and the labels: the proof/derivation/assurance/tier
facts are `Implemented`; the invalid-remote-key and conflicting-label
projection outcomes are `Inferred`; whether the proof should be a
replicated event field, whether assurance should track proof
provenance, whether a conflicting label should update/reject, and
whether the source event table/spec should be corrected are
`Unknown`. README/PROGRESS now cover findings `0001`–`0374`;
PROGRESS names 0374. The revision table is unchanged because no
source head moved.

## Next investigation

Named next file/symbol: the actor identity-URI redaction path and its
interaction with `identity_assurance`/rebuild —
`oag-graph/src/redaction.rs::redact_actor_identity_uri`, the
`actor_identity_uri_redactions` projection, and whether a redacted
identity URI changes the assurance score or is recomputed from the
post-redaction actor row.

## 2026-12-07 — finding 0375: actor identity_uri redaction, rebuild reapplication, and the post-redaction assurance drop

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0375` closes the actor identity-URI redaction path and the
journal's assurance question. `GraphService::redact_actor_identity_uri`
(`redaction.rs:98-148`) is an Admin-gated local operator tombstone,
not an event. Under `BEGIN IMMEDIATE` it checks
`actor_identity_uri_redactions` for a repeat (`ActorAlreadyRedacted`),
updates `actors SET identity_uri = NULL` (0 rows -> `NotFound`),
inserts `(actor_id, redacted_at, reason)`, and commits. Only
`identity_uri` is blanked; public key/name/type, the key-derived
actor id, API keys, assertions, and evidence remain. The tombstone
table has no FK to `actors` (because `actors` is wiped/replayed by
rebuild), is excluded from `clear_projection_tables`, and
`rebuild_projection` replays the event log (restoring the original
URI from `ActorDeclarePayload`) and then reapplies every outstanding
tombstone, returning `actor_redactions_reapplied` (the tombstone
count, not rows changed). The event log and other peers' copies
retain the original URI; the redaction is local-only and is not an
erasure from the log or an earlier backup.

Because `identity_assurance_score` reads the post-redaction actor
row (`corroboration.rs:144-157,351-363`), a key+URI actor drops
1.0 -> 0.7, a URI-only actor 0.3 -> 0.0, and a key-only/bare actor is
unchanged; the edge mean across distinct actors changes. The public
key remains, so the actor is still the same key-derived actor and its
API keys/assertions remain. The spec/17:67-69 explicitly predicts
this assurance drop as an expected side effect, not a correctness
break. The service has no explicit "already blank" branch; it relies
on the update's rows-affected and does not pre-read the URI. The
named tests use a non-NULL URI; the already-NULL case is not covered
and is marked Unknown/small edge. A repeat redaction errors
`ActorAlreadyRedacted`; an unknown actor errors `NotFound` before a
tombstone; a non-admin is refused. There is no unredact. A later
same-key declaration with a new URI derives the same actor id and the
projector's `INSERT OR IGNORE` ignores the new row, so it does not
restore the URI (Inferred; no redaction-plus-redeclaration test).
At rebuild, a tombstone for a missing actor row leaves the tombstone
and still counts it in the summary; the reapplication is blind
(Inferred from the code; normal redaction required the actor). The
CLI `oag redact actor-identity-uri <id> [--reason] --force` requires
--force with a warning that the redaction is permanent, local, and
cannot reach replicated copies; the API/MCP require admin with no
--force; `GET /api/v1/redactions` and `oag redact list` include
`actor_redactions`.

Labels: the service/repo/rebuild/assurance/surface facts are
`Implemented`; the later same-key declaration not restoring the URI
is `Inferred`; the already-NULL URI case, whether the no-FK/blind
rebuild is intended for a missing actor, and the local-only privacy
boundary are `Unknown`/Documented intent; the spec/17 assurance-drop
prediction is documented and consistent with the read-time score.
README/PROGRESS now cover findings `0001`–`0375`; PROGRESS names
0375. The revision table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the evidence redaction and search-suppression
path — `GraphService::redact_evidence`, `redactions_repo`,
`suppress_node_from_search`/`unsuppress_node_from_search`,
`search_suppressions_repo`, and how redacted evidence still contributes
to `evidence_strength`/corroboration and how suppression is applied as
a live search filter, including the rebuild reapplication counts.

## 2026-12-07 — finding 0376: evidence redaction and search suppression, durable tombstones, and the evidence-strength answer

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0376` closes the evidence redaction and search-suppression
path. Evidence redaction (`redaction.rs:39-87`) is Admin-gated and
reason-limited: `BEGIN IMMEDIATE`, tombstone exists ->
`AlreadyRedacted`, `UPDATE evidence SET title=NULL, excerpt=NULL
WHERE id=?` (0 rows -> `NotFound`), insert `redactions(event_id PK
REFERENCES events, redacted_at, reason)`, commit. Only title/excerpt
are nulled; evidence type/URI/content hash/timestamps and the signed
event remain. The `redactions` table has an FK to `events` and is
excluded from `clear_projection_tables`; rebuild replays the
ADD_EVIDENCE event and reapplies the tombstone, returning
`redactions_reapplied` (the evidence count; actor redactions are a
separate count). The evidence-strength loop
(`corroboration.rs:239-260,322-326`) uses `content_hash`, `uri`, and
`evidence_type`, not title/excerpt, so redacted evidence still
contributes to `evidence_strength`, `source_groups`, and
`source_independence`. The event log/other peers/backups retain the
original; there is no unredact; repeat -> AlreadyRedacted, missing
evidence row -> NotFound, non-admin -> PermissionDenied, oversized
reason -> InvalidInput. The CLI `oag redact evidence <id>
[--reason] --force` warns/forces; API/MCP require admin without
--force; `GET /redactions`/`graph_list_redactions`/`oag redact list`
include the combined view.

Search suppression (`redaction.rs:150-168`,
`search_suppressions.rs:1-64`, `nodes.rs:157-188`, schema
`0006_redactions.sql:20-31`) is Admin-gated: `INSERT OR IGNORE` into
`search_suppressions(node_id PK, suppressed_at)` (suppress twice keeps
the first time), `DELETE` on unsuppress (no-op if absent), and
`nodes::search` excludes the node with
`AND nodes.node_id NOT IN (SELECT node_id FROM search_suppressions)`.
It is a live SQL filter, not a cached `nodes` flag; the node, edges,
assertions, direct reads, and corroboration remain. The table has no
FK to `nodes` because nodes are wiped/replayed by rebuild; the
suppression survives rebuild without reapplication (the table is not
wiped), and `RebuildSummary` has no suppression count. The table can
outlive a missing node row and still list it; the `NOT IN` then
excludes nothing. Suppression is local-only, not a privacy control;
other peers/search indexes are not told. The CLI/API/MCP surfaces
require admin; the `redact list` view includes `suppressed_nodes`.

Labels: the service/repo/schema/rebuild/live-filter/evidence-strength
facts are `Implemented`; the numerically unchanged evidence-strength
values and the "all search surfaces use nodes::search" scope are
`Inferred`; the FK/no-FK asymmetry intent, whether other search
paths should honor suppression, and whether evidence redaction should
alter metadata for some privacy model are `Unknown`/Documented
intent. README/PROGRESS now cover findings `0001`–`0376`;
PROGRESS names 0376. The revision table is unchanged because no
source head moved.

## Next investigation

Named next file/symbol: the authority/PageRank recomputation path —
`oag-graph/src/authority.rs` and its CLI/REST/MCP exposure — to
document what feeds the node authority score (evidence/assertion
structure, redacted/suppressed data, recompute trigger/caching) and
whether redaction or search suppression can change a previously
recomputed authority rank without a recomputation.

## 2026-12-07 — finding 0377: node authority, batch PageRank over the edge list, CLI-only recompute, and the stale/non-atomic cache boundary

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0377` closes the authority/PageRank path. `pagerank`
(`authority.rs:1-125`) is pure over the plain edge list: damping
0.85, max 50 iterations, convergence epsilon 1e-6 (sum of absolute
per-node differences), initial 1/n, dangling mass redistributed
uniformly, only nodes in at least one edge scored (isolated nodes
get no row/`None`); parallel edges are separate entries; retracted/
superseded edges remain because the edges table is not filtered by
assertion status. `recompute_authority` (`91-117`) reads all edges,
runs the pagerank, clears all `node_authority` rows, and upserts
each scored node with `computed_at = now`; it returns
`AuthoritySummary { nodes_scored, edges_considered, iterations }`.
The schema is `(node_id PK, score REAL NOT NULL, computed_at INTEGER
NOT NULL)`; the repo upserts, clears all, and gets `Option<f32>`.

The recompute is CLI-only (`oag authority recompute`, commands.rs
312-317, main.rs 642-644) and is not triggered on writes or at serve
startup; the API/MCP only read the stored score in the node payload
(`authority: Option<f32>`, null if never computed or no edge), with
no recompute trigger (spec/06). `rebuild_projection` wipes/replays
the projection tables but does not clear or recompute
`node_authority`; the `clear_projection_tables` list excludes it. A
rebuild with the same event log reconstructs the same edges and
leaves a valid cache; new edges or a different graph require an
explicit recompute. The recompute is not transactional: it clears
all rows and then upserts, so a failure/interruption after the clear
can leave the table empty or a subset of the new scores (no old/new
mix); the next read returns None/missing until another recompute.
The non-atomicity is code-level; the specific crash window is
Inferred. Evidence redaction (title/excerpt), actor identity-URI
redaction, and search suppression do not change the edge list, so a
previously recomputed rank remains valid after them; retraction/
supersession also leave edges in place, so the authority graph is
the full AssertRelation edge set, not active-assertion-only. A new
AssertRelation that adds an edge makes the stored authority stale
until the next recompute.

Labels: the algorithm/input/trigger/read/rebuild/non-atomicity facts
are `Implemented`; the crash-window partial-table outcome and the
stale-after-different-edge-set rebuild are `Inferred`; whether the
operator must recompute after every import/large write, whether the
non-atomic clear/upsert should be transactional, whether the read
should expose `computed_at`, and whether the CLI-only posture is
intended are `Unknown`/Documented intent. README/PROGRESS now cover
findings `0001`–`0377`; PROGRESS names 0377. The revision table is
unchanged because no source head moved.

## Next investigation

Named next file/symbol: the embedding recompute/caching path —
`oag-graph` embedding recompute, `oag-embeddings` providers, the
`node_embeddings` table, and the `oag embeddings recompute` command
— to document what feeds the embeddings, whether redacted/suppressed
data affects them, the recompute trigger/caching, and whether the
rebuild refreshes them.

## 2026-12-07 — finding 0378: embedding recompute/cache, the semantic read path, and the provider/model/suppression boundary

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0378` closes the embedding cache/recompute path.
`embeddable_text` (`semantic_search.rs:36-46`) joins canonical
identifier, then name, then description (the doc comment says the
opposite order; the test asserts canonical-first). The canonical
identifier is required, so the text is non-empty in practice and the
empty skip is defensive. `recompute_embeddings` (`48-86`) reads all
nodes, clears all `node_embeddings`, then embeds/upserts each node
with the passed provider, storing provider/model/dim/computed_at;
it returns `EmbeddingSummary { nodes_embedded, nodes_skipped }`.
The clear happens before any embed and there is no transaction, so a
disabled/failing provider or interruption leaves the table empty or
partial; the old vectors are not preserved. The CLI
`oag embeddings recompute` (`commands.rs:351-357`) resolves the
search-section provider and prints the summary; the API/MCP have no
recompute endpoint, and the recompute is not automatic on writes or
startup.

`semantic_search` (`88-117`) embeds the query with the caller-passed
provider, lists all stored embeddings, brute-forces cosine
(`oag-embeddings/src/similarity.rs:7-30`), clamps the limit to
`[0,1000]`, resolves nodes, skips missing ids, and records latency
including the query embed. It has no `search_suppressions` filter,
no provider/model/dim validation against the stored metadata, and no
offset/cursor; the keyword `search_page` path has the `NOT IN
search_suppressions` filter and pagination. The stored
provider/model/dim/computed_at are written but unused by the read.
A provider/model change without recompute mixes vector spaces:
dimension mismatch yields 0.0 similarities, same-dimension model
changes yield meaningless nonzero scores; a recompute clears and
regenerates. The semantic path does not lazily embed new nodes; a
node created after the last recompute is absent from semantic
results until the next recompute, though keyword search can find it.
Evidence redaction (title/excerpt) and actor identity-URI redaction
do not change the node text used for embeddings, so they do not
invalidate vectors. Search suppression does not remove nodes from the
embedding table or the recompute; the semantic path still returns
suppressed nodes because it lacks the keyword filter. The recompute
includes suppressed nodes.

The rebuild does not clear/recompute `node_embeddings`; the
`clear_projection_tables` list excludes it, and `rebuild_projection`
does not call `recompute_embeddings`. With the same event log/node
text the stored vectors remain valid; new/changed node text or a
different event log/backup requires an explicit recompute. The table
has no FK to `nodes`; orphans can survive a rebuild and are skipped
by the semantic read. The recompute is not atomic/serialized with
reads; a concurrent semantic search can observe the empty/partial
table. The `node_embeddings` schema is `(node_id PK, provider, model,
dim, embedding BLOB, computed_at)`; the repo upserts, clears all,
gets, and lists all; the migration calls it a thin fully-rebuildable
cache with only `recompute_embeddings` as writer and no ANN index.

Labels: the input/trigger/read/rebuild/non-atomicity facts are
`Implemented`; the same-dimension mismatch scores, the concurrent
partial-table observation, and the same-node-text rebuild validity
are `Inferred`; whether a recompute is required for node-text
changes (not detected), whether the read should validate
provider/model/dim, whether suppression should apply to semantic
search, and whether the recompute should be transactional/
preflighted are `Unknown`/Documented intent. README/PROGRESS now
cover findings `0001`–`0378`; PROGRESS names 0378. The revision
table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the keyword search pagination/cursor and FTS
maintenance path — `GraphService::search`/`search_page`,
`oag-graph/src/search.rs`, the cursor/offset logic and FTS triggers
— including the semantic/keyword pagination asymmetry, the
search-suppression scope, and the FTS index maintenance across
rebuild/insert/delete.

## 2026-12-07 — finding 0379: keyword search pagination/cursor and trigger-maintained FTS

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding `0379` closes the keyword side of the search pair that 0378
opened. `sanitize_fts_query` replaces non-alphanumeric/non-whitespace
characters with spaces, double-quotes each remaining word, and joins
with spaces; an empty result returns an empty page. The sanitized
string is a bound parameter; the FTS query control is the sanitizer,
the SQL control is the binding. `GraphService::search` clamps limit to
0..1000 and offset to >=0 and calls `nodes::search`, which joins
`nodes_fts` to `nodes` on rowid, MATCHes the sanitized query, excludes
live `search_suppressions` via `NOT IN`, orders by `rank, nodes.node_id`,
and applies `LIMIT ? OFFSET ?`. The clamp is service-layer, not
repo-layer; a direct repo caller with a negative limit would hit
SQLite's negative-LIMIT unlimited behavior.

`search_page` is the paginated contract: with a cursor it calls
`search_after`; without one it calls `search` and offers a next cursor
when the page is full, using the last node id. The offset path's
full-page signal is a "may be more" heuristic: an exact-end full page
still offers a cursor, and the next page would be empty. The cursor
path fetches `limit + 1`, truncates to `limit`, and sets `next_cursor`
only when there are more. `SearchCursor` is the last seen node id
(hex), not a rank or query hash. `search_after` re-resolves that node's
current FTS rank via `current_rank`; if the node no longer matches the
query (deleted or text changed) the boundary is NULL and the walk
restarts. With a valid cursor, the subquery selects `nodes.*` plus
`nodes_fts.rank`, and the outer filter keeps
`(search_rank > boundary) OR (search_rank = boundary AND node_id >
boundary_id)`; the cursor row itself is excluded. A cursor from a
different query is not detected: a non-matching node restarts, a
matching node is treated as the boundary. The boundary moves with the
data, so an insertion above the last seen row does not shift it; the
test covers the insertion-above case and asserts no duplicates and
the 11 rows visible at the start are covered. The code doc says a
reorder can repeat or skip; the spec/07's "never repeats" sentence is
stronger than the code's documented reordering limitation. The
`search_after` test covers insertion, not reorder. With limit=0 both
paths return an empty page and no next cursor (no last row to name).

The FTS index is external content: `nodes_fts` over
`name`/`description`/`canonical_identifier` with `content='nodes'` and
`content_rowid='rowid'`, maintained by `nodes_fts_ai/ad/au`; the
`evidence_fts` table/triggers are the sibling over
`title`/`excerpt`/`uri`. The schema comment explains why canonical
identifier is included: assertion-created nodes often lack
name/description. `clear_projection_tables` deletes the 11 base
projection tables child-first but not the FTS virtual tables, not
`search_suppressions`, not `redactions`, not
`actor_identity_uri_redactions`, not peer tables, and not
`node_authority`. The base-table deletes fire the FTS delete
triggers; the `rebuild_projection` replay fires insert triggers; the
redaction reapply updates evidence and fires the evidence update
trigger. The whole rebuild is one `BEGIN IMMEDIATE` transaction; a
failure rolls back the FTS changes too; readers see the old state
until commit. The rebuild summary has no FTS count. Suppressions and
redactions are durable operator decisions that survive rebuild; the
keyword `NOT IN` filter is live. The 0376 finding's schema/filter
facts stand. Within the inspected source, no query references
`evidence_fts`; the node search uses `nodes_fts` only. The spec/07
describes the evidence index, but the inspected keyword path is
node-only; whether an evidence search is intended is Unknown. The
evidence redaction update would fire the evidence update trigger, so
the index would reflect NULL title/excerpt if queried.

Surfaces: REST/MCP/CLI keyword use `search_page` with limit default 20
and offset default 0; the human UI uses offset-only `search` with a
fixed 50 and no cursor. Semantic is a separate branch in all three:
limit-only, no offset/cursor, no suppression filter, flat results.
The API/MCP/CLI semantic branches ignore offset/cursor. The API/MCP
keyword responses include `next_cursor`; the human UI does not. The
`search_page` cursor-wins rule is in the service, so REST and MCP
cannot drift. The semantic/keyword node sets can differ: suppressed
nodes are in semantic and out of keyword, and the ranking is bm25
versus embedding cosine.

Labels: the sanitize/clamp/SQL/cursor-boundary/trigger/rebuild/surface
facts are `Implemented`; the spec's historical negative-limit
confirmation, the "never repeats" sentence, the evidence-FTS
coverage claim, and the test claims are `Documented intent`; the
exact exact-end next page, the reorder repeat/skip, and the
rebuild rollback/commit behavior are `Inferred` (not executed);
whether the spec's no-repeat is universal, whether the evidence FTS
is meant to be queried, whether the service clamp is the intended
boundary, and whether a matching cursor from another query should be
rejected are `Unknown`. README/PROGRESS now cover findings `0001`–`0379`;
PROGRESS names 0379. The revision table is unchanged because no
source head moved.

## Next investigation

Named next file/symbol: the `search_suppressions` lifecycle and the
evidence FTS consumer — `GraphService::suppress_node_from_search` /
`unsuppress_node_from_search` / `list_suppressed_nodes`, the CLI/MCP
admin commands around `redact_suppress_node` /
`redact_unsuppress_node`, and whether any code queries
`evidence_fts`; to document who may suppress, whether suppression
survives rebuild and embedding recompute, whether the
semantic/keyword asymmetry is intended, and whether the evidence FTS
is dead schema or has an unsearched consumer.

## 2026-12-07 — finding 0380: 0379 spec/07 correction and search-suppression lifecycle

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0380 first corrects 0379: `git grep -i evidence
spec/07-search.md` returns no lines; the spec is node-only
(`nodes_fts` over name/description/canonical_identifier). The
evidence FTS is in `0001_init.sql:165-221` (schema comment, virtual
table, triggers), not in spec/07. 0379's no-consumer conclusion
stands; only its spec attribution was wrong. 0379 stays; this is a
new correction finding.

The suppression lifecycle: `search_suppressions(node_id BLOB PK,
suppressed_at)` has no FK to `nodes` because nodes are wiped and
replayed by rebuild; a FK would fail the delete while the tombstone
survives. The opposite of `redactions.event_id`'s FK to `events`
(the event log is never wiped). `suppress` is INSERT OR IGNORE, so a
repeat is a no-op and the original `suppressed_at` is retained;
`unsuppress` is a DELETE that is Ok even if absent; `list_all`
selects the table with no join and no ORDER BY, so stale/unknown node
ids remain listed while being inert for search; `is_suppressed` is a
helper used by its own test, not by the search/service. The service
methods all require Admin; there is no node existence lookup and no
event. The table is not in the clear list; rebuild replays nodes and
the live `NOT IN` still excludes replayed nodes (test
`search_suppression_survives_rebuild`); `recompute_embeddings` clears
only `node_embeddings`, so the suppression survives and the semantic
path still does not filter it. Suppression is local-only: not signed,
not replicated, not in the event log; other peers do not know. The
CLI suppression commands use a synthetic admin and no `--force`
(evidence/actor redactions require `--force`); the API/MCP require
real admin and have no `--force`; the combined list is
`redactions`/`suppressed_nodes`/`actor_redactions`. The API non-admin
test uses a fake node id and expects 403; the admin round-trip tests
use a real node. The spec/17 listing fix and live-verification claims
are Documented intent/spec; the tests are source evidence. An admin
suppressing a missing id and the stale-list lifecycle are
Inferred (no test), not Observed.

Evidence FTS: `0001_init.sql:198-221` defines `evidence_fts` over
evidence title/excerpt/uri with ai/ad/au triggers; the
`redact_evidence` update fires the update trigger; rebuild replays
evidence/redactions. Across the six inspected source branches,
`git grep evidence_fts` hits only open-agent-graph's schema/triggers;
no query references it. `GraphService::search` and the repo
`nodes::search`/`search_after` use `nodes_fts` only; semantic uses
embeddings. The other five repos have no hits. It is a
maintained-but-unqueried index in the inspected system; dead/reserved/
legacy and any unsearched evidence-search consumer are Unknown.

Labels: the schema/repo/service/search/rebuild/surface/no-query facts
are Implemented; the spec/17 listing fix, live-verification claims,
no-FK framing, and test claims are Documented intent; the
admin-missing-id suppression, stale-list lifecycle, timestamp
retention, and dead/reserved evidence-FTS conclusions are Inferred;
whether missing-id suppression should be rejected, whether the list
should join/filter, whether the first-wins timestamp is intended,
whether suppression is intentionally local-only, whether API/MCP
should have --force/warning, whether evidence_fts has a consumer, and
whether the spec/17 live verification still holds are Unknown.
README/PROGRESS now cover findings `0001`–`0380`; PROGRESS names
0380. The revision table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the durable-operator-table set as a whole —
`redactions` (FK to `events`, irreversible, `--force`, already-redacted
error), `actor_identity_uri_redactions` (no FK to `actors`, rebuild
reapplication), `search_suppressions` (no FK to `nodes`, live keyword
filter, rebuild-surviving), and `peer_forks` (durable fork evidence,
separate migration) — to audit the table invariants, the rebuild
reapplication counts, and the FK/no-FK asymmetry in one place, and
to resolve the evidence-FTS intended-use question (`evidence_fts` and
any unsearched evidence-search path) after 0380's correction.

## 2026-12-07 — finding 0381: the durable operator/fork table set

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0381 is the cross-table synthesis requested by the journal's
next investigation: four durable tables, not one mechanism.
`redactions` (evidence), `actor_identity_uri_redactions` (actor URI),
and `search_suppressions` (node search) are operator overlays
excluded from `clear_projection_tables`; `peer_forks` is ingest fork
evidence in the peer-network group, also outside the projection clear
list. The FK/no-FK shape tracks the target's rebuild treatment:
`redactions.event_id` has an FK to `events` (never wiped), while the
other two have no FK because `actors`/`nodes` are wiped/replayed (a
FK would make the clear delete fail while the tombstone survives);
`peer_forks` has no FK to `peers`, and `remove_peer` deletes
addresses + peer row but not fork evidence. The pool enables
`foreign_keys = ON`, so the redactions FK is enforced; the no-FK
tables are load-bearing for the clear/replay.

Rebuild: `clear_projection_tables` deletes the 11 base projection
tables child-first (evidence ... nodes), excluding the three operator
tables and all peer tables; `rebuild_projection` replays the log in
one `BEGIN IMMEDIATE`, then lists and re-applies `redactions` via
`assertions::redact_evidence` and `actor_identity_uri_redactions` via
`actors::redact_identity_uri`, then commits. The summary reports
`redactions_reapplied`/`actor_redactions_reapplied` as the tombstone
list lengths, not rows changed; the reapply calls ignore the update
bool, so a tombstone whose target is missing at rebuild still counts
(Inferred; no missing-target rebuild executed). `search_suppressions`
is not re-applied: it was not cleared and the live keyword `NOT IN`
excludes replayed nodes. `peer_forks` is not touched: peer tables are
not projection tables; the fork evidence and sticky `peers.forked`
survive; the rebuild does not resolve or re-evaluate them. No
suppression/fork counts exist in `RebuildSummary`.

Lifecycle contrast: evidence/actor redactions are Admin-gated,
irreversible tombstones with `--force` in the CLI and typed
`AlreadyRedacted`/`ActorAlreadyRedacted`/`NotFound` live paths; their
repo inserts are plain INSERT and the service pre-checks the
tombstone; they carry `redacted_at`/optional `reason` (<= 2048).
Suppression is Admin-gated, reversible, idempotent (`INSERT OR
IGNORE`, first `suppressed_at` retained), `unsuppress` is a DELETE
no-op, no reason, no `--force`. `peer_forks` is written by ingest on
fork detection: `record_fork` is `INSERT OR IGNORE` on
`(peer_id, sequence)` with both ids and the incoming signed JSON;
`mark_forked` sets a sticky `peers.forked`; the incoming event is not
projected and the head does not advance; `remove_peer` orphans the
evidence; no resolver/merge. The three operator lists combine in
`redact list`/`GET /api/v1/redactions`/`graph_list_redactions`;
`oag peer forks` is the separate read-only fork viewer; there is no
API/MCP peer-fork surface.

The evidence FTS is outside this set: `0001_init.sql:198-221`
defines/triggers it on evidence changes, it is derived/external
content, it has no operator write path or reapplication count, and no
inspected query references it; `GraphService::search` and the repo
node search use `nodes_fts`. 0379's correction and 0380's no-query
finding stand; the FTS intended-use remains Unknown.

Labels: the schema/FK/clear-list/replay/reapply/count/idempotence/
surfaces/no-query facts are Implemented; the spec/17 "related third
durable audit table" fork paragraph, the spec/02/docs replication
fork descriptions, the no-FK/rebuild explanations, and the test
claims are Documented intent; the missing-target reapply count, the
remove_peer orphan permanence, the repeated-fork first-row retention,
and the dead/reserved evidence-FTS conclusion are Inferred; whether
the counts should be rows changed, whether the no-FK/no-resolver/
orphan shapes are intentional beyond the comments, whether a fork
resolver is intended, and whether the evidence FTS has a consumer are
Unknown. README/PROGRESS now cover findings `0001`–`0381`; PROGRESS
names 0381. The revision table is unchanged because no source head
moved.

## Next investigation

Named next file/symbol: the evidence-FTS intended-use and any
unsearched evidence-search path (`evidence_fts`, `0001_init.sql:198-
221`, `GraphService::search`/`nodes::search`/`search_after`), and then
the fork resolver/merge gap from 0372 (`record_fork`/`mark_forked`,
the two pull loops, `oag peer forks`, and the absence of a resolver
command). The first closes the 0380 correction's remaining Unknown;
the second is the operational fork-stuck gap that 0372 documents but
does not resolve.

## 2026-12-07 — finding 0382: fork resolver/merge gap

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0382 closes the operational fork gap named after 0381. A fork
is a durable, sticky, parked state: ingest records a `peer_forks`
row with existing id (`event_id_a`), incoming id (`event_id_b`),
detection time, and the incoming full signed JSON
(`event_b_signed_json`); it upserts the peer, sets `peers.forked = 1`,
commits, and returns `Forked` without inserting/projecting the
incoming and without advancing the origin head. The existing event
stays in `events` with its prior projection. `record_fork` is
`INSERT OR IGNORE` on `(peer_id, sequence)`; `mark_forked` is
`UPDATE peers SET forked = 1`; `upsert_peer` does not clear the flag;
`remove_peer` deletes addresses + peer but not `peer_forks` (no FK),
so the evidence orphans. The core and Reticulum pull loops break on
`Forked`; the next tick re-encounters the same fork point,
`record_fork` ignores the duplicate, `summary.forks` increments, and
the head does not move. Default `minimum_trust = 0.0` keeps allowing
the origin and retrying; a positive minimum trust refuses a forked
origin (`trust_score` returns 0.0 for `forked`) unless the
same-cluster exception applies. `oag peer sync` prints
applied/already_known/forks and returns; it does not loop past the
fork. The only operations are `oag peer forks` (read-only evidence,
both ids, detected_at, incoming signed JSON), `oag peer list`
(`forked=1`, trust 0.0), and `oag peer remove` (deletes peer/addresses,
not the fork evidence, does not advance the head; it hides the stuck
state). There is no resolver/merge/accept command, API/MCP endpoint, or
background path; `oag peer resolve` is DNS, not fork resolution. The
spec/02 "neither event is projected" wording should be read with the
0372 distinction: the existing event's prior projection stands, the
incoming is not projected. The non-fork ingest path would
insert/project/advance for a new id at the expected sequence, but the
fork branch returns before that; re-ingesting the incoming would hit
the same fork again. A resolver would need to parse the incoming
JSON, choose or merge, insert/project/advance the chosen successor,
and clear `peers.forked`; the code has no such path. `rebuild`
replays the local log (existing branch) and preserves the fork
evidence/flag; it does not resolve. The consequence is an indefinite
stuck state (or a hidden one after peer removal) with the rejected
branch only inspectable as signed JSON; the system does not choose a
winner.

Labels: the fork branch/evidence/sticky flag/parked head/loop break/
default trust/positive-trust refusal/remove_peer scope/absence of a
resolver/rebuild peer exclusion are Implemented; the spec/02
"neither event is projected" wording, docs/replication "until an
operator investigates", spec/17 durable-audit, docs/api.md
`oag peer forks`, and the test claims are Documented intent; the
resolver requirements, the claim that the non-fork path cannot simply
be re-run, the remove_hides_not_resolves consequence, and the
merge-is-not-a-simple-append analysis are Inferred; whether a resolver
is intended outside the inspected repos, whether the incoming JSON is
sufficient/appropriate for a merge, whether manual DB intervention
is expected, whether the same-cluster exception applies, and whether
the system should choose existing/incoming/merged are Unknown.
README/PROGRESS now cover findings `0001`–`0382`; PROGRESS names
0382. The revision table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the evidence-FTS intended-use and any
unsearched evidence-search path (`evidence_fts`, `0001_init.sql:198-
221`, `GraphService::search`/`nodes::search`/`search_after`), the
other item named by the journal after 0380's correction. The fork
resolver/merge gap is now documented as an absence (0382); if the
next gap is chosen elsewhere, the fork resolver would be the
operational follow-up, but no source path exists to implement in
this repository.

## 2026-12-07 — finding 0383: evidence-FTS intended use and no unsearched search path

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0383 closes the evidence-FTS intended-use item. The evidence
table (`0001_init.sql:109-122`) has id, assertion_id, evidence_type,
uri, title, excerpt, content_hash, observed_at, retrieved_at, and
metadata. `evidence_fts` is an FTS5 external-content table over
title/excerpt/uri with ai/ad/au triggers (198-221). `git grep
evidence_fts` returns only those schema/trigger lines; no
`crates/*/src` file references the table. The only MATCH queries are
the three `nodes_fts` queries in `nodes.rs` (search, current_rank,
search_after); the semantic path uses embeddings. The evidence read
paths are relational: `GraphService::list_evidence(assertion_id)`
calls the assertions repo by assertion id; `GraphService::find_sources
(node_id)` traverses edges to assertions and collects their evidence.
The API `/assertions/{id}` and `/nodes/{id}/sources`, the CLI `oag
assertion get`, the MCP `graph_get_assertion`/`graph_find_sources`,
and the human UI evidence views use those paths. There is no
evidence full-text/search-by-title/excerpt/uri endpoint, tool, or
CLI command. The schema comment’s FTS5 coverage of evidence
title/excerpt/uri is a documented design statement, not an
implemented search. The spec/07 has no evidence mention; the
spec/17 is redaction/suppression. The `redact_evidence` update nulls
title/excerpt and fires the evidence update trigger; rebuild replays
evidence and reapplies redactions; the index would reflect the
redaction if queried, but nothing does. The other five repositories
have no `evidence_fts` hits; the index is open-agent-graph-specific.
The evidence FTS is not one of the durable operator/fork tables from
0381; it is a derived index with no reapplication count.

Labels: the schema/triggers/no-query/only nodes_fts MATCH/relational
read paths/surfaces/other-repo no-hits are Implemented; the schema
comment’s evidence-FTS coverage, the spec/07 node-only scope, the
spec/17 redaction/suppression scope, and the docs/api relational
endpoints are Documented intent; the dead/reserved/legacy
conclusion, the redacted-row NULL behavior if queried, and the
read-path completeness are Inferred; the intended use (reserved/
unbuilt/legacy/accidental), whether the spec/07 omission is
intentional, whether an evidence search is planned outside the
inspected repos, whether the index should be dropped, and whether
any evidence is unreachable from the read paths are Unknown. No
target test, server, migration, or client was run. README/PROGRESS
now cover findings `0001`–`0383`; PROGRESS names 0383. The revision
table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the evidence retrieval traversal and its
coverage — `GraphService::list_evidence` (`oag-graph/src/assert.rs:
371-380`, `oag-storage/src/repo/assertions.rs:204`),
`GraphService::find_sources` (`oag-graph/src/sources.rs:23`), the API
`/assertions/{id}` and `/nodes/{id}/sources` handlers, the CLI
`oag assertion get`, the MCP `graph_get_assertion`/
`graph_find_sources`, and the human UI evidence views — to document
whether the relational read paths cover every
evidence/assertion/edge combination and whether any evidence is
unreachable from the public read surfaces. The evidence-FTS
intended-use remains the separate Unknown above; the next gap is the
retrieval traversal, not the FTS schema.

## 2026-12-07 — finding 0384: evidence retrieval traversal and coverage

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0384 closes the journal's named retrieval-traversal item.
`find_sources(node)` calls `edges::list_touching` (`SELECT * FROM
edges WHERE subject_node_id = ? OR object_node_id = ?`), then
`assertions_repo::list_by_edge` per edge, then
`list_evidence` per assertion, extending a flat `Vec<Evidence>`.
`list_evidence` is `SELECT * FROM evidence WHERE assertion_id = ?`.
Neither has a status filter, ORDER BY, pagination, or dedup. The
`OR` query returns a self-loop once, so a consistent projection does
not duplicate self-loop evidence. The flat `Evidence` includes
assertion_id but not edge/node/assertion-status context. The API
`/nodes/{id}/sources` and MCP `graph_find_sources` return the flat
node-traversal list; `/assertions/{id}` and
`graph_get_assertion` return the assertion plus evidence,
observations, disputes, and retractions; the CLI `oag assertion get`
returns assertion+evidence only; the human node/assertion pages add
rendered context. `/nodes/{id}/assertions` lists assertions but not
evidence. The read paths do not apply `search_suppressions` and do
not filter redacted evidence: a suppressed node's evidence is still
returned, and redacted evidence still appears with NULL title/excerpt
(the `redactions` tombstone is separate). The evidence FTS is not
used (0383).

Coverage: the schema chain is evidence.assertion_id -> assertions.id
-> assertions.edge_id -> edges.id -> edges.subject/object_node_id ->
nodes.id. Every evidence row in the projection with its assertion/
edge/nodes in the projection is reachable by its assertion id or by
either endpoint node's `/sources` traversal. The only evidence not
reachable is evidence not in the projection (e.g. a fork branch
parked in `peer_forks`) or evidence whose assertion/edge is missing
from an inconsistent projection; fork evidence is separate and read
by `oag peer forks`. `rebuild_projection` replays the event log and
reapplies redactions; if the ADD_EVIDENCE event is in the log, the
evidence returns. Redacted evidence is still returned with NULL text;
suppressed-node evidence is still returned by these non-search reads.

Labels: the traversals/queries/no status/order/dedup/self-loop/flat
list/surfaces/non-filtering/projection boundary/fork separation are
Implemented; the spec/01 section 81 explainability and docs/api
read descriptions and the test claims are Documented intent; the
completeness for projection evidence, the self-loop non-duplication,
the redacted/suppressed read behavior, and the not-in-projection
unreachability are Inferred; the flat-list context/status question,
the CLI observations/disputes/retractions omission, whether the reads
should filter redacted/suppressed evidence, the unspecified order,
and any real-deployment unreachable evidence are Unknown. No target
test, server, migration, or client was run. README/PROGRESS now
cover findings `0001`–`0384`; PROGRESS names 0384. The revision
table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the evidence read-path context/parity and
ordering — `GraphService::find_sources`/`list_evidence`, the API
`get_node_sources`/`get_assertion`, the MCP
`graph_find_sources`/`graph_get_assertion`, the CLI
`oag assertion get`, and the human evidence views — to document
whether the flat `/nodes/{id}/sources` should include
edge/assertion-status context, whether the CLI should include
observations/disputes/retractions like the API/MCP, whether the
unspecified order is intentional, and whether the read paths should
filter redacted/suppressed evidence. That is the remaining
read-surface follow-up after 0384; the evidence-FTS intended-use
remains the separate Unknown.

## 2026-12-07 — finding 0385: evidence redaction visibility in the read paths

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0385 closes the journal’s read-path visibility follow-up.
`redact_evidence` requires Admin, checks the reason length, opens
`BEGIN IMMEDIATE`, checks `redactions` (AlreadyRedacted), updates
`evidence SET title=NULL, excerpt=NULL WHERE id=?` (rows_affected 0
-> NotFound), inserts a `redactions` row with the evidence event id,
`redacted_at`, and optional reason, and commits. The `redactions`
table is `(event_id PK REFERENCES events(event_id), redacted_at,
reason)`; the evidence id is the `ADD_EVIDENCE` event id. The table
is excluded from the projection clear list; the rebuild replays and
reapplies the tombstone, counting the tombstone list length. The
evidence read paths — `list_evidence`, `find_sources`,
`/assertions/{id}`, `graph_get_assertion`, `oag assertion get`, and
the human views — do not join or filter `redactions`. The evidence
row remains with `title`/`excerpt` NULL; the `Evidence` struct has
Option fields and no redacted flag, so a read-only caller cannot
distinguish redacted evidence from evidence that never had
title/excerpt, and cannot see the tombstone/reason through the
evidence read response. Only the Admin `redact list`/`GET
/api/v1/redactions`/`graph_list_redactions` shows the tombstone and
reason; the evidence read paths are `graph:read`. The `redact
evidence` operation returns a status/CLI message, not the evidence or
tombstone. The `redact_evidence` service does not check whether the
evidence already had NULL title/excerpt; the update still affects the
row and a tombstone is inserted, so a redacted tombstone can exist
for an evidence item that had no free text to blank. Suppression is
node-level and search-only (`search_suppressions`, the keyword
`NOT IN`); the evidence read paths do not check it, so a suppressed
node’s evidence is still returned. The evidence FTS (if queried)
would see the redacted row’s NULL title/excerpt and remaining
URI/content metadata; no inspected source queries it (0383).

Labels: the redact/repo/schema/rebuild/count/no-join/no-flag/Option/
Admin-vs-read/already-NULL-text update-no-text-check/suppression
scope/FTS no-query facts are Implemented; the spec/17 redaction scope,
docs/api endpoints, and test claims are Documented intent; the
read-only indistinguishability, the tombstone/reason visibility-only-
Admin conclusion, the already-NULL-text tombstone insertion, and the
suppressed-evidence read behavior are Inferred; whether the read
paths should join the tombstone/expose a flag (and whether the reason
should be exposed to graph:read), whether they should filter
redacted evidence, whether read-only callers should see redaction
status without the reason, whether `redact_evidence` should refuse
already-NULL-text evidence, and how a future evidence search should
treat the redacted row are Unknown. No target test, server,
migration, or client was run. README/PROGRESS now cover findings
`0001`–`0385`; PROGRESS names 0385. The revision table is unchanged
because no source head moved.

## Next investigation

Named next file/symbol: the redaction/suppression visibility policy
and authorization boundary — the `redactions` table/repo,
`GraphService::redact_evidence`/`list_redactions`, the evidence read
paths (`list_evidence`/`find_sources`/`get_assertion`), the
`search_suppressions` table and the keyword-only filter, and the
Admin/`graph:read` authorization — to document whether a read-only
caller should see redaction status without the reason, whether the
read paths should filter redacted evidence, whether the tombstone
should be joined into the evidence read response, and whether
`redact_evidence` should refuse an evidence that already had NULL
title/excerpt. The suppression visibility edge and the
already-NULL-text tombstone are the remaining policy questions; the
evidence-FTS intended-use remains the separate Unknown.

## 2026-12-07 — finding 0386: redaction/suppression authorization and visibility matrix

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0386 closes the journal’s authorization-boundary follow-up.
The primitive is the `Permission` enum (GraphRead/GraphAssert/
GraphVerify/GraphRetractOwn/GraphCrawl/Admin), `AuthContext::require`
(accepts the named permission or Admin), `authenticate` (BLAKE3-hash
the raw key, active `actor_keys` row, permissions),
`authenticate_read` (GraphRead), and the human `?key=`
`authenticate_query` (GraphRead). API/MCP redaction handlers/tools use
`authenticate` plus the service Admin check; evidence/actor/search
reads use `authenticate_read`/graph:read. The human UI has no
redaction actions; the `/ui/*` pages are graph:read via `?key=`.
The CLI redactions use `cli_admin_auth` (synthetic
`oag-cli:local-operator`, Admin, never persisted/looked up); CLI reads
use local filesystem trust and no bearer key. API/MCP use real
bearer keys. The CLI evidence/actor redactions require `--force` in
addition to the synthetic Admin; suppression does not; the API/MCP
redactions have no `--force`. `--force` is a muscle-memory guard;
Admin is the security boundary. The evidence/actor read paths do not
join `redactions`/`actor_identity_uri_redactions`: the evidence shows
NULL title/excerpt, the actor shows NULL identity_uri, and neither
shows a tombstone or reason; only the Admin `redact list`/`GET
/api/v1/redactions`/`graph_list_redactions` shows the tombstones and
reasons. The `redact list` combines evidence tombstones, suppressed
nodes, and actor tombstones. Suppression is Admin to set/unset/list
and is applied only in the keyword search `NOT IN`; evidence/actor
reads do not check it. The actor redaction blanks only
`identity_uri`, leaves public_key/name/actor_type, and is
reapplied by rebuild like evidence redaction (0375). The
already-NULL-text edge applies to both: the update affects the row
and inserts a tombstone even if the field was already NULL, and the
read path still shows NULL with no flag. The redactions/actor
redactions/suppression are local-only, not events; the original
content remains in the event log/other peers/backups. The
`redact_evidence`/actor redaction repeat/unknown errors are
Admin-only; the read paths do not expose them. The evidence-FTS
no-query boundary stands.

Labels: the Permission/AuthContext/auth primitives, the Admin/graph:read
checks, the synthetic CLI admin/local read trust, the matrix,
the no-join/no-flag evidence/actor read behavior, the keyword-only
suppression, the `--force`/Admin distinction, the already-NULL-text
tombstone edge, and the local-only tombstones are Implemented; the
spec/17 redaction scope, docs/api permissions, and the test claims
are Documented intent; the read-only indistinguishability, the
401/403 matrix, the synthetic-admin non-persistence, and the
already-NULL-text tombstone insertion are Inferred; whether
read-only callers should see a redacted flag/status without the
reason, whether reads should filter redacted rows, whether
suppression should hide evidence/actor reads, whether API/MCP should
have `--force`/warnings, whether the CLI synthetic admin is the
intended local-trust model, whether the human UI should expose
redaction status, and whether the redactions-list reason should ever
be non-Admin are Unknown. No target test, server, migration, or
client was run. README/PROGRESS now cover findings `0001`–`0386`;
PROGRESS names 0386. The revision table is unchanged because no
source head moved.

## Next investigation

Named next file/symbol: the actor-specific redaction read/assurance
parity — `GraphService::redact_actor_identity_uri`,
`actors::redact_identity_uri`,
`actor_identity_uri_redactions`, `get_actor`,
`list_actor_redactions`, the API/MCP/CLI actor redaction tools, and
the `redact list` composition — to document whether the actor read
path joins the tombstone (it does not), how the post-redaction
`identity_assurance_score` change is exposed, and whether the
`redact list` composition is complete for actor redactions. The
evidence-specific visibility matrix is 0385; the actor parity and
assurance effect are the remaining follow-up; the evidence-FTS
intended-use remains the separate Unknown.

## 2026-12-07 — finding 0387: actor-specific redaction read/assurance parity

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0387 closes the journal’s actor-specific follow-up.
`redact_actor_identity_uri` requires Admin, checks the reason
length, opens `BEGIN IMMEDIATE`, checks the actor tombstone
(`ActorAlreadyRedacted`), updates `actors.identity_uri = NULL`
(`NotFound` on zero rows), inserts the
`actor_identity_uri_redactions` tombstone, and commits.
`get_actor` reads the actor row with `actors::get_by_id` and does
not join the tombstone; the API `/actors/{id}` and MCP
`graph_get_actor` use `authenticate_read`/graph:read and return the
actor with NULL identity_uri and no redacted flag/reason; the CLI
`oag actor get` is local. Only the Admin `list_actor_redactions`/
`redact list` shows the tombstone/reason. The actor tombstone has no
FK to actors, is excluded from the projection clear list, and the
rebuild reapplies it, counting `actor_redactions_reapplied` as the
tombstone list length (not rows changed). The actor redaction is
local-only; the original URI remains in the ActorDeclare
event/other peers/backups. The repeat/unknown errors are Admin-only;
the actor read does not expose them. The already-NULL-URI edge
applies: the update affects the row and inserts a tombstone even if
the URI was already NULL; the actor read still shows NULL with no
flag.

The assurance is presence-only:
`identity_assurance_score` = key+URI 1.0, key only 0.7, URI only
0.3, neither 0.0. Redaction nulls the URI, so key+URI drops
1.0 -> 0.7 and URI-only drops 0.3 -> 0.0; key-only/bare are
unchanged. The spec/17:67-69 calls the drop an expected side effect,
not a correctness break. `get_edge_corroboration` computes the mean
of `identity_assurance_score` across distinct actors, not the max;
a redacted actor that is a distinct actor lowers the edge’s
`identity_assurance`. The assurance is computed on demand, not
stored; the actor read does not include it; the edge corroboration
includes `identity_assurance`; the `redact list` shows the
tombstone/reason, not the assurance. The `redact list` combines
evidence tombstones, suppressed nodes, and actor tombstones; the
actor-specific list is Admin; the actor read is graph:read. The
`redact actor-identity-uri` CLI requires `--force` plus the synthetic
Admin; the API/MCP actor redaction has no `--force` and uses a real
admin key. The evidence-FTS no-query boundary stands.

Labels: the actor redaction/tombstone/read/rebuild/no-FK/reapply/
count, the presence-only assurance and drops, the mean edge
aggregation, the on-demand/no stored assurance, the `redact list`
composition, the Admin/graph:read split, the local-only/original-URI
retention, and the already-NULL-URI edge are Implemented; the
spec/17 actor redaction/assurance-drop statements, docs/api endpoints,
and test claims are Documented intent; the read-only
indistinguishability, the already-NULL-URI tombstone insertion, and
the redacted-actor edge-mean effect are Inferred; whether the actor
read/edge corroboration should expose a redacted flag/assurance,
whether `redact list` should include the assurance, whether the
actor read should filter redacted actors, whether
`redact_actor_identity_uri` should refuse an already-NULL URI, and
how a later same-key declaration/new URI interacts are Unknown. No
target test, server, migration, or client was run. README/PROGRESS
now cover findings `0001`–`0387`; PROGRESS names 0387. The revision
table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the `--force`/Admin policy for API/MCP and
the human `?key=` exposure — the CLI `--force` guards
(`redact_evidence`/`redact_actor_identity_uri`), the API/MCP
redaction handlers/tools (no `--force`), the human
`authenticate_query`/`?key=` path, and the docs/spec permission
statements — to document whether `--force` should be replicated to
API/MCP or the Admin key is the only intended guard, whether the
human URL key exposure is acceptable for the read surfaces, and
whether the `redact list`/actor assurance exposure policy changes.
The actor read/assurance parity is 0387; the evidence-FTS intended
use remains the separate Unknown.

## 2026-12-07 — finding 0388: --force/Admin policy and human ?key= exposure

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0388 closes the journal’s --force/Admin policy and human
?key= follow-up. The CLI evidence/actor redactions require
`--force` plus `cli_admin_auth()` (synthetic
`oag-cli:local-operator`, Admin, never persisted/looked up); the
suppression commands and `redact list` use the same synthetic Admin
but no `--force`. The API/MCP redactions use a real bearer key and
the service Admin check and have no `--force`/warning; the Admin
permission is the security boundary, while `--force` is a CLI
muscle-memory guard. The CLI reads use local filesystem trust and no
bearer key. The human `/ui/search`, `/ui/nodes/{id}`, and
`/ui/assertions/{id}` authenticate a `?key=` value with
`authenticate_query` and require GraphRead (Admin also satisfies it
via `AuthContext::require`); `node_link`/`assertion_link` append
`?key={key}` to every link, so the read key travels in the URL and
subsequent links. The human UI has no redaction actions and no
redactions-list route; it only reads. The `/ipfs-site/*` routes are
deliberately unauthenticated and separate. The human evidence view
maps the evidence row; redacted evidence has NULL title/excerpt and
no redaction flag/tombstone/reason; the human assertion page shows
the assertion/evidence/observations/disputes/retractions/actor
name/type/id, not the redactions list or actor assurance. The actor
redaction nulls identity_uri; the human UI shows no redaction flag;
the actor redactions list is Admin. The `?key=` exposure is a
read-key exposure (blast radius read, not Admin/redaction), but the
key may appear in browser history/referer/proxy/server logs/shared
URLs; the human UI propagates it via links. The human UI is not an
Admin console. The /ipfs-site/* pages are separately unauthenticated.

Labels: the CLI --force/synthetic Admin, suppression/no-force, API/MCP
real Admin/no-force, the Admin security boundary, the human ?key=/
graph:read path, the link key propagation, the human no-redaction
actions/no-list route, the human NULL/no-tombstone rendering, and the
separate /ipfs-site routes are Implemented; the spec/17
--force/synthetic-admin statements, docs/api/human-UI descriptions,
and the test claims are Documented intent; the read-key blast-radius
conclusion, the Admin-key-in-URL still-read-only human UI
conclusion, and the rendered NULL/no-tombstone human evidence are
Inferred; whether --force should be replicated to API/MCP or Admin
is the only intended guard, whether the human ?key= exposure is
acceptable or should be a session/cookie/POST/flow, whether the
human UI should expose redaction status/redactions list to an Admin
key, whether the redact list/actor assurance exposure should change,
and whether the key-in-URL propagation should be restricted
(Referrer-Policy/no-log/different link scheme) are Unknown. No target
test, server, migration, or client was run. README/PROGRESS now
cover findings `0001`–`0388`; PROGRESS names 0388. The revision
table is unchanged because no source head moved.

## Next investigation

Named next file/symbol: the `redact list`/actor assurance exposure
policy and the human `?key=` replacement — `list_redactions`/
`list_actor_redactions`/the combined JSON, the actor assurance
computation/exposure, the human `authenticate_query`/`KeyQuery`/
link helpers, and the docs/spec permission statements — to document
whether the Admin list should include the assurance, whether the
actor read/edge corroboration should expose a redacted flag, and
whether the human ?key= should be replaced by a session/cookie/POST/
flow. The --force/Admin policy and human ?key= exposure are 0388;
the actor read/assurance parity is 0387; the evidence-FTS intended
use remains the separate Unknown.

## 2026-12-07 — finding 0389: redact-list composition, actor-assurance exposure, and human ?key= replacement

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0389 closes the journal’s redact-list/actor-assurance
exposure follow-up. The Admin `redact list` is
`list_redactions` (evidence tombstones) + `list_suppressed_nodes` +
`list_actor_redactions` (actor tombstones), combined into
`redactions`/`suppressed_nodes`/`actor_redactions`; all three are
Admin. The actor tombstone fields are actor_id/redacted_at/reason;
there is no assurance and no redacted-status flag in the list. The
actor assurance is presence-only (key+URI 1.0, key only 0.7, URI
only 0.3, neither 0.0), computed on demand, and appears in the edge
corroboration response as the mean across distinct actors; the actor
read (`get_actor`) returns the actor with NULL identity_uri and no
assurance; the redact list does not include the assurance. The actor
read/edge corroboration are graph:read; the redact list/actor
redactions list are Admin. The human UI has no redaction/list/
assurance route; it renders the evidence/assertion/actor data. The
human `/ui/*` uses `?key=` via `authenticate_query` (GraphRead, Admin
also satisfies it); there is no session/cookie/POST; the links append
the key; the /ipfs-site routes are separately unauthenticated; the
human evidence view maps the row, so redacted evidence has NULL
title/excerpt and no flag/tombstone/reason. The key-in-URL exposure
is a read-key exposure (blast radius read, not Admin/redaction), but
may appear in history/referer/logs/shared URLs. The policy Unknowns
are whether the Admin list should include the assurance, whether the
actor read/edge corroboration should expose a redacted flag, whether
the human ?key= should be a session/cookie/POST/flow, and whether
the key-in-URL propagation should be restricted. The finding
documents the implemented exposure, not a proposed change.

Labels: the redact-list composition/Admin gate, the tombstone fields,
the absence of assurance/redacted flag in the list, the presence-only/
on-demand assurance and mean edge aggregation, the actor-read/edge-
corroboration exposure asymmetry, the human ?key=/GraphRead path and
link propagation, the no session/cookie/POST path, the human
no-redaction/no-list/no-assurance route, the NULL/no-flag evidence
rendering, and the separate /ipfs-site routes are Implemented; the
spec/17/docs/api/test claims are Documented intent; the Admin-list
exposure, read-key blast-radius, and rendered NULL/no-flag
conclusions are Inferred; whether the Admin list should include the
assurance, whether the actor read/edge corroboration should expose a
redacted flag, whether the human ?key= should be a session/cookie/
POST/flow, and whether the key-in-URL propagation should be
restricted are Unknown. No target test, server, migration, or client
was run. README/PROGRESS now cover findings `0001`–`0389`; PROGRESS
names 0389. The revision table is unchanged because no source head
moved.

## Next investigation

Named next file/symbol: the cross-repository connection register and
the other source repositories’ mechanisms — `flows/connection-register.md`,
the six source branches, and the relevant `oag-mesh`/`oag-listend`/
`oag-collisions`/`oag-imagination`/data-roads symbols — to verify the
documented cross-repo connections/non-connections and find the next
uncovered mechanism beyond the open-agent-graph deep dive. The
redact-list/actor-assurance exposure is 0389; the evidence-FTS
intended use remains the separate Unknown.

## 2026-12-07 — finding 0390: cross-repository dependency boundaries and the test-only CONNECT tunnel

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0390 closes the journal's cross-repository connection-register gap. The
repositories' only cross-repository edges are build/source links and one-shot
storage reads, not event-log runtime integration. oag-mesh and
oag-imagination git-depend on base `oag-core`, `oag-crypto`, and
`oag-storage` at locked revisions `59ccf3de95d211f9acaf1766d2083335bac32ccf`
and `4bdef2d00b706b9d210b9f2b1678978f94a2b4f1`; their adapters open the base
database and read peers (and tensor pads for imagination) through
`oag_storage::open_pool`. The inspected adapters do not write base graph rows,
but `open_pool` can create/migrate base schema. No inspected repository reads
another's event log: scoped searches for `oag_events`, `event_origins`,
`event_refs`, `events_repo`, and `events::` over the mesh, imagination,
listend, and collisions trees are empty. oag-listend and oag-collisions are
standalone: their manifests contain only external crates and their source
trees contain no OAG imports. data-roads has no executable implementation.
The SPEC/README stack prose, including the "same carrier seam as imagination's
`socket::Transport`" analogy, is Documented intent, not a data path.

The CONNECT tunnel is test-only. The only CONNECT code is the minimal proxy
in `crates/oag-listend/tests/tunnel.rs:21-56`, used by the test at
`:73-130` to speak native frames through a local proxy. There is no CONNECT
handler in `src/`, no proxy/tunnel argument in `main.rs`, and no tunnel in
`main.rs:325-437`. The runtime carriers are native TCP, HTTP, UDP, Unix, and
(opt-in) Reticulum; IPFS is an outbound mirror and a `/ipfs/<cid>` read path
that re-sniffs but does not store. SPEC's top-level list (`SPEC.md:5-8`)
presents the tunnel as part of the service surface, while its later text
(`SPEC.md:503-505`) calls it a client-side wrapper, "so nothing to build";
the top-level list is the mismatch.

The connection register now has C-006 (oag-listend standalone), C-007
(oag-collisions standalone), and C-008 (no event-log runtime reads; the
base-storage links are one-shot adapter reads), plus a note that mesh/imagination
are pinned to older base revisions and their adapters are load/save
snapshots, not streaming subscriptions. README and PROGRESS now cover 0390.

Labels: the manifest, import, adapter, tunnel, and no-import facts are
Implemented; the SPEC/README stack prose and the tunnel's top-level
presentation are Documented intent; the load/save-as-not-streaming and
standalone/non-integration conclusions are Inferred; whether a real tunnel
carrier was planned/removed, whether the locked core revisions are deliberate
pins, and whether any future branch adds event-log or mesh/imagination
runtime links are Unknown. No target test, server, migration, or client was
run. No source repository was modified.

Change since 0389: source heads unchanged; 0181-0191, 0350, 0195, 0033/0034,
0313/0332, and 0028/0192-0194 already cover the individual mechanisms. 0390
adds the dependency-boundary audit, the register's confirmed non-connections,
and the CONNECT test-only correction. It does not supersede those mechanism
findings. The `goal-check.sh` run after this journal entry was
`SCORE: -910`, exit 1 by design; the earlier run before the entry reported
`CHECK: JOURNAL.md missing finding 0390` and `SCORE: -940`.

## Next investigation

Named next file/symbol: the oag-collisions ranking experiments —
`crates/oag-collisions/examples/ranking_margin.rs` and
`crates/oag-collisions/examples/ordering.rs` — to document what they measure
and whether they are example-only. 0350 references them in comments but does
not record the experiment outputs. The connection-register non-connections
are 0390; the evidence-FTS intended use remains the separate Unknown from
0383.

## 2026-12-07 — finding 0391: the oag-collisions ranking and ordering examples

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0391 closes the journal's next investigation: the oag-collisions
ranking and ordering examples. `ranking_margin.rs` is an example-only
experiment that builds an 800-token window-sampled corpus (window 3, budget
200), inserts 20 variants at each edit distance 2..256 into a 10,000-item
index, and measures prefix versus Hamming signals: per-distance means,
pair inversion rate, Spearman correlations, the candidate set via
`collide`, the same candidates re-ranked by `collide_by_hamming`, candidate
counts per distance, and the index top-1 versus a Hamming scan. It uses a
fixed LCG and prints panels; it writes no files and has no production
caller. `ordering.rs` builds a 200-token document, substitutes two tokens,
reverses it, and swaps two adjacent tokens, computes Hamming distances under
word unigrams and word unigrams-plus-bigrams, inserts the base and reversed
documents into a 64-level default-unigram index, and prints whether the
reversed document collides and at how many shared bits. It is also
example-only and prints to stdout.

The library facts are `Collision { shared_bits, hamming }`,
`collide`'s prefix ladder with `MIN_COLLISION_BITS = 8` and prefix sort,
`collide_by_hamming`'s same-candidate Hamming sort, and
`collide_multi_probe`'s high-order bucket expansion. The examples exercise
`collide`/`collide_by_hamming`/`collide_text`, not multi-probe; `recall.rs`
is the separate multi-probe experiment.

The `EXPERIMENTS.md` records prior results: EXP-008 records unigram 0/0/0 and
bigram 1/24/2 for substitution/reversal/adjacent swap, and a 64-shared-bit
reversed collision; EXP-024 records 22.3% inversions among 10,409 comparable
pairs, 29.7% among the 62 candidates, and 98 of 160 variants excluded
(61%), and a
top-1 that is a 4-token edit under prefix ranking versus a 2-token edit under
Hamming ranking. I did not run either example, so those numbers remain
recorded experiment results/Documented intent, not `Observed`.

The unigram invariance is structural: `Words { shingle: 1, bigram_weight: 0 }`
emits one unit per token and `simhash_weighted` sums per-bit votes, so a
permutation preserves the multiset and the hash; the source test
`lib.rs:904-922` asserts equality for reversal and adjacent swap, and
`lib.rs:864-902` asserts the unigram/bigram contrast. The prefix re-rank
cannot change the candidate set; it only orders what the prefix ladder
found. The examples do not modify the library.

README, PROGRESS, and the findings range now cover 0391. Labels: the example
code, corpus/variant construction, library methods, and absence of a
production caller are Implemented; the EXPERIMENTS.md tables and the
22.3%/29.7%/61% exclusion (62 of 160 candidates)/0/1/0/24/0/2/64-bit claims are Documented intent or
recorded experiment results; the unigram invariance and candidate-set
boundary are Inferred from the code; whether the recorded outputs still hold
without rerunning the examples, and whether the examples are the sole
measurement, are Unknown. No target test, example, server, migration, or
client was run.

Change since 0390: collisions head unchanged; 0350 and 0195 already cover
the index and aberration, and 0350 references ranking_margin in comments
without recording outputs. 0391 adds the example-only layer and the
experiment/result distinction. The `goal-check.sh` run after this journal
entry was `SCORE: -929`, exit 1 by design.

## Next investigation

Named next file/symbol: `crates/oag-collisions/examples/recall.rs` and
`CollisionIndex::collide_multi_probe` (`lib.rs:647-699`) — the multi-probe
candidate expansion, the recall/false-positive table, and the EXP-025
record. The ranking/ordering finding is 0391; the evidence-FTS intended use
remains the separate Unknown from 0383.

## 2026-12-07 — finding 0392: `collide_multi_probe` and the recall example

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0392 closes the journal's next investigation: the multi-probe API
and the recall example. `collide_multi_probe` starts with the normal prefix
ladder (lengths 8 through the indexed level count), then probes the
length-8 bucket `base ^ mask` for every nonzero mask with at most
`max_flips` bits set among the first `probe_bits` positions, unions the
ids in a `HashSet`, builds `Collision { shared_bits, hamming }` for each,
and sorts by `hamming` ascending. It clamps `probe_bits` to 8 and
`max_flips` to `probe_bits`. `max_flips = 0` is exactly the standard
ladder; extra flips never narrow the candidate set; every result is
Hamming-ordered. The source test at `lib.rs:1085-1129` pins those three
properties. The method does not re-filter the expanded set by
`shared_bits >= MIN_COLLISION_BITS`; a perturbed length-8 bucket only
guarantees that the top 8 bits differ in at most `max_flips` positions,
so a returned item can have `shared_bits` below 8. The API returns
`shared_bits`/`hamming` for a caller to filter, but does not filter itself.
The source test does not pin a minimum shared-bits value for expanded
results; the unrelated-input test uses `collide_text`, not multi-probe.

`recall.rs` is an example-only experiment: an 800-token window-3/budget-200
corpus with 160 near-duplicates (20 per edit distance 2..256) and 160
unrelated documents, indexed in a 10,000-item index. It runs standard
`(8, 0)`, 1-flip `(8, 1)`, and 2-flip `(8, 2)` schemes, counts returned
near/unrelated ids, computes the 57/65/93 probe counts, prints the
near-per-unrelated exchange rate, and prints a per-distance recall table.
It does not filter by `shared_bits`, does not print it, and writes no
files. It counts every id returned by `collide_multi_probe_text`, so its
false-positive column includes any sub-threshold bucket hits.

The `EXPERIMENTS.md` EXP-025 record reports 62/160 near (38.8%), 118/160
(73.8%), and 143/160 (89.4%) for standard/1-flip/2-flip; 1/160 (0.6%),
5/160 (3.1%), and 22/160 (13.8%) unrelated; per-distance recovery of
20/20 at 2/4/8 with 1 flip; and a recommendation to use `max_flips = 1`
as the default, with the far end remaining open. I did not run the example,
so these are recorded experiment results/Documented intent, not `Observed`.

Labels: the method, clamping, union, construction, sort, no re-filter,
probe-count arithmetic, and example corpus/tables are Implemented; the
EXP-025 table and recommendation are Documented intent/recorded experiment
results; the sub-threshold possibility and its inclusion in the example's
false-positive column are Inferred; whether the API intended to preserve
the normal threshold, whether callers should filter, whether the recorded
table still holds without rerunning, and whether 1-flip is the right
default beyond this corpus are Unknown. No example, test, server, migration,
or client was run.

Change since 0391: collisions head unchanged; 0391 documented the
ranking/ordering examples and noted `recall.rs` as the separate multi-probe
experiment. 0392 documents the method, the example, the recorded EXP-025
trade, and the threshold-relaxation boundary. It does not supersede 0350 or
0391. The `goal-check.sh` run after this journal entry was
`SCORE: -948`, exit 1 by design.

## Next investigation

Named next file/symbol: `crates/oag-collisions/examples/dual_hash.rs` and
`simhash_with_domain` (`lib.rs:329-361`) — the second independent hash,
the union recall/false-positive measurement, and the EXP-026 record. The
multi-probe finding is 0392; the evidence-FTS intended use remains the
separate Unknown from 0383.

## 2026-12-07 — finding 0393: `simhash_with_domain`, `dual_hash.rs`, and EXP-026

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0393 closes the journal's next investigation: the domain-separated
SimHash primitive and the dual-hash experiment. `simhash_with_domain`
hashes `domain || token` with BLAKE3, takes the first 8 digest bytes
little-endian as a u64, accumulates weighted per-bit votes, and outputs the
majority bits; zero-weight units are skipped and negative weights vote the
other way. The empty domain is `simhash_weighted`. The example
`dual_hash.rs` builds the same 800-token/window-3/budget-200 corpus as
EXP-025 (160 near-duplicates at 20 per distance 2..256, 160 unrelated
documents, LCG 0x5EED), computes hashes with domains
`oag-collisions/index-a` and `/index-b`, and applies a `found_by_ladder`
predicate: the hash is found if equal or if the first differing bit is at
or below bit 8. It counts A-found, B-found, union, and both; the variable
names `a_only`/`b_only` are misleading because they count each hash's
found set, not exclusive-only sets. It prints the recall table, the
unrelated false-positive table, and the per-edit-distance table. It does
not build an index, count bucket lookups, or measure memory. The example
is example-only, prints to stdout, and writes no files.

The `EXPERIMENTS.md` EXP-026 record reports A 117/160 (73.1%), B 36/160
(22.5%), union 121/160 (75.6%), and 0/160 unrelated for all three; the
union gains 2.5 points over the better hash, the hashes differ by about
50 points, and the union is close to the independence prediction 0.791.
The record concludes doubling memory for 2.5 points is not worth it and
that the 50-point spread points to the base document's near-zero bit
distribution, which EXP-027 measures. I did not run the example, so these
are recorded experiment results/Documented intent, not `Observed`. The
record's "not worth its memory" is a design judgment from the recall numbers
and the obvious second-index cost, not a memory measurement.

Labels: the domain hash, weighted vote, majority output, corpus
construction, ladder predicate, A/B/union/both counts, and the absence of
an index/memory measurement are Implemented; the EXP-026 table and
conclusion are Documented intent/recorded experiment results; the
independence, union closeness, and base-document-property inferences are
Inferred; whether another domain pair differs, whether a real dual-hash
index would match, whether the gain is worth memory, and whether the
recorded table still holds without rerunning are Unknown. No example,
test, server, migration, or client was run.

Change since 0392: collisions head unchanged; 0392 documented multi-probe
and `recall.rs` and named `dual_hash.rs` as next. 0393 documents the
primitive, the example, and the recorded EXP-026 union result. It does not
supersede 0151, 0318, or 0392. The `goal-check.sh` run after this journal
entry was `SCORE: -967`, exit 1 by design.

## Next investigation

Named next file/symbol: `crates/oag-collisions/examples/recall_variance.rs`
and the EXP-027 record — the 24-base-document recall distribution, the
standard/1-flip/2-flip comparison, and the base-document near-zero bit
mechanism. The dual-hash finding is 0393; the evidence-FTS intended use
remains the separate Unknown from 0383.

## 2026-12-07 — finding 0394: `recall_variance.rs` and the EXP-027 base-document spread

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0394 closes the journal's next investigation: the base-document
recall experiment. `recall_variance.rs` is example-only. It builds 24 base
documents of 800 alphanumeric-only tokens each, window 3/budget 200, and
24 variants per base at a 32-token run, with LCG `0x5EED`. For each base it
computes the empty-domain SimHash, independently recomputes the 64 per-bit
vote sums with BLAKE3(unit), marks bits with absolute sum <= 1 as
near-zero, and records the highest near-zero bit. For each variant it
counts the standard ladder (equal hash or first differing bit <= 8) and
the 1-flip/2-flip multi-probe predicates (same, or the top 8 bits differ
in at most `max_flips` positions). It prints the per-base arrays for the
standard and 1-flip schemes and summarizes all three with mean/min/median/
max/population standard deviation; it does not build an index, count bucket
lookups, or include unrelated documents.

The EXP-027 record reports standard 20.8/50.0/95.8% with a 4.2 variant
standard deviation, 1-flip 66.7/91.7/100% with 2.5, and 2-flip
91.7/100/100% with 0.7; the 2-flip scheme makes every base recall at
least 19/24. The record's mechanism is that a near-duplicate's flipped
bits are the base's near-zero vote-sum positions, which are effectively
random per base, while the standard ladder only sees the first differing
bit and multi-probe perturbs the high-order bits to cross a shallow
near-zero bit. The record concludes recall is base-dependent, so a
deployment should measure it per corpus, and that multi-probe both raises
and stabilizes it. It cites EXP-025 for the 8/36 extra probes and 3.1%/13.8%
unrelated-hit costs. The record's honest limits are one 32-token edit
model, one size/window/budget, synthetic bases sharing a token shape, and
multi-probe rows computed from the index condition rather than a built
index; EXP-025 measured the built index and its per-distance table
agrees. The example also prints a mean, which the record table omits.

I did not run the example, so the table is a recorded experiment result,
not `Observed`. The example is deterministic and prints to stdout; it
writes no files.

Labels: the construction, near-zero computation, predicates, per-base
recalls, summaries, and absence of an index/false-positive measurement are
Implemented; the EXP-027 table/mechanism/cost cross-reference/honest limits
are Documented intent or recorded experiment results; the near-zero
mechanism, the full-index correspondence, and the 19/24 lower bound are
Inferred; whether the spread holds at other edit distances/sizes/windows/
budgets/base shapes, whether the 24 bases are representative, whether the
condition matches a built index on this exact setup, and whether the table
still holds without rerunning are Unknown. No example, test, server,
migration, or client was run.

Change since 0393: collisions head unchanged; 0393 documented the domain
hash and `dual_hash.rs` and named `recall_variance.rs` as next. 0394
documents the base-document experiment and the recorded EXP-027 table. It
does not supersede 0151, 0318, 0392, or 0393. The `goal-check.sh` run after
this journal entry was `SCORE: -986`, exit 1 by design.

## Next investigation

Named next file/symbol: `crates/oag-collisions/examples/sensitivity.rs` and
the EXP-007 record — the unit-count/sensitivity surface, the noise floor,
and the claim that document size, not tokenizer choice, is the binding
constraint. The base-document finding is 0394; the evidence-FTS intended
use remains the separate Unknown from 0383.

## 2026-12-07 — finding 0395: the sensitivity example and the EXP-007 surface

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0395 closes the journal's next investigation: the sensitivity
example. `sensitivity.rs` is example-only and multi-panel. Its primary
panel is the EXP-007 surface: 10/20/50/100/200/400/800 token documents,
edits of 1/2/4/8/16/32/64 tokens capped at half the document, unigram
SimHash bits moved averaged over 8 seeds. The same file contains the
e2/e4 ranking-gap panel, a fixed-50-unit-budget panel and budget sweep
(EXP-014), a stride-vs-shuffle panel (EXP-015), and earlier bigram-weight
and top-1 panels (EXP-010/011; the later margin metric is
`ranking_tradeoff.rs`). It does not build an index for the main surface;
it uses `simhash` directly and prints tables.

The recorded EXP-007 table gives 800 units 0.5/0.9/1.0/2.2/4.0/5.0/7.8 bits
for e=1..64, the ~19.5-bit unrelated noise floor, and the e2/e4 gap
5.1/1.8/1.3/0.1 bits at 10/50/200/800 units. The record concludes the
window is a ranking window, not a detection window; detection degrades
gracefully while ranking near-duplicates against each other breaks. It
also notes 60 tokens sits inside the resolvable band, so EXP-004's
60-token failure is not explained by majority-vote sensitivity; EXP-006
had recorded it as unexplained. The example's first-token replacement and
`units / 2` cap explain the plateau columns.

The later records: EXP-014 finds a fixed 50-unit budget flattens the
surface (100/200/400/800 tokens in a 2.4–4.9 bit band versus 0.5/0.9 for
unbudgeted 800), makes the budget sweep monotone (20: 5.2 ... 800: 0.9),
and says the unit-count constraint is bypassable at the cost of coverage.
EXP-015 finds the stride is a structural step function (1.0/0.0/1.0/0.0
bits at offsets 0/2/4/6) while the shuffle is positive and smooth
(0.9/0.9/0.6/1.5), with the stride always sampling index 0 as a bias.
These are recorded results; the example's stdout was not executed.

Labels: the helpers, loops, caps, fixed-budget and stride/shuffle panels,
and the absence of an index/false-positive measurement in the main surface
are Implemented; the EXP-007/010..015 tables and conclusions are
Documented intent/recorded experiment results; the first-token/cap
explanation, the fixed-budget flattening mechanism, the stride step
function, and the e2/e4 gap as the ranking metric are Inferred; whether
the surface holds on real corpora or other edit models, whether the
60-token failure is outside sensitivity, whether stride/shuffle/window is
the right budget policy, and whether the tables still hold without
rerunning are Unknown. No example, test, server, migration, or client was
run.

Change since 0394: collisions head unchanged; 0394 documented
`recall_variance.rs`/EXP-027 and named `sensitivity.rs` as next. 0395
documents the multi-panel sensitivity example and the recorded EXP-007
surface and related EXP-010..015 results. It does not supersede 0151,
0318, 0392, 0393, or 0394. The `goal-check.sh` run after this journal
entry was `SCORE: -1005`, exit 1 by design.

## Next investigation

Named next file/symbol: `crates/oag-collisions/examples/ranking_tradeoff.rs`
and the prefix-level API (`with_capacity_and_levels`, `prefix_levels`,
`entries_per_item`): the memory cost of each extra level versus ranking
resolution, and whether the answer depends on document length. The
sensitivity-surface finding is 0395; the evidence-FTS intended use remains
the separate Unknown from 0383.

## 2026-12-07 — finding 0396: `ranking_tradeoff.rs`, prefix levels, and EXP-004

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0396 closes the journal's next investigation: the prefix-level
trade-off. `ranking_tradeoff.rs` is example-only and multi-panel. Its
primary panel is EXP-004: a 200-token base with graded variants, an index
at 64/32/16/8 prefix levels, top-1 correctness, top ties, distinct bucket
keys, and an entry ratio relative to 64 levels. The prefix API clamps
levels to 1..=64; `entries_per_item` is the level count;
`insert_units` inserts every level; `bucket_entries()` is the number of
distinct `(length, prefix)` buckets, not `items * levels`.

The example's corpus requests 60 documents and prints 0..=118 replacements,
but `corpus_with_seed` caps at `words / 4 + 1` = 51 documents (50
near-duplicates, up to 100 replacements) at 200 tokens. The record says 59
variants and 2..118; the current example builds 51/0..100. The short
document sweep also uses the cap: 60 tokens becomes 16 documents, 20
becomes 6, and 8 becomes 3, not the same 60. This is a record/source
mismatch, and it may affect the record's exact entry counts and top-1
table.

The recorded EXP-004 table is 64: 2570 entries/1.00x, 32: 995/0.39x,
16: 269/0.10x, 8: 42/0.02x; 16 and 8 are top-1 correct but tied, while
32 is the fewest without a tie. The second sweep: 200 tokens works at 32;
60/20/8 have no working level count. The diagnostic reports 51 shared bits
at 200, an unrelated 11-bit best hit at 60, and nothing above the 8-bit
threshold at 20/8. The record concludes 32 is the measured sweet spot for
long documents, short documents fail because the hash signal is noise, the
default stays 64, and a deployment should measure its own corpus. The
example's stdout was not executed; the record is labeled RUN, `4fcd431`.

The same file contains later panels for the margin metric (EXP-012),
margin in the resolvable band (EXP-013), stride-versus-window (EXP-016),
false-negative rates (EXP-017), the absorption floor (EXP-019/020), and
the optimal-budget sweep (EXP-020..022). They are separate experiments;
this finding documents the prefix-level panel and API and cross-references
the rest.

Labels: the prefix API, corpus cap, first-table/length construction,
distinct-bucket count, top-tie detection, and absence of a production
caller are Implemented; the EXP-004 table/second sweep/diagnostic and the
later-panel cross-references are Documented intent/recorded experiment
results; the 51/100 cap being operative, the record/entry-count mismatch,
and the short-document signal/noise interpretation are Inferred; whether
the record's exact counts reproduce with the cap, whether 32 levels is safe
outside the 200-token generator, and whether the later records still hold
without rerunning are Unknown. No example, test, server, migration, or
client was run.

Change since 0395: collisions head unchanged; 0395 documented the
sensitivity example and named `ranking_tradeoff.rs` as next. 0396 documents
the prefix-level panel, the EXP-004 record, the corpus cap mismatch, and
the later panels as a separate multi-panel harness. It does not supersede
0151, 0318, 0392, 0393, 0394, or 0395. The `goal-check.sh` run after this
journal entry was `SCORE: -1024`, exit 1 by design.

## Next investigation

Named next file/symbol: the rest of `crates/oag-collisions/examples/ranking_tradeoff.rs`
and the sampling tokenizers — the absorption floor and optimal-budget
panels (EXP-019..022), the stride-versus-window panel (EXP-016), and the
`WordsBudget` / `WordsShuffledBudget` / `WordsWindowBudget` sampling
semantics. The prefix-level finding is 0396; the evidence-FTS intended use
remains the separate Unknown from 0383.

## 2026-12-07 — finding 0397: sampling tokenizers and the later EXP-016..022 panels

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0397 closes the journal's next investigation: the rest of
`ranking_tradeoff.rs` and the sampling tokenizers. It documents
`crates/oag-collisions/src/lib.rs:177-243`:

- `WordsBudget` builds all word/shingle units, clamps the target to at least 1, and if
  the count exceeds the target samples every `ceil(len / target)`-th unit from index 0.
  It is deterministic and has a periodic blind spot.
- `WordsShuffledBudget` builds the same units, runs a seeded Fisher-Yates permutation
  with the caller's LCG seed, truncates, and restores document order. It has no periodic
  blind spot but clusters; for a fixed length and seed the sampled positions are fixed.
- `WordsWindowBudget` builds every overlapping `window`-token window (or one joined unit
  if the text is shorter), then strides over window starts. It has no shingle/weights and
  every unit has weight 1.

The budget bounds returned units and hashing, not transient allocation (all three branches
build the full unit vector first) and not the index's `items * levels` bucket storage
(`insert_units`, `lib.rs:519-531`). The index stores the tokenizer (`:425`, `:468-477`),
so the sample is reproducible inside one index; the budget is not an index-storage or
`max_items` control.

The finding also covers the later panels: EXP-016 stride-versus-window differing bits
(1.0/0.0/1.0/0.0 stride versus 1.0/1.0/2.0/1.0 windows); EXP-017/018 false-negative
rates (stride 35.4%, shuffle 40.6%, windows 86.5%) and window widths (40.7/86.5/97.2/95.4%);
the example's EXP-019 absorption panel, which the record has no heading for and folds into
EXP-020 (budget 200 peaks at 86.5%, budget 800 is 44.9%); and EXP-021/022, whose 1600
peak moves from 25.1% to 49.9% with the budget grid, so the constant-optimal-fraction
conclusion is withdrawn and 25-50% is the only defensible range. The record's EXP-020
table has no separate EXP-019 section; the example comments label that panel EXP-019.

Inferred from the stride formula and the records: at stride 4, width 2 leaves 2-token gaps
between sampled windows, width 3 closes the gap for every 2-token edit, and widths 5/8 are
continuous; the budget-200 stride-4 plateau is budgets 200-265 for 798 windows. These are
arithmetic readings, not new runs. The example's `shuffle` local at `:644` with seed 0 is
unused; the loop uses `0x5EED + seed * 7919`.

Labels: Implemented for the tokenizer branches, clamps, stride formula, shuffle LCG, window
construction, index tokenizer storage, and the unused local; Documented intent/recorded
results for all EXP-016..022 tables and conclusions; Inferred for the stride/overlap gap
explanation and the 200-265 plateau; Unknown for whether the records reproduce, whether the
stride step function fully explains the EXP-020 decline, whether the width-3 jump is pure
gap closure, and whether the window gap closure holds for other edit sizes. No example,
test, server, migration, or client was run.

Change since 0396: collisions head unchanged; 0396 documented the prefix-level panel and
named the rest of `ranking_tradeoff.rs` and the sampling tokenizers as next. 0397 documents
those tokenizers and the later EXP-016..022 panels, including the missing EXP-019 heading
and the record's EXP-020 withdrawal. It does not supersede 0151, 0318, 0392, 0393, 0394,
0395, or 0396. The `goal-check.sh` run after this journal entry was
`SCORE: -1023`, exit 1 by design.

## Next investigation

Named next file/symbol: `crates/oag-collisions/examples/distribution.rs` and
`EXPERIMENTS.md:1110+` (EXP-023). That entry measures the distribution over many
(budget, position, seed) triples and reports that the rate is a step function of the
stride. The open questions are whether the stride step function fully explains the
EXP-020 decline above budget 200, whether the width-3 jump is pure stride-gap closure
or also depends on the window count, whether the window gap closure holds for other edit
sizes and widths, and whether the recorded tables reproduce. The next finding should read
`distribution.rs` and the EXP-023 output rather than reinterpret 0397.

## 2026-12-07 — finding 0398: `distribution.rs` and EXP-023

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0398 closes the journal's next investigation: `distribution.rs` and
EXP-023. It documents the example's measurement design: an 800-token document,
a 2-token edit, window 3, budgets 10..200 step 10, 100 pseudo-random positions,
5 seeds per position (500 trials per budget), base tokenization once per budget,
and the changed text tokenized per trial. `sample_positions` is an LCG with
deduplication and sorting, chosen to avoid the systematic-step resonance the
record describes; the earlier step-16 and step-7 versions are history, not
current source. `window_stride` is `ceil(798 / budget)` for this setup.

The finding records the EXP-023 results: the fine budget grid table; the stride
grouping showing same-stride budgets are identical with spread 0.0; 8 of 19
adjacent budget pairs exceeding their combined Wilson half-widths; the margin
histograms at 50/100/200; the residue table at budget 100 (stride 8) with
residues 3-6 at 100% miss and residue 7 at 4.7%; the general 2-token
blind-spot fraction `(stride - window - 1) / stride` = 50%; and the edit-length
margin panel (1/2/4/8/16 tokens: 56.8/84.2/89.6/96.4/99.2% detection and
1.12/1.68/2.13/3.12/4.06 mean bits). The record's conclusion is that the rate
is a step function of the stride, the window scheme has no 2-token blind spot
only at `stride <= window + 1` (budget >= 199.5 here), most detections are
1-2 bits, the margin grows with the edit rather than the budget, and a high
rate is not a confident detection.

The finding also corrects the record's denominator wording: the example's
histogram columns are shares of all trials, so the budget-200 62.2% 1-2-bit
figure is 62.2% of all trials, or 73.9% of the 84.2% detections. The record's
"62.2% of the detections" is imprecise. The finding notes that panel 4 filters
positions with `p + len < tokens`, so longer edits have slightly fewer trials,
and that the residue table uses the same 100 positions, not all 798.

Labels: Implemented for the sampler, stride helper, per-budget base
tokenization, histogram buckets, Wilson interval, stride grouping, adjacent-jump
count, residue table, edit-length panel, and the absence of a ranking join;
Documented intent/recorded results for the procedure and all tables; Inferred
for the stride-step explanation and the corrected 73.9% share; Unknown for
reproduction, full-798 residue behavior, other budgets/windows, and the joint
ranking effect. No example, test, server, migration, or client was run.

Change since 0397: collisions head unchanged; 0397 documented the sampling
tokenizers and the later EXP-016..022 panels and named `distribution.rs`/EXP-023
as next. 0398 documents the distribution example and EXP-023, including the
62.2% denominator correction and the remaining ranking join. It does not
supersede 0151, 0318, 0392, 0393, 0394, 0395, 0396, or 0397. The
`goal-check.sh` run after this journal entry was
`SCORE: -1022`, exit 1 by design.

## Next investigation

Named next file/symbol: `EXPERIMENTS.md:1272+` (EXP-024) and
`crates/oag-collisions/examples/ranking_margin.rs`, specifically the join EXP-023
leaves open: whether a 1-2-bit detection with a long shared prefix is ordered
correctly by `CollisionIndex::collide` versus `collide_by_hamming`, and whether
the prefix filter's recall limit is the binding constraint for far near-duplicates.
Finding 0391 already documents EXP-024's inversion and candidate-set results; the
next finding should synthesize 0398's margin distribution with 0391's ranking
inversion rather than re-read either. If a different gap is preferred, the next
candidate is the oag-listend/admission or oag-imagination surface not yet covered
by a finding.

## 2026-12-07 — finding 0399: the detection-to-ranking chain

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0399 closes the journal's next investigation: the EXP-023/EXP-024
ranking join. It documents the chain in `lib.rs:583-699`:

- `collide` searches prefixes 8..=64, keeps the maximum shared prefix per id,
  computes `hamming` from the stored full hash, and sorts by `shared_bits`
  descending. The 8-bit floor is implicit in the bucket search.
- `collide_by_hamming` calls `collide` and re-sorts the same candidates by
  `hamming` ascending. It changes order, not the candidate set.
- `collide_multi_probe` adds perturbed 8-bit-prefix buckets, builds
  `Collision` values for the union, and sorts by Hamming. It does not
  re-apply the 8-bit floor, so it can return sub-threshold items; 0392
  documents that asymmetry.

The finding joins EXP-023's detection distribution with EXP-024's ranking
inversion: 84.2% detection at a 2-token edit, 62.2% of all trials at 1-2 bits
(73.9% of detections), and the stride step/blind-spot results from 0398; then
+0.916 Hamming versus -0.443 prefix Spearman with edit distance, 2,322/10,409
(22.3%) inversions, 479/1,613 (29.7%) among the 62 candidates, 62/160
candidates with 98 excluded (61%), and the per-distance exclusion table. The
conclusion is that the thin margin is not the ranking bottleneck: the ranking
uses the first differing bit, and the candidate set is the recall limit.
`collide_by_hamming` fixes order within the candidate set; `collide_multi_probe`
widens the set but trades recall for false positives (57/65/93 probes,
62/118/143 near recalls, 1/5/22 unrelated hits, 1-flip recommended). The
top-1 is a 4-token edit under prefix ranking and a 2-token edit under Hamming
ranking; the closest detectable variant is a 2-token edit. The record's
"one draw, not a rate" is the honest limit.

The finding also records a source-reading caveat: the example calls the run
"exactly reproducible" because the corpus, LCG, and tokenizer are fixed, but
`CollisionIndex` uses a `HashMap` and `collide`/`collide_by_hamming` sort only
by their key; tied candidates inherit hash iteration order, which is not
guaranteed across processes. The example does not print ties, so the recorded
top-1 may still be stable if the winner is unique, but the code does not
guarantee it. This is a reproducibility caveat, not an observed failure.

Labels: Implemented for the three APIs, the implicit 8-bit floor, the same-candidate
re-sort, the multi-probe no-re-filter behavior, the `ranking_margin.rs` corpus and
panels, and the HashMap/sort-key tie structure; Documented intent/recorded results
for all EXP-023/EXP-024 tables and the 57/65/93, 62/118/143, 1/5/22 multi-probe
numbers; Inferred for the chain conclusion, the candidate-set recall limit, the
1-flip frontier, and the tie caveat; Unknown for process-to-process top-1
reproduction on ties, the recoverability of the remaining exclusion, the
corpus generality, and the deployment edit-size sensitivity. No example,
test, server, migration, or client was run.

Change since 0398: collisions head unchanged; 0398 documented `distribution.rs`
and EXP-023 and named the EXP-023/EXP-024 ranking join as next. 0399 joins
the two and names the multi-probe recall frontier as next. It does not
supersede 0151, 0318, 0391, 0392, 0393, 0394, 0395, 0396, 0397, or 0398. The
`goal-check.sh` run after this journal entry was
`SCORE: -1021`, exit 1 by design.

## Next investigation

Named next file/symbol: `examples/recall.rs` and `EXPERIMENTS.md:1350-1453`
(EXP-025), specifically the multi-probe recall frontier against the 61%
exclusion and the 8-bit floor. The 0392 finding documents `collide_multi_probe`,
the 57/65/93 probe counts, the 62/118/143 near recalls, the 1/5/22 unrelated
hits, and the 1-flip recommendation. The next finding should synthesize 0399's
candidate-set limit with 0392's recall frontier: which excluded variants are
recoverable by 1-flip probing, how many false positives that costs, and whether
the remaining exclusion requires more flips or a full scan. If that join is
considered closed, the next gap is the oag-listend/admission or oag-imagination
surface not yet covered by a finding.

## 2026-12-07 — finding 0400: the multi-probe recall frontier

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0400 closes the journal's next investigation: the multi-probe recall
frontier. It documents `collide_multi_probe` in `lib.rs:661-699`: the standard
57-bucket ladder plus perturbed 8-bit prefixes (8 extra for 1 flip, 28 for 2;
65 and 93 total), the union of candidates, the Hamming sort, and the **absence
of an 8-bit re-filter**. The example counts every returned id and does not
filter by `shared_bits`, so the recorded unrelated hits include sub-threshold
items. The probe count is a bucket-lookup count, not a count of returned items.

The finding records the EXP-025 trade: standard 57 probes, 62/160 near, 1/160
unrelated; 1 flip 65 probes, 118/160 near, 5/160 unrelated; 2 flips 93 probes,
143/160 near, 22/160 unrelated. Against the standard baseline, 1 flip is 56
near per 4 unrelated (14) and 2 flips is 81 near per 21 unrelated (3.9); the
2-flip marginal over 1 flip is 25 near per 17 unrelated (≈1.5). The 1-flip
scheme recovers every 2/4/8-token variant, 18/20 at 16, and 12/20 at 32; the
2-flip scheme improves the far end (17/20 at 32, 14/20 at 64, 18/20 at 128,
15/20 at 256). The far end remains: 256 tokens is 15/20 even with 2 flips, and
no probe count short of a full scan reliably recovers it.

The finding also records the arithmetic correction to the record's 3.9: it is
the 2-flip total incremental ratio against the standard baseline, not the
2-flip marginal over 1 flip. The 1-flip ratio is 14; the 2-flip marginal is
25/17 ≈ 1.5. The 2-flip scheme increases the 1-flip false-positive rate by
about 4.5x for 15.6 more near points. It does not propose a source change.

Labels: Implemented for the multi-probe ladder, clamped parameters, candidate
union, absent 8-bit re-filter, Hamming sort, the example's probe-count formula,
corpus construction, and per-distance counting; Documented intent/recorded
results for the 57/65/93, 62/118/143, 1/5/22, per-distance, and far-end tables;
Inferred for the 1-flip near-end trade, the sub-threshold inclusion in the
example's counts, the probe-count understatement, and the corpus-dependent far
end; Unknown for reproduction, the effect of filtering by `shared_bits`, a
different unrelated generator, and a different far-end distribution. No
example, test, server, migration, or client was run.

Change since 0399: collisions head unchanged; 0399 documented the
detection-to-ranking chain and named the multi-probe recall frontier as next.
0400 documents `collide_multi_probe` and EXP-025, including the 57/65/93 probe
counts, the 62/118/143 and 1/5/22 results, the 14 vs 3.9 vs 1.5 ratio
correction, the absent 8-bit re-filter, and the 256-token far-end limit. It
does not supersede 0151, 0318, 0391, 0392, 0393, 0394, 0395, 0396, 0397, 0398,
or 0399. The `goal-check.sh` run after this journal entry was
`SCORE: -1020`, exit 1 by design.

## Next investigation

Named next file/symbol: a new corpus or a finer far-end sweep for the same
`collide_multi_probe` API, or, if the project needs a different repository, the
oag-listend/admission or oag-imagination surface not yet covered by a finding.
The direct next measurement is a corpus with a different unrelated generator
and a wider edit-size distribution, to test whether the 1-flip 100% at 2/4/8
and the 15/20 at 256 hold outside this synthetic corpus. The source-side
question is whether filtering `collide_multi_probe` results by `shared_bits >= 8`
changes the 1-flip trade; the example does not do that. Neither is a source
change.

## 2026-12-07 — finding 0401: imagination's TCP serving loop and pad gathering

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0401 closes the imagination serving gap named by 0192 and the journal's
next-investigation pointer. It documents `socket.rs`:

- The wire is a 4-byte big-endian length prefix plus JSON, capped at
  `MAX_MESSAGE_BYTES` (16 MiB). `serve` binds and calls `serve_on`, which uses
  `serve_on_with_limits` with 30s inbound/upstream timeouts, 1024 max
  connections, and a pre-accept semaphore whose permit is held until the
  connection ends.
- The loop reads one message, dispatches `Request`, `PadRequest`, or
  `PadResponse`. A `Request` goes through `Engine::handle`, which appends a
  contribution, tries the resolver, checks `MAX_ROUTE_HOPS` (64) after the
  resolver, and routes with `route` without reinforcing. `RouteTo` goes through
  `forward_and_observe`, which uses direct `TcpStream` (not the `Transport`
  trait), classifies the reply as `Answered` if it has an answer else
  `Forwarded`, observes the hop, relays the reply, and on failure observes
  `Failed` and returns the mutated request to the client with no answer.
  `NoRoute`/`TooManyHops` also get the request back. The inbound read and the
  upstream forward are timed out; the engine `handle`/resolver path is not
  wrapped in a `Limits` timeout, so the `Limits` doc's "timeouts make each
  connection finite" covers the wire read and the forward, not the engine
  path. The server is TCP-only for forwarding even though
  `gather_file_with` can use any `Transport`.
- A `PadRequest` returns the node's local `data_pad()` and ignores the incoming
  `pad_id`. `gather_file_with` sends an empty `pad_id` to every node, fans out
  with at most 32 in flight, requires every response to be a `PadResponse`,
  then calls `datapad::gather` (manifest order/IDs) and `reconstruct`. The
  gather is all-or-nothing: a transport error, non-pad response, missing pad,
  shard count/order problem, or hash mismatch aborts it. The `pad_id` field is
  a seam, not a current selector; the manifest selects.
- The source tests for two-node gather, bounded fan-out, inbound timeout, and
  unreachable hop are inspected, not run. The finding records the
  `NotAPad`/`CountMismatch`/`OutOfOrder`/`HashMismatch` failures, the
  all-or-nothing behavior, the missing engine deadline, the TCP-only
  forwarding scope, and the absence of graceful shutdown/logging.

Labels: Implemented for the framing/caps, the serve loop, the pre-accept
semaphore, the engine/route/forward/observe path, the local-pad response and
empty-`pad_id` gather, the 32-way fan-out, the direct-TCP forwarding, and the
failure paths; Documented intent/recorded results for the `Limits` timeout
claim, the transport-agnostic engine comment, the `MAX_ROUTE_HOPS`
amplification rationale, and the source tests' described behavior; Inferred for
the resolver-holds-permit/connection gap, the `pad_id` not being a current
selector, the all-or-nothing gather as design, and the TCP-only forwarding as
a carrier scope limit; Unknown for resolver blocking duration, whether the
empty-`pad_id` gather is the intended protocol or a seam for a future carrier,
whether a custom `Transport` is expected to serve, and whether the missing
per-request engine deadline is intentional. No server, node, test, migration,
or client was run.

Change since 0400: imagination head unchanged; 0400 documented the multi-probe
recall frontier and named a new corpus/far-end sweep or the oag-listend/
oag-imagination surface. 0401 closes the imagination TCP serving/pad-gathering
gap and names `target.rs` `Target::infer`/`Resolver` as next. It does not
supersede 0192, 0194, 0324, 0325, 0326, or 0400. The `goal-check.sh` run after
this journal entry was `SCORE: -1019`, exit 1 by design.

## Next investigation

Named next file/symbol: `crates/oag-imagination/src/target.rs`, specifically
`Target::infer`, the `Resolver` trait, and the `LocalResolver`/`FnResolver`
seams (the 0322 next investigation). That path decides what a request's JSON
target becomes and how the resolver answer is produced; it is the missing input
to the `Engine::handle`/resolver step documented in 0401. If that is closed, the
next gap is the dream log and receipt verification interaction
(`Engine::dreams`, `verify_receipt`) rather than another transport carrier.

## 2026-12-07 — finding 0402: target inference and the resolver chain

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0402 closes the target-inference next investigation. It documents
`target.rs:8-548` and `examples/node.rs:38-53`:

- `Target::infer` is a prefix match: `http://`/`https://` -> `Url`;
  `Qm`/`bafy`/`bafk` -> `Cid`; `oagp_` -> `Peer`; any other string -> `Query`;
  any non-string JSON -> `Other`. It has no `Target::Store` arm. The enum has a
  `Store` variant and derives `Serialize`/`Deserialize`, but the engine calls
  `Target::infer(&request.target)`, and no code in the crate constructs
  `Target::Store` from the request JSON. The example composes
  `LocalResolver`, `StoreResolver`, `UrlResolver`, `CidResolver`, and
  `PeerResolver`, but the store arms are not reachable through the normal
  `socket::serve` -> `Engine::handle` -> `Target::infer` path. A store can be
  approximated by a `Query` key for `LocalResolver`, but that is not the
  `StoreResolver` write path.
- `CompositeResolver` tries its resolvers in insertion order and returns the
  first `Some`; `None` means route onward. There is no parallel or per-resolver
  timeout. `LocalResolver` answers `Store`/`Query` exact keys; `UrlResolver`
  handles `Url` only, returns `Some({"status", "body"})` for HTTP success and
  `Some({"status", "body": null})` for a non-success HTTP status, and returns
  `None` for a transport error or a non-UTF-8 body. It has no explicit timeout
  and ignores the payload.
- `CidResolver` handles `Cid` only, calls a `CidFetcher`, and returns
  `{"cid","length","body"}` with a lossy UTF-8 body; it does not verify the
  CID. `HttpGatewayFetcher` GETs `<gateway>/ipfs/<cid>`, returns `None` on a
  non-success/transport error, and otherwise returns the bytes without
  verification. The example uses `https://ipfs.io`.
- `PeerResolver` handles `Peer` only, takes the CID from `payload.as_str()?`,
  calls `PeerFetcher::fetch`, and returns the bytes with a lossy body. It drops
  the receipt. `HttpPeerFetcher` signs a transfer request with a fresh nonce,
  the node identity, the current time, `relay_hops_remaining: 0`, and an empty
  `relay_path`, POSTs to `<peer>/oag/transfer/v1/fetch`, and can parse an
  `x-oag-transfer-receipt` header; `PeerResolver` does not use
  `fetch_with_receipt`, so the receipt is discarded. `verify_receipt` checks
  the client nonce, content hash, canonical unsigned JSON, 64-byte signature,
  and the `OAG:TRANSFER_RECEIPT:v1:` domain, but the resolver chain does not
  call it. `StoreResolver` handles `Target::Store` with a null-payload read and
  a non-null write, in-memory behind a mutex; it is also unreachable through
  `Target::infer`.
- The source tests for inference, local/composite/url/store resolution, receipt
  verification, peer resolution, and CID resolution are inspected, not run.

Labels: Implemented for the enum/inference, the resolver trait, all concrete
resolvers, the composite, the example composite, the signed request/receipt
parser, and `verify_receipt`; Documented intent/recorded results for the
example's "store (reads and writes)" comment, the `Target::infer` doc, the
receiver doc/tests, and 0324; Inferred for the Store arm being unreachable
through the normal path, the dropped receipt and unverified CID being trust
boundaries or omissions, and the HTTP error JSON being an answer; Unknown for
whether a typed `Target::Store` path exists outside `Target::infer`, whether
the receipt/CID verification belongs in a different layer, whether `UrlResolver`
should return `None` for HTTP errors, and whether the relay fields are used by
another carrier. No resolver, network call, test, server, or client was run.

Change since 0401: imagination head unchanged; 0401 documented the TCP serving
loop and pad gather and named `target.rs` `Target::infer`/`Resolver` as next.
0402 documents the target inference and resolver chain, the unreachable Store
arms, the unwired receipt/CID verification, and the example composite. It does
not supersede 0320-0326 or 0401. The `goal-check.sh` run after this journal
entry was `SCORE: -1018`, exit 1 by design.

## Next investigation

Named next file/symbol: the typed `Target` path and the receipt wiring: whether
any caller can construct `Target::Store` from JSON (or whether a typed
`Target` deserialization path exists outside `Target::infer`), and whether
`PeerResolver` should call `fetch_with_receipt` and `verify_receipt` instead
of `fetch`. The 0323/0324 findings cover the receipt verifier; the next finding
should close the "is it wired?" question by tracing the transfer-protocol
adapter and the `PeerFetcher` implementations outside `target.rs`. If that is
closed, the next gap is the `Engine::handle` dream log and receipt interaction
(`Engine::dreams`, `DreamLog`) rather than another resolver.

## 2026-12-07 — finding 0403: the transfer receipt wiring, base path vs imagination clone

Fetch: all six source branches were fetched; no source head moved:
open-agent-graph `fb54e431332a030a566099c76fb2558084765422`, oag-mesh
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0403 closes the 0402 next investigation. It adds
`findings/0403-transfer-receipt-wiring-base-vs-imagination.md` and records:

- The base `oag-api`/`oag-cli` path is complete and wired:
  `oag peer fetch` -> `fetch_and_verify` -> `verify_receipt` ->
  `record_transfer`; the server route -> verify/rate-limit/fetch-or-relay ->
  build receipt -> record -> response. The client verifies before writing; the
  server records before responding. The base `verify_receipt` checks the CID,
  client nonce, server peer/key pairing, signature, 300s clock skew, and the
  mutual `receipt_hash`; the client also compares the verified server ID to the
  expected ID. `relay_fetch` re-signs a fresh request per hop, skips the path,
  decrements hops, and puts `relayed_via` on the relaying server's server-side
  record. The original client's record does not carry `relayed_via`; the relay
  chain is on the relaying server's record (spec/31 Phase 2).
- Imagination has a local `PeerFetcher`/`HttpPeerFetcher` and
  `verify_receipt`, but `PeerResolver` calls `fetch` and drops the receipt.
  `HttpPeerFetcher` builds a request fixed at `relay_hops_remaining: 0` and an
  empty `relay_path`, POSTs to the same route/header, and returns
  `(bytes, Option<Receipt>)`; a missing/malformed receipt is not an error at
  that layer. The local verifier checks the client nonce, content hash,
  canonical unsigned JSON, 64-byte signature, and the domain under a
  caller-supplied public key. It does not check the receipt CID against an
  expected CID, the mutual `receipt_hash`, `served_at`/clock skew, or
  `server_peer_id` against the supplied key's derived peer ID. The resolver
  passes no key or expected peer ID at all.
- The imagination crate does not depend on `oag-api` and has no route
  handler/adapter; the base has no `Target::Store` and no imagination
  dependency. The only full wired receipt verification is the base path. The
  imagination fetcher is written to the same wire route/header, but that is a
  wire-level, one-way client compatibility, not an integrated adapter; it was
  not executed.
- The typed `Target::Store` answer: `Target::infer` has no `Store` arm and the
  engine uses `Target::infer` on `serde_json::Value`; no request path
  constructs `Target::Store` from JSON. The only occurrences are the resolver
  arms at `target.rs:91`/`:536` and direct test/example constructions at
  `:568`/`:583`/`:589`/`:630`. The base has no `Target::Store`; the base
  transfer path uses `TransferRequest`. Direct construction is a
  test/example convenience, not the request path.
- `flows/connection-register.md` gains C-009: wire-level, one-way client
  compatibility between imagination's fetcher and the base route; not a crate
  integration or an executed transfer. The final paragraph no longer says no
  connection; it says C-009 is the one.

Labels: Implemented for the base request/receipt construction, full verify,
relay, record, and CLI/server handlers; the imagination receipt structs, local
verifier, fetchers/resolvers, `StoreResolver`, and direct
`Target::Store` constructions; the absence of an `oag-api` dependency and of a
base `Target::Store`/imagination import. Documented intent/recorded results
for the spec's protocol/Phase 2/live run, the `PeerFetcher` "adapts to this
trait" and "leaves receipt verification to the caller" comments, the example's
"store" comment, and the base spec's client-writes-only-after-checks
statement. Inferred for the trust-boundary/seam interpretation, the
server-record-before-response intent, wire-shape compatibility for a direct
non-relay exchange, and the local verifier being a weaker subset. Unknown for
the intended future adapter, deliberate omission, future imagination server,
typed-target deserialization intent, whether relay records are synced to the
original client, and whether the base relay semantics are complete outside
tested cases. No transfer, resolver, network call, test, server, or client was
run. The spec's two-process live run is not this invocation's execution.

Change since 0402: no source head moved; 0403 closes the 0402 next
investigation and does not supersede 0320-0326, 0324, or 0402. The
`goal-check.sh` run after this journal entry was `SCORE: -1016`,
exit 1 by design.

## Next investigation

Named next file/symbol: `Engine::dreams` and `DreamLog` in
`crates/oag-imagination/src/engine.rs`, the interaction between a
dream/contribution and the transfer receipt/record path. If that is closed,
the next candidate is a source-side test or a new corpus/far-end sweep for the
multi-probe recall frontier, not another transport carrier.

SCORE: -1017

## 2026-12-07 — finding 0404: the dream log and the answered-only record point

Fetch: all six source branches were fetched earlier in this invocation; no source
head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0404 adds
`findings/0404-dream-log-bounded-in-memory-answers.md` and records:

- `DreamEntry` is a private `Request` plus a cached serialized size.
  `DreamLog` is a public `VecDeque` with `max_entries`, `max_bytes`, and
  `current_bytes`; the defaults are 1,000 entries and 8 MiB.
  `DreamLog::new` uses the defaults; `with_bounds` is for deployments/tests.
  `record` serializes the request, adds the length to `current_bytes`, pushes
  the entry to the back, and calls `evict`, which pops from the front while
  either cap is exceeded, subtracting each cached size. It does not
  special-case the newest entry. A single entry larger than the byte cap is
  evicted along with the older entries, leaving the log empty; the count-only
  and byte-cap source tests show the FIFO survivors and the caps.
- The stored request is the mutated request after the node's contribution and
  the resolver answer. `Engine::handle` adds the contribution, calls the
  resolver, and only on `Some(answer)` sets `answer`, records a clone, and
  returns `Answered`. On `None` it checks `MAX_ROUTE_HOPS` after the resolver
  attempt, then routes or returns `TooManyHops`/`NoRoute` without recording.
  An answer at the budget is recorded; an unfulfilled over-budget request is
  not. The log does not affect routing, the pad, or the answer.
- Queries are `dreams()` (oldest-first iterator), `for_target` (exact
  `serde_json::Value` target equality), `for_node` (any contribution with the
  matching node ID), `last` (most recently recorded), `len`, `is_empty`, and
  `bytes`. There is no ID, time, answer, or prefix query, no deduplication by
  `id`, and no timestamp; "last" means most recently recorded. The
  `Engine.dreams` field is public and `DreamLog` is exported from `lib.rs`;
  the socket/adapter has no dream query, so only in-process Rust code can
  read the log.
- The log is in-memory only: `DreamLog`/`DreamEntry` derive only `Debug`, not
  `Serialize`/`Deserialize`, and there is no persistence call, table, or
  file. A restart forgets it. It is per-engine and does not affect the pad or
  the source. A serialization failure is cached as size 0, so the byte cap
  cannot account for that entry; the count cap still bounds the log. The log
  does not validate a malformed prior contribution chain; `handle` falls back
  to `genesis_previous()` and can still answer/record. A remote peer cannot
  read the log; there is no wire/API dream query.
- The log stores the resolved answer and contribution chain, not a transfer
  receipt. The imagination resolver drops the receipt (0403), and the
  imagination engine does not call the base `record_transfer`/`verify_receipt`;
  a peer-fetched dream has no receipt attached. It is not a transfer record or
  an audit log.

Labels: Implemented for the log struct/defaults/`record`/`evict`/queries, the
`Engine` field/initialization, the `handle` record point and non-answered
paths, the public field/export, and the absence of persistence and a socket
dream query; Documented intent/recorded results for the source tests' count,
byte, oversized, query, and answer/save expectations and the comments about
the unbounded-`Vec` defect, the 16 MiB/8 MiB rationale, and the
in-memory/restart posture; Inferred for the observation/debug rather than
audit interpretation, the per-process posture, the unwirability of the
serialization-failure path from the JSON wire path in the inspected code,
the absence of a wire query as a scope limit, and the log not being a security
boundary; Unknown for persistence/retention/wire-query intent, whether routed
or unfulfilled requests or receipts should be logged, whether the
`unwrap_or(0)` path is reachable, whether the byte cap should include TCP
framing, whether the log should deduplicate by `id`, and the intended
`for_node` scope. No resolver, network call, test, server, or client was run.
The source tests are inspected, not executed.

Change since 0403: no source head moved; 0404 closes the dream-log part of
0403's next investigation and does not supersede 0401-0403. The
`goal-check.sh` run after this journal entry was `SCORE: -1016`,
exit 1 by design.

## Next investigation

Named next file/symbol: a new corpus/far-end sweep for `collide_multi_probe`
in oag-collisions (`crates/oag-collisions/src/lib.rs:661-699`), using
`examples/recall.rs` as the experiment harness. The dream log itself has no
persistence/query gap to close. The next finding should record what a new
corpus changes about the 1-flip/2-flip far-end recall without treating the
recorded example as an execution.

SCORE: -1016

## 2026-12-07 — finding 0405: datapad split, attach, gather, and reconstruct

Fetch: all six source branches were fetched earlier in this invocation; no source
head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0405 adds
`findings/0405-datapad-split-gather-reconstruct.md` and records:

- `DEFAULT_SHARD_COUNT` is 1,000. `split` rejects a zero count, computes
  `len.div_ceil(count).max(1)`, chunks the data, pads with empty shards to
  exactly `shard_count`, and returns a manifest with `file_id` = blake3 of the
  whole file, `shard_size` = that ceiling, and default `pad-0..` pad IDs.
  A short file gets empty tail shards (4 bytes/10 shards = 1-byte shards plus
  six empty); a 0-byte file gets `shard_size` 1 and all-empty shards.
  `split_to_pads` uses the supplied pad IDs in order and the supplied length
  as the shard count. `attach` attaches a shard without validating the index
  or pad ID.
- `gather` builds a `pad_id` -> `DataPad` map, walks `manifest.pad_ids` in
  order, clones the shard, and returns `CountMismatch` with `actual` set to
  the manifest index for a missing pad or a pad with no shard. It does not
  check `pad_ids.len() == shard_count`, the shard index, the hash, extra pads,
  or duplicate manifest pad IDs; duplicate input pad IDs resolve to the last
  pad in the map. The `reconstruct` count mismatch uses the actual shard
  count, unlike the `gather` missing-pad error.
- `reconstruct` checks `shards.len() == manifest.shard_count`, sorts by
  `shard.index`, rejects a gap or duplicate with `OutOfOrder`, concatenates,
  and compares blake3 of the result with `file_id`, returning `HashMismatch`.
  It does not use `shard_size`, so a wrong ceiling with correct shards/hash
  still reconstructs. The input vector order is normalized by the sort; a
  shuffled vector of correct indices succeeds, while a gap or duplicate
  index fails. The source tests cover the exact round trip, short-file empty
  tails, missing shard, wrong index, 1,000-pad construction, and manifest
  order; they are inspected, not run.
- The module is pure in-memory data movement: no I/O, persistence, network,
  or locks. `NodeUnreachable`/`NotAPad`/`Transport` are carrier-level variants
  in the same enum, not produced by the datapad functions. The socket's 32-way
  all-or-nothing fan-out and `gather_file_with` are 0401's subject.

Labels: Implemented for the types/constants, split/split_to_pads math and
padding, attach, gather map/order/missing-pad behavior and the
`actual: index` error value, reconstruct count/sort/order/concatenate/hash
behavior and its non-use of `shard_size`, the public exports, and the socket
call sites; Documented intent/recorded results for the "not erasure-coded /
not redundant / no transport" comments, the 1,000-pad example, the source
tests' expectations, and 0401's socket behavior; Inferred for the
caller-responsible manifest consistency, the duplicate-input-pad-ID last-wins
`HashMap` behavior, the wrong-`shard_size`-with-correct-hash reconstruction,
and the `actual: index` value being a misleading error detail; Unknown for
whether `shard_size` is a per-shard length record elsewhere, whether duplicate
or ambiguous pad IDs should be validated, whether the `gather` `actual` field
should be the pad count, whether a wrong `shard_size` should be rejected,
where the carrier-level variants are produced, and whether empty-tail padding
is the intended tiny-file manifest shape. No split, gather, reconstruct,
socket, test, server, or client was run. The source tests are inspected, not
executed.

Change since 0404: no source head moved; 0405 documents the datapad library
that 0401 only summarized at the socket-gather level and does not supersede
0401. The `goal-check.sh` run after this journal entry was `SCORE: -1015`, exit 1 by design.

## Next investigation

Named next file/symbol: `source.rs` `RandomSource`, `MixedSource`,
`HardwareRandom`, and `DeviceRandom`, especially the mixed-source probability
quantization and the device fallback. The datapad library has no persistence
or transport gap in this module; the next mechanism is the contribution
randomness source that `Engine::handle` consumes at `engine.rs:518`.

SCORE: -1015

## 2026-12-07 — finding 0406: contribution randomness sources

Fetch: all six source branches were fetched earlier in this invocation; no source
head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0406 adds
`findings/0406-contribution-randomness-sources.md` and records:

- `RandomSource` is a `Debug` trait returning `[u8; 32]`; the engine stores it
  as `Box<dyn RandomSource + Send + Sync>`, and `Engine::handle` calls
  `self.source.next()` once before the resolver to set the contribution
  `value`. The source is not consulted for routing, the pad, or the answer;
  the pad is learned by `observe_hop`. The default is `SoftwareRandom` in
  `Engine::new` and `NodeAdapter::load`.
- `MixedSource<F>` always draws a software candidate, uses only
  `candidate[0] as f32 / 255.0` and a strict `<` against the clamped
  `random_probability` to choose the candidate or a caller `real_data`
  closure, and falls back to the candidate when the closure returns `None`.
  The choice is a 256-bin approximation: at 1.0 the first-byte value 255 still
  takes the real-data branch (1/256); at 0.0 it always asks real data. The
  candidate is always drawn and is the fallback; the closure is called only
  on the real-data branch. The probability is clamped at use, not
  construction; a NaN is not normalized and would take the real-data branch.
  The manual `Debug` omits the closure.
- `HardwareRandom` is a placeholder with a `kind` label and always software
  randomness. `DeviceRandom` defaults to `/dev/hwrng`, reads exactly 32
  bytes, and falls back to `random_bytes_32` on any open/read/short-read
  failure; it does not distinguish error kinds, retry, or log. The source
  comment says the fallback is documented rather than silent; the
  documentation is the comment, not a log call.
- The mixed/hardware/device sources are exported and have source tests, but
  the default node construction uses `SoftwareRandom`; the convergence
  example uses a custom `CounterSource` (`BLAKE3(counter)`) with
  `Engine::with_source` for reproducibility. The source does not persist its
  state or the random/real choice; the contribution value is in the request
  chain. The source's output is not labeled random or real.

Labels: Implemented for the trait, `SoftwareRandom`, `MixedSource`'s
draw/decision/fallback logic and 256-bin quantization, the manual `Debug`,
`HardwareRandom`, `DeviceRandom`'s 32-byte read/fallback and default path,
the engine field/draw/default construction, and the public exports;
Documented intent/recorded results for the source comments and the source
tests' expectations; Inferred for the 256-bin effective probability, the NaN
real-data branch, the unlogged device fallback as a scope/implementation
choice, and the mixed/hardware/device sources being seams rather than the
default; Unknown for production use of the mixed/device sources, an exact
rather than quantized probability, logging/retrying the device fallback, a
real `HardwareRandom` driver, and persisting source state or the
random/real choice. No source, engine, example, test, server, or client was
run. The source tests are inspected, not executed.

Change since 0405: no source head moved; 0406 documents the contribution
randomness source named by 0405's next investigation and does not supersede
0401-0405. The `goal-check.sh` run after this journal entry was `SCORE: -1014`, exit 1 by design.

## Next investigation

Named next file/symbol: the pad-learning path
`Engine::observe_hop`/`reinforce`/`hop_answered_gain`/`hop_failed_penalty`/
`HOP_STEP`/`PAD_FLOOR_FRAC` in `engine.rs`, and the convergence example's
measurement, especially how the multiplicative update, normalization, and
floor bound recovery. The source/randomness gap is closed; the next mechanism
is how the pad learns from `HopOutcome` and how the floor bounds unlearning.

SCORE: -1014

## 2026-12-07 — finding 0407: the pad-learning path and the stored floor

Fetch: all six source branches were fetched earlier in this invocation; no source
head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0407 adds
`findings/0407-pad-learning-multiplicative-floor-recovery.md` and records:

- `HopOutcome` has `Answered`, `Forwarded`, and `Failed`. `observe_hop`
  ignores an unknown neighbor; `Answered` multiplies the slot by
  `exp(HOP_STEP)`, `Forwarded` does nothing, `Failed` multiplies by
  `exp(-HOP_STEP)`; then it normalizes the whole pad to mean 1.0 and floors
  the first `neighbors.len()` slots at 1% of their mean, renormalizing if any
  slot changed. The order is multiply, normalize, floor, renormalize. The
  floor is on the stored pad, not just `route`'s view.
- `HOP_STEP` is 0.1; the answered/failed weight ratio is `exp(2 * HOP_STEP)`
  per comparison, and the half-life is `ln 2 / HOP_STEP` (about 6.9 hops).
  `PAD_FLOOR_FRAC` is 0.01; the stored ratio is capped at about
  `neighbours / 0.01`, and recovery is bounded at
  `ln(ratio) / HOP_STEP` decisions. The source tests measure a stored ratio
  <=400 for three neighbours after 1,000 answered/failed cycles and recovery
  <=200 for four neighbours (the analytic bound is ~60, with discrete slack).
  The convergence example records 1,061 pre-floor recovery and about 69
  post-floor for four neighbours; the old constant reinforcement produced a
  ~96% rich-get-richer lock.
- `route` is deterministic given `(pad, neighbors, seed)`: it uses the first
  `neighbors.len()` slots, clamps negatives to 0, floors at
  `max(mean * 0.01, 1e-12)`, hashes `ROUTE_DOMAIN` plus the last contribution
  chain value, takes the first four bytes LE / `u32::MAX` * total, and walks
  the cumulative weights. It does not modify the pad. `handle` passes the last
  contribution's chain value as the seed; routing alone does not change the
  pad. `observe_hop` is the only normal learning path.
- `reinforce` is additive (`pad[index] += amount`), ignores out-of-range
  indices, and does not normalize/floor. The convergence `--no-signal`
  control uses it with 1.0 per taken hop, reproducing the old rich-get-richer
  behavior; the signal path uses `observe_hop`. The source test that uses
  `reinforce` calls `normalize` afterward; the control does not.
- `combine_pads` adds element-wise, does not normalize, and truncates to the
  shorter length. `PAD_MEAN` is 1.0; the pad is also the published
  representation, so normalization keeps combination a preference combination
  rather than a traffic-count sum.
- `Engine::with_source` seeds the pad for the neighbor count: it computes the
  existing mean, resizes if shorter, replaces zero slots with the seed,
  normalizes, and floors the first `neighbors.len()` slots. `PAD_DIM` is 32 by
  default; extra slots are padding; a shorter pad is resized.

Labels: Implemented for the outcome enum, constants/gains/penalties,
`route`/`combine_pads`/`reinforce`/`seed_weight`/`normalize`/
`floor_routing_slots`, the `with_source` seeding, `handle`'s route-only
behavior, `observe_hop`'s order/unknown-neighbor handling, the source tests,
and the convergence example's signal/control/recovery paths; Documented
intent/recorded results for the 1,061 pre-floor and ~69 post-floor numbers,
the ~96% old control, the 1.05/0.90 replacement, the floor's exploration
cost, and the source tests' expectations; Inferred for the floor as the
intended exploration/unlearning guarantee, `Forwarded` being a deliberate
no-op, `reinforce` being the old control rather than the production path, and
the `combine_pads` truncation being a limitation; Unknown for whether the
carrier always reports `Forwarded` vs. leaves the outcome unobserved, whether
0.1/0.01 are deployment constants, whether the ratio cap or the recovery bound
is the guarantee, whether `combine_pads` should normalize/reject unequal
lengths, and whether the public `engine.pad` field is intended for external
mutation. No engine, example, test, server, or client was run. The source
tests and example numbers are inspected, not executed.

Change since 0406: no source head moved; 0407 documents the pad-learning path
named by 0406's next investigation and does not supersede 0401-0406. The
`goal-check.sh` run after this journal entry was `SCORE: -1013`, exit 1 by design.

## Next investigation

Named next file/symbol: the UDP/IPFS carrier paths in `socket.rs`
(`serve_udp`/`serve_udp_on`, `HttpIpfsPublisher`, `ReticulumCarrier`) or the
full `gather_file_with` fan-out/error mapping, whichever the next writer
prefers. The pad-learning gap is closed; the next mechanism is a different
carrier or the full gather path.

SCORE: -1013

## 2026-12-07 — finding 0408: alternate carriers (proxy, IPFS pair, HTTP API, UDP)

Fetch: all six source branches were fetched earlier in this invocation; no source
head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0408 adds
`findings/0408-alternate-carriers-proxy-ipfs-udp.md` and records:

- `ProxiedTransport` strips a leading `http://`/`https://`, connects to the
  proxy, sends `CONNECT target HTTP/1.1` with `Host: target`, reads up to
  1,024 bytes, requires a response starting with `HTTP/1.1 200` or
  `HTTP/1.0 200`, then writes the framed message and reads the reply over the
  tunnel. It does not parse proxy headers beyond the status line, handle
  auth, or loop for a full header block.
- `HttpIpfsPublisher` posts a multipart form with a `file` part named
  `message` to `{api}/api/v0/add`; it returns the API's `Hash` string or
  `None` on transport/non-success/parse/missing `Hash` failure.
  `PublishingIpfsTransport` ignores the destination, publishes, and on a
  `Request` sets `answer = {"cid": ...}`; on publish failure it returns an io
  error. `IpfsTransport` treats the address as a CID, fetches through a
  `CidFetcher`, returns `NotFound` on `None`, parses the bytes as a `Message`
  (`InvalidData` on bad JSON), and ignores the input message. The two are
  complementary write/read halves, not one automatic carrier.
- `HttpTransport` POSTs JSON to `{address}/oag-imagination/v1/message` and
  parses the JSON reply; transport/non-success/parse failures are io errors.
  It sets no timeout.
- `UdpTransport` serializes one JSON datagram, binds an ephemeral UDP socket,
  connects, sends, receives into `MAX_DATAGRAM_BYTES` (65,507), and parses
  the reply; it does not pre-check the send length or reuse a socket.
  `serve_udp_on` loops, drops unparseable datagrams silently, handles only
  `Message::Request`, locks the engine, calls `handle`, discards the
  `HandleOutcome`, serializes the mutated request, and sends it back,
  ignoring send/serialization failures. It does not forward routed requests
  or answer `PadRequest`/`PadResponse`; it has no TCP-style limits, timeout,
  or pre-accept semaphore. The UDP cap is the datagram buffer, not the
  16 MiB TCP message cap.
- `ReticulumCarrier` is a `Send + Sync` trait seam (`send(destination,
  message) -> Option<Message>`) with no implementation in the inspected
  imagination source; the base Reticulum transport is mentioned as the intended
  adapter, but this crate does not depend on it.
- The source tests use minimal local HTTP servers/gateways, a minimal proxy,
  and a local UDP socket; they are inspected, not executed. They do not test
  a real IPFS node, proxy auth, timeouts/retries, routed UDP requests, pad
  requests, oversized datagrams, or unparseable input.

Labels: Implemented for the proxy CONNECT/tunnel path, the IPFS publisher and
the two IPFS transports, the HTTP carrier, the UDP transport/server loop and
its drops/ignored outcome/no forwarding, the `ReticulumCarrier` trait seam,
and the public exports; Documented intent/recorded results for the carrier
comments, the UDP local-answer-only/forwarding caveat, the datagram cap
intent, and the source tests' expectations; Inferred for the oversized-UDP
send being OS/stack-dependent without an explicit pre-check, the 1,024-byte
CONNECT response read being a practical limit, the proxy auth/header-loop
gaps being scope limits, the UDP silent drops/ignored outcome being
intentional local-answer semantics, and the Reticulum trait being an
unimplemented seam; Unknown for whether UDP is intended for routed/multi-hop
use with a separate forwarder, whether it should handle pad requests, whether
the oversized-UDP behavior should be an explicit error, whether the proxy
should support auth/full header parsing, whether the IPFS publishers should
set timeouts/verify CIDs, and whether a Reticulum implementation is planned.
No carrier, proxy, IPFS node/gateway, HTTP server, UDP server, test, or client
was run. The source tests are inspected, not executed.

Change since 0407: no source head moved; 0408 documents the alternate
carriers named by 0407's next investigation and does not supersede
0401-0407. The `goal-check.sh` run after this journal entry was `SCORE: -1012`, exit 1 by design.

## Next investigation

Named next file/symbol: the full `gather_file_with` fan-out/error mapping in
`socket.rs:552-607` and the `NodeAdapter::load` storage/pad path in
`node.rs`, or the `integration.rs` Reticulum/IPFS wiring. The alternate
carriers are closed; the next mechanism is the full gather error mapping or
the node storage integration.

SCORE: -1012

## 2026-12-07 — finding 0409: the node read adapter and one-shot storage load

Fetch: all six source branches were fetched earlier in this invocation; no source
head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0409 adds
`findings/0409-node-read-adapter-storage-load.md` and records:

- `NodeAdapter::load` opens the oag pool with `open_pool` (base migrations
  only), acquires one connection, reads this node's pad from
  `tensor_pads` (missing row -> empty `Vec<f32>`), lists peers, skips the
  node itself and peers with no address, takes each peer's first address,
  and builds `Engine::with_source(hex(node_peer_id), pad, neighbors,
  SoftwareRandom)` with shard `None`. It writes no pad/peer/address rows,
  adds no migrations of its own, and returns only the `Engine`; the pool and
  connection drop when it returns. It is a one-shot snapshot, not a
  subscription or a live reload.
- The missing-pad + neighbors case is the subtle one: the storage read yields
  an empty `Vec<f32>`, but `Engine::with_source` resizes it to the neighbor
  count with seed 0.0, the zeros stay 0.0, normalization leaves a zero-sum
  pad alone, and the floor returns on a zero mean. The effective engine pad
  is a zero vector of length `neighbors.len()`, and `route` floors uniformly.
  The test `a_node_with_no_pad_starts_empty_and_peers_without_addresses_are_skipped`
  has no neighbors, so it asserts an empty pad; it does not cover
  missing-pad-with-neighbors.
- The neighbor order is the `peers::list_peers` order with each peer's first
  address; the adapter does not sort, dedupe, prefer an address type, or
  validate reachability. The node's own peer row is skipped. Only the first
  address per peer is used; extra addresses are ignored. The engine's
  `node_id` is the 64-character hex encoding of the raw 32-byte PeerId, not
  the `peer:<id>` canonical form. The source is hard-coded to
  `SoftwareRandom`; the adapter does not load a shard or a custom source.
- Errors: `open_pool`/query failures become `NodeError::Storage`; the
  `pool.acquire` failure becomes `NodeError::Sqlx(e.to_string())`, reducing
  the sqlx error to a string. There are no retries, per-query timeouts, or
  query-error fallback. A missing pad is not an error; a peer with no address
  is skipped, not an error; an unreachable/malformed address is included and
  fails later at routing/carrier time. A fresh migrated DB with no rows can
  yield an empty/zero-filled engine rather than a "not an oag node" error.
- The tests cover a loaded pad/one-address peer and the missing-pad/self/
  no-address case; they do not cover missing-pad-with-neighbors. They are
  source-inspected, not executed. No database, pool, migration, engine,
  server, or client was run.

Labels: Implemented for the `NodeError` mapping, the `NodeAdapter` wrapper,
the `load` sequence, the self/no-address skips, the first-address policy,
the `Engine::with_source` construction with `SoftwareRandom`, the hex node
id, the shard-`None` behavior, and the one-shot/no-write/no-subscription
behavior; Documented intent/recorded results for the adapter's not-a-writer/
not-a-migration comments, the missing-pad empty-pad comment, the
`TensorPad::default`/zeroed wording, the load/save-snapshot posture in
0390/0401, and the source tests' expectations; Inferred for the storage
getter's empty `Vec<f32>` default, the `with_source` zero-fill to the
neighbor count, the first-address/storage order being the effective policy,
and a fresh migrated DB yielding an empty/zero-filled engine rather than a
"not found" error; Unknown for whether missing-pad-with-neighbors should be
an error or an empty/zero pad, whether the first address is the intended
policy, whether the adapter should load a shard/custom source, whether the
application should reload periodically, and whether the `Sqlx(String)` loss
of error type is intentional. No database, pool, migration, engine, server,
or client was run. The source tests are inspected, not executed.

Change since 0408: no source head moved; 0409 documents the node read
adapter named by 0408's next investigation and does not supersede
0401-0408. The `goal-check.sh` run after this journal entry was `SCORE: -1011`, exit 1 by design.

## Next investigation

Named next file/symbol: the full `gather_file_with` fan-out/error mapping in
`socket.rs:552-607`, including the semaphore/JoinSet behavior, the
`NotAPad`/`Transport` mapping, and the `datapad::gather`/`reconstruct`
handoff; or the `integration.rs` Reticulum/IPFS wiring. The node read adapter
is closed; the next mechanism is the full gather error mapping or the
integration wiring.

SCORE: -1011

## 2026-12-07 — finding 0410: full file gather fan-out and first-error return

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0410 adds
`findings/0410-full-file-gather-fanout.md` and records:

- `MAX_CONCURRENT_GATHERS = 32` (`socket.rs:552-559`); the comment says a
  1,000-pad file would otherwise cost a thousand sequential round-trips and
  that the gather is all-or-nothing because `datapad::gather` needs every
  shard, so fan-out is the only lever.
- `gather_file_with` (`socket.rs:566-607`) creates a `Semaphore` in an `Arc`
  and a `JoinSet`, spawns one task per node, each acquiring a permit,
  sending `PadRequest { pad_id: String::new() }`, and returning the response;
  maps semaphore/transport errors to `DataPadError::Transport`. The collector
  loops `join_next` (completion order), maps join/panic errors to
  `Transport`, requires `Message::PadResponse` (anything else is
  `NotAPad`), and pushes pads. It then calls `datapad::gather` (manifest
  `pad_ids` -> shards, missing pad/pad-without-shard -> `CountMismatch`
  with the manifest index as `actual`) and `datapad::reconstruct` (count,
  order, hash errors), returning the reconstructed bytes.
- The request uses an empty pad ID; the server returns the local pad and
  `datapad::gather` selects by manifest `pad_ids`. The pads vector is
  completion order, but `gather` maps by pad ID, so the manifest order is
  restored. The function does not deduplicate nodes, does not require
  `nodes.len() == manifest.pad_ids.len()`, does not pre-validate the manifest
  before fan-out (the task count is `nodes.len()`), does not cap total tasks
  (only in-flight sends), and has no outer gather timeout; extra nodes are
  ignored by `gather`, missing pads cause `CountMismatch`.
- The loop returns on the first failing completion, not necessarily the
  lowest-index node; the early return drops the `JoinSet` and abandons the
  remaining tasks (Tokio `JoinSet` drop behavior, Inferred), so the result is
  all-or-nothing and no partial file is returned. The transport calls already
  made are not rolled back. The source tests documented in 0401 cover a
  two-node and a custom-transport gather; they were not audited for every
  mapping (task panic, semaphore failure, duplicate manifest pad IDs). No
  gather/transport/node/test was run.
- Labels: Implemented for the fan-out/semaphore/JoinSet/response matching/
  error mapping/completion-order collection/datapad handoff and the early
  returns; Documented intent/recorded results for the 1,000-round-trip and
  all-or-nothing comments and the source tests' expectations; Inferred for
  the `JoinSet` abort, the first-completing-error nuance, duplicate nodes
  being usually redundant, and the empty-pad-id request being the intended
  protocol; Unknown for expected error precedence, duplicate node/manifest
  validation, an outer timeout/total-node cap, transport-timeout sufficiency,
  and whether a specific-pad request should replace the empty one. No
  gather/transport/node/test was run.

Change since 0409: no source head moved; 0410 documents the full gather
fan-out/error mapping named by 0409's next investigation and does not
supersede 0401-0409. The `goal-check.sh` run after this journal entry was
`SCORE: -1010`, exit 1 by design.

## Next investigation

Named next file/symbol: the `oag-imagination-reticulum` crate's
`ReticulumTransport` and `serve`/`serve_on` implementation (the separate
crate that plugs a Reticulum `Link` into the imagination engine), and the
test-only `crates/oag-imagination/src/integration.rs` end-to-end test. The
full gather is closed; the next mechanism is the Reticulum adapter or the
production composition.

SCORE: -1010

## 2026-12-07 — finding 0411: the Reticulum adapter and test-only composition

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0411 adds
`findings/0411-reticulum-adapter-and-test-composition.md` and records:

- The separate `oag-imagination-reticulum` crate implements the imagination
  layer's `ReticulumCarrier` and `Transport` seams on the `reticulum` crate.
  `ReticulumTransport::connect(uplink_tcp, identity_seed)` derives a
  `PrivateIdentity` from the seed, spawns a `TcpClient` on the uplink, and
  holds a long-lived announce receiver; it does not dial the destination or
  wait for an announce. `local_address(seed)` recomputes the identity from
  the supplied seed because the transport does not store the seed or a copy
  for that purpose; a different seed yields a different address. The crate
  is separate so the imagination layer keeps no `reticulum` dependency.
- Framing: 4-byte big-endian length + JSON, 8 MiB maximum, 1400-byte
  chunks; `encode_message`/`decode_message` check the body length, the
  declared length, the payload length, and JSON; `Reassembler` accumulates
  chunks per link (server) or per request (client), returns `Ok(None)` while
  incomplete, `Err(DeclaredTooLarge)` over 8 MiB, and `Ok(Some(frame))`
  when complete, draining exactly the frame.
- Client: `request` acquires a send lock, parses the destination, waits for
  the destination announce (30s default), opens a link, waits for activation
  (15s), chunks the encoded message, builds and sends one packet per chunk
  (ignoring `send_packet` results), then waits up to 15s for a reassembled
  reply, returning `LinkClosed` on close, `ReplyTimeout` on elapsed, and
  `ReticulumError::Framing` (via `From<FramingError>`) for reply framing/JSON
  errors. The outer timeout maps only elapsed time to `ReplyTimeout`.
  `ReticulumCarrier::send` maps every error to `None`; `Transport::send`
  maps `None` to a generic `TimedOut` io error "reticulum send failed". No
  retry, per-chunk acknowledgment, application-level relay, or durable queue.
- Server: `serve` creates the identity/transport, spawns a `TcpServer` on the
  Reticulum TCP interface, adds the (`oag-imagination`, `engine`) destination,
  and calls `serve_on`. `serve_on` logs, spawns a detached announcer that
  sends an announce every 5 seconds (ignoring the send result), keeps a
  `HashMap<link, Reassembler>`, and loops: lagged events warn and continue
  without resync; closed in-link stream returns
  `Err(Serve("link events closed"))`; Activated inserts a reassembler,
  Closed removes it; Data pushes into the link reassembler, a framing error
  drops the reassembler and continues, a complete frame is decoded, and only
  `Message::Request` is handled by locking the engine, calling
  `engine.handle(&mut request, resolver)` in place, discarding the return
  value, and sending the mutated request back in 1400-byte chunks. Non-
  `Request` messages are ignored; a `RouteTo` is not forwarded. Reply encode
  failure sends nothing; a reply packet build failure warns and breaks the
  chunk loop (partial reply possible); `send_packet` results are not
  checked. The server has no forwarding, gather coordination, or
  persistence.
- The loopback tests (`tests/loopback.rs:1-123`) cover one request over a
  real Reticulum link with a local resolver and no neighbors, an unknown
  destination failing softly within its announce wait, and a bad address
  returning `None`; they are source-inspected, not executed. The separate
  `oag-imagination/src/integration.rs` is test-only (`#[cfg(test)] mod
  tests` at line 8), uses TCP `serve_on`/`send`, a real oag DB,
  `NodeAdapter::load`, and a three-node chain (`:29-139`); it is not the
  Reticulum path and is not run.
- Labels: Implemented for the identity/framing/reassembly/waits/send lock/
  carrier mappings/server announce loop/per-link reassemblers/request-only
  handling/in-place engine call/reply chunking/no forwarding; Documented
  intent/recorded results for the comments about packet capacity, seed
  stability, serialization, 5-second announcements, and the loopback test's
  no-graph/no-TCP-engine/public-network claims, plus the source tests'
  expectations; Inferred for `local_address` needing the same seed, a
  different seed yielding a different address, the request-only boundary
  meaning no multi-hop route here, lag/malformed buffer effects, ignored
  `send_packet` producing partial replies/timeouts, and the
  `parse_address` slash tolerance being delegated to the library; Unknown for
  whether `AddressHash::new_from_hex_string` accepts slashes, whether seed
  stability is enforced, future `RouteTo` forwarding, whether ignored
  `send_packet` results are intentional, whether a per-message deadline
  beyond the three waits is intended, and whether a shutdown path for the
  announcer loop/reassembler map is needed. No Reticulum network, engine,
  test, server, or client was run. The loopback and integration tests are
  inspected, not executed.

Change since 0410: no source head moved; 0411 documents the
`oag-imagination-reticulum` adapter named by 0410's next investigation and
does not supersede 0401-0410. The separate `integration.rs` is a test-only
TCP composition; it does not supersede the Reticulum adapter or the TCP
server findings. The `goal-check.sh` run after this journal entry was
`SCORE: -1009`, exit 1 by design.

## Next investigation

Named next file/symbol: the production wiring that composes `NodeAdapter::load`,
the engine, the chosen carrier (TCP `serve_on`/`send` or the Reticulum
`serve`/`ReticulumTransport`), and the resolver/identity setup — for example
the binary/example entry points and any configuration selecting the seed,
uplink/listen address, and resolver. The Reticulum adapter is closed; the
next mechanism is the production composition or the TCP 3-node chain
semantics in `integration.rs`.

SCORE: -1009

## 2026-12-07 — finding 0412: the example composition and absent production wiring

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0412 adds
`findings/0412-example-composition-and-absent-production-wiring.md` and
records:

- The only application-level node composition in the imagination repo is
  `crates/oag-imagination/examples/node.rs`, an example, not a binary or
  service. It takes `<oag.sqlite> <node-peer-id-hex> <listen-addr>` (the
  first missing arg panics with the usage message; the second/third have
  their own messages; extra args are ignored), hex-decodes the peer ID into
  `[u8;32]`, calls `NodeAdapter::load`, clones the engine's `node_id` and
  neighbor count, wraps the engine in `Arc<Mutex<_>>`, builds a
  `CompositeResolver` in order Local (empty), Store (in-memory), Url, Cid
  (`HttpGatewayFetcher` to hardcoded `https://ipfs.io`), and Peer
  (`HttpPeerFetcher` with `oag_crypto::PeerIdentity::generate()`), logs the
  node/listen/neighbor count to stderr, and calls `socket::serve`, which
  serves TCP forever (0401).
- The resolver list is hardcoded, not read from the node. The in-memory
  `StoreResolver` is not the oag store; the `LocalResolver` is empty; the
  Cid resolver uses a public gateway with no verify/pin/timeout; the Peer
  resolver uses `HttpPeerFetcher::fetch` (not `fetch_with_receipt`), so the
  example's peer path does not verify receipts (0402/0403). The peer fetcher
  identity is fresh per run and is not the adapter's `node_peer_id`; it is
  not loaded from the oag DB. The example's comments claim the composite is
  "assembled from the resolvers the node happens to have" and that the peer
  fetch goes through oag's transfer protocol; the code shows a hardcoded
  list, an in-memory store, a public gateway, and a fresh identity.
- The crate has no `src/main.rs`, no `[[bin]]`, no application configuration
  (only `.cargo/config.toml` build settings), no Reticulum seed/uplink, no
  `gather_file` path, no engine persistence, no custom source or shard, no
  graceful shutdown, and no metrics. The example does not call
  `gather_file`/`gather_file_with`, does not use Reticulum, does not set
  dream-log bounds (defaults apply), and does not set a resolver timeout or
  global deadline. It does not handle signals; the server runs until killed.
  There is no startup validation that the DB is an oag DB, the peer ID is a
  real peer, the listen address is free, or the resolvers can reach anything.
- The Reticulum crate has no example/binary; its only composition is the
  loopback test. The imagination `integration.rs` is test-only
  (`#[cfg(test)] mod tests` at line 8) and uses TCP `serve_on`/`send` with
  a real oag DB and a three-node chain; it is not production. No file in the
  imagination repo wires the Reticulum adapter into a runnable node or
  `gather_file` into a service; those are library APIs plus tests.
- Labels: Implemented for the example's args/hex/load/resolver order/
  hardcoded gateway/fresh peer identity/log/`socket::serve` and the absence
  of a binary/config/Reticulum/gather/persistence/source/shard/shutdown/
  metrics in the imagination crate/repo; Documented intent/recorded results
  for the example's doc-comment claims, the "assembled from the resolvers
  the node has" wording, the peer-transfer-protocol claim, and the test
  descriptions; Inferred for the example not being a production service,
  the fresh peer identity being ephemeral and not the node ID, the in-memory
  store not being the oag store, the hardcoded gateway not being
  configuration, and the peer path not verifying receipts; Unknown for
  whether a production binary/service is planned outside the repo, whether
  the fresh identity is intentional or a gap, whether the hardcoded gateway
  is acceptable, whether the in-memory store is intended, what production
  configuration would need, and whether another crate is expected to wrap
  Reticulum/gather in a binary. No example/engine/database/resolver/server/
  client was run; the loopback and integration tests are inspected, not
  executed.

Change since 0411: no source head moved; 0412 documents the example
composition and absent production wiring named by 0411's next investigation
and does not supersede 0401-0411. The Reticulum crate has no example/
binary; its loopback test is the only composition, and `integration.rs` is
a test-only TCP composition. The `goal-check.sh` run after this journal
entry was `SCORE: -1008`, exit 1 by design.

## Next investigation

Named next file/symbol: the TCP three-node chain semantics in
`crates/oag-imagination/src/integration.rs` (`:70-139`): the node-a/b/c
construction, the `FnResolver` that returns `None` on A/B and an answer on
C, the expected three contributions and order, and whether the test
exercises the engine's `RouteTo`/forward path or only the TCP `serve_on`
dispatch and in-memory routing. The example composition is closed; the next
mechanism is the TCP 3-node chain or a production wiring outside this
repository.

SCORE: -1008

## 2026-12-07 — finding 0413: TCP three-node chain and hop observation

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0413 adds
`findings/0413-tcp-three-node-chain-and-observation.md` and records:

- `integration.rs:70-139` (test-only) builds `node-a`/`node-b`/`node-c`
  engines with `Engine::new` (C: zero pad, no neighbors, resolver answering
  `answer-from-c`; A/B: 32-slot pads of 1.0, one neighbor each, resolvers
  returning `None`), serves them with `serve_on` (default 30s inbound/30s
  upstream/1024 connections), sleeps 50 ms, sends one request to A, and
  asserts the answer and exactly three contributions in order
  `["node-a", "node-b", "node-c"]`.
- `Engine::handle` (`engine.rs:510-558`) draws a source value, computes
  `previous` from the last chain value or genesis, appends the contribution,
  resolves first, answers/records a dream and returns `Answered` on
  `Some`, then checks `contributions.len() >= MAX_ROUTE_HOPS` (64) after
  the resolver and returns `TooManyHops`, otherwise routes with the last
  chain value as seed and returns `RouteTo(next)` or `NoRoute` without
  reinforcing. `observe_hop` (`:561-585`) is the only pad-learning path.
- The TCP `serve_on` (`socket.rs:488-550`) handles `Request` by locking the
  engine and calling `handle`; on `RouteTo(next)` it calls
  `forward_and_observe`, and if that returns `Some` it returns without
  writing the original request; on `Answered`/`NoRoute`/`TooManyHops` it
  writes the mutated request back. `forward_and_observe`
  (`:610-654`) connects, writes the cloned request, and reads one response
  under the upstream timeout; connect/write/read/non-Request failure
  observes `Failed` and returns `None` (the caller writes the original back
  unanswered); otherwise it observes `Answered` if `response.answer.is_some()`
  else `Forwarded`, relays the response, and returns `Some(())`. A
  `NoRoute`/`TooManyHops` unanswered response is therefore classified
  `Forwarded` and relayed, not `Failed`.
- The chain order: A appends A/routes to B; B appends B/routes to C; C
  appends C/answers; C's server writes the A/B/C request back to B; B
  observes C as `Answered` and relays; A observes B as `Answered` and
  relays. The test does not inspect pads, chain values, previous links,
  dreams, or the `HandleOutcome` values; it does not exercise `NoRoute`,
  `TooManyHops`, `Failed` observations, multiple neighbors, pad-based
  choice among candidates, or the pad-learning effect. The 50 ms sleep is a
  fixed startup delay, not a readiness barrier; the server handles are
  aborted, not joined.
- The companion `the_full_stack_runs_against_a_real_oag_database`
  (`integration.rs:29-68`) creates a temp oag DB, upserts a pad and a peer
  with `127.0.0.1:9000`, loads the adapter, serves with a resolver that
  always answers, sends one request, asserts the answer and the first
  contribution's hex node id, aborts, and removes the temp dir. It exercises
  the adapter/storage read and a single-node TCP answer, not the
  neighbor/route path (the resolver answers first).
- Labels: Implemented for the test construction/assertions, the engine
  append/resolve/route order and no-reinforcement rule, the
  `MAX_ROUTE_HOPS` post-resolver check, the TCP `serve_on`/
  `forward_and_observe` path, the `Answered`/`Forwarded`/`Failed`
  classification, the relay, the 50 ms sleep/abort behavior, and the
  companion adapter/storage/single-node test; Documented intent/recorded
  results for the test/module comments, the engine comments about no
  reinforcement and `observe_hop` as the learning signal, and the source
  tests' expectations; Inferred for the test exercising the `RouteTo`/forward
  path rather than only TCP dispatch, the contribution order, the
  `NoRoute`/`TooManyHops`-as-`Forwarded` classification, the 50 ms sleep not
  being a readiness guarantee, and the test not covering the pad-learning
  effect; Unknown for whether the fixed sleep is an acceptable CI gate,
  whether the `Forwarded` classification of a dead end is intentional,
  whether `forward_and_observe` should distinguish a further route from a
  dead end, whether the test should assert chain values/previous links/
  dreams/pads, and whether production wiring outside the repo uses the same
  pattern. No test/engine/server/client/database was run; the tests are
  inspected, not executed.

Change since 0412: no source head moved; 0413 documents the TCP 3-node
chain named by 0412's next investigation and does not supersede 0401-0412.
The test is test-only; the adapter/storage and Reticulum findings remain
separate. The `goal-check.sh` run after this journal entry was
`SCORE: -1007`, exit 1 by design.

## Next investigation

Named next file/symbol: the engine's `observe_hop`/pad learning under real
TCP forwarding in `engine.rs:561-585` combined with
`socket.rs:617-654`, or the `NoRoute`/`TooManyHops`/failure paths the chain
test does not exercise (for example a missing/unreachable neighbor, a
resolver that returns no answer after the limit, and the resulting
`Forwarded`-vs-`Failed` classification and client-visible unanswered
request). The chain is closed; the next mechanism is the observation/learning
loop or the refusal paths.

SCORE: -1007

## 2026-12-07 — finding 0414: refusal paths and unanswered requests

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0414 adds
`findings/0414-refusal-paths-and-unanswered-requests.md` and records:

- The wire types have no distinct refusal status: `Request` is
  `id`/`target`/`payload`/`contributions`/`answer`, and `Message` is
  `Request`/`PadRequest`/`PadResponse`. `NoRoute` (empty neighbor list;
  `route` returns `None` only then) and `TooManyHops` (64-contribution
  forwarding budget checked after the resolver) are written back as a
  `Request` with `answer: None` and the contributions collected so far. A
  failed forward in `forward_and_observe` writes the **local** request back
  with the contributions up to the local node and no answer. `send`/
  `send_with` return that `Request` successfully on I/O success; only a
  non-`Request` message or I/O is an error, so the caller must check
  `answer.is_none()` and the response cannot distinguish `NoRoute` from
  `TooManyHops`, a dead end, or a failed forward.
- `Engine::handle` order: draw source/previous, append contribution, resolve
  (answer/dream/Answered before the budget), then check
  `contributions.len() >= 64` -> `TooManyHops` (the contribution is still
  added), then `route` -> `RouteTo` or `NoRoute`, with no reinforcement.
  `route` returns `None` only for empty neighbors; with non-empty neighbors
  it always returns `Some` (floored weights, BLAKE3 seed walk, last on
  overflow). The engine tests (`:691-749`) cover near-limit
  `MAX_ROUTE_HOPS - 2` -> RouteTo with `MAX_ROUTE_HOPS - 1`
  contributions, at-limit `MAX_ROUTE_HOPS - 1` -> TooManyHops with
  `MAX_ROUTE_HOPS` contributions, and an answerable
  `MAX_ROUTE_HOPS + 500` chain -> Answered.
- `serve_on` (`socket.rs:488-550`) handles `Request` by locking the engine
  and calling `handle`; on `RouteTo` it calls `forward_and_observe` and
  returns if that relays; on `NoRoute`/`TooManyHops`/`Answered` it writes
  the mutated request back; on a failed forward it writes the local request
  back. `forward_and_observe` (`:610-654`) connects, writes the cloned
  request, and reads one response under the upstream timeout; connect/
  write/read/non-Request failure observes `Failed` and returns `None` (no
  relay, local request written back); otherwise it observes `Answered` if
  `response.answer.is_some()` else `Forwarded`, relays the response
  (ignoring the client-relay write result), and returns `Some(())`. A
  relayed unanswered response is therefore `Forwarded` (no pad change) and
  passed to the client; a `NoRoute`/`TooManyHops` dead end propagates that
  way, while the hop that failed to connect/write/read is penalized
  `Failed` and its partial response is not relayed. The `TcpTransport` write
  propagates with `?`; the client-relay and non-route writes are ignored, so
  a client write failure can drop the connection. The 16 MiB inbound
  `read_message` cap and malformed/oversized input drop the connection
  before the engine.
- The TCP 3-node chain test uses three hops and never exercises
  `NoRoute`/`TooManyHops`/a failed forward; the engine budget tests cover
  the refusal boundaries. The client-visible contribution-count clues are
  documented; a 64-contribution `TooManyHops` is distinguishable from a
  shorter dead end, but not the reason in general, and a failed forward at
  the origin looks like a one-contribution `NoRoute`.
- Labels: Implemented for the wire types without a status field, the engine
  append/resolve/budget/route order and no-reinforcement rule, the
  near/at-limit and answerable-long-chain behavior, `route`'s
  empty-neighbor `None` and always-`Some` with neighbors, the TCP
  `serve_on`/`forward_and_observe` handling and local-request writeback,
  the `Failed`/`Answered`/`Forwarded` classification, the ignored
  client-relay/non-route writes, the unanswered-request client behavior,
  and the source test expectations; Documented intent/recorded results for
  the engine comments that the budget bounds forwarding not recording or
  answering, the `forward_and_observe` comment about answered/unreachable/
  forwarded-but-unanswered, the test comments, and the source tests'
  expectations; Inferred for `NoRoute` being effectively the empty-neighbor
  refusal, the client not distinguishing refusal reasons, a failed forward
  at the origin looking like a one-contribution `NoRoute`, upstream hops
  before a relayed dead end observing `Forwarded`, and the ignored
  client-relay write turning a clean refusal into a reset/timeout; Unknown
  for whether the missing status field is intentional and clients should
  infer refusals, whether `NoRoute`/`TooManyHops` should be distinguished
  on the wire, whether a `TooManyHops` reason should be included, whether
  the client-relay write should be retried/surfaced, and whether the
  `Forwarded` classification of a dead end is intended or should penalize.
  No engine/test/server/client/database was run; the tests are inspected,
  not executed.

Change since 0413: no source head moved; 0414 documents the
refusal/observation boundary named by 0413's next investigation and does
not supersede 0401-0413. The engine budget tests and TCP chain test are
source-inspected, not executed. The `goal-check.sh` run after this journal
entry was `SCORE: -1006`, exit 1 by design.

## Next investigation

Named next file/symbol: the pad-learning effect under real TCP forwarding —
`engine.rs:561-585` (`observe_hop` gains/penalties/floor/normalize) combined
with `socket.rs:617-654` (which hop gets which outcome in the chain) — or
the client-side handling of `answer: None` in the examples/tests (whether
any client checks the answer or treats it as a normal response). The
refusal paths are closed; the next mechanism is the observation/learning
loop or the client's unanswered-request policy.

SCORE: -1006

## 2026-12-07 — finding 0415: unreachable-next-hop test and pad observation

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0415 adds
`findings/0415-unreachable-next-hop-test-and-pad-observation.md` and
records:

- `socket.rs:798-837` (`an_unreachable_next_hop_still_gets_a_response_not_a_hang`)
  drops a listener to get a closed port, builds `node-a` with a
  `[1.0; PAD_DIM]` pad and one dead neighbor, a `None` resolver, default
  limits, a 50 ms startup sleep, and a 5-second client timeout; it sends
  `req-dead` and asserts `answer: None`, exactly one contribution
  `node-a`, and that the call returned. The path is A appends/resolves
  None/routes to the dead neighbor; `forward_and_observe`'s
  `TcpStream::connect` is refused, observes `Failed`, returns `None`;
  `serve_on` writes the local request back. The test proves the
  refused-connect no-hang/local-unanswered behavior, not the pad: the
  engine is moved into the spawned `serve_on`, so the test cannot inspect
  the pad, and the `Failed` penalty (`hop_failed_penalty()`,
  normalize/floor) is code behavior, not asserted.
- The test is a refused-connect case, not a black-hole/read/write/
  non-Request/client-relay failure. The 0414 caveat is narrowed: the
  refused-connect branch is covered by this test; the other failure
  branches, the client-relay write, the relayed `NoRoute`/`TooManyHops`
  propagation, and pad/observation assertions remain uninspected or
  unasserted. The same file's successful two-node test
  (`socket.rs:679-711`) asserts the answer and 2 contributions without
  inspecting pads or observations; the 3-node integration test (0413)
  asserts the A/B/C order. The 0407 unit tests/convergence example cover
  the pad math, not the TCP relay's outcome choice.
- The inspected examples/tests treat `answer` explicitly on the paths they
  exercise (successful tests assert `Some` and chain order; the unreachable
  test asserts `None` and the local contribution), but no inspected example
  or test defines a general `answer: None` retry/fallback/typed-refusal
  policy. `examples/node.rs` is a server; `examples/convergence.rs` is the
  pad-learning example. The `send`/`send_with` API returns `answer: None` as
  a normal `Ok`, so the caller must add such a policy.
- Labels: Implemented for the test setup/path/assertions, the
  `forward_and_observe` connect-failure/`Failed` branch, the `serve_on`
  local-request writeback, the successful two-node test, and the
  client-visible unanswered form; Documented intent/recorded results for
  the test comments, the 0407 pad-math comments, and the source tests'
  expectations; Inferred for the refused-connect branch, the `Failed`
  penalty/normalize/floor, the moved engine preventing pad inspection, the
  uncovered branches, and the absence of a general client policy; Unknown
  for whether the test should inspect the pad/observation, whether a refused
  connect is sufficient, whether other branches are tested elsewhere, what
  a production client should do on `answer: None`, and whether the 50 ms
  sleep is acceptable CI. No test/engine/server/client/database was run;
  the tests are inspected, not executed.

Change since 0414: no source head moved; 0415 documents the
unreachable-next-hop test named by 0414's next investigation and narrows
0414's test-coverage caveat to the refused-connect branch. The engine
budget tests, TCP chain test, and this test are source-inspected, not
executed. It does not supersede 0401-0414. The `goal-check.sh` run after
this journal entry was `SCORE: -1005`, exit 1 by design.

## Next investigation

Named next file/symbol: a test that inspects the pad after a real TCP
forwarded/answered/failed hop — for example keeping an `Arc<Mutex<Engine>>`
handle (or a callback) so the test can read `engine.pad`/`neighbors` after
`forward_and_observe` and assert the `Answered`/`Failed` multiplier and
floor — or a client-side `answer: None` policy in a real client (retry,
fallback, or typed refusal) in the examples/tests. The refused-connect test
is closed; the next mechanism is the observation/learning assertion or the
client's unanswered-request policy.

SCORE: -1005

## 2026-12-07 — finding 0416: pad learning under TCP forwarding

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0416 adds
`findings/0416-pad-learning-under-tcp-forwarding.md` and records:

- In the TCP path, the pad mutation is `forward_and_observe` ->
  `Engine::observe_hop`; `handle` deliberately does not reinforce. The
  outcome mapping is Answered -> `exp(0.1)`, Forwarded -> no multiplier but
  still normalize/floor, Failed -> `exp(-0.1)`, then normalize to mean 1.0
  and floor the first `neighbors.len()` slots at 1% of the mean. The
  convergence example and some tests also call `observe_hop` directly
  (0407).
- From the tests' uniform 32-slot pad of 1.0, one Answered hop leaves the
  chosen slot at ~1.101550571671602 and the other 31 at ~0.9967241751073675
  (ratio exp(0.1) = 1.1051709180756477); one Failed hop leaves the chosen
  slot at ~0.9075362772662937 and the other 31 at ~1.0029827007333454
  (ratio exp(-0.1) = 0.9048374180359595). The floor (0.01) does not bind.
  The code uses f32, so the stored values differ in the last bits; the
  numbers are derived from the source, not executed.
- The 2-node successful test: A (`[1.0;32]`, neighbor B) observes B as
  Answered and gains one factor; B (`[0.0;32]`, no neighbors) answers and
  is not updated by its own answer. The unreachable test: A observes the
  refused connect as Failed for the dead neighbor. The 3-node integration
  test: A observes B as Answered and B observes C as Answered; C does not
  observe its own answer and its zero pad is not updated. The tests assert
  only the final answer/contributions and move the engines into spawned
  tasks, so the pads/observations are not asserted.
- The `Forwarded` branch (a relayed unanswered `NoRoute`/`TooManyHops`) is
  not exercised by the three TCP tests; a pad-inspection test would need a
  downstream that refuses rather than answers. The pad is updated before
  the client-relay write, so a client write failure still leaves the
  observation; the relay write result is ignored. A pad-inspection test
  would need to keep the `Arc<Mutex<Engine>>`/engine handle or a callback
  (or send a second request and observe the route) and read `engine.pad`/
  `neighbors` after the response; the current tests keep only the response.
  The 0407 budget tests exercise `handle` only, not `observe_hop`; the
  `observe_hop` unit tests and convergence example are in 0407.
- Labels: Implemented for the mapping/multipliers/normalize/floor/
  observation-before-relay/index lookup/no-reinforcement-in-handle and the
  test scenarios; Documented intent/recorded results for the engine comments
  (no reinforcement in `handle`, `observe_hop` as the only pad change,
  exponential-weights/half-life/ratio), the 0407 convergence comments, and
  the source tests' expectations; Inferred for the f64 one-hop values/f32
  last-bit differences, the tests not reading pads, the `Forwarded`
  normalize/floor being effectively a no-op on an already normalized pad,
  the client-relay failure leaving the pad updated, and the pad-inspection
  test requirements; Unknown for whether the TCP tests should inspect the
  pad/observations, whether a second-request route test is preferable,
  whether the `Forwarded` branch should be covered, whether a client-relay
  failure should roll back the observation, and whether the convergence
  recovery applies to the TCP relay's one-hop gains. No engine/test/server/
  client/database was run; the arithmetic is derived, not executed.

Change since 0415: no source head moved; 0416 documents the pad-learning
effect under TCP forwarding named by 0415's next investigation and does not
supersede 0401-0415. The tests are source-inspected, not executed. The
`goal-check.sh` run after this journal entry was
`SCORE: -1004`, exit 1 by design.

## Next investigation

Named next file/symbol: a pad-inspection test that keeps the
`Arc<Mutex<Engine>>`/engine handle (or a callback) and reads `engine.pad`
after a real TCP forward, asserting the one-hop gain/penalty and floor for
`Answered`/`Failed`/`Forwarded`, or a client-side `answer: None` policy in
a real client (retry, fallback, or typed refusal). The TCP pad arithmetic
is closed; the next mechanism is the observation assertion or the client's
unanswered-request policy.

SCORE: -1004

## 2026-12-07 — finding 0417: the client API contract and the absent unanswered policy

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0417 adds
`findings/0417-client-api-contract-and-absent-unanswered-policy.md` and
records:

- The client surface is `send`/`send_with` over a `Transport` (TCP,
  Reticulum, IPFS, HTTP, UDP, custom) plus the Reticulum
  `ReticulumCarrier::send` Option API. `send`/`send_with` return
  `Ok(Message::Request)` for any request response, including
  `answer: None`; only a non-Request (`InvalidData` "expected a request
  response"), transport error, malformed JSON, or the 16 MiB
  `read_message` cap is Err. `TcpTransport` is a plain connect/write/read
  with no client timeout/retry/answer check. The Reticulum crate has
  `ReticulumCarrier::send` -> `Option` (any error -> None) and
  `Transport::send` -> generic `TimedOut` io error "reticulum send
  failed"; the loopback test uses the carrier directly. `gather_file_with`
  is a separate PadRequest/NotAPad client, not the request/answer client.
- Call-site audit: integration full-stack/3-node and socket 2-node assert
  `Some` plus contributions; the full-server/limit test checks only
  `is_ok()`/elapsed >=200ms and does not inspect the answer; the
  unreachable test asserts `None` + one `node-a` contribution and treats
  it as expected; IPFS publish/HTTP/tunnel/UDP/custom assert `Some`; the
  IPFS retrieve test asserts only `request.id == "req-ipfs"` (the gateway
  returns the published request, which had no answer); the Reticulum
  success test retries every 200ms up to 45s at the test level, the
  unknown/bad-address tests assert `None` and timing. No example or
  production client implements retry/fallback/typed refusal; `examples/
  node.rs` is a server and `examples/convergence.rs` is an engine-direct
  pad-learning loop, not a TCP client. The base transfer client has a
  different receipt/--out contract (0403) and is not the engine-response
  client.
- A client with `Ok` and `answer: None` can inspect the contribution
  count/contents but cannot distinguish `NoRoute` from `TooManyHops`, or a
  failed forward from a relayed dead end; `HandleOutcome`/pad are not on
  the wire. One contribution at the origin is consistent with `NoRoute` or
  a failed forward; a longer chain with a relayed dead end or a failed
  forward after upstream hops; 64 contributions with `TooManyHops` or a
  64-node dead end. The API has no retry/fallback/deadline/typed refusal.
  The tests' differing strictness (Some, None, is_ok-only, ID-only) is a
  map of what the suite guarantees; the full-server test would not notice
  an unanswered response, and the IPFS retrieve test is an echo/ID check,
  not an engine-answer check.
- Labels: Implemented for the wire types, the `Transport`/`TcpTransport`/
  `send`/`send_with` contract, the 16 MiB cap, the Reticulum Option/TimedOut
  mappings, the `gather_file_with` contract, the call-site assertions, and
  the absence of retry/fallback/policy in the inspected examples/tests;
  Documented intent/recorded results for the doc comments, the test
  comments (unanswered response, soft failure, 200ms/45s retry), and the
  source tests' expectations; Inferred for the audit completeness, the
  absence of a production policy, the ambiguity of `None`, the full-server
  test not noticing an unanswered response, and the IPFS retrieve test
  being an ID/echo check; Unknown for the desired client policy, whether a
  status/typed refusal is planned, whether contributions suffice, whether
  the base transfer receipt path should be reused, whether the Reticulum
  None vs TCP Ok distinction is intentional, and whether the test-level
  Reticulum retry should be reusable. No client/engine/test was run; the
  tests are inspected, not executed.

Change since 0416: no source head moved; 0417 documents the client-side
unanswered-request policy named by 0416's next investigation and does not
supersede 0401-0416. The pad-inspection test remains the other branch. The
`goal-check.sh` run after this journal entry was
`SCORE: -1023`, exit 1 by design.

## Next investigation

Named next file/symbol: the pad-inspection test that keeps the
`Arc<Mutex<Engine>>`/engine handle (or a callback) and reads `engine.pad`
after a real TCP forward, asserting the one-hop gain/penalty and floor for
`Answered`/`Failed`/`Forwarded` — or, if a client policy is to be built,
the base transfer receipt client's error/outcome handling in
`oag-api`/`oag-cli` (0403) as a possible typed-refusal model. The
client-side policy is closed; the next mechanism is the pad-inspection
test or a typed-refusal model.

SCORE: -1023

## 2026-12-07 — finding 0418: proposed pad-inspection test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0418 adds
`findings/0418-proposed-pad-inspection-test.md` and records:

- The source has no test that reads `engine.pad` after a real TCP forward.
  The 2-node (`socket.rs:679-711`), 3-node (`integration.rs:70-139`), and
  unreachable (`socket.rs:798-837`) tests move the `Arc<Mutex<Engine>>`
  into the spawned `serve_on` and keep only the response; they cannot read
  the pad. The 0407 unit tests/convergence example exercise
  `observe_hop`/`reinforce` directly on a local engine, not the TCP relay's
  choice of outcome. `serve_on` takes the `Arc` by value and the task
  moves it; cloning before the move would preserve an outer handle. The pad
  is updated before the client-relay write, so it is visible after the
  response in the normal path.
- Proposed, test-only design (the source repo is not modified and no test
  was added/run): keep `Arc<Mutex<Engine>>` clones outside, snapshot the
  pad, send one request, read the pad after the response, abort the server,
  and assert f32-relative ratio/mean values rather than exact f64. Test 1
  (Answered 2-node): A `[1.0;32]` neighbor B, B `[0.0;32]` no neighbors and
  an answerer; A chosen/other ratio ~exp(0.1), chosen ~1.10155, others
  ~0.99672, mean ~1.0, B unchanged. Test 2 (Answered 3-node): A and B
  each gain exp(0.1); C unchanged (zero pad); response answer Some + 3
  contributions A/B/C. Test 3 (Failed, refused connect): A chosen/other
  ratio ~exp(-0.1), chosen ~0.90754, others ~1.00298; response None + one
  `node-a`. Test 4 (Forwarded): A `[1.0;32]` neighbor B; B `[0.0;32]` no
  neighbors and a `None` resolver, so B returns `NoRoute`/an unanswered
  request; A observes `Forwarded` (not Failed), its multiplier is 1.0 and
  the pad is effectively unchanged; response None + 2 contributions A/B.
  This is the scenario the current tests do not exercise. Test 5 (optional)
  would close the client during/after the relay write and assert the pad
  still reflects the observation; timing-sensitive/Unknown.
- The test should assert `pad.len() == PAD_DIM`, mean ~1.0, chosen/other
  ratio ~exp(+/-0.1) or 1.0, non-chosen slots equal within tolerance, the
  response's answer/contributions, and the other nodes' unchanged pads; the
  floor (0.01) does not bind in these one-hop cases, so floor/recovery
  belongs to 0407. The test would not prove multi-neighbor choice, the
  convergence/recovery horizon, pad persistence, the client policy, or
  multi-hop `Forwarded` propagation.
- Labels: Implemented for the source behavior/current tests and the
  absence of pad reads; Documented intent/recorded results for the engine
  comments, the 0407 convergence comments, and the source tests'
  expectations; Proposed for the pad-inspection design, the outer
  `Arc`/snapshot/read-after-response pattern, the four scenarios, the
  assertion style, and the optional client-relay variant (not present in
  the source repo); Inferred for the f32/f64 tolerance, the observation
  being visible after `send` returns, the `Forwarded` no-op on an already
  normalized/floored pad, the lack of a pad handle in the current tests,
  and the non-flaky one-neighbor setups; Unknown for whether to add the
  test, the exact tolerance, `NoRoute` vs `TooManyHops` for the
  `Forwarded` scenario, the optional variant's flakiness, and a
  second-request pad assertion. No test/engine/server/client/database was
  run.

Change since 0417: no source head moved; 0418 documents the
pad-inspection test named by 0417's next investigation as a Proposed,
test-only design and does not supersede 0401-0417. The source repo is not
modified; the test is not present and was not run. The `goal-check.sh`
run after this journal entry was `SCORE: -1042`, exit
1 by design.

## Next investigation

Named next file/symbol: the typed-refusal model based on the base transfer
receipt client's error/outcome handling in `oag-api`/`oag-cli` (0403), or a
multi-neighbor TCP pad/route test (for example two neighbors and a pad
that must choose between them) to extend the pad-inspection design beyond
the one-neighbor cases. The Proposed pad-inspection design is closed as
documentation; the next mechanism is a typed-refusal model or a
multi-neighbor TCP test.

SCORE: -1042

## 2026-12-07 — finding 0419: typed-refusal model from transfer receipts

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0419 adds
`findings/0419-typed-refusal-model-from-transfer-receipts.md` and
records the typed-refusal model named by 0417/0418's next investigation:

- Base transfer typed success boundary (`transfer.rs`): the client generates
  a nonce/request, POSTs, requires the receipt header, recomputes the
  content hash, verifies the receipt (CID/client nonce/server peer-key
  pairing/signature/300s clock skew/mutual hash), compares the verified
  server ID to the expected one, records its side, and returns
  `VerifiedFetch`; the CLI writes `--out` only after that returns. A
  transport error or non-success HTTP status becomes `TransferError::Internal`
  with the status/body; missing/malformed receipt and final serialization
  are `Internal`; content mismatch and receipt verification are typed
  client errors; the expected-peer mismatch is `PeerIdKeyMismatch`.
- Base server (`transfer.rs:553-629`): `verify_request` (peer ID/key
  pairing, signature, 300s skew, nonce), rate limit, provider, local
  fetch or relay (`relay_fetch` decrements hops, appends the path, tries
  candidates, first success, cycle check), builds/signs the receipt,
  records the server side with `relayed_via` if it relayed, then builds the
  response. The server's `TransferError` mapping is 401/503/404/502/429/
  500 with a JSON `{"error": ...}` body, but the client does not parse
  that body into those variants; its non-success path is `Internal`.
  The receipt has no status/reason/route field; it is an
  immediate-server/content proof. The server records before the response;
  the client records after verification; the server record can outlive a
  client rejection, and a failed client record/write leaves the server
  record. The CLI writes with a direct `std::fs::write`, not temp+rename;
  the typed success boundary is before the write, not atomic filesystem
  atomicity. If the final receipt serialization/header construction fails,
  the server has already recorded but sends no response.
- Engine current contract (`engine.rs:31-45, 454-466, 517-584`;
  `socket.rs:41-47, 110-123, 617-654`): `Request.answer` is
  `Option<Value>` with no status/reason; `HandleOutcome` (`Answered`/
  `RouteTo`/`NoRoute`/`TooManyHops`) is internal and not serialized;
  `handle` records only answered requests in the in-memory `DreamLog` and
  deliberately does not change the pad; `observe_hop` is the only pad
  mutation (Answered gain, Failed penalty, Forwarded no-op); `send_with`
  returns the `Message::Request` response even when `answer: None`;
  `forward_and_observe` classifies an unanswered `Message::Request` as
  `Forwarded` and only connect/write/read/non-`Message::Request` failures
  as `Failed` (which writes the local request back unanswered). A client
  with `Ok` + `answer: None` sees the contributions but cannot distinguish
  origin `NoRoute`, origin forward failure, relayed `NoRoute`/`TooManyHops`,
  a failed forward after upstream hops, or a 64-contribution budget stop.
  The wire has no status/reason.
- Proposed typed-refusal model (not source behavior): a distinct
  response/enum or response envelope with a reason taxonomy (at least
  `NoRoute`, `TooManyHops`, forward failure, and relayed/dead-end
  outcomes, plus transfer-style cases if shared), a transport/client
  contract that returns it, and a separate decision on durable/observable
  refusal logging. The base receipt can be modeled as a success-only
  proof; a refusal needs its own type/status and an answer/response
  binding, and the base's server error taxonomy is not fully surfaced by
  its current client. The base has two-sided graph records; the engine's
  only existing dream log is in-memory and answered-only. None of the
  proposed model is implemented in either source repository.
- Labels: Implemented for the base transfer order/status mapping/CLI write
  and the engine request/outcome/wire/client behavior; Documented intent
  for the spec and code comments (receipt/relay/two-process, answer/
  outcome/forwarding comments, base writes-after-checks); Inferred for
  the base server error taxonomy not being fully surfaced, the receipt
  being immediate-server/content rather than route/origin, `answer: None`
  conflating the refusal/failure classes, the write-after-success being
  an orchestration boundary rather than atomic filesystem atomicity, and
  the two-sided records outliving a client rejection or failed client
  record; Proposed for the typed-refusal model and any durable refusal
  logging; Unknown for whether the engine intends a status/reason or a
  separate response type, whether the base error body/status should be
  parsed, whether the base receipt should be extended or a separate
  refusal proof used, whether refusals should be durable/logged, the
  desired retry/fallback/client policy, whether the base relay chain or
  `relayed_via` should be exposed to the original client, and whether the
  engine answer can be content-addressed for a receipt-like proof. No
  resolver, network call, transfer, test, server, or client was run.

Change since 0418: no source head moved; 0419 documents the typed-refusal
model and does not supersede 0403 (base transfer wiring), 0414/0415/0417
(engine refusal and client contract), or 0418 (proposed pad-inspection
test). The source repository is not modified; no test/engine/server/
client/database was run. The `goal-check.sh` run after this journal entry
was `SCORE: -1041`, exit 1 by design.

## Next investigation

Named next file/symbol: the multi-neighbor TCP pad/route test
(`Engine::handle`/`Engine::observe_hop` plus
`socket::forward_and_observe` with two neighbors and a pad that must choose
between them), the second branch of the next investigation. The other
branch is a concrete typed-refusal client design if the team wants to move
from this model to a client contract: `oag_api::transfer::fetch_and_verify`/
`TransferError`/`peer_fetch` for surfacing the base error/status and the
engine's `Engine::handle`/`HandleOutcome`/`socket::send_with` for the
refusal envelope. The model finding is closed; the next mechanism is the
multi-neighbor TCP test or a concrete client-side typed-refusal design.

SCORE: -1041

## 2026-12-07 — finding 0420: proposed multi-neighbor TCP pad/route test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0420 adds
`findings/0420-multi-neighbor-tcp-pad-route-test.md` and records the
multi-neighbor TCP pad/route test named by 0419's next investigation:

- `Engine::handle` appends its own contribution, computes the seed from
  that contribution (the last after appending), calls `route` with the
  pre-forward pad/neighbors/seed, and forwards to the one returned
  neighbor; it does not change the pad. `route` (`engine.rs:259-294`)
  reads the first `neighbors.len()` slots, clamps negatives, floors relative
  to their mean, hashes `ROUTE_DOMAIN || seed`, and walks the cumulative
  weights; the last neighbor is the overflow answer. Slots beyond the first
  two are normalization padding.
- `forward_and_observe` (`socket.rs:617-654`) classifies the upstream
  `Message::Request` as `Answered` if it has an answer, `Forwarded` if it
  does not, and `Failed` on connect/write/read/non-Request; it observes
  the chosen `next` and then relays. `observe_hop` (`:571-584`) multiplies
  only the chosen slot, then normalizes/floors the whole pad. So the
  non-chosen slot is not multiplied by the outcome, but normalization can
  rescale it; the meaningful assertion is the chosen/other ratio and the
  mean, not the non-chosen slot's absolute pre-send value.
- Current tests have one neighbor per relevant node: 2-node
  (`socket.rs:679-711`) A->B answerer; 3-node (`integration.rs:70-139`)
  A->B->C, each one neighbor; unreachable (`socket.rs:798-837`) A one dead
  neighbor. They assert answers/contributions/order, not route choice or
  pads. 0418's pad-inspection design is also one-neighbor. The gap is the
  absence of a test where the pad has a choice and the test proves which
  neighbor was chosen and that the non-chosen neighbor is not contacted.
- Proposed, test-only design (source repo not modified; no test added/run):
  keep the 0418 outer `Arc`/snapshot/read-after-response pattern; use a
  fixed `RandomSource` (the trait is public at `source.rs:15-18`; the
  example's `CounterSource` at `examples/convergence.rs:39-52` is the same
  idea) or compute the expected choice with `route` from the pre-send pad
  and the origin contribution's chain value. Four scenarios: (1) A chooses
  between answerers B/D, B wins, answer B, D not contacted, A's B slot
  gains `exp(0.1)`, D slot not multiplied; (2) A chooses a forwarder B to
  C answerer, answer A/B/C, A->B and B->C choices asserted, D not
  contacted, chosen slots gain; (3) A chooses forwarder B whose downstream
  C refuses with `NoRoute`, response A/B answer None, both A and B see
  `Forwarded` (1.0, effectively unchanged on an already normalized/floored
  pad), D not contacted; (4) A chooses a dead B while D is alive, response
  one contribution A/None, B's slot gains `exp(-0.1)`, D not contacted.
  Assertions: first two slots are routing, the rest padding; chosen/other
  ratio and mean, not the non-chosen slot's absolute pre-send value;
  f32-relative tolerance; response answer/contribution sequence/absence of
  the non-chosen neighbor; keep the `Arc` clones outside and read after
  `send` returns; the 50ms sleep is not a readiness barrier. The test would
  prove route choice, the chosen slot update, the non-chosen
  non-contact/non-multiplication, and the `Answered`/`Forwarded`/`Failed`
  classification for a multi-choice origin; it would not prove every node
  choosing in a long chain, convergence/recovery (0407), pad persistence,
  client policy (0417/0419), or multi-hop `Forwarded` propagation.
- Labels: Implemented for the route/observe/forward order, the one-neighbor
  tests, and the absence of a two-neighbor route-choice test; Documented
  intent for the route/floor/carrier comments; Proposed for the
  multi-neighbor scenarios, fixed source/pad control, outer `Arc`/
  snapshot/read-after-response pattern, and assertions (not present in the
  source repo); Inferred for the f32 tolerance, fixed-source reproducibility,
  the non-chosen non-multiplication/normalization rescaling, the expected
  route computation, the 50ms sleep not being a readiness barrier, and
  determinism with a fixed source; Unknown for whether to add the test, the
  exact pad/fixed source, whether to assert only the first two slots or
  all 32, whether to add a second multi-choice node, `NoRoute` vs
  `TooManyHops` for the `Forwarded` case, and whether the source repo
  should adopt the pattern. No test/engine/server/client/database was run.

Change since 0419: no source head moved; 0420 documents the multi-neighbor
TCP pad/route test named by 0419's next investigation as a Proposed,
test-only design and does not supersede 0413/0416/0418. The source
repository is not modified; no test/engine/server/client/database was
run. The `goal-check.sh` run after this journal entry was
`SCORE: -1060`, exit 1 by design.

## Next investigation

Named next file/symbol: the multi-hop multi-choice pad/route test (extend
0420 to two nodes that each choose between two neighbors, asserting the
chosen path at both choices), using
`Engine::route`/`Engine::handle`/`Engine::observe_hop` and
`socket::forward_and_observe`. The other branch is the concrete
typed-refusal client design from 0419, using
`oag_api::transfer::fetch_and_verify`/`TransferError`/`peer_fetch` and
the engine's `Engine::handle`/`HandleOutcome`/`socket::send_with`. The
multi-neighbor design is closed as documentation; the next mechanism is
the multi-hop multi-choice test or the typed-refusal client design.

SCORE: -1060

## 2026-12-07 — finding 0421: proposed multi-hop multi-choice TCP pad/route test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0421 adds
`findings/0421-multi-hop-multi-choice-pad-route-test.md` and records the
multi-hop multi-choice test named by 0420's next investigation:

- 0420 covered one choice at the origin. The 2x2 extension has A choosing
  between B/D and B choosing between C/E, with C/E as leaves and D as a
  non-chosen neighbor at A. The 3-node integration (`integration.rs:70-139`)
  has A -> B -> C but one neighbor per node, so it cannot distinguish the
  pad's choice from the only option. No current test asserts the chosen
  path at two nodes.
- The test keeps A and B `Arc<Mutex<Engine>>` clones outside `serve_on`,
  snapshots both pre-forward pads, and computes the expected choices with
  `route` from the pre-forward pads and the relevant contribution chain
  values: A's seed is A's own contribution (first in the response), B's
  seed is B's own contribution (second). Fixed `RandomSource` values make
  the seeds reproducible; the pads/fixed sources should be chosen (or
  verified with `route`) so the expected choices are B at A and C at B.
- Three scenarios: (1) **2x2 Answered** — A chooses B, B chooses C, C
  answers, E answers but is not chosen, D is not chosen; response A/B/C,
  answer C; A's B slot and B's C slot gain exp(0.1); D/E not contacted;
  the chosen/other ratios at A and B are ~exp(0.1), means ~1.0. (2)
  **2x2 Forwarded at the second hop** — A chooses B, B chooses C, C has no
  neighbors/`None` resolver and returns `NoRoute`; E answers but is not
  chosen; B observes C `Forwarded` (1.0, effectively unchanged on the
  already normalized/floored pad), relays unanswered to A, and A observes
  B `Forwarded` (1.0); response A/B answer None; D/E not contacted; the
  chosen/other ratios at A and B are ~1.0. (3) **2x2 Failed at the second
  hop** — A chooses B, B chooses C dead; E answers but is not chosen; B
  observes `Failed` on C and applies exp(-0.1) to C's slot, writes the
  local B request back unanswered; A reads an unanswered `Message::Request`
  and classifies B `Forwarded` (1.0, not Failed); response A/B answer
  None; B's chosen/other ratio ~exp(-0.1), A's ~1.0; D/E not contacted.
  The asymmetry is the point: the failure is observed by B, the node that
  attempted the failed connect, while A only sees a forwarded unanswered
  response.
- Assertions: keep both engine handles outside and read both pads after
  `send` returns; the first two slots at each node are routing and the
  rest padding; assert the chosen/other ratio and the whole-pad mean, not
  the non-chosen slot's absolute pre-send value (normalization can
  rescale it); f32-relative tolerance; the 0416 values are f64
  derivations; the floor (0.01) should not bind in these one-hop-per-node
  cases (0407 covers floor/recovery); assert the response answer,
  contribution sequence, and absence of the non-chosen leaves; the
  `Forwarded` response has A/B with no answer, and the second-hop
  `Failed` response also has A/B with no answer even though the failure
  was B's attempt to reach C. The existing 50ms sleep is not a readiness
  barrier; do not depend on it as a guarantee.
- Labels: Implemented for the per-node route/handle/observe/forward order,
  the one-neighbor current tests, and the absence of a two-choice
  multi-hop test; Documented intent for the route/floor/carrier comments;
  Proposed for the 2x2 scenarios, fixed-source/expected-route control,
  two-engine snapshot/read-after-response pattern, and assertions (not
  present in the source repo); Inferred for the f32 tolerance, fixed-source
  reproducibility, the non-chosen non-multiplication/normalization
  rescaling, the expected-route computation, the second-hop failure being
  observed by B and seen by A as `Forwarded`, and determinism with fixed
  sources; Unknown for whether to add the test, the exact pads/fixed
  sources, whether to assert only the first two slots or all 32, whether
  to add a third choice/longer chain, `NoRoute` vs `TooManyHops` for the
  `Forwarded` case, and whether the source repo should adopt the pattern.
  No test/engine/server/client/database was run.

Change since 0420: no source head moved; 0421 documents the multi-hop
multi-choice pad/route test named by 0420's next investigation as a
Proposed, test-only design and does not supersede 0413/0416/0418/0420.
The source repository is not modified; no test/engine/server/client/
database was run. The `goal-check.sh` run after this journal entry was
`SCORE: -1079`, exit 1 by design.

## Next investigation

Named next file/symbol: the concrete typed-refusal client design from
0419, using `oag_api::transfer::fetch_and_verify`/`TransferError`/
`peer_fetch` for the base error/status surface and the engine's
`Engine::handle`/`HandleOutcome`/`socket::send_with` for the refusal
envelope. The second mechanism is a longer multi-hop/multi-choice pad/route
test (three multi-choice nodes, or a chain that exercises choices at every
node), using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and
`socket::forward_and_observe`. The 2x2 design is closed as documentation;
the next mechanism is the typed-refusal client design or a longer
multi-hop/multi-choice test.

SCORE: -1079

## 2026-12-07 — finding 0422: concrete typed-refusal client design

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0422 adds
`findings/0422-typed-refusal-client-design.md` and records the concrete
typed-refusal client design named by 0421's next investigation:

- Current engine contract: `send_with` returns `std::io::Result<Request>`
  and `Ok` for any `Message::Request` response, including `answer: None`;
  `HandleOutcome` (`NoRoute`/`TooManyHops`) and the carrier's
  `Forwarded`/`Failed` are internal and not on the wire. `handle`
  (`engine.rs:517-558`) records only answered requests in the in-memory
  `DreamLog` and does not change the pad; `observe_hop` (`:571-584`) is
  the only pad mutation; `route` (`:259-294`) is the deterministic
  pre-forward choice. A client with `Ok` + `None` cannot distinguish
  origin `NoRoute`, `TooManyHops`, a forward failure, a relayed
  unanswered response, or a transport/protocol failure from the
  contributions alone.
- Base transfer contrast: `TransferError` (`transfer.rs:102`)/status
  mapping (`:136-157`) and `VerifiedFetch` (`:410`) are a typed
  success/server-side taxonomy, but `fetch_and_verify` (`:425-510`)
  collapses non-success HTTP into `Internal` and does not parse the
  server's error body into its variants; the receipt is a
  content/immediate-server proof with no status/reason/route. A typed
  engine refusal must not copy that collapse; it should make refusal a
  first-class outcome and keep transport/protocol errors distinct.
- The scoped `git grep` over the imagination source/examples found only
  `HopOutcome` (`engine.rs:308`) and `HandleOutcome` (`engine.rs:456`);
  there is no engine response/status/refusal type or `send_typed`. The
  current tests assert `answer: None`/contributions or the answer, not a
  refusal reason (0414/0415/0417); 0419/0420/0421 are Proposed designs.
- Proposed concrete design: an `Outcome` enum (`Answered` vs `Refused`
  with a `RefusalReason`: `NoRoute`, `TooManyHops`, `ForwardFailed` with
  hop/kind, `Relayed` with inner reason/path, optional `Timeout`/`Internal`),
  an additive `send_typed` returning `Result<Outcome, TransportError>`
  (or a single error enum with a clear `Refused` variant), and a new
  versioned response envelope (e.g. `Message::Response(TypedResponse)`)
  carrying `request_id`, outcome/reason, contributions, and optional
  origin/hop detail; the existing `Message::Request` path remains for
  `send_with`. The server must attach the final outcome; an intermediate
  relays the inner reason (optionally `Relayed` with `via`) while its pad
  observation stays `Forwarded` for a relayed refusal or `Failed` for a
  forward failure. The pad observation and the client reason must stay
  separate: a relayed `NoRoute` is still a `Forwarded` hop (no pad
  change), and a failed connect is `Failed` at the node that attempted
  it. A `Timeout` reason needs a defined deadline scope; the current
  source has per-connection/per-hop timeouts, not an overall request
  deadline.
- Client policy: the typed outcome enables explicit retry/fallback/
  logging/reporting, but the engine client only has an origin address, so
  fallback needs a higher-level origin/neighbor registry/router; the base
  transfer client also has no retry/fallback. The design does not provide
  a policy. Durability/observability is a separate choice: the
  answered-only/in-memory `DreamLog` would need extension or a new log
  if refusals are recorded; the base transfer's two-sided graph records
  are not required for a typed refusal. The pad remains the learning
  state.
- Proposed test matrix: origin `NoRoute`, `TooManyHops`, origin
  `ForwardFailed`, relayed `NoRoute`/`TooManyHops` (client gets the inner
  reason; intermediate pad stays `Forwarded`), second-hop `ForwardFailed`
  (the attempting node gets `ForwardFailed` and penalizes its hop; the
  origin sees a forwarded unanswered response and relays the inner
  reason), transport/protocol error (`Err`, not `Refused`), and a
  compatibility check that the old `send_with`/wire path still returns
  the current `Request` shape. The 0414/0415/0417 tests currently assert
  `answer: None`/contributions; a typed design would add reason
  assertions. None of these tests exist in the source.
- Labels: Implemented for the current `answer`/`send_with`/
  `forward_and_observe`/`observe_hop`/`route` behavior, the internal
  `HandleOutcome`, the base `TransferError`/status/`VerifiedFetch`/
  client `Internal` behavior, the answered-only `DreamLog`, and the
  absence of an engine response/status/refusal type or client policy in
  the inspected source; Documented intent for the spec/comments and the
  base writes-after-checks statement; Inferred for the need for a new
  response envelope/version and server-side final-outcome attachment, the
  pad-vs-client-reason separation, the base taxonomy being only a partial
  model, the current client's inability to distinguish refusal classes,
  and the pad/route tests becoming richer without changing pad semantics;
  Proposed for the `Outcome`/`RefusalReason`/`ForwardFailureKind` sketch,
  `send_typed`, the versioned response envelope, the hop-vs-reason
  separation, client-policy options, the durability choice, and the test
  matrix; Unknown for the exact taxonomy/names, one error enum vs
  `Result<Outcome, TransportError>`, wire variant/version vs additive
  field, durable refusal logging/bounds, the `Timeout` deadline scope,
  alternative-origin/fallback support, adoption by the source repo, and
  interoperation with old `Message::Request` clients. No source change;
  no resolver/network/transfer/test/server/client run.

Change since 0421: no source head moved; 0422 documents the concrete
typed-refusal client design named by 0421's next investigation as
Proposed and does not supersede 0403/0414/0415/0417/0419/0420/0421. The
source repository is not modified; no test/engine/server/client/database
was run. The `goal-check.sh` run after this journal entry was
`SCORE: -1078`, exit 1 by design.

## Next investigation

Named next file/symbol: the longer multi-hop/multi-choice pad/route test
(three multi-choice nodes, or a chain with a choice at every node), using
`Engine::route`/`Engine::handle`/`Engine::observe_hop` and
`socket::forward_and_observe`. The second mechanism is a client-side
`answer: None` policy/test matrix for the typed-refusal design, using
`oag_api::transfer::fetch_and_verify`/`TransferError`/`peer_fetch` for
the base error/status contrast and the engine's
`Engine::handle`/`HandleOutcome`/`socket::send_with` for the response
envelope. The 2x2 design is closed as documentation; the next mechanism
is the longer multi-hop/multi-choice test or a concrete client-policy
test matrix.

SCORE: -1078

## 2026-12-07 — finding 0423: proposed longer multi-hop multi-choice TCP pad/route test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0423 adds
`findings/0423-longer-multi-hop-multi-choice-pad-route-test.md` and
records the longer multi-hop/multi-choice test named by 0422's next
investigation:

- The topology is A choosing B/D, B choosing C/E, and C choosing F/G,
  with F/G leaves and D/E non-chosen answerers. The test keeps A/B/C
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots all three
  pre-forward pads, sends one request, reads all three pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's seed
  is A's own contribution (first), B's is B's own (second), C's is C's
  own (third). Fixed `RandomSource` values make the seeds reproducible;
  the pads/fixed sources should be chosen/verified so the expected
  choices are B at A, C at B, and F at C.
- Scenario 1 (three-choice Answered): A->B, B->C, C->F, F answers; G
  answers but is not chosen; D/E are non-chosen answerers. Response
  A/B/C/F with answer F; A/B/C chosen slots each gain exp(0.1); D/E/G
  not contacted; chosen/other ratios ~exp(0.1), means ~1.0.
- Scenario 2 (three-choice Forwarded at the last choice): F has no
  neighbors/`None` resolver and returns `NoRoute`; G answers but is not
  chosen. F relays unanswered to C; C observes F `Forwarded` (1.0),
  relays to B; B observes C `Forwarded` (1.0); B relays to A; A observes
  B `Forwarded` (1.0). Response A/B/C/F with `answer: None` (F's
  contribution is present because F refused); D/E/G not contacted; all
  chosen/other ratios ~1.0 on the already normalized/floored pad.
- Scenario 3 (three-choice Failed at the last choice): F is dead; C's
  connect to F fails, so C observes `Failed` on F and penalizes F's slot
  by exp(-0.1), then writes the local A/B/C request back unanswered.
  B observes C `Forwarded` (1.0, not Failed); A observes B `Forwarded`
  (1.0). Response A/B/C with `answer: None`; F is not in the
  contributions because the connection failed; D/E/G not contacted; C's
  chosen/other ratio ~exp(-0.1), A/B's ~1.0. The asymmetry is the point:
  the failure is observed by C, the node that attempted the forward,
  while B/A only see forwarded unanswered responses. The Forwarded
  response includes F; the Failed response stops at C.
- Assertions: keep all three engine handles outside and read all three
  pads after `send` returns; each pad is 32 slots with the first two
  routing and the rest padding; assert the chosen/other ratio and the
  whole-pad mean at each node, not the non-chosen slot's absolute
  pre-send value (normalization can rescale it); f32-relative tolerance;
  the 0416 values are f64 derivations; the floor (0.01) should not bind
  in these one-hop-per-node cases (0407 covers floor/recovery); assert
  the response answer/contribution sequence and the absence of
  D/E/G. For Forwarded, the sequence is A/B/C/F with no answer; for
  Failed, A/B/C with no answer and no F. The 50ms sleep is not a
  readiness barrier. The test would prove the three choices, the
  chosen-slot updates at A/B/C, the non-chosen non-contact/non-
  multiplication, and the classification at the last choice plus the
  upstream `Forwarded` no-ops; it would not prove a longer chain with
  choices at every node, convergence/recovery (0407), pad persistence,
  client policy (0417/0419/0422), or `Forwarded` propagation beyond the
  tested hops. It would not replace 0407/0420/0421.
- Labels: Implemented for the per-node route/handle/observe/forward order,
  the one-/two-choice current tests, and the absence of a three-choice
  multi-hop test; Documented intent for the route/floor/carrier comments;
  Proposed for the three-choice topology, fixed-source/expected-route
  control, three-engine snapshot/read-after-response pattern, and
  assertions (not present in the source repo); Inferred for the f32
  tolerance, fixed-source reproducibility, the non-chosen
  non-multiplication/normalization rescaling, the expected-route
  computation, the last-choice failure being observed by C while A/B see
  `Forwarded`, the Forwarded response including F while Failed stops at
  C, and determinism with fixed sources; Unknown for whether to add the
  test, the exact pads/fixed sources, whether to assert only the first
  two slots or all 32, whether to add a fourth choice/longer chain,
  `NoRoute` vs `TooManyHops` for the `Forwarded` case, and whether the
  source repo should adopt the pattern. No test/engine/server/client/
  database was run.

Change since 0422: no source head moved; 0423 documents the longer
multi-hop/multi-choice pad/route test named by 0422's next investigation
as Proposed and does not supersede 0413/0416/0418/0420/0421/0422. The
source repository is not modified; no test/engine/server/client/database
was run. The `goal-check.sh` run after this journal entry was
`SCORE: -1097`, exit 1 by design.

## Next investigation

Named next file/symbol: the client-side `answer: None` policy/test matrix
for the typed-refusal design from 0422, using
`oag_api::transfer::fetch_and_verify`/`TransferError`/`peer_fetch` for
the base error/status contrast and the engine's
`Engine::handle`/`HandleOutcome`/`socket::send_with` for the response
envelope. The second mechanism is a four-choice or longer multi-hop
multi-choice pad/route test, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe`. The three-choice
design is closed as documentation; the next mechanism is the
client-policy test matrix or a longer chain.

SCORE: -1097

## 2026-12-07 — finding 0424: proposed client-side answer:None policy and test matrix

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0424 adds
`findings/0424-client-answer-policy-test-matrix.md` and records the
client-side `answer: None` policy/test matrix named by 0423's next
investigation:

- Current engine client: `send_with` returns `std::io::Result<Request>`
  and `Ok` for any `Message::Request` response, including
  `answer: None`; `Err` only for non-Request/transport/I-O/JSON/oversize.
  `handle` returns an internal `HandleOutcome` (`NoRoute`/`TooManyHops`)
  and the carrier classifies `Answered`/`Forwarded`/`Failed`; the wire
  has no status. A server-side forward failure writes the local request
  back unanswered, so the client sees `Ok` + `None`, not a transport
  error. A client with `Ok` + `None` sees the contributions but not the
  reason. No source implements a client policy or typed outcome.
- Base transfer contrast: `peer_fetch` calls `fetch_and_verify` and maps
  any `Err` to anyhow; it writes `--out` only after success
  (`commands.rs:125-127`) with a direct `std::fs::write` (not temp+rename),
  then prints the verified fields. It has no retry/fallback and no typed
  refusal reason. `fetch_and_verify` returns `Result<VerifiedFetch,
  TransferError>`; transport/non-success HTTP becomes `Internal` with the
  status/body (`:452-458`), missing/malformed receipt is `Internal`
  (`:460-468`), content mismatch is `ReceiptMismatch` (`:475-478`),
  receipt verification/expected-peer errors are typed (`:481-484`), and a
  client record failure propagates. The server's `TransferError`/status
  taxonomy (`:101-157`) is not parsed into the client's variants on the
  non-success path. The receipt is a content/immediate-server proof, not
  an engine route refusal. The write-after-success rule is the right
  boundary for not writing before success, but the direct write is not
  atomic and a pre-existing `--out` would remain on failure.
- Proposed pure policy: `Action` (`UseAnswer`, `RetryOrigin { next }`,
  `Fallback { next }`, `Report(RefusalReason)`, `Abort(TransportError)`,
  `Escalate(RefusalReason, Vec<Origin>)`) and a `PolicyContext`
  (origins, attempts, deadline, allow_fallback, max_attempts, backoff),
  with a pure `decide(outcome, context) -> Action`. `RetryOrigin { next }`
  means the next configured origin, not the same origin; `Fallback` is
  the same transition under another policy label. `Answered` ->
  `UseAnswer` and no retry; the caller's write/commit/record happens only
  after success. `NoRoute` -> fallback/retry another origin if allowed,
  else report; no same-path retry by default. `TooManyHops` -> no
  blind same-path retry; only an explicitly allowed different
  budget/route/origin. `ForwardFailed` -> fallback/retry another origin
  if plausibly transient, else report hop/kind; distinguish
  `Connect` from `Write`/`Read`/`NotARequest`. `Relayed` -> surface the
  inner reason, then apply the inner rule. `Timeout` -> retry/fallback
  only with a retry budget/transient failure, else report; the deadline
  scope is a design Unknown. `Internal` -> report/abort by default.
  `Err(TransportError)` -> the default retryable category with
  backoff/timeout/max attempts, but no success side effect until a
  verified `Answered`; classify the transport error because a malformed/
  protocol response may not be safely retried. The pure policy can be
  unit-tested with injected outcomes; fallback needs a higher-level
  origin/neighbor registry/router because the engine client has one
  origin address.
- Test matrix (Proposed): unit tests of the pure `decide` with injected
  `Outcome`/`PolicyContext` covering zero/one/many origins, max
  attempts/deadline, each refusal reason, and the
  `Answered`/transport-error split; a stub typed transport integration
  matrix to verify the policy calls the next origin/fallback, does not
  write/commit/record on refusal or transport error, stops at the
  attempt/deadline limit, and distinguishes refusal from transport
  error; a compatibility test that old `send_with` still returns
  `Ok(Request)` with `answer: None` for an unanswered response; and a
  base `peer_fetch` contrast test that `--out` is written only after
  `fetch_and_verify` succeeds and is not created/overwritten on failure
  (fresh path; a pre-existing file would remain). The 0414/0415/0417
  tests currently assert `answer: None`/contributions; a typed
  client/policy would add reason assertions. The 0420/0421/0423 pad/route
  tests are server/pad tests and do not exercise this policy; they could
  add a typed reason assertion, but the matrix is orthogonal. No
  engine/network/test was run.
- Labels: Implemented for the current answer/`send_with`/
  `forward_and_observe`/`handle` behavior, the internal
  `HandleOutcome`/carrier classifications, the base `peer_fetch`
  write-only-after-success/direct `std::fs::write`/no retry/fallback,
  the base `TransferError`/status/`fetch_and_verify`/non-success
  `Internal` behavior, the answered-only `DreamLog`, and the absence of
  an engine client policy or typed outcome in the inspected source;
  Documented intent for the base spec/client-writes-after-checks and the
  0422 design; Inferred for the pure policy/testability, the
  higher-level registry/router need for fallback, the write-after-success
  boundary, the base taxonomy being partial because non-success becomes
  `Internal`, and the pad/route tests being orthogonal to the client
  policy; Proposed for the `Action`/`PolicyContext`/`decide` sketch, the
  reason-by-reason rules, the unit + stub-transport matrix, the additive
  `send_typed`/policy wiring, the compatibility test, and the base
  contrast test; Unknown for the exact action taxonomy and whether
  retry/fallback is desired, the origin/neighbor registry/router design,
  the policy's location (client vs higher-level router), the
  `Timeout`/deadline scope, how a base typed refusal would be surfaced
  from the current `Internal`/status path, durable refusal logging/bounds,
  adoption by the source repo, and interoperation with old `send_with`
  clients. No source change; no resolver/network/transfer/test/server/
  client run.

Change since 0423: no source head moved; 0424 documents the client-side
`answer: None` policy/test matrix named by 0423's next investigation as
Proposed and does not supersede 0414/0415/0417/0419/0420/0421/0422/0423.
The source repository is not modified; no test/engine/server/client/
database was run. The `goal-check.sh` run after this journal entry was
`SCORE: -1096`, exit 1 by design.

## Next investigation

Named next file/symbol: a four-choice or longer multi-hop/multi-choice
pad/route test, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe`. The second mechanism is
a concrete client-policy implementation/test run for the proposed
`decide`/`Action` design, using `oag_api::transfer::fetch_and_verify`/
`TransferError`/`peer_fetch` for the base error/status contrast and the
engine's `Engine::handle`/`HandleOutcome`/`socket::send_with` for the
response envelope. The client-policy matrix is closed as documentation;
the next mechanism is a longer chain or a concrete client-policy
design/run.

SCORE: -1096

## 2026-12-07 — finding 0425: proposed four-choice multi-hop multi-choice pad/route test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0425 adds
`findings/0425-four-choice-multi-hop-pad-route-test.md` and records the
four-choice/longer test named by 0424's next investigation:

- Topology: A chooses B/X1, B chooses C/X2, C chooses D/X3, and D
  chooses E/X4, with E the chosen leaf and X1–X4 non-chosen answerers.
  The chain is A->B->C->D->E. The test keeps A/B/C/D
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots all four
  pre-forward pads, sends one request, reads all four after `send`
  returns, then aborts. Expected choices are computed with `route` from
  the pre-forward pads and the contribution chain values: A's seed is
  A's own contribution (first), B's second, C's third, D's fourth.
  Fixed `RandomSource` values make the seeds reproducible; the pads/
  fixed sources should be chosen/verified so the expected choices are
  B at A, C at B, D at C, and E at D.
- Scenario 1 (four-choice Answered): A->B, B->C, C->D, D->E; E answers;
  X1–X4 answer but are not chosen. Response A/B/C/D/E with answer E;
  A/B/C/D chosen slots each gain exp(0.1); X1–X4 not contacted;
  chosen/other ratios ~exp(0.1), means ~1.0.
- Scenario 2 (four-choice Forwarded at the last choice): E has no
  neighbors/`None` resolver and returns `NoRoute`; X4 answers but is not
  chosen. E relays unanswered to D; D observes E `Forwarded` (1.0),
  relays to C; C observes D `Forwarded` (1.0); C relays to B; B observes
  C `Forwarded` (1.0); B relays to A; A observes B `Forwarded` (1.0).
  Response A/B/C/D/E with `answer: None` (E's contribution is present
  because E refused); X1–X4 not contacted; all chosen/other ratios ~1.0
  on the already normalized/floored pad.
- Scenario 3 (four-choice Failed at the last choice): E is dead; D's
  connect to E fails, so D observes `Failed` on E, penalizes E's slot by
  exp(-0.1), and writes the local A/B/C/D request back unanswered. C
  observes D `Forwarded` (1.0, not Failed); B observes C `Forwarded`
  (1.0); A observes B `Forwarded` (1.0). Response A/B/C/D with
  `answer: None`; E is not in the contributions because the connection
  failed; X1–X4 not contacted; D's ratio ~exp(-0.1), C/B/A's ~1.0. The
  asymmetry is the point: the failure is observed by D, the node that
  attempted the forward, while C/B/A only see forwarded unanswered
  responses. The Forwarded response includes E; the Failed response
  stops at D.
- Assertions: keep all four engine handles outside and read all four pads
  after `send` returns; each pad is 32 slots with the first two routing
  and the rest padding; assert the chosen/other ratio and the whole-pad
  mean at each choosing node, not the non-chosen slot's absolute pre-send
  value (normalization can rescale it); f32-relative tolerance; the 0416
  values are f64 derivations; the floor (0.01) should not bind in these
  one-hop-per-node cases (0407 covers floor/recovery); assert the
  response answer/contribution sequence and the absence of X1–X4. For
  Forwarded, the sequence is A/B/C/D/E with no answer; for Failed,
  A/B/C/D with no answer and no E. The 50ms sleep is not a readiness
  barrier. The test would prove the four choices, chosen-slot updates at
  A/B/C/D, non-chosen non-contact/non-multiplication, and the
  classification at the last choice plus the upstream `Forwarded`
  no-ops; it would not prove a longer chain with choices at every node
  (five or more), convergence/recovery (0407), pad persistence, client
  policy (0417/0419/0422/0424), or `Forwarded` propagation beyond the
  tested hops. It would not replace 0407/0420/0421/0423.
- Labels: Implemented for the per-node route/handle/observe/forward order,
  the one-/two-/three-choice current tests, and the absence of a
  four-choice multi-hop test; Documented intent for the route/floor/
  carrier comments; Proposed for the four-choice topology,
  fixed-source/expected-route control, four-engine
  snapshot/read-after-response pattern, and assertions (not present in
  the source repo); Inferred for the f32 tolerance, fixed-source
  reproducibility, the non-chosen non-multiplication/normalization
  rescaling, the expected-route computation, the last-choice failure
  being observed by D while A/B/C see `Forwarded`, the Forwarded
  response including E while Failed stops at D, and determinism with
  fixed sources; Unknown for whether to add the test, the exact
  pads/fixed sources, whether to assert only the first two slots or all
  32, whether to add a fifth choice/longer chain, `NoRoute` vs
  `TooManyHops` for the `Forwarded` case, and whether the source repo
  should adopt the pattern. No test/engine/server/client/database was
  run.

Change since 0424: no source head moved; 0425 documents the
four-choice/longer multi-hop/multi-choice pad/route test named by 0424's
next investigation as Proposed and does not supersede 0413/0416/0418/
0420/0421/0422/0423/0424. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after
this journal entry was `SCORE: -1115`, exit 1 by
design.

## Next investigation

Named next file/symbol: a concrete client-policy implementation/test run
for the proposed `decide`/`Action` design from 0424, using
`oag_api::transfer::fetch_and_verify`/`TransferError`/`peer_fetch` for
the base error/status contrast and the engine's
`Engine::handle`/`HandleOutcome`/`socket::send_with` for the response
envelope. The second mechanism is a fifth-choice or longer multi-hop
multi-choice pad/route test, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe`. The four-choice
design is closed as documentation; the next mechanism is the
client-policy implementation/test run or a longer chain.

SCORE: -1115

## 2026-12-07 — finding 0426: concrete client-policy test harness and scoped no-policy search

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0426 adds
`findings/0426-client-policy-test-harness-and-no-policy-search.md` and
records the concrete client-policy harness and scoped no-policy search
named by 0425's next investigation:

- Scoped search (source inspection, not a test): base
  `git grep -n -i -E 'retry|backoff|fallback|max_attempts|attempts|decide'
  -- crates/oag-api/src/transfer.rs crates/oag-cli/src/commands.rs`
  returns only `transfer.rs:516`, the `relay_fetch` comment "the caller
  decides what error that becomes" (a server-side relay/Error-choice
  seam, not a client retry/fallback policy). Base CLI
  `git grep -n -i -E 'retry|backoff|fallback' -- crates/oag-cli/src`
  returns only `config.rs:71`, an unrelated semantic-search "runtime
  fallback" comment. `peer_fetch` call sites are `commands.rs:91` and
  `main.rs:722`; no retry/fallback loop. Imagination
  `git grep -n -i -E 'retry|backoff|fallback|decide|policycontext|action'
  -- crates/oag-imagination/src crates/oag-imagination/examples` returns
  only comments: `engine.rs:237-249` (pad floor/recovery "per decision")
  and `source.rs:73,96` (hardware label/device fallback; not a client
  policy). No `decide`/`Action`/`PolicyContext`/retry loop. The
  `send`/`send_with` call sites (`integration.rs:62,125`;
  `socket.rs:705,786,826,963,984,1022,1077,1101,1132`) are tests/gather
  calls. Within `socket.rs`, the production engine-message wrappers are
  `send`/`send_with` (`:106-123`), which return the request without
  inspecting `answer`; other carriers/transports exist (0401/0408), but
  none adds a client policy in the inspected paths. This is scoped to
  the base transfer/CLI and imagination engine/example paths, not every
  external caller.
- Proposed concrete harness (test-only, not a source change):
  `policy.rs` (pure `Action`/`PolicyContext`/`decide`, no I/O/clock/
  globals); `stub_transport.rs` (queued `Outcome`/`TransportError`
  sequence, records origins/addresses, no network); `policy_loop.rs`
  (test-only loop consuming `decide`, calling the next origin for
  `RetryOrigin`/`Fallback`, stopping on `Report`/`Abort`/`Escalate`, and
  tracking whether the success side effect would run);
  `unit_matrix.rs` (table-driven pure `decide` tests; the 0424 matrix
  plus zero/one/many origins, max_attempts 0/1/many, deadline exceeded,
  allow_fallback false, each refusal reason, answered/transport split,
  same-origin vs next-origin); `stub_integration.rs` (action sequence,
  fallback to a different origin, no success side effect on refusal or
  transport error, stop at max attempts/deadline, refusal vs transport
  distinction); `compat.rs` (old `send_with` still returns
  `Ok(Request)` with `answer: None` for an unanswered response; typed
  path additive); and `base_contrast.rs` (`peer_fetch` with a fresh
  `--out` and a failing/missing server asserts `--out` is not created
  and no success print; a success case asserts `--out` is written after
  `fetch_and_verify` succeeds; a pre-existing `--out` would remain, and
  the direct `std::fs::write` is not atomic, so the test asserts the
  current write-only-after-success boundary, not atomic replacement).
  The harness can be a separate test-only crate/module; the source repos
  are read-only. The run plan is the project's test runner in the
  test-only crate/module; the pure tests are deterministic, the stub
  tests avoid the network, and the base contrast test would use the real
  base client/CLI or a transport double. None of this is run.
- Compact matrix: pure `decide` for `Answered`, `NoRoute` with/without
  another origin, `TooManyHops` same/different path,
  `ForwardFailed` Connect vs Write/Read/NotARequest with/without
  another origin, `Relayed` inner reason, `Timeout` with/without a
  retry budget, `Internal`, and `Err(TransportError)` with retries
  remaining/exhausted; stub-loop tests for fallback, transport retry,
  stop at the limit, `Answered` exactly-once success side effect, and
  refusal-vs-transport; compatibility old `send_with`; base contrast
  failing/successful `peer_fetch`. If `decide` takes only `Outcome`, the
  loop maps `Err(TransportError)` to a transport action before calling
  it; the transport rows use the loop/result boundary, not the pure
  `Outcome` function. The matrix is a proposal; it does not assert that
  any test exists or passes. The 0414/0415/0417 tests currently assert
  `answer: None`/contributions; a typed client/policy would add reason
  assertions. The 0420/0421/0423/0425 pad/route tests are server/pad
  tests and do not exercise this policy.
- Durable/rejected: the engine client returns `Ok(Request)` with
  `answer: None` and no reason; no retry/fallback policy; the
  `DreamLog` is answered-only; a transport error is `Err` while a
  server-side forward failure is `Ok` + `None` because the server writes
  the local request back. The base `peer_fetch` writes `--out` only after
  `fetch_and_verify` succeeds; a failure does not create/overwrite
  `--out` and does not print success (the direct write can be partial;
  a pre-existing `--out` remains). The harness would not change source
  behavior; pure tests are deterministic and stub tests do not prove the
  real wire/envelope; a separate wire-level integration test would be
  needed. If a policy is adopted, the success side effect should be
  after `Answered`; refusals/transport errors should not
  write/commit/record; fallback should use a different origin; transport
  errors may retry with backoff/max attempts; a refusal should not be
  silently retried on the same path.
- Labels: Implemented for the scoped search results (no retry/fallback/
  decision loop in the relevant base transfer/CLI or imagination
  engine/example paths; only unrelated comments) and the current
  answer/`send_with`/`forward_and_observe`/`handle` behavior, internal
  `HandleOutcome`/carrier classifications, base `peer_fetch`
  write-only-after-success/direct `std::fs::write`/no retry/fallback,
  base `TransferError`/status/`fetch_and_verify`/non-success `Internal`
  behavior, answered-only `DreamLog`, and the absence of an engine client
  policy or typed outcome in the inspected source; Documented intent for
  the base spec/client-writes-after-checks, the `relay_fetch` "caller
  decides" comment, and the 0422/0424 designs; Inferred for the pure
  policy/testability, the action-loop/stub sufficiency, the higher-level
  registry/router need for fallback, the write-after-success boundary,
  the base taxonomy being partial because non-success becomes
  `Internal`, and the stub tests not proving the real wire/envelope;
  Proposed for the harness layout (`policy.rs`, `stub_transport.rs`,
  `policy_loop.rs`, `unit_matrix.rs`, `stub_integration.rs`,
  `compat.rs`, `base_contrast.rs`), the compact matrix, the test-only
  crate/module choice, the run plan, and the additive
  `send_typed`/policy wiring; Unknown for whether the harness/source
  should adopt the policy, the exact crate/module location, the exact
  action taxonomy and whether retry/fallback is desired, the
  origin/neighbor registry/router design, the policy's location (client
  vs higher-level router), the `Timeout`/deadline scope, how a base
  typed refusal would be surfaced from the current `Internal`/status
  path, durable refusal logging/bounds, adoption by the source repo, and
  interoperation with old `send_with` clients. No source change; no
  resolver/network/transfer/test/server/client run.

Change since 0425: no source head moved; 0426 documents the concrete
client-policy test harness and scoped no-policy search named by 0425's
next investigation as Proposed and does not supersede 0414/0415/0417/
0419/0420/0421/0422/0423/0424/0425. The source repository is not
modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was
`SCORE: -1114`, exit 1 by design.

## Next investigation

Named next file/symbol: a fifth-choice or longer multi-hop/multi-choice
pad/route test, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe`. The second mechanism is
a concrete client-policy implementation if the source team adopts the
proposed harness, using the test-only `decide`/`Action`/stub transport
and the base `peer_fetch` contrast. The harness/no-policy search is
closed as documentation; the next mechanism is a longer chain or an
adopted client-policy implementation.

SCORE: -1114

## 2026-12-07 — finding 0427: five-choice / middle-choice multi-hop pad/route test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0427 adds
`findings/0427-five-choice-middle-choice-pad-route-test.md` and records
the five-choice/middle-choice test named by 0426's next investigation:

- The five-choice topology: A chooses B/X1, B chooses C/X2, C chooses
  D/X3, D chooses E/X4, and E chooses F/X5, with F the leaf and X1–X5
  non-chosen answerers. There are five choice points A–E. The pads at
  A–E are independent 32-slot pads; the first two slots are routing
  and the rest normalization padding. The test keeps the relevant
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, and E's fifth. Fixed `RandomSource` values or
  the real source can be used; the test should not assume the first
  neighbor is chosen, and the pads/fixed sources should be chosen/verified
  so the expected choices are B at A, C at B, D at C, E at D, and F at
  E.
- Base five-choice scenarios (the 0425 pattern extended by E->F):
  Answered — A->B, B->C, C->D, D->E, E->F; F answers; X1–X5 answer
  but are not chosen; response A/B/C/D/E/F with answer F; A–E chosen
  slots gain exp(0.1); X1–X5 not contacted; chosen/other ratios
  ~exp(0.1), means ~1.0. Forwarded at the last choice — F has no
  neighbors/`None` resolver and returns `NoRoute`; E observes F
  `Forwarded` (1.0), relays to D; D observes E `Forwarded`; C/B/A
  observe `Forwarded`; response A/B/C/D/E/F with no answer (F's
  contribution is present because F refused); X1–X5 not contacted; all
  chosen/other ratios ~1.0. Failed at the last choice — F is dead;
  E's connect to F fails, so E observes `Failed` on F and applies
  exp(-0.1) to F's slot; E writes the local A/B/C/D/E request back
  unanswered; D observes E `Forwarded` (1.0, not `Failed`); C/B/A
  observe `Forwarded`; response A/B/C/D/E with no answer; F is not in
  the contributions; X1–X5 not contacted; E's ratio ~exp(-0.1),
  D/C/B/A ~1.0. The asymmetry: the last choice observes the failed
  connect, the upstream nodes see `Forwarded`, and the Failed response
  stops at the last choice, unlike Forwarded where the refuser is
  present.
- New gap — middle-choice Failed at D: D's chosen neighbor E is a dead
  forwarder (bind-then-drop), not the leaf F; E's intended chosen leaf
  F is not started. The expected choices are B at A, C at B, D at C,
  and E at D; D's computed choice must be E, not X4. D's connect to E
  fails, so D observes `Failed` on E and applies exp(-0.1) to E's slot;
  D writes the local A/B/C/D request back unanswered. C observes D
  `Forwarded` (1.0, not `Failed`); B and A observe `Forwarded`. The
  response is A/B/C/D with `answer: None`; E and F are not in the
  contributions because D's connect to E failed; X1–X4 are not
  contacted; X5 is not contacted because E is never reached. D's
  chosen/other ratio is ~exp(-0.1); C/B/A's are ~1.0. The failure is
  observed by D, a non-final choice, while C/B/A only see `Forwarded`;
  the Failed response stops at D, before E/F. This closes the
  distinction between "the last choice saw a failed forward" and
  "some choice in the chain saw a failed forward and stopped the chain
  there," and it proves a dead forwarder is not treated like a leaf
  refusal (a leaf refusal includes the refusing node and stops there).
- Companion middle-choice Forwarded: D's chosen E is a live leaf with
  no neighbors/`None` resolver, so E returns `NoRoute`; E relays
  unanswered to D; D observes E `Forwarded` (1.0, effectively
  unchanged on the already normalized/floored pad); D relays to C; C
  observes D `Forwarded` (1.0); C relays to B; B observes C
  `Forwarded` (1.0); B relays to A; A observes B `Forwarded` (1.0).
  The response is A/B/C/D/E with no answer (E's contribution is
  present because E responded); F/X5 are not in the contributions;
  X1–X4 are not contacted; D/C/B/A's chosen/other ratios are ~1.0.
  This proves the `Forwarded` classification at D, a non-final choice,
  with the response stopping at E (the refuser) rather than at a leaf
  F.
- Assertions: for the middle-choice Failed case, keep the A/B/C/D
  `Arc<Mutex<Engine>>` clones outside `serve_on` (E is dead, so there
  is no E engine); snapshot the four pre-forward pads; after `send`
  returns, read all four; then abort. For the middle-choice Forwarded
  case, keep A/B/C/D/E clones outside (E is alive); snapshot all five
  pre-forward pads; read after `send` returns; then abort. Each pad is
  32 slots; the first two are routing and the rest padding; assert the
  chosen/other ratio and the whole-pad mean at each choosing node, not
  the non-chosen slot's absolute pre-send value (normalization can
  rescale it). Use f32-relative tolerance (0416's values are f64
  derivations and the code stores f32). The `Answered`/`Failed` ratios
  are exp(0.1)/exp(-0.1); the `Forwarded` case is ~1.0 on an already
  normalized/floored pad; the floor (0.01) should not bind in these
  one-hop-per-node cases, and floor/recovery belongs to 0407. Assert
  the response answer, the contribution sequence, and the absence of
  X1–X5 and unreachable targets: Answered A/B/C/D/E/F answer F;
  last-choice Forwarded A/B/C/D/E/F no answer; last-choice Failed
  A/B/C/D/E no answer and no F; middle-choice Failed A/B/C/D no answer
  and no E/F; middle-choice Forwarded A/B/C/D/E no answer and no F/X5.
  The existing 50ms sleep is not a readiness barrier; the source has no
  readiness API in the inspected path; note the flakiness risk.
- What it proves/doesn't: the base scenarios prove the five choices,
  the chosen-slot updates at A–E, the non-chosen
  non-contact/non-multiplication, and the last-choice classification
  plus the upstream `Forwarded` no-ops. The middle-choice scenarios
  prove the `Failed`/`Forwarded` classification at a non-final choice
  and the contribution sequence stopping at D (Failed, before E/F) or
  at E (Forwarded, with E present and F absent). They would not prove a
  longer chain with a choice at every node (six or more), the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops; they would not replace 0407's unit tests/convergence
  or 0420/0421/0423/0425's one-/two-/three-/four-choice scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-/two-/three-/
  four-choice current tests, and the absence of a five-choice or
  middle-choice multi-hop test; Documented intent for the
  `route`/`observe_hop`/`forward_and_observe` comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal; Proposed for the five-choice topology, the
  fixed-source/expected-route control, the five-/four-engine
  snapshot/read-after-response pattern, the base and middle-choice
  scenarios, and the assertions (none present in the source repo; the
  source repo is not modified); Inferred for the f32 tolerance and
  exact stored last-bit differences, fixed-source reproducibility, the
  non-chosen non-multiplication/normalization rescaling, the
  expected-route computation, the middle-choice failure being observed
  by D while C/B/A see `Forwarded`, the Failed response stopping at D
  (no E/F) while the middle-choice Forwarded response includes E but
  not F, and determinism with fixed sources; Unknown for whether to add
  the test, the exact pads/fixed sources, whether to assert only the
  first two slots or all 32, whether to add a sixth choice or a longer
  chain, whether the `Forwarded` scenario should use `NoRoute` or
  `TooManyHops`, whether the middle-choice Forwarded case should use a
  live leaf with no neighbors/None or a `TooManyHops` at a leaf, and
  whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0426: no source head moved; 0427 documents the
five-choice/middle-choice multi-hop/multi-choice pad/route test named by
0426's next investigation as Proposed and does not supersede 0413/
0416/0418/0420/0421/0422/0423/0424/0425/0426. The source repository
is not modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was
`SCORE: -1133`, exit 1 by design.

## Next investigation

Named next file/symbol: a sixth-choice or longer chain with a
middle-choice classification, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe`. The second
mechanism is a concrete client-policy implementation if the source team
adopts the proposed 0426 harness, using the test-only
`decide`/`Action`/stub transport and the base `peer_fetch` contrast.
The five-choice/middle-choice design is closed as documentation; the
next mechanism is a longer chain or an adopted client-policy
implementation.

SCORE: -1133

## 2026-12-07 — finding 0428: six-choice / middle-choice multi-hop pad/route test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0428 adds
`findings/0428-six-choice-middle-choice-pad-route-test.md` and records
the six-choice/middle-choice test named by 0427's next investigation:

- The six-choice topology: A chooses B/X1, B C/X2, C D/X3, D E/X4, E
  F/X5, and F G/X6, with G the leaf and X1–X6 non-chosen answerers.
  There are six choice points A–F. The pads at A–F are independent
  32-slot pads; the first two slots are routing and the rest
  normalization padding. The test keeps the relevant
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, E's fifth, and F's sixth. Fixed
  `RandomSource` values or the real source can be used; the test should
  not assume the first neighbor is chosen, and the pads/fixed sources
  should be chosen/verified so the expected choices are B at A, C at
  B, D at C, E at D, F at E, and G at F. In the middle-choice Failed
  at C, C's computed choice must be D, not X3; in the middle-choice
  Forwarded at E, E's computed choice must be F, not X5. If `route`
  says X3 or X5, the pad/fixed source is wrong and the case would not
  test the chosen-path classification.
- Base six-choice scenarios (the 0427 pattern extended by one choice):
  Answered — A->B, B->C, C->D, D->E, E->F, F->G; G answers; X1–X6
  answer but are not chosen; response A/B/C/D/E/F/G with answer G;
  A–F chosen slots gain exp(0.1); X1–X6 not contacted; chosen/other
  ratios ~exp(0.1), means ~1.0. Forwarded at the last choice — G has
  no neighbors/`None` resolver and returns `NoRoute`; F observes G
  `Forwarded` (1.0), relays to E; E observes F `Forwarded`; D/C/B/A
  observe `Forwarded`; response A/B/C/D/E/F/G with no answer (G's
  contribution is present because G refused); X1–X6 not contacted;
  all chosen/other ratios ~1.0. Failed at the last choice — G is dead;
  F's connect to G fails, so F observes `Failed` on G and applies
  exp(-0.1) to G's slot; F writes the local A/B/C/D/E/F request back
  unanswered; E observes F `Forwarded` (1.0, not `Failed`); D/C/B/A
  observe `Forwarded`; response A/B/C/D/E/F with no answer; G is not
  in the contributions; X1–X6 not contacted; F's ratio ~exp(-0.1),
  E/D/C/B/A ~1.0. The asymmetry: the last choice observes the failed
  connect, the upstream nodes see `Forwarded`, and the Failed response
  stops at F, unlike Forwarded where the refuser G is present.
- New gap — middle-choice Failed at C: C's chosen D is a dead
  forwarder (bind-then-drop); D's intended E is not started, and
  E/F/G are not reached. The expected choices are B at A, C at B, and
  D at C; C's computed choice must be D, not X3. C's connect to D
  fails, so C observes `Failed` on D and applies exp(-0.1) to D's
  slot; C writes the local A/B/C request back unanswered. B observes C
  `Forwarded` (1.0, not `Failed`); A observes B `Forwarded` (1.0).
  The response is A/B/C with `answer: None`; D/E/F/G are not in the
  contributions because C's connect to D failed; X1–X2 are not
  contacted; X3 is not contacted; X4–X6 are not contacted because
  D/E/F/G are not reached. C's chosen/other ratio is ~exp(-0.1);
  B/A's are ~1.0. The failure is observed by C, the third choice, two
  hops before the last, while B/A only see `Forwarded`; the Failed
  response stops at C, before D. This is the six-choice counterpart of
  0427's middle-choice Failed at D and of 0415's unreachable-next-hop
  test; it would prove the `Failed` classification at a non-final
  choice not D, the chosen-slot penalty at C, the upstream
  `Forwarded` no-ops, the contribution sequence stopping at C, and the
  non-chosen non-contact/non-multiplication. It would not prove a
  seventh-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops.
- Companion middle-choice Forwarded at E: E chooses F; F is a live
  leaf with no neighbors/`None` resolver, so F returns `NoRoute`; E
  observes F `Forwarded` (1.0); D observes E `Forwarded` (1.0); C/B/A
  observe `Forwarded` (1.0). The response is A/B/C/D/E/F with no
  answer (F's contribution is present because F responded); G/X6 are
  not in the contributions; X1–X5 are not contacted; F is the refuser
  and is in the contributions; G/X6 are not started; E/D/C/B/A's
  chosen/other ratios are ~1.0. This proves the `Forwarded`
  classification at E, a genuine forwarder whose chosen leaf F refuses,
  with the response stopping at F (the refuser) rather than at the
  leaf G. It distinguishes a live forwarder's downstream refusal from
  a dead forwarder's failed connect. It would not prove a
  seventh-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops.
- Assertions: for the middle-choice Failed at C, keep the A/B/C
  `Arc<Mutex<Engine>>` clones outside `serve_on` (D is dead, so there
  is no D engine); snapshot the three pre-forward pads; after `send`
  returns, read all three; then abort. For the middle-choice Forwarded
  at E, keep the A–E `Arc<Mutex<Engine>>` clones outside (F is a live
  leaf, so its engine must remain alive to answer/refuse, but F's pad
  has no neighbors and is not a routing pad; it is not asserted);
  snapshot the five pre-forward pads A–E; read after `send` returns;
  then abort. For the base six-choice cases, keep A–F clones outside
  for the Answered/Failed-last-choice cases and snapshot A–F; for the
  last-choice Forwarded, G is alive and its pad can be snapshotted
  too, but G's chosen slot is the `Forwarded` no-op; the key
  assertions are A–F. Each pad is 32 slots; the first two are routing
  and the rest padding; assert the chosen/other ratio and the whole-pad
  mean at each choosing node, not the non-chosen slot's absolute
  pre-send value (normalization can rescale it). Use f32-relative
  tolerance (0416's values are f64 derivations and the code stores
  f32). The `Answered`/`Failed` ratios are exp(0.1)/exp(-0.1); the
  `Forwarded` case is ~1.0 on an already normalized/floored pad; the
  floor (0.01) should not bind in these one-hop-per-node cases, and
  floor/recovery belongs to 0407. Assert the response answer, the
  contribution sequence, and the absence of X1–X6 and unreachable
  targets: Answered A/B/C/D/E/F/G answer G; last-choice Forwarded
  A/B/C/D/E/F/G no answer; last-choice Failed A/B/C/D/E/F no answer
  and no G; middle-choice Failed at C A/B/C no answer and no D/E/F/G;
  middle-choice Forwarded at E A/B/C/D/E/F no answer and no G/X6. The
  existing 50ms sleep is not a readiness barrier; the source has no
  readiness API in the inspected path; note the flakiness risk.
- What it proves/doesn't: the base six-choice scenarios prove the six
  choices, the chosen-slot updates at A–F, the non-chosen
  non-contact/non-multiplication, and the last-choice classification
  plus the upstream `Forwarded` no-ops. The middle-choice Failed at C
  proves the `Failed` classification at the third choice, two hops
  before the last, with the response stopping at C (no D/E/F/G). The
  middle-choice Forwarded at E proves the `Forwarded` classification
  at a genuine forwarder with the response stopping at F (the refuser),
  with F present and G absent. They would not prove a seventh-choice
  or longer chain, the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  `Forwarded` propagation beyond the tested hops; they would not
  replace 0407's unit tests/convergence or 0420/0421/0423/0425/0427's
  one-/two-/three-/four-/five-choice scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-/two-/
  three-/four-/five-choice current tests, and the absence of a
  six-choice or middle-choice-at-C/E multi-hop test; Documented intent
  for the `route`/`observe_hop`/`forward_and_observe` comments about
  weighted preference, the floor/exploration guarantee, and the carrier
  being the only learning signal; Proposed for the six-choice topology,
  the fixed-source/expected-route control, the six-engine (or
  three-engine for the middle-choice Failed at C, or five-engine for
  the middle-choice Forwarded at E) snapshot/read-after-response
  pattern, the base scenarios, the middle-choice Failed at C and
  Forwarded at E, and the assertions (none present in the source repo;
  the source repo is not modified); Inferred for the f32 tolerance and
  exact stored last-bit differences, fixed-source reproducibility, the
  non-chosen non-multiplication/normalization rescaling, the
  expected-route computation, the middle-choice Failed at C being
  observed by C while B/A see `Forwarded`, the Failed response stopping
  at C (no D/E/F/G) while the middle-choice Forwarded at E includes F
  but not G, and determinism with fixed sources; Unknown for whether to
  add the test, the exact pads/fixed sources, whether to assert only
  the first two slots or all 32, whether to add a seventh choice or a
  longer chain, whether the `Forwarded` scenario should use `NoRoute`
  or `TooManyHops`, whether the middle-choice Forwarded at E should use
  a live leaf with no neighbors/None or a `TooManyHops` at a leaf, and
  whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0427: no source head moved; 0428 documents the
six-choice/middle-choice multi-hop/multi-choice pad/route test named by
0427's next investigation as Proposed and does not supersede 0413/
0416/0418/0420/0421/0422/0423/0424/0425/0426/0427. The source
repository is not modified; no test/engine/server/client/database was
run. The `goal-check.sh` run after this journal entry was
`SCORE: -1152`, exit 1 by design.

## Next investigation

Named next file/symbol: a seventh-choice or longer chain with a
middle-choice classification, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe`. The second
mechanism is a concrete client-policy implementation if the source team
adopts the proposed 0426 harness, using the test-only
`decide`/`Action`/stub transport and the base `peer_fetch` contrast.
The six-choice/middle-choice design is closed as documentation; the
next mechanism is a longer chain or an adopted client-policy
implementation.

SCORE: -1152

## 2026-12-07 — finding 0429: seven-choice / early-middle-choice and non-chosen forwarder-subtree test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0429 adds
`findings/0429-seven-choice-early-middle-and-forwarder-subtree-test.md`
and records the seven-choice/early-middle-choice and non-chosen
forwarder-subtree test named by 0428's next investigation:

- The seven-choice topology: A chooses B/X1, B C/X2, C D/X3, D E/X4,
  E F/X5, F G/X6, and G H/X7, with H the leaf and X1–X7 non-chosen
  answerers. There are seven choice points A–G. The pads at A–G are
  independent 32-slot pads; the first two slots are routing and the
  rest normalization padding. The test keeps the relevant
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, E's fifth, F's sixth, and G's seventh. Fixed
  `RandomSource` values or the real source can be used; the test should
  not assume the first neighbor is chosen, and the pads/fixed sources
  should be chosen/verified so the expected choices are B at A, C at
  B, D at C, E at D, F at E, G at F, and H at G. In the
  middle-choice Failed at B, B's computed choice must be C, not X2; in
  the non-chosen forwarder subtree at C, C's computed choice must be
  D, not X3. If `route` says X2 or X3, the pad/fixed source is wrong
  and the case would not test the chosen-path classification or the
  subtree pruning.
- Base seven-choice scenarios (the 0428 pattern extended by one
  choice): Answered — A->B, B->C, C->D, D->E, E->F, F->G, G->H; H
  answers; X1–X7 answer but are not chosen; response A/B/C/D/E/F/G/H
  with answer H; A–G chosen slots gain exp(0.1); X1–X7 not contacted;
  chosen/other ratios ~exp(0.1), means ~1.0. Forwarded at the last
  choice — H has no neighbors/`None` resolver and returns `NoRoute`;
  G observes H `Forwarded` (1.0), relays to F; F observes G
  `Forwarded`; E/D/C/B/A observe `Forwarded`; response
  A/B/C/D/E/F/G/H with no answer (H's contribution is present because
  H refused); X1–X7 not contacted; all chosen/other ratios ~1.0.
  Failed at the last choice — H is dead; G's connect to H fails, so G
  observes `Failed` on H and applies exp(-0.1) to H's slot; G writes
  the local A/B/C/D/E/F/G request back unanswered; F observes G
  `Forwarded` (1.0, not `Failed`); E/D/C/B/A observe `Forwarded`;
  response A/B/C/D/E/F/G with no answer; H is not in the
  contributions; X1–X7 not contacted; G's ratio ~exp(-0.1),
  F/E/D/C/B/A ~1.0. The asymmetry: the last choice observes the
  failed connect, the upstream nodes see `Forwarded`, and the Failed
  response stops at G, unlike Forwarded where the refuser H is present.
- New primary — middle-choice Failed at B: B's chosen C is a dead
  forwarder (bind-then-drop); C's intended D is not started, and
  D/E/F/G/H are not reached. The expected choices are B at A and C at
  B; B's computed choice must be C, not X2. B's connect to C fails,
  so B observes `Failed` on C and applies exp(-0.1) to C's slot; B
  writes the local A/B request back unanswered. A observes B
  `Forwarded` (1.0, not `Failed`). The response is A/B with
  `answer: None`; C/D/E/F/G/H are not in the contributions because
  B's connect to C failed; X1 is not contacted; X2 is not contacted;
  X3–X7 are not contacted because C/D/E/F/G/H are not reached. B's
  chosen/other ratio is ~exp(-0.1); A's is ~1.0. The failure is
  observed by B, the second choice, while A only sees `Forwarded`; the
  Failed response stops at B, before C. This is the seven-choice
  counterpart of 0428's middle-choice Failed at C and of 0415's
  unreachable-next-hop test; it would prove the `Failed` classification
  at the second choice, the chosen-slot penalty at B, the upstream
  `Forwarded` no-op, the contribution sequence stopping at B, and the
  non-chosen non-contact/non-multiplication. It would not prove an
  eighth-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops.
- New secondary — non-chosen forwarder subtree at C: C's chosen D is
  the live forwarder along the chosen path to E/F/G/H; C's non-chosen
  X3 is a forwarder to an answerer Z (Z answers). C's computed choice
  must be D, not X3. The chosen path A/B/C/D/E/F/G/H is active; H
  answers. X3/Z are viable alternatives but are not chosen; they must
  not appear in the contributions or be contacted. C's chosen/other
  ratio is ~exp(0.1) after D is `Answered`; the upstream A/B
  chosen/other ratios are ~exp(0.1). The response is
  A/B/C/D/E/F/G/H with answer H; X3/Z are not in the contributions
  and are not contacted. This proves the route choice prunes a viable
  forwarder subtree, not just a non-chosen leaf: C chose D over X3,
  the chosen path reached H, and X3/Z was never contacted. It would not
  prove an eighth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested hops.
- Assertions: for the middle-choice Failed at B, keep the A/B
  `Arc<Mutex<Engine>>` clones outside `serve_on` (C is dead, so there
  is no C engine); snapshot the two pre-forward pads; after `send`
  returns, read both; then abort. The response is A/B with no answer;
  C/D/E/F/G/H are absent; X1–X7 are absent. B's ratio ~exp(-0.1); A
  ~1.0. For the non-chosen forwarder subtree at C, keep the chosen-path
  engines A–H outside; X3/Z are served but not contacted. If their
  pads are asserted, keep their clones outside too, but the core
  assertion is the absence of X3/Z from the contributions and the
  presence of the chosen path. Snapshot the chosen-path pre-forward
  pads A–H; read after `send` returns; then abort. The response is
  A/B/C/D/E/F/G/H with answer H; no X3/Z; C's chosen/other ~exp(0.1);
  upstream A/B ~exp(0.1). The test must assert the expected choice at
  C is D, not X3. For the base seven-choice cases, keep A–G clones
  outside for the Answered/Failed-last-choice cases and snapshot A–G;
  for the last-choice Forwarded, H is alive and its pad can be
  snapshotted too, but H's chosen slot is the `Forwarded` no-op; the
  key assertions are A–G. Each pad is 32 slots; the first two are
  routing and the rest padding; assert the chosen/other ratio and the
  whole-pad mean at each choosing node, not the non-chosen slot's
  absolute pre-send value (normalization can rescale it). Use
  f32-relative tolerance (0416's values are f64 derivations and the
  code stores f32). The `Answered`/`Failed` ratios are
  exp(0.1)/exp(-0.1); the `Forwarded` case is ~1.0 on an already
  normalized/floored pad; the floor (0.01) should not bind in these
  one-hop-per-node cases, and floor/recovery belongs to 0407. Assert
  the response answer, the contribution sequence, and the absence of
  X1–X7 and unreachable targets: Answered A/B/C/D/E/F/G/H answer H;
  last-choice Forwarded A/B/C/D/E/F/G/H no answer; last-choice Failed
  A/B/C/D/E/F/G no answer and no H; middle-choice Failed at B A/B no
  answer and no C/D/E/F/G/H; non-chosen forwarder subtree
  A/B/C/D/E/F/G/H answer H and no X3/Z. The existing 50ms sleep is
  not a readiness barrier; the source has no readiness API in the
  inspected path; note the flakiness risk.
- What it proves/doesn't: the seven-choice Answered proves the seven
  choices and the chosen-slot updates at A–G; the last-choice
  Failed/Forwarded prove the last-choice classification and the upstream
  `Forwarded` no-ops; the middle-choice Failed at B proves the
  `Failed` classification at the second choice, with the response
  stopping at B (no C/D/E/F/G/H); the non-chosen forwarder subtree at
  C proves the route choice prunes a viable forwarder subtree (X3/Z
  absent) while the chosen path is present. They would not prove an
  eighth-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops; they would
  not replace 0407's unit tests/convergence or 0420/0421/0423/0425/
  0427/0428's one-/two-/three-/four-/five-/six-choice scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-neighbor
  current tests, and the absence of a seventh-choice,
  early-middle-choice (B), or non-chosen forwarder-subtree multi-hop
  test; the one-/two-/three-/four-/five-/six-choice designs are
  Proposed, not current source tests. Documented intent for the
  `route`/`observe_hop`/`forward_and_observe` comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal. Proposed for the seven-choice topology,
  the fixed-source/expected-route control, the seven-engine (or
  two-engine for the middle-choice Failed at B, or seven-plus-two-engine
  for the non-chosen forwarder subtree) snapshot/read-after-response
  pattern, the base scenarios, the middle-choice Failed at B, the
  non-chosen forwarder subtree, and the assertions (none present in
  the source repo; the source repo is not modified). Inferred for the
  f32 tolerance and exact stored last-bit differences, fixed-source
  reproducibility, the non-chosen non-multiplication/normalization
  rescaling, the expected-route computation, the middle-choice Failed
  at B being observed by B while A sees `Forwarded`, the Failed
  response stopping at B (no C/D/E/F/G/H), the non-chosen forwarder
  X3/Z being absent while the chosen path is present, and determinism
  with fixed sources. Unknown for whether to add the test, the exact
  pads/fixed sources, whether to assert only the first two slots or
  all 32, whether to add an eighth choice or a longer chain, whether
  the `Forwarded` scenario should use `NoRoute` or `TooManyHops`,
  whether the non-chosen forwarder subtree should use a live answerer
  Z or a dead leaf, and whether the source repo should adopt the
  pattern. No test/engine/server/client/database was run.

Change since 0428: no source head moved; 0429 documents the
seventh-choice/early-middle-choice and non-chosen forwarder-subtree
multi-hop/multi-choice pad/route test named by 0428's next investigation
as Proposed and does not supersede 0413/0416/0418/0420/0421/0422/
0423/0424/0425/0426/0427/0428. The source repository is not modified;
no test/engine/server/client/database was run. The `goal-check.sh` run
after this journal entry was `SCORE: -1171`, exit 1
by design.

## Next investigation

Named next file/symbol: an eighth-choice or longer chain with an even
earlier middle-choice classification, a non-chosen forwarder subtree at
another position, or a client-policy implementation if the source team
adopts the proposed 0426 harness, using `Engine::route`/`Engine::
handle`/`Engine::observe_hop` and `socket::forward_and_observe` for
the chain cases and the test-only `decide`/`Action`/stub transport for
the policy case. The seventh-choice/early-middle-choice and
non-chosen forwarder-subtree design is closed as documentation; the
next mechanism is a longer chain, another pruning position, or an
adopted client-policy implementation.

SCORE: -1171

## 2026-12-07 — finding 0430: eighth-choice / origin-B forwarder-subtree test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0430 adds
`findings/0430-eighth-choice-origin-b-forwarder-subtree-test.md` and
records the eighth-choice/origin-B pruning test named by 0429's next
investigation:

- The eight-choice topology: A chooses B/X1, B C/X2, C D/X3, D E/X4,
  E F/X5, F G/X6, G H/X7, and H I/X8, with I the leaf and X1–X8
  non-chosen answerers. There are eight choice points A–H. The pads at
  A–H are independent 32-slot pads; the first two slots are routing
  and the rest normalization padding. The test keeps the relevant
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, E's fifth, F's sixth, G's seventh, and H's
  eighth. Fixed `RandomSource` values or the real source can be used;
  the test should not assume the first neighbor is chosen, and the
  pads/fixed sources should be chosen/verified so the expected choices
  are B at A, C at B, D at C, E at D, F at E, G at F, H at G, and I
  at H. In the pruning case, A's computed choice must be B, not X1;
  B's computed choice must be C, not X2. If `route` says X1 or X2, the
  pad/fixed source is wrong and the case would not test the pruning.
- Base eight-choice scenarios (the 0429 pattern extended by one
  choice): Answered — A->B, B->C, C->D, D->E, E->F, F->G, G->H,
  H->I; I answers; X1–X8 answer but are not chosen; response
  A/B/C/D/E/F/G/H/I with answer I; A–H chosen slots gain exp(0.1);
  X1–X8 not contacted; chosen/other ratios ~exp(0.1), means ~1.0.
  Forwarded at the last choice — I has no neighbors/`None` resolver
  and returns `NoRoute`; H observes I `Forwarded` (1.0), relays to G;
  G observes H `Forwarded`; F/E/D/C/B/A observe `Forwarded`; response
  A/B/C/D/E/F/G/H/I with no answer (I's contribution is present
  because I refused); X1–X8 not contacted; all chosen/other ratios
  ~1.0. Failed at the last choice — I is dead; H's connect to I fails,
  so H observes `Failed` on I and applies exp(-0.1) to I's slot; H
  writes the local A/B/C/D/E/F/G/H request back unanswered; G observes
  H `Forwarded` (1.0, not `Failed`); F/E/D/C/B/A observe `Forwarded`;
  response A/B/C/D/E/F/G/H with no answer; I is not in the
  contributions; X1–X8 not contacted; H's ratio ~exp(-0.1),
  G/F/E/D/C/B/A ~1.0. The asymmetry: the last choice observes the
  failed connect, the upstream nodes see `Forwarded`, and the Failed
  response stops at H, unlike Forwarded where the refuser I is present.
- New pruning — origin/B non-chosen forwarder subtrees: A chooses B,
  B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G
  chooses H, H chooses I; I answers. A's non-chosen X1 is a forwarder
  to Z1 (Z1 answers); B's non-chosen X2 is a forwarder to Z2 (Z2
  answers); X3–X8 are non-chosen answerers/leaves as applicable. A's
  computed choice must be B, not X1; B's computed choice must be C,
  not X2. The chosen path A/B/C/D/E/F/G/H/I is active; I answers.
  X1/Z1 and X2/Z2 are viable alternatives but are not chosen; they
  must not appear in the contributions or be contacted. A's chosen/other
  ratio is ~exp(0.1) after B is `Answered`; B's is ~exp(0.1) after C
  is `Answered`; the upstream A/B chosen/other ratios are ~exp(0.1).
  The response is A/B/C/D/E/F/G/H/I with answer I; X1/Z1 and X2/Z2
  are absent. This proves the route choice prunes viable forwarder
  subtrees at the origin and at the second choice: A chose B over X1,
  B chose C over X2, the chosen path reached I, and X1/Z1/X2/Z2 were
  never contacted. It would not prove a ninth-choice or longer chain,
  the convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops.
- Assertions: for the origin/B pruning case, keep the chosen-path
  engines A–I outside `serve_on`; X1/Z1 and X2/Z2 are served but not
  contacted. If their pads are asserted, keep their clones outside
  too, but the core assertion is the absence of X1/Z1 and X2/Z2 from
  the contributions and the presence of the chosen path. Snapshot the
  chosen-path pre-forward pads A–I; after `send` returns, read them;
  then abort. The response is A/B/C/D/E/F/G/H/I with answer I; no
  X1/Z1/X2/Z2; A/B chosen/other ~exp(0.1). The test must assert the
  expected choice at A is B, not X1, and at B is C, not X2. For the
  base eight-choice cases, keep A–H clones outside for the
  Answered/Failed-last-choice cases and snapshot A–H; for the
  last-choice Forwarded, I is alive and its pad can be snapshotted
  too, but I's chosen slot is the `Forwarded` no-op; the key
  assertions are A–H. Each pad is 32 slots; the first two are routing
  and the rest padding; assert the chosen/other ratio and the whole-pad
  mean at each choosing node, not the non-chosen slot's absolute
  pre-send value (normalization can rescale it). Use f32-relative
  tolerance (0416's values are f64 derivations and the code stores
  f32). The `Answered`/`Failed` ratios are exp(0.1)/exp(-0.1); the
  `Forwarded` case is ~1.0 on an already normalized/floored pad; the
  floor (0.01) should not bind in these one-hop-per-node cases, and
  floor/recovery belongs to 0407. Assert the response answer, the
  contribution sequence, and the absence of X1–X8 and unreachable
  targets: Answered A/B/C/D/E/F/G/H/I answer I; last-choice Forwarded
  A/B/C/D/E/F/G/H/I no answer; last-choice Failed A/B/C/D/E/F/G/H no
  answer and no I; origin/B pruning A/B/C/D/E/F/G/H/I answer I and no
  X1/Z1/X2/Z2. The existing 50ms sleep is not a readiness barrier; the
  source has no readiness API in the inspected path; note the
  flakiness risk.
- What it proves/doesn't: the eight-choice Answered proves the eight
  choices and the chosen-slot updates at A–H; the last-choice
  Failed/Forwarded prove the last-choice classification and the upstream
  `Forwarded` no-ops; the origin/B pruning case proves the route choice
  prunes viable forwarder subtrees at A and B (X1/Z1 and X2/Z2 absent)
  while the chosen path is present. They would not prove a ninth-choice
  or longer chain, the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  `Forwarded` propagation beyond the tested hops; they would not
  replace 0407's unit tests/convergence or 0420/0421/0423/0425/0427/
  0428/0429's one-/two-/three-/four-/five-/six-/seven-choice scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-neighbor
  current tests, and the absence of an eighth-choice or origin/B
  non-chosen forwarder-subtree multi-hop test; the one-/two-/three-/
  four-/five-/six-/seven-choice designs are Proposed, not current
  source tests. Documented intent for the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal. Proposed for the eight-choice topology, the
  fixed-source/expected-route control, the eight-engine (or
  eight-plus-four-engine for the two pruning subtrees)
  snapshot/read-after-response pattern, the base scenarios, the
  origin/B pruning case, and the assertions (none present in the source
  repo; the source repo is not modified). Inferred for the f32 tolerance
  and exact stored last-bit differences, fixed-source reproducibility,
  the non-chosen non-multiplication/normalization rescaling, the
  expected-route computation, A choosing B over X1 and B choosing C
  over X2, the chosen path reaching I, X1/Z1 and X2/Z2 being absent
  while the chosen path is present, and determinism with fixed sources.
  Unknown for whether to add the test, the exact pads/fixed sources,
  whether to assert only the first two slots or all 32, whether to add
  a ninth choice or a longer chain, whether the `Forwarded` scenario
  should use `NoRoute` or `TooManyHops`, whether the pruning subtrees
  should use live answerers Z1/Z2 or dead leaves, and whether the
  source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0429: no source head moved; 0430 documents the
eighth-choice/origin-B non-chosen forwarder-subtree multi-hop/multi-choice
pad/route test named by 0429's next investigation as Proposed and does
not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/
0427/0428/0429. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run
after this journal entry was `SCORE: -1190`, exit 1
by design.

## Next investigation

Named next file/symbol: a ninth-choice or longer chain with pruning at
another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
eighth-choice/origin-B forwarder-subtree design is closed as
documentation; the next mechanism is a longer chain, another pruning
position, or an adopted client-policy implementation.

SCORE: -1190

## 2026-12-07 — finding 0431: ninth-choice / later-position forwarder-subtree test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0431 adds
`findings/0431-ninth-choice-later-forwarder-subtree-test.md` and records
the ninth-choice/later-position pruning test named by 0430's next
investigation:

- The nine-choice topology: A chooses B/X1, B C/X2, C D/X3, D E/X4,
  E F/X5, F G/X6, G H/X7, H I/X8, and I J/X9, with J the leaf and
  X1–X9 non-chosen answerers. There are nine choice points A–I. The
  pads at A–I are independent 32-slot pads; the first two slots are
  routing and the rest normalization padding. The test keeps the
  relevant `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, E's fifth, F's sixth, G's seventh, H's
  eighth, and I's ninth. Fixed `RandomSource` values or the real source
  can be used; the test should not assume the first neighbor is chosen,
  and the pads/fixed sources should be chosen/verified so the expected
  choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G,
  I at H, and J at I. In the pruning case, C's computed choice must be
  D, not X3; D's computed choice must be E, not X4. If `route` says X3
  or X4, the pad/fixed source is wrong and the case would not test the
  pruning.
- Base nine-choice scenarios (the 0430 pattern extended by one choice):
  Answered — A->B, B->C, C->D, D->E, E->F, F->G, G->H, H->I,
  I->J; J answers; X1–X9 answer but are not chosen; response
  A/B/C/D/E/F/G/H/I/J with answer J; A–I chosen slots gain exp(0.1);
  X1–X9 not contacted; chosen/other ratios ~exp(0.1), means ~1.0.
  Forwarded at the last choice — J has no neighbors/`None` resolver
  and returns `NoRoute`; I observes J `Forwarded` (1.0), relays to H;
  H observes I `Forwarded`; G/F/E/D/C/B/A observe `Forwarded`; response
  A/B/C/D/E/F/G/H/I/J with no answer (J's contribution is present
  because J refused); X1–X9 not contacted; all chosen/other ratios
  ~1.0. Failed at the last choice — J is dead; I's connect to J fails,
  so I observes `Failed` on J and applies exp(-0.1) to J's slot; I
  writes the local A/B/C/D/E/F/G/H/I request back unanswered; H
  observes I `Forwarded` (1.0, not `Failed`); G/F/E/D/C/B/A observe
  `Forwarded`; response A/B/C/D/E/F/G/H/I with no answer; J is not in
  the contributions; X1–X9 not contacted; I's ratio ~exp(-0.1),
  H/G/F/E/D/C/B/A ~1.0. The asymmetry: the last choice observes the
  failed connect, the upstream nodes see `Forwarded`, and the Failed
  response stops at I, unlike Forwarded where the refuser J is present.
- New pruning — C/D non-chosen forwarder subtrees: A chooses B, B
  chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G
  chooses H, H chooses I, I chooses J; J answers. C's non-chosen X3
  is a forwarder to Z3 (Z3 answers); D's non-chosen X4 is a forwarder
  to Z4 (Z4 answers); X1–X2 and X5–X9 are non-chosen
  answerers/leaves as applicable. C's computed choice must be D, not
  X3; D's computed choice must be E, not X4. The chosen path
  A/B/C/D/E/F/G/H/I/J is active; J answers. X3/Z3 and X4/Z4 are
  viable alternatives but are not chosen; they must not appear in the
  contributions or be contacted. C's chosen/other ratio is ~exp(0.1)
  after D is `Answered`; D's is ~exp(0.1) after E is `Answered`; the
  upstream A/B/E/F/G/H/I chosen/other ratios are ~exp(0.1) as the
  chosen path is answered. The response is
  A/B/C/D/E/F/G/H/I/J with answer J; X3/Z3 and X4/Z4 are absent. This
  proves the route choice prunes viable forwarder subtrees at C and D:
  C chose D over X3, D chose E over X4, the chosen path reached J, and
  X3/Z3/X4/Z4 were never contacted. It would not prove a tenth-choice
  or longer chain, the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  `Forwarded` propagation beyond the tested hops.
- Assertions: for the C/D pruning case, keep the chosen-path engines
  A–J outside `serve_on`; X3/Z3 and X4/Z4 are served but not
  contacted. If their pads are asserted, keep their clones outside
  too, but the core assertion is the absence of X3/Z3 and X4/Z4 from
  the contributions and the presence of the chosen path. Snapshot the
  chosen-path pre-forward pads A–J; after `send` returns, read them;
  then abort. The response is A/B/C/D/E/F/G/H/I/J with answer J; no
  X3/Z3/X4/Z4; C/D chosen/other ~exp(0.1); upstream A/B/E/F/G/H/I
  ~exp(0.1). The test must assert the expected choice at C is D, not
  X3, and at D is E, not X4. For the base nine-choice cases, keep
  A–I clones outside for the Answered/Failed-last-choice cases and
  snapshot A–I; for the last-choice Forwarded, J is alive and its pad
  can be snapshotted too, but J's chosen slot is the `Forwarded`
  no-op; the key assertions are A–I. Each pad is 32 slots; the first
  two are routing and the rest padding; assert the chosen/other ratio
  and the whole-pad mean at each choosing node, not the non-chosen
  slot's absolute pre-send value (normalization can rescale it). Use
  f32-relative tolerance (0416's values are f64 derivations and the
  code stores f32). The `Answered`/`Failed` ratios are
  exp(0.1)/exp(-0.1); the `Forwarded` case is ~1.0 on an already
  normalized/floored pad; the floor (0.01) should not bind in these
  one-hop-per-node cases, and floor/recovery belongs to 0407. Assert
  the response answer, the contribution sequence, and the absence of
  X1–X9 and unreachable targets: Answered A/B/C/D/E/F/G/H/I/J answer J;
  last-choice Forwarded A/B/C/D/E/F/G/H/I/J no answer; last-choice
  Failed A/B/C/D/E/F/G/H/I no answer and no J; C/D pruning
  A/B/C/D/E/F/G/H/I/J answer J and no X3/Z3/X4/Z4. The existing 50ms
  sleep is not a readiness barrier; the source has no readiness API in
  the inspected path; note the flakiness risk.
- What it proves/doesn't: the nine-choice Answered proves the nine
  choices and the chosen-slot updates at A–I; the last-choice
  Failed/Forwarded prove the last-choice classification and the upstream
  `Forwarded` no-ops; the C/D pruning case proves the route choice
  prunes viable forwarder subtrees at C and D (X3/Z3 and X4/Z4 absent)
  while the chosen path is present. They would not prove a tenth-choice
  or longer chain, the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  `Forwarded` propagation beyond the tested hops; they would not
  replace 0407's unit tests/convergence or 0420/0421/0423/0425/0427/
  0428/0429/0430's one-/two-/three-/four-/five-/six-/seven-/eight-choice
  scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-neighbor
  current tests, and the absence of a ninth-choice or later-position
  (C/D) non-chosen forwarder-subtree multi-hop test; the one-/two-/
  three-/four-/five-/six-/seven-/eight-choice designs are Proposed,
  not current source tests. Documented intent for the
  `route`/`observe_hop`/`forward_and_observe` comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal. Proposed for the nine-choice topology, the
  fixed-source/expected-route control, the nine-engine (or
  nine-plus-four-engine for the two pruning subtrees)
  snapshot/read-after-response pattern, the base scenarios, the C/D
  pruning case, and the assertions (none present in the source repo;
  the source repo is not modified). Inferred for the f32 tolerance and
  exact stored last-bit differences, fixed-source reproducibility, the
  non-chosen non-multiplication/normalization rescaling, the
  expected-route computation, C choosing D over X3 and D choosing E
  over X4, the chosen path reaching J, X3/Z3 and X4/Z4 being absent
  while the chosen path is present, and determinism with fixed sources.
  Unknown for whether to add the test, the exact pads/fixed sources,
  whether to assert only the first two slots or all 32, whether to add
  a tenth choice or a longer chain, whether the `Forwarded` scenario
  should use `NoRoute` or `TooManyHops`, whether the pruning subtrees
  should use live answerers Z3/Z4 or dead leaves, and whether the
  source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0430: no source head moved; 0431 documents the
ninth-choice/later-position non-chosen forwarder-subtree multi-hop/multi-choice
pad/route test named by 0430's next investigation as Proposed and does
not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/
0427/0428/0429/0430. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run
after this journal entry was `SCORE: -1209`, exit 1
by design.

## Next investigation

Named next file/symbol: a tenth-choice or longer chain with pruning at
another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
ninth-choice/later-position forwarder-subtree design is closed as
documentation; the next mechanism is a longer chain, another pruning
position, or an adopted client-policy implementation.

SCORE: -1209

## 2026-12-07 — finding 0432: tenth-choice / later-position forwarder-subtree test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0432 adds
`findings/0432-tenth-choice-later-forwarder-subtree-test.md` and records
the tenth-choice/later-position pruning test named by 0431's next
investigation:

- The ten-choice topology: A chooses B/X1, B C/X2, C D/X3, D E/X4,
  E F/X5, F G/X6, G H/X7, H I/X8, I J/X9, and J K/X10, with K the
  leaf and X1–X10 non-chosen answerers. There are ten choice points
  A–J. The pads at A–J are independent 32-slot pads; the first two
  slots are routing and the rest normalization padding. The test keeps
  the relevant `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots
  the pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, E's fifth, F's sixth, G's seventh, H's
  eighth, I's ninth, and J's tenth. Fixed `RandomSource` values or the
  real source can be used; the test should not assume the first
  neighbor is chosen, and the pads/fixed sources should be
  chosen/verified so the expected choices are B at A, C at B, D at C,
  E at D, F at E, G at F, H at G, I at H, J at I, and K at J. In the
  pruning case, E's computed choice must be F, not X5; F's computed
  choice must be G, not X6. If `route` says X5 or X6, the pad/fixed
  source is wrong and the case would not test the pruning.
- Base tenth-choice scenarios (the 0431 pattern extended by one choice):
  Answered — A->B, B->C, C->D, D->E, E->F, F->G, G->H, H->I,
  I->J, J->K; K answers; X1–X10 answer but are not chosen; response
  A/B/C/D/E/F/G/H/I/J/K with answer K; A–J chosen slots gain exp(0.1);
  X1–X10 not contacted; chosen/other ratios ~exp(0.1), means ~1.0.
  Forwarded at the last choice — K has no neighbors/`None` resolver
  and returns `NoRoute`; J observes K `Forwarded` (1.0), relays to I;
  I observes J `Forwarded`; H/G/F/E/D/C/B/A observe `Forwarded`; response
  A/B/C/D/E/F/G/H/I/J/K with no answer (K's contribution is present
  because K refused); X1–X10 not contacted; all chosen/other ratios
  ~1.0. Failed at the last choice — K is dead; J's connect to K fails,
  so J observes `Failed` on K and applies exp(-0.1) to K's slot; J
  writes the local A/B/C/D/E/F/G/H/I/J request back unanswered; I
  observes J `Forwarded` (1.0, not `Failed`); H/G/F/E/D/C/B/A observe
  `Forwarded`; response A/B/C/D/E/F/G/H/I/J with no answer; K is not in
  the contributions; X1–X10 not contacted; J's ratio ~exp(-0.1),
  I/H/G/F/E/D/C/B/A ~1.0. The asymmetry: the last choice observes the
  failed connect, the upstream nodes see `Forwarded`, and the Failed
  response stops at J, unlike Forwarded where the refuser K is present.
- New pruning — E/F non-chosen forwarder subtrees: A chooses B, B
  chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G
  chooses H, H chooses I, I chooses J, J chooses K; K answers. E's
  non-chosen X5 is a forwarder to Z5 (Z5 answers); F's non-chosen X6
  is a forwarder to Z6 (Z6 answers); X1–X4 and X7–X10 are non-chosen
  answerers/leaves as applicable. E's computed choice must be F, not
  X5; F's computed choice must be G, not X6. The chosen path
  A/B/C/D/E/F/G/H/I/J/K is active; K answers. X5/Z5 and X6/Z6 are
  viable alternatives but are not chosen; they must not appear in the
  contributions or be contacted. E's chosen/other ratio is ~exp(0.1)
  after F is `Answered`; F's is ~exp(0.1) after G is `Answered`; the
  upstream A/B/C/D/G/H/I/J chosen/other ratios are ~exp(0.1) as the
  chosen path is answered. The response is
  A/B/C/D/E/F/G/H/I/J/K with answer K; X5/Z5 and X6/Z6 are absent.
  This proves the route choice prunes viable forwarder subtrees at E
  and F: E chose F over X5, F chose G over X6, the chosen path reached
  K, and X5/Z5/X6/Z6 were never contacted. It would not prove an
  eleventh-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops.
- Assertions: for the E/F pruning case, keep the chosen-path engines
  A–K outside `serve_on`; X5/Z5 and X6/Z6 are served but not
  contacted. If their pads are asserted, keep their clones outside
  too, but the core assertion is the absence of X5/Z5 and X6/Z6 from
  the contributions and the presence of the chosen path. Snapshot the
  chosen-path pre-forward pads A–K; after `send` returns, read them;
  then abort. The response is A/B/C/D/E/F/G/H/I/J/K with answer K; no
  X5/Z5/X6/Z6; E/F chosen/other ~exp(0.1); upstream A/B/C/D/G/H/I/J
  ~exp(0.1). The test must assert the expected choice at E is F, not
  X5, and at F is G, not X6. For the base ten-choice cases, keep
  A–J clones outside for the Answered/Failed-last-choice cases and
  snapshot A–J; for the last-choice Forwarded, K is alive and its pad
  can be snapshotted too, but K's chosen slot is the `Forwarded`
  no-op; the key assertions are A–J. Each pad is 32 slots; the first
  two are routing and the rest padding; assert the chosen/other ratio
  and the whole-pad mean at each choosing node, not the non-chosen
  slot's absolute pre-send value (normalization can rescale it). Use
  f32-relative tolerance (0416's values are f64 derivations and the
  code stores f32). The `Answered`/`Failed` ratios are
  exp(0.1)/exp(-0.1); the `Forwarded` case is ~1.0 on an already
  normalized/floored pad; the floor (0.01) should not bind in these
  one-hop-per-node cases, and floor/recovery belongs to 0407. Assert
  the response answer, the contribution sequence, and the absence of
  X1–X10 and unreachable targets: Answered A/B/C/D/E/F/G/H/I/J/K answer K;
  last-choice Forwarded A/B/C/D/E/F/G/H/I/J/K no answer; last-choice
  Failed A/B/C/D/E/F/G/H/I/J no answer and no K; E/F pruning
  A/B/C/D/E/F/G/H/I/J/K answer K and no X5/Z5/X6/Z6. The existing 50ms
  sleep is not a readiness barrier; the source has no readiness API in
  the inspected path; note the flakiness risk.
- What it proves/doesn't: the ten-choice Answered proves the ten
  choices and the chosen-slot updates at A–J; the last-choice
  Failed/Forwarded prove the last-choice classification and the upstream
  `Forwarded` no-ops; the E/F pruning case proves the route choice
  prunes viable forwarder subtrees at E and F (X5/Z5 and X6/Z6 absent)
  while the chosen path is present. They would not prove an
  eleventh-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops; they would
  not replace 0407's unit tests/convergence or 0420/0421/0423/0425/0427/
  0428/0429/0430/0431's one-/two-/three-/four-/five-/six-/seven-/
  eight-/nine-choice scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-neighbor
  current tests, and the absence of a tenth-choice or later-position
  (E/F) non-chosen forwarder-subtree multi-hop test; the one-/two-/
  three-/four-/five-/six-/seven-/eight-/nine-choice designs are
  Proposed, not current source tests. Documented intent for the
  `route`/`observe_hop`/`forward_and_observe` comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal. Proposed for the ten-choice topology, the
  fixed-source/expected-route control, the ten-engine (or
  ten-plus-four-engine for the two pruning subtrees)
  snapshot/read-after-response pattern, the base scenarios, the E/F
  pruning case, and the assertions (none present in the source repo;
  the source repo is not modified). Inferred for the f32 tolerance and
  exact stored last-bit differences, fixed-source reproducibility, the
  non-chosen non-multiplication/normalization rescaling, the
  expected-route computation, E choosing F over X5 and F choosing G
  over X6, the chosen path reaching K, X5/Z5 and X6/Z6 being absent
  while the chosen path is present, and determinism with fixed sources.
  Unknown for whether to add the test, the exact pads/fixed sources,
  whether to assert only the first two slots or all 32, whether to add
  an eleventh choice or a longer chain, whether the `Forwarded` scenario
  should use `NoRoute` or `TooManyHops`, whether the pruning subtrees
  should use live answerers Z5/Z6 or dead leaves, and whether the
  source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0431: no source head moved; 0432 documents the
tenth-choice/later-position non-chosen forwarder-subtree multi-hop/multi-choice
pad/route test named by 0431's next investigation as Proposed and does
not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/
0427/0428/0429/0430/0431. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run
after this journal entry was `SCORE: -1228`, exit 1
by design.

## Next investigation

Named next file/symbol: an eleventh-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
tenth-choice/later-position forwarder-subtree design is closed as
documentation; the next mechanism is a longer chain, another pruning
position, or an adopted client-policy implementation.

SCORE: -1228

## 2026-12-07 — finding 0433: eleventh-choice / later-position forwarder-subtree test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0433 adds
`findings/0433-eleventh-choice-later-forwarder-subtree-test.md` and records
the eleventh-choice/later-position pruning test named by 0432's next
investigation:

- The eleven-choice topology: A chooses B/X1, B C/X2, C D/X3,
  D E/X4, E F/X5, F G/X6, G H/X7, H I/X8, I J/X9, J K/X10, and
  K L/X11, with L the leaf and X1–X11 non-chosen answerers. There
  are eleven choice points A–K. The pads at A–K are independent
  32-slot pads; the first two slots are routing and the rest
  normalization padding. The test keeps the relevant
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, E's fifth, F's sixth, G's seventh, H's
  eighth, I's ninth, J's tenth, and K's eleventh. Fixed
  `RandomSource` values or the real source can be used; the test should
  not assume the first neighbor is chosen, and the pads/fixed sources
  should be chosen/verified so the expected choices are B at A, C at
  B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J,
  and L at K. In the pruning case, G's computed choice must be H, not
  X7; H's computed choice must be I, not X8. If `route` says X7 or
  X8, the pad/fixed source is wrong and the case would not test the
  pruning.
- Base eleventh-choice scenarios (the 0432 pattern extended by one
  choice): Answered — A->B, B->C, C->D, D->E, E->F, F->G, G->H,
  H->I, I->J, J->K, K->L; L answers; X1–X11 answer but are not
  chosen; response A/B/C/D/E/F/G/H/I/J/K/L with answer L; A–K chosen
  slots gain exp(0.1); X1–X11 not contacted; chosen/other ratios
  ~exp(0.1), means ~1.0. Forwarded at the last choice — L has no
  neighbors/`None` resolver and returns `NoRoute`; K observes L
  `Forwarded` (1.0), relays to J; J observes K `Forwarded`; I/H/G/
  F/E/D/C/B/A observe `Forwarded`; response
  A/B/C/D/E/F/G/H/I/J/K/L with no answer (L's contribution is
  present because L refused); X1–X11 not contacted; all chosen/other
  ratios ~1.0. Failed at the last choice — L is dead; K's connect to
  L fails, so K observes `Failed` on L and applies exp(-0.1) to L's
  slot; K writes the local A/B/C/D/E/F/G/H/I/J/K request back
  unanswered; J observes K `Forwarded` (1.0, not `Failed`);
  I/H/G/F/E/D/C/B/A observe `Forwarded`; response
  A/B/C/D/E/F/G/H/I/J/K with no answer; L is not in the
  contributions; X1–X11 not contacted; K's ratio ~exp(-0.1),
  J/I/H/G/F/E/D/C/B/A ~1.0. The asymmetry: the last choice observes
  the failed connect, the upstream nodes see `Forwarded`, and the
  Failed response stops at K, unlike Forwarded where the refuser L is
  present.
- New pruning — G/H non-chosen forwarder subtrees: A chooses B, B
  chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G
  chooses H, H chooses I, I chooses J, J chooses K, K chooses L;
  L answers. G's non-chosen X7 is a forwarder to Z7 (Z7 answers);
  H's non-chosen X8 is a forwarder to Z8 (Z8 answers); X1–X6 and
  X9–X11 are non-chosen answerers/leaves as applicable. G's computed
  choice must be H, not X7; H's computed choice must be I, not X8.
  The chosen path A/B/C/D/E/F/G/H/I/J/K/L is active; L answers.
  X7/Z7 and X8/Z8 are viable alternatives but are not chosen; they
  must not appear in the contributions or be contacted. G's
  chosen/other ratio is ~exp(0.1) after H is `Answered`; H's is
  ~exp(0.1) after I is `Answered`; the upstream A/B/C/D/E/F/I/J/K/L
  chosen/other ratios are ~exp(0.1) as the chosen path is answered.
  The response is A/B/C/D/E/F/G/H/I/J/K/L with answer L; X7/Z7 and
  X8/Z8 are absent. This proves the route choice prunes viable
  forwarder subtrees at G and H: G chose H over X7, H chose I over
  X8, the chosen path reached L, and X7/Z7/X8/Z8 were never contacted.
  It would not prove a twelfth-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops.
- Assertions: for the G/H pruning case, keep the chosen-path engines
  A–L outside `serve_on`; X7/Z7 and X8/Z8 are served but not
  contacted. If their pads are asserted, keep their clones outside
  too, but the core assertion is the absence of X7/Z7 and X8/Z8 from
  the contributions and the presence of the chosen path. Snapshot the
  chosen-path pre-forward pads A–L; after `send` returns, read them;
  then abort. The response is A/B/C/D/E/F/G/H/I/J/K/L with answer L;
  no X7/Z7/X8/Z8; G/H chosen/other ~exp(0.1); upstream A/B/C/D/E/F/
  I/J/K/L ~exp(0.1). The test must assert the expected choice at G is
  H, not X7, and at H is I, not X8. For the base eleventh-choice
  cases, keep A–K clones outside for the Answered/Failed-last-choice
  cases and snapshot A–K; for the last-choice Forwarded, L is alive
  and its pad can be snapshotted too, but L's chosen slot is the
  `Forwarded` no-op; the key assertions are A–K. Each pad is 32 slots;
  the first two are routing and the rest padding; assert the
  chosen/other ratio and the whole-pad mean at each choosing node, not
  the non-chosen slot's absolute pre-send value (normalization can
  rescale it). Use f32-relative tolerance (0416's values are f64
  derivations and the code stores f32). The `Answered`/`Failed` ratios
  are exp(0.1)/exp(-0.1); the `Forwarded` case is ~1.0 on an already
  normalized/floored pad; the floor (0.01) should not bind in these
  one-hop-per-node cases, and floor/recovery belongs to 0407. Assert
  the response answer, the contribution sequence, and the absence of
  X1–X11 and unreachable targets: Answered A/B/C/D/E/F/G/H/I/J/K/L
  answer L; last-choice Forwarded A/B/C/D/E/F/G/H/I/J/K/L no answer;
  last-choice Failed A/B/C/D/E/F/G/H/I/J/K no answer and no L; G/H
  pruning A/B/C/D/E/F/G/H/I/J/K/L answer L and no X7/Z7/X8/Z8. The
  existing 50ms sleep is not a readiness barrier; the source has no
  readiness API in the inspected path; note the flakiness risk.
- What it proves/doesn't: the eleventh-choice Answered proves the
  eleven choices and the chosen-slot updates at A–K; the last-choice
  Failed/Forwarded prove the last-choice classification and the upstream
  `Forwarded` no-ops; the G/H pruning case proves the route choice
  prunes viable forwarder subtrees at G and H (X7/Z7 and X8/Z8 absent)
  while the chosen path is present. They would not prove a twelfth-choice
  or longer chain, the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  `Forwarded` propagation beyond the tested hops; they would not
  replace 0407's unit tests/convergence or 0420/0421/0423/0425/0427/
  0428/0429/0430/0431/0432's one-/two-/three-/four-/five-/six-/
  seven-/eight-/nine-/ten-choice scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-neighbor
  current tests, and the absence of an eleventh-choice or later-position
  (G/H) non-chosen forwarder-subtree multi-hop test; the one-/two-/
  three-/four-/five-/six-/seven-/eight-/nine-/ten-choice designs are
  Proposed, not current source tests. Documented intent for the
  `route`/`observe_hop`/`forward_and_observe` comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal. Proposed for the eleven-choice topology,
  the fixed-source/expected-route control, the eleven-engine (or
  eleven-plus-four-engine for the two pruning subtrees)
  snapshot/read-after-response pattern, the base scenarios, the G/H
  pruning case, and the assertions (none present in the source repo;
  the source repo is not modified). Inferred for the f32 tolerance and
  exact stored last-bit differences, fixed-source reproducibility, the
  non-chosen non-multiplication/normalization rescaling, the
  expected-route computation, G choosing H over X7 and H choosing I
  over X8, the chosen path reaching L, X7/Z7 and X8/Z8 being absent
  while the chosen path is present, and determinism with fixed sources.
  Unknown for whether to add the test, the exact pads/fixed sources,
  whether to assert only the first two slots or all 32, whether to add
  a twelfth choice or a longer chain, whether the `Forwarded` scenario
  should use `NoRoute` or `TooManyHops`, whether the pruning subtrees
  should use live answerers Z7/Z8 or dead leaves, and whether the
  source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0432: no source head moved; 0433 documents the
eleventh-choice/later-position non-chosen forwarder-subtree multi-hop/multi-choice
pad/route test named by 0432's next investigation as Proposed and does
not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/
0427/0428/0429/0430/0431/0432. The source repository is not modified;
no test/engine/server/client/database was run. The `goal-check.sh` run
after this journal entry was `SCORE: -1247`, exit 1
by design.

## Next investigation

Named next file/symbol: a twelfth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
eleventh-choice/later-position forwarder-subtree design is closed as
documentation; the next mechanism is a longer chain, another pruning
position, or an adopted client-policy implementation.

SCORE: -1247

## 2026-12-07 — finding 0434: twelfth-choice / late middle-choice Failed and pruning test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0434 adds
`findings/0434-twelfth-choice-late-failed-and-pruning-test.md` and records
the twelfth-choice/late middle-choice `Failed` at I and I/J pruning test
named by 0433's next investigation:

- The twelve-choice topology: A chooses B/X1, B C/X2, C D/X3,
  D E/X4, E F/X5, F G/X6, G H/X7, H I/X8, I J/X9, J K/X10,
  K L/X11, and L M/X12, with M the leaf and X1–X12 non-chosen
  answerers. There are twelve choice points A–L. The pads at A–L are
  independent 32-slot pads; the first two slots are routing and the
  rest normalization padding. The test keeps the relevant
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, E's fifth, F's sixth, G's seventh, H's
  eighth, I's ninth, J's tenth, K's eleventh, and L's twelfth. Fixed
  `RandomSource` values or the real source can be used; the test should
  not assume the first neighbor is chosen, and the pads/fixed sources
  should be chosen/verified so the expected choices are B at A, C at
  B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J,
  L at K, and M at L. In the middle-choice Failed at I, I's computed
  choice must be J, not X9. In the pruning case, I's computed choice
  must be J, not X9, and J's computed choice must be K, not X10. If
  `route` says X9 or X10, the pad/fixed source is wrong and the case
  would not test the classification or the pruning.
- Base twelfth-choice scenarios (the 0433 pattern extended by L->M):
  Answered — A->...->M; M answers; X1–X12 answer but are not chosen;
  response A/B/C/D/E/F/G/H/I/J/K/L/M with answer M; A–L chosen slots
  gain exp(0.1); X1–X12 not contacted; chosen/other ratios ~exp(0.1),
  means ~1.0. Forwarded at the last choice — M has no
  neighbors/`None` resolver and returns `NoRoute`; L observes M
  `Forwarded` (1.0), relays to K; K/J/I/H/G/F/E/D/C/B/A observe
  `Forwarded`; response A/B/C/D/E/F/G/H/I/J/K/L/M with no answer
  (M's contribution is present because M refused); X1–X12 not
  contacted; all chosen/other ratios ~1.0. Failed at the last choice —
  M is dead; L's connect to M fails, so L observes `Failed` on M and
  applies exp(-0.1) to M's slot; L writes the local
  A/B/C/D/E/F/G/H/I/J/K/L request back unanswered; K observes L
  `Forwarded` (1.0, not `Failed`); J/I/H/G/F/E/D/C/B/A observe
  `Forwarded`; response A/B/C/D/E/F/G/H/I/J/K/L with no answer; M is
  not in the contributions; X1–X12 not contacted; L's ratio
  ~exp(-0.1), K/J/I/H/G/F/E/D/C/B/A ~1.0. The asymmetry: the last
  choice observes the failed connect, the upstream nodes see
  `Forwarded`, and the Failed response stops at L, unlike Forwarded
  where the refuser M is present.
- New middle-choice Failed at I: I's chosen J is a dead forwarder
  (bind-then-drop); J's intended K is not started, and K/L/M are not
  reached. The expected choices are ... H chooses I, and I chooses J;
  I's computed choice must be J, not X9. I's connect to J fails, so
  I observes `Failed` on J and applies exp(-0.1) to J's slot; I writes
  the local A/B/C/D/E/F/G/H/I request back unanswered. H observes I
  `Forwarded` (1.0, not `Failed`); G/F/E/D/C/B/A observe `Forwarded`
  (1.0). The response is A/B/C/D/E/F/G/H/I with `answer: None`;
  J/K/L/M are not in the contributions because I's connect to J
  failed. X1–X8 are not contacted; X9 is not contacted; X10–X12 are
  not contacted because J/K/L/M are not reached. I's chosen/other
  ratio is ~exp(-0.1); H/G/F/E/D/C/B/A's are ~1.0. The failure is
  observed by I, the ninth choice, while H/G/F/E/D/C/B/A only see
  `Forwarded`; the Failed response stops at I, before J. This is the
  twelfth-choice counterpart of 0429's middle-choice Failed at B and
  0428's Failed at C, and of 0415's unreachable-next-hop test; it
  would prove the `Failed` classification at a late non-final choice,
  the chosen-slot penalty at I, the upstream `Forwarded` no-ops, the
  contribution sequence stopping at I, and the non-chosen
  non-contact/non-multiplication. It would not prove a thirteenth-choice
  or longer chain, the convergence/recovery horizon (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or
  `Forwarded` propagation beyond the tested hops.
- New I/J pruning — non-chosen forwarder subtrees: I's chosen J is
  the live path; I's non-chosen X9 is a forwarder to Z9 (Z9 answers);
  J's chosen K is the live path; J's non-chosen X10 is a forwarder to
  Z10 (Z10 answers); X1–X8 and X11–X12 are non-chosen
  answerers/leaves as applicable. I's computed choice must be J, not
  X9; J's computed choice must be K, not X10. The chosen path
  A/B/C/D/E/F/G/H/I/J/K/L/M is active; M answers. X9/Z9 and X10/Z10
  are viable alternatives but are not chosen; they must not appear in
  the contributions or be contacted. I's chosen/other ratio is
  ~exp(0.1) after J is `Answered`; J's is ~exp(0.1) after K is
  `Answered`; the upstream A/B/C/D/E/F/G/H/K/L/M chosen/other ratios
  are ~exp(0.1) as the chosen path is answered. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M with answer M; X9/Z9 and X10/Z10 are
  absent. This proves the route choice prunes viable forwarder
  subtrees at I and J: I chose J over X9, J chose K over X10, the
  chosen path reached M, and X9/Z9/X10/Z10 were never contacted. It
  would not prove a thirteenth-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops.
- Assertions: for the middle-choice Failed at I, keep the A–I
  `Arc<Mutex<Engine>>` clones outside `serve_on` (J is dead, so there
  is no J engine); snapshot the nine pre-forward pads A–I; after
  `send` returns, read all nine; then abort. The response is
  A/B/C/D/E/F/G/H/I with no answer; J/K/L/M are absent; X1–X12 are
  absent. I's ratio ~exp(-0.1); H/G/F/E/D/C/B/A ~1.0. For the I/J
  pruning, keep the chosen-path engines A–M outside `serve_on`;
  X9/Z9 and X10/Z10 are served but not contacted. If their pads are
  asserted, keep their clones outside too, but the core assertion is
  the absence of X9/Z9 and X10/Z10 from the contributions and the
  presence of the chosen path. Snapshot the chosen-path pre-forward
  pads A–M; after `send` returns, read them; then abort. The response
  is A/B/C/D/E/F/G/H/I/J/K/L/M with answer M; no X9/Z9/X10/Z10;
  I/J chosen/other ~exp(0.1); upstream A/B/C/D/E/F/G/H/K/L/M ~exp(0.1).
  The test must assert the expected choice at I is J, not X9, and at
  J is K, not X10. For the base twelfth-choice cases, keep A–L clones
  outside for the Answered/Failed-last-choice cases and snapshot A–L;
  for the last-choice Forwarded, M is alive and its pad can be
  snapshotted too, but M's chosen slot is the `Forwarded` no-op; the
  key assertions are A–L. Each pad is 32 slots; the first two are
  routing and the rest padding; assert the chosen/other ratio and the
  whole-pad mean at each choosing node, not the non-chosen slot's
  absolute pre-send value (normalization can rescale it). Use
  f32-relative tolerance (0416's values are f64 derivations and the
  code stores f32). The `Answered`/`Failed` ratios are
  exp(0.1)/exp(-0.1); the `Forwarded` case is ~1.0 on an already
  normalized/floored pad; the floor (0.01) should not bind in these
  one-hop-per-node cases, and floor/recovery belongs to 0407. Assert
  the response answer, the contribution sequence, and the absence of
  X1–X12 and unreachable targets: Answered A/B/C/D/E/F/G/H/I/J/K/L/M
  answer M; last-choice Forwarded A/B/C/D/E/F/G/H/I/J/K/L/M no answer;
  last-choice Failed A/B/C/D/E/F/G/H/I/J/K/L no answer and no M;
  middle-choice Failed at I A/B/C/D/E/F/G/H/I no answer and no
  J/K/L/M; I/J pruning A/B/C/D/E/F/G/H/I/J/K/L/M answer M and no
  X9/Z9/X10/Z10. The existing 50ms sleep is not a readiness barrier;
  the source has no readiness API in the inspected path; note the
  flakiness risk.
- What it proves/doesn't: the twelfth-choice Answered proves the
  twelve choices and the chosen-slot updates at A–L; the last-choice
  Failed/Forwarded prove the last-choice classification and the upstream
  `Forwarded` no-ops; the middle-choice Failed at I proves the
  `Failed` classification at the ninth choice, with the response
  stopping at I (before J); the I/J pruning case proves the route
  choice prunes viable forwarder subtrees at I and J (X9/Z9 and
  X10/Z10 absent) while the chosen path is present. They would not
  prove a thirteenth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested
  hops; they would not replace 0407's unit tests/convergence or
  0420/0421/0423/0425/0427/0428/0429/0430/0431/0432/0433's one-/two-/
  three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-choice
  scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-neighbor
  current tests, and the absence of a twelfth-choice, late middle-choice
  (I) `Failed`, or I/J non-chosen forwarder-subtree multi-hop test; the
  one-/two-/three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-choice
  designs are Proposed, not current source tests. Documented intent for
  the `route`/`observe_hop`/`forward_and_observe` comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal. Proposed for the twelfth-choice topology,
  the fixed-source/expected-route control, the twelfth-engine (or
  nine-engine for the middle-choice Failed at I, or
  twelve-plus-four-engine for the I/J pruning)
  snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed at I, the I/J pruning case, and the assertions
  (none present in the source repo; the source repo is not modified).
  Inferred for the f32 tolerance and exact stored last-bit differences,
  fixed-source reproducibility, the non-chosen
  non-multiplication/normalization rescaling, the expected-route
  computation, I choosing J over X9 and J choosing K over X10, the
  middle-choice failure being observed by I while H sees `Forwarded`,
  the Failed response stopping at I (before J) while the I/J pruning
  response includes the chosen path through M and excludes
  X9/Z9/X10/Z10, and determinism with fixed sources. Unknown for
  whether to add the test, the exact pads/fixed sources, whether to
  assert only the first two slots or all 32, whether to add a
  thirteenth choice or a longer chain, whether the `Forwarded`
  scenario should use `NoRoute` or `TooManyHops`, whether the pruning
  subtrees should use live answerers Z9/Z10 or dead leaves, and
  whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0433: no source head moved; 0434 documents the
twelfth-choice/late middle-choice `Failed` at I and I/J pruning multi-hop/multi-choice
pad/route test named by 0433's next investigation as Proposed and does
not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/
0427/0428/0429/0430/0431/0432/0433. The source repository is not
modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was
`SCORE: -1266`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirteenth-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, or a client-policy implementation if the source team adopts
the proposed 0426 harness, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe` for the chain
cases and the test-only `decide`/`Action`/stub transport for the
policy case. The twelfth-choice/late middle-choice and I/J pruning
design is closed as documentation; the next mechanism is a longer
chain, another pruning position, or an adopted client-policy
implementation.

SCORE: -1266

## 2026-12-07 — finding 0435: thirteenth-choice / late middle-choice Failed and pruning test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0435 adds
`findings/0435-thirteenth-choice-late-failed-and-pruning-test.md` and records
the thirteenth-choice/late middle-choice `Failed` at K and K/L pruning test
named by 0434's next investigation:

- The thirteenth-choice topology: A chooses B/X1, B C/X2, C D/X3,
  D E/X4, E F/X5, F G/X6, G H/X7, H I/X8, I J/X9, J K/X10,
  K L/X11, L M/X12, and M N/X13, with N the leaf and X1–X13
  non-chosen answerers. There are thirteen choice points A–M. The pads
  at A–M are independent 32-slot pads; the first two slots are routing
  and the rest normalization padding. The test keeps the relevant
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, E's fifth, F's sixth, G's seventh, H's
  eighth, I's ninth, J's tenth, K's eleventh, L's twelfth, and M's
  thirteenth. Fixed `RandomSource` values or the real source can be
  used; the test should not assume the first neighbor is chosen, and
  the pads/fixed sources should be chosen/verified so the expected
  choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G,
  I at H, J at I, K at J, L at K, M at L, and N at M. In the
  middle-choice Failed at K, K's computed choice must be L, not X11.
  In the pruning case, K's computed choice must be L, not X11, and L's
  computed choice must be M, not X12. If `route` says X11 or X12, the
  pad/fixed source is wrong and the case would not test the
  classification or the pruning.
- Base thirteenth-choice scenarios (the 0434 pattern extended by M->N):
  Answered — A->...->N; N answers; X1–X13 answer but are not chosen;
  response A/B/C/D/E/F/G/H/I/J/K/L/M/N with answer N; A–M chosen
  slots gain exp(0.1); X1–X13 not contacted; chosen/other ratios
  ~exp(0.1), means ~1.0. Forwarded at the last choice — N has no
  neighbors/`None` resolver and returns `NoRoute`; M observes N
  `Forwarded` (1.0), relays to L; L/K/J/I/H/G/F/E/D/C/B/A observe
  `Forwarded`; response A/B/C/D/E/F/G/H/I/J/K/L/M/N with no answer
  (N's contribution is present because N refused); X1–X13 not
  contacted; all chosen/other ratios ~1.0. Failed at the last choice —
  N is dead; M's connect to N fails, so M observes `Failed` on N and
  applies exp(-0.1) to N's slot; M writes the local
  A/B/C/D/E/F/G/H/I/J/K/L/M request back unanswered; L observes M
  `Forwarded` (1.0, not `Failed`); K/J/I/H/G/F/E/D/C/B/A observe
  `Forwarded`; response A/B/C/D/E/F/G/H/I/J/K/L/M with no answer; N is
  not in the contributions; X1–X13 not contacted; M's ratio
  ~exp(-0.1), L/K/J/I/H/G/F/E/D/C/B/A ~1.0. The asymmetry: the last
  choice observes the failed connect, the upstream nodes see
  `Forwarded`, and the Failed response stops at M, unlike Forwarded
  where the refuser N is present.
- New middle-choice Failed at K: K's chosen L is a dead forwarder
  (bind-then-drop); L's intended M is not started, and M/N are not
  reached. The expected choices are ... J chooses K, and K chooses L;
  K's computed choice must be L, not X11. K's connect to L fails, so
  K observes `Failed` on L and applies exp(-0.1) to L's slot; K writes
  the local A/B/C/D/E/F/G/H/I/J/K request back unanswered. J observes K
  `Forwarded` (1.0, not `Failed`); I/H/G/F/E/D/C/B/A observe `Forwarded`
  (1.0). The response is A/B/C/D/E/F/G/H/I/J/K with `answer: None`;
  L/M/N are not in the contributions because K's connect to L failed.
  X1–X10 are not contacted; X11 is not contacted; X12–X13 are not
  contacted because L/M/N are not reached. K's chosen/other ratio is
  ~exp(-0.1); J/I/H/G/F/E/D/C/B/A's are ~1.0. The failure is observed
  by K, the tenth choice, while J/I/H/G/F/E/D/C/B/A only see
  `Forwarded`; the Failed response stops at K, before L. This is the
  thirteenth-choice counterpart of 0434's late middle-choice Failed at
  I, 0429's Failed at B, 0428's Failed at C, and 0415's
  unreachable-next-hop test; it would prove the `Failed` classification
  at a late non-final choice, the chosen-slot penalty at K, the upstream
  `Forwarded` no-ops, the contribution sequence stopping at K, and the
  non-chosen non-contact/non-multiplication. It would not prove a
  fourteenth-choice or longer chain, the convergence/recovery horizon
  (0407), pad persistence, the client policy (0417/0419/0422/0424/
  0426), or `Forwarded` propagation beyond the tested hops.
- New K/L pruning — non-chosen forwarder subtrees: K's chosen L is
  the live path; K's non-chosen X11 is a forwarder to Z11 (Z11 answers);
  L's chosen M is the live path; L's non-chosen X12 is a forwarder to
  Z12 (Z12 answers); X1–X10 and X13 are non-chosen
  answerers/leaves as applicable. K's computed choice must be L, not
  X11; L's computed choice must be M, not X12. The chosen path
  A/B/C/D/E/F/G/H/I/J/K/L/M/N is active; N answers. X11/Z11 and
  X12/Z12 are viable alternatives but are not chosen; they must not
  appear in the contributions or be contacted. K's chosen/other ratio
  is ~exp(0.1) after L is `Answered`; L's is ~exp(0.1) after M is
  `Answered`; the upstream A/B/C/D/E/F/G/H/I/J/M/N chosen/other ratios
  are ~exp(0.1) as the chosen path is answered. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N with answer N; X11/Z11 and X12/Z12 are
  absent. This proves the route choice prunes viable forwarder
  subtrees at K and L: K chose L over X11, L chose M over X12, the
  chosen path reached N, and X11/Z11/X12/Z12 were never contacted. It
  would not prove a fourteenth-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops.
- Assertions: for the middle-choice Failed at K, keep the A–K
  `Arc<Mutex<Engine>>` clones outside `serve_on` (L is dead, so there
  is no L engine); snapshot the eleven pre-forward pads A–K; after
  `send` returns, read all eleven; then abort. The response is
  A/B/C/D/E/F/G/H/I/J/K with no answer; L/M/N are absent; X1–X13 are
  absent. K's ratio ~exp(-0.1); J/I/H/G/F/E/D/C/B/A ~1.0. For the
  K/L pruning, keep the chosen-path engines A–N outside `serve_on`;
  X11/Z11 and X12/Z12 are served but not contacted. If their pads are
  asserted, keep their clones outside too, but the core assertion is
  the absence of X11/Z11 and X12/Z12 from the contributions and the
  presence of the chosen path. Snapshot the chosen-path pre-forward
  pads A–N; after `send` returns, read them; then abort. The response
  is A/B/C/D/E/F/G/H/I/J/K/L/M/N with answer N; no X11/Z11/X12/Z12;
  K/L chosen/other ~exp(0.1); upstream A/B/C/D/E/F/G/H/I/J/M/N ~exp(0.1).
  The test must assert the expected choice at K is L, not X11, and at
  L is M, not X12. For the base thirteenth-choice cases, keep A–M
  clones outside for the Answered/Failed-last-choice cases and snapshot
  A–M; for the last-choice Forwarded, N is alive and its pad can be
  snapshotted too, but N's chosen slot is the `Forwarded` no-op; the
  key assertions are A–M. Each pad is 32 slots; the first two are
  routing and the rest padding; assert the chosen/other ratio and the
  whole-pad mean at each choosing node, not the non-chosen slot's
  absolute pre-send value (normalization can rescale it). Use
  f32-relative tolerance (0416's values are f64 derivations and the
  code stores f32). The `Answered`/`Failed` ratios are
  exp(0.1)/exp(-0.1); the `Forwarded` case is ~1.0 on an already
  normalized/floored pad; the floor (0.01) should not bind in these
  one-hop-per-node cases, and floor/recovery belongs to 0407. Assert
  the response answer, the contribution sequence, and the absence of
  X1–X13 and unreachable targets: Answered A/B/C/D/E/F/G/H/I/J/K/L/M/N
  answer N; last-choice Forwarded A/B/C/D/E/F/G/H/I/J/K/L/M/N no
  answer; last-choice Failed A/B/C/D/E/F/G/H/I/J/K/L/M no answer and
  no N; middle-choice Failed at K A/B/C/D/E/F/G/H/I/J/K no answer and
  no L/M/N; K/L pruning A/B/C/D/E/F/G/H/I/J/K/L/M/N answer N and no
  X11/Z11/X12/Z12. The existing 50ms sleep is not a readiness barrier;
  the source has no readiness API in the inspected path; note the
  flakiness risk.
- What it proves/doesn't: the thirteenth-choice Answered proves the
  thirteen choices and the chosen-slot updates at A–M; the last-choice
  Failed/Forwarded prove the last-choice classification and the upstream
  `Forwarded` no-ops; the middle-choice Failed at K proves the
  `Failed` classification at the tenth choice, with the response
  stopping at K (before L); the K/L pruning case proves the route
  choice prunes viable forwarder subtrees at K and L (X11/Z11 and
  X12/Z12 absent) while the chosen path is present. They would not
  prove a fourteenth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested
  hops; they would not replace 0407's unit tests/convergence or 0420/
  0421/0423/0425/0427/0428/0429/0430/0431/0432/0433/0434's one-/two-/
  three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-/twelve-choice
  scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-neighbor
  current tests, and the absence of a thirteenth-choice, late
  middle-choice (K) `Failed`, or K/L non-chosen forwarder-subtree
  multi-hop test; the one-/two-/three-/four-/five-/six-/seven-/
  eight-/nine-/ten-/eleven-/twelve-choice designs are Proposed, not
  current source tests. Documented intent for the
  `route`/`observe_hop`/`forward_and_observe` comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal. Proposed for the thirteenth-choice
  topology, the fixed-source/expected-route control, the
  thirteenth-engine (or ten-engine for the middle-choice Failed at K,
  or thirteenth-plus-four-engine for the K/L pruning)
  snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed at K, the K/L pruning case, and the assertions
  (none present in the source repo; the source repo is not modified).
  Inferred for the f32 tolerance and exact stored last-bit differences,
  fixed-source reproducibility, the non-chosen
  non-multiplication/normalization rescaling, the expected-route
  computation, K choosing L over X11 and L choosing M over X12, the
  middle-choice failure being observed by K while J sees `Forwarded`,
  the Failed response stopping at K (before L) while the K/L pruning
  response includes the chosen path through N and excludes
  X11/Z11/X12/Z12, and determinism with fixed sources. Unknown for
  whether to add the test, the exact pads/fixed sources, whether to
  assert only the first two slots or all 32, whether to add a
  fourteenth choice or a longer chain, whether the `Forwarded`
  scenario should use `NoRoute` or `TooManyHops`, whether the pruning
  subtrees should use live answerers Z11/Z12 or dead leaves, and
  whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0434: no source head moved; 0435 documents the
thirteenth-choice/late middle-choice `Failed` at K and K/L pruning multi-hop/multi-choice
pad/route test named by 0434's next investigation as Proposed and does
not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/
0427/0428/0429/0430/0431/0432/0433/0434. The source repository is not
modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was
`SCORE: -1285`, exit 1 by design.

## Next investigation

Named next file/symbol: a fourteenth-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, or a client-policy implementation if the source team adopts
the proposed 0426 harness, using `Engine::route`/`Engine::handle`/
`Engine::observe_hop` and `socket::forward_and_observe` for the chain
cases and the test-only `decide`/`Action`/stub transport for the
policy case. The thirteenth-choice/late middle-choice and K/L pruning
design is closed as documentation; the next mechanism is a longer
chain, another pruning position, or an adopted client-policy
implementation.

SCORE: -1285

## 2026-12-07 — finding 0436: fourteenth-choice / late middle-choice Failed and pruning test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0436 adds
`findings/0436-fourteenth-choice-late-failed-and-pruning-test.md` and records
the fourteenth-choice/late middle-choice `Failed` at M and M/N pruning test
named by 0435's next investigation:

- The fourteenth-choice topology: A chooses B/X1, B C/X2, C D/X3,
  D E/X4, E F/X5, F G/X6, G H/X7, H I/X8, I J/X9, J K/X10,
  K L/X11, L M/X12, M N/X13, and N O/X14, with O the leaf and
  X1–X14 non-chosen answerers. There are fourteen choice points A–N.
  The pads at A–N are independent 32-slot pads; the first two slots
  are routing and the rest normalization padding. The test keeps the
  relevant `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots
  the pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, E's fifth, F's sixth, G's seventh, H's
  eighth, I's ninth, J's tenth, K's eleventh, L's twelfth, M's
  thirteenth, and N's fourteenth. Fixed `RandomSource` values or the
  real source can be used; the test should not assume the first
  neighbor is chosen, and the pads/fixed sources should be
  chosen/verified so the expected choices are B at A, C at B, D at C,
  E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K,
  M at L, N at M, and O at N. In the middle-choice Failed at M, M's
  computed choice must be N, not X13. In the pruning case, M's
  computed choice must be N, not X13, and N's computed choice must be
  O, not X14. If `route` says X13 or X14, the pad/fixed source is
  wrong and the case would not test the classification or the pruning.
- Base fourteenth-choice scenarios (the 0435 pattern extended by N->O):
  Answered — A->...->O; O answers; X1–X14 answer but are not chosen;
  response A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with answer O; A–N chosen
  slots gain exp(0.1); X1–X14 not contacted; chosen/other ratios
  ~exp(0.1), means ~1.0. Forwarded at the last choice — O has no
  neighbors/`None` resolver and returns `NoRoute`; N observes O
  `Forwarded` (1.0), relays to M; M/L/K/J/I/H/G/F/E/D/C/B/A observe
  `Forwarded`; response A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with no answer
  (O's contribution is present because O refused); X1–X14 not
  contacted; all chosen/other ratios ~1.0. Failed at the last choice —
  O is dead; N's connect to O fails, so N observes `Failed` on O and
  applies exp(-0.1) to O's slot; N writes the local
  A/B/C/D/E/F/G/H/I/J/K/L/M/N request back unanswered; M observes N
  `Forwarded` (1.0, not `Failed`); L/K/J/I/H/G/F/E/D/C/B/A observe
  `Forwarded`; response A/B/C/D/E/F/G/H/I/J/K/L/M/N with no answer; O
  is not in the contributions; X1–X14 not contacted; N's ratio
  ~exp(-0.1), M/L/K/J/I/H/G/F/E/D/C/B/A ~1.0. The asymmetry: the last
  choice observes the failed connect, the upstream nodes see
  `Forwarded`, and the Failed response stops at N, unlike Forwarded
  where the refuser O is present.
- New middle-choice Failed at M: M's chosen N is a dead forwarder
  (bind-then-drop); N's intended O is not started, and O is not
  reached. The expected choices are ... L chooses M, and M chooses N;
  M's computed choice must be N, not X13. M's connect to N fails, so
  M observes `Failed` on N and applies exp(-0.1) to N's slot; M writes
  the local A/B/C/D/E/F/G/H/I/J/K/L/M request back unanswered. L
  observes M `Forwarded` (1.0, not `Failed`); K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0). The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M with `answer: None`; N/O are not in the
  contributions because M's connect to N failed. X1–X12 are not
  contacted; X13 is not contacted; X14 is not contacted because N/O
  are not reached. M's chosen/other ratio is ~exp(-0.1);
  L/K/J/I/H/G/F/E/D/C/B/A's are ~1.0. The failure is observed by M,
  the eleventh choice, while L/K/J/I/H/G/F/E/D/C/B/A only see
  `Forwarded`; the Failed response stops at M, before N. This is the
  fourteenth-choice counterpart of 0435's late middle-choice Failed at
  K, 0434's Failed at I, 0429's Failed at B, 0428's Failed at C, and
  0415's unreachable-next-hop test; it would prove the `Failed`
  classification at a late non-final choice, the chosen-slot penalty
  at M, the upstream `Forwarded` no-ops, the contribution sequence
  stopping at M, and the non-chosen non-contact/non-multiplication. It
  would not prove a fifteenth-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops.
- New M/N pruning — non-chosen forwarder subtrees: M's chosen N is
  the live path; M's non-chosen X13 is a forwarder to Z13 (Z13
  answers); N's chosen O is the live path; N's non-chosen X14 is a
  forwarder to Z14 (Z14 answers); X1–X12 are non-chosen
  answerers/leaves as applicable. M's computed choice must be N, not
  X13; N's computed choice must be O, not X14. The chosen path
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O is active; O answers. X13/Z13 and
  X14/Z14 are viable alternatives but are not chosen; they must not
  appear in the contributions or be contacted. M's chosen/other ratio
  is ~exp(0.1) after N is `Answered`; N's is ~exp(0.1) after O is
  `Answered`; the upstream A/B/C/D/E/F/G/H/I/J/K/L/O chosen/other
  ratios are ~exp(0.1) as the chosen path is answered. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with answer O; X13/Z13 and X14/Z14
  are absent. This proves the route choice prunes viable forwarder
  subtrees at M and N: M chose N over X13, N chose O over X14, the
  chosen path reached O, and X13/Z13/X14/Z14 were never contacted. It
  would not prove a fifteenth-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops.
- Assertions: for the middle-choice Failed at M, keep the A–M
  `Arc<Mutex<Engine>>` clones outside `serve_on` (N is dead, so there
  is no N engine); snapshot the thirteen pre-forward pads A–M; after
  `send` returns, read all thirteen; then abort. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M with no answer; N/O are absent;
  X1–X14 are absent. M's ratio ~exp(-0.1); L/K/J/I/H/G/F/E/D/C/B/A
  ~1.0. For the M/N pruning, keep the chosen-path engines A–O outside
  `serve_on`; X13/Z13 and X14/Z14 are served but not contacted. If
  their pads are asserted, keep their clones outside too, but the core
  assertion is the absence of X13/Z13 and X14/Z14 from the contributions
  and the presence of the chosen path. Snapshot the chosen-path
  pre-forward pads A–O; after `send` returns, read them; then abort.
  The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with answer O; no
  X13/Z13/X14/Z14; M/N chosen/other ~exp(0.1); upstream
  A/B/C/D/E/F/G/H/I/J/K/L/O ~exp(0.1). The test must assert the
  expected choice at M is N, not X13, and at N is O, not X14. For the
  base fourteenth-choice cases, keep A–N clones outside for the
  Answered/Failed-last-choice cases and snapshot A–N; for the
  last-choice Forwarded, O is alive and its pad can be snapshotted
  too, but O's chosen slot is the `Forwarded` no-op; the key assertions
  are A–N. Each pad is 32 slots; the first two are routing and the rest
  padding; assert the chosen/other ratio and the whole-pad mean at
  each choosing node, not the non-chosen slot's absolute pre-send
  value (normalization can rescale it). Use f32-relative tolerance
  (0416's values are f64 derivations and the code stores f32). The
  `Answered`/`Failed` ratios are exp(0.1)/exp(-0.1); the `Forwarded`
  case is ~1.0 on an already normalized/floored pad; the floor (0.01)
  should not bind in these one-hop-per-node cases, and floor/recovery
  belongs to 0407. Assert the response answer, the contribution
  sequence, and the absence of X1–X14 and unreachable targets:
  Answered A/B/C/D/E/F/G/H/I/J/K/L/M/N/O answer O; last-choice
  Forwarded A/B/C/D/E/F/G/H/I/J/K/L/M/N/O no answer; last-choice
  Failed A/B/C/D/E/F/G/H/I/J/K/L/M/N no answer and no O;
  middle-choice Failed at M A/B/C/D/E/F/G/H/I/J/K/L/M no answer and
  no N/O; M/N pruning A/B/C/D/E/F/G/H/I/J/K/L/M/N/O answer O and no
  X13/Z13/X14/Z14. The existing 50ms sleep is not a readiness barrier;
  the source has no readiness API in the inspected path; note the
  flakiness risk.
- What it proves/doesn't: the fourteenth-choice Answered proves the
  fourteen choices and the chosen-slot updates at A–N; the last-choice
  Failed/Forwarded prove the last-choice classification and the upstream
  `Forwarded` no-ops; the middle-choice Failed at M proves the
  `Failed` classification at the eleventh choice, with the response
  stopping at M (before N); the M/N pruning case proves the route
  choice prunes viable forwarder subtrees at M and N (X13/Z13 and
  X14/Z14 absent) while the chosen path is present. They would not
  prove a fifteenth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested
  hops; they would not replace 0407's unit tests/convergence or 0420/
  0421/0423/0425/0427/0428/0429/0430/0431/0432/0433/0434/0435's one-/two-/
  three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-/twelve-/
  thirteen-choice scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-neighbor
  current tests, and the absence of a fourteenth-choice, late
  middle-choice (M) `Failed`, or M/N non-chosen forwarder-subtree
  multi-hop test; the one-/two-/three-/four-/five-/six-/seven-/
  eight-/nine-/ten-/eleven-/twelve-/thirteenth-choice designs are
  Proposed, not current source tests. Documented intent for the
  `route`/`observe_hop`/`forward_and_observe` comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal. Proposed for the fourteenth-choice
  topology, the fixed-source/expected-route control, the
  fourteenth-engine (or eleven-engine for the middle-choice Failed at
  M, or fourteenth-plus-four-engine for the M/N pruning)
  snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed at M, the M/N pruning case, and the assertions
  (none present in the source repo; the source repo is not modified).
  Inferred for the f32 tolerance and exact stored last-bit differences,
  fixed-source reproducibility, the non-chosen
  non-multiplication/normalization rescaling, the expected-route
  computation, M choosing N over X13 and N choosing O over X14, the
  middle-choice failure being observed by M while L sees `Forwarded`,
  the Failed response stopping at M (before N) while the M/N pruning
  response includes the chosen path through O and excludes
  X13/Z13/X14/Z14, and determinism with fixed sources. Unknown for
  whether to add the test, the exact pads/fixed sources, whether to
  assert only the first two slots or all 32, whether to add a
  fifteenth choice or a longer chain, whether the `Forwarded`
  scenario should use `NoRoute` or `TooManyHops`, whether the pruning
  subtrees should use live answerers Z13/Z14 or dead leaves, and
  whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0435: no source head moved; 0436 documents the
fourteenth-choice/late middle-choice `Failed` at M and M/N pruning multi-hop/multi-choice
pad/route test named by 0435's next investigation as Proposed and does
not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/
0427/0428/0429/0430/0431/0432/0433/0434/0435. The source repository
is not modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was
`SCORE: -1304`, exit 1 by design.

## Next investigation

Named next file/symbol: a fifteenth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
fourteenth-choice/late middle-choice and M/N pruning design is closed as
documentation; the next mechanism is a longer chain, another pruning
position, or an adopted client-policy implementation.

SCORE: -1304

## 2026-12-07 — finding 0437: fifteenth-choice / late middle-choice Failed and pruning test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0437 adds
`findings/0437-fifteenth-choice-late-failed-and-pruning-test.md` and records
the fifteenth-choice/late middle-choice `Failed` at N and N/O pruning test
named by 0436's next investigation:

- The fifteenth-choice topology: A chooses B/X1, B C/X2, C D/X3,
  D E/X4, E F/X5, F G/X6, G H/X7, H I/X8, I J/X9, J K/X10,
  K L/X11, L M/X12, M N/X13, N O/X14, and O P/X15, with P the leaf
  and X1–X15 non-chosen answerers. There are fifteen choice points
  A–O. The pads at A–O are independent 32-slot pads; the first two
  slots are routing and the rest normalization padding. The test keeps
  the relevant `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots
  the pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's
  seed is A's own contribution (first in the response), B's second,
  C's third, D's fourth, E's fifth, F's sixth, G's seventh, H's
  eighth, I's ninth, J's tenth, K's eleventh, L's twelfth, M's
  thirteenth, N's fourteenth, and O's fifteenth. Fixed `RandomSource`
  values or the real source can be used; the test should not assume
  the first neighbor is chosen, and the pads/fixed sources should be
  chosen/verified so the expected choices are B at A, C at B, D at C,
  E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K,
  M at L, N at M, O at N, and P at O. In the middle-choice Failed at N,
  N's computed choice must be O, not X14. In the pruning case, N's
  computed choice must be O, not X14, and O's computed choice must be
  P, not X15. If `route` says X14 or X15, the pad/fixed source is
  wrong and the case would not test the classification or the pruning.
- Base fifteenth-choice scenarios (the 0436 pattern extended by O->P):
  Answered — A->...->P; P answers; X1–X15 answer but are not chosen;
  response A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P with answer P; A–O chosen
  slots gain exp(0.1); X1–X15 not contacted; chosen/other ratios
  ~exp(0.1), means ~1.0. Forwarded at the last choice — P has no
  neighbors/`None` resolver and returns `NoRoute`; O observes P
  `Forwarded` (1.0), relays to N; N/O/M/L/K/J/I/H/G/F/E/D/C/B/A observe
  `Forwarded`; response A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P with no answer
  (P's contribution is present because P refused); X1–X15 not
  contacted; all chosen/other ratios ~1.0. Failed at the last choice —
  P is dead; O's connect to P fails, so O observes `Failed` on P and
  applies exp(-0.1) to P's slot; O writes the local
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O request back unanswered; N observes O
  `Forwarded` (1.0, not `Failed`); M/L/K/J/I/H/G/F/E/D/C/B/A observe
  `Forwarded`; response A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with no answer;
  P is not in the contributions; X1–X15 not contacted; O's ratio
  ~exp(-0.1), N/M/L/K/J/I/H/G/F/E/D/C/B/A ~1.0. The asymmetry: the
  last choice observes the failed connect, the upstream nodes see
  `Forwarded`, and the Failed response stops at O, unlike Forwarded
  where the refuser P is present.
- New middle-choice Failed at N: N's chosen O is a dead forwarder
  (bind-then-drop); O's intended P is not started, and P is not
  reached. The expected choices are ... M chooses N, and N chooses O;
  N's computed choice must be O, not X14. N's connect to O fails, so
  N observes `Failed` on O and applies exp(-0.1) to O's slot; N writes
  the local A/B/C/D/E/F/G/H/I/J/K/L/M/N request back unanswered. M
  observes N `Forwarded` (1.0, not `Failed`); L/K/J/I/H/G/F/E/D/C/B/A
  observe `Forwarded` (1.0). The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N with `answer: None`; O/P are not in the
  contributions because N's connect to O failed. X1–X13 are not
  contacted; X14 is not contacted; X15 is not contacted because O/P
  are not reached. N's chosen/other ratio is ~exp(-0.1);
  M/L/K/J/I/H/G/F/E/D/C/B/A's are ~1.0. The failure is observed by N,
  the twelfth choice, while M/L/K/J/I/H/G/F/E/D/C/B/A only see
  `Forwarded`; the Failed response stops at N, before O. This is the
  fifteenth-choice counterpart of 0436's late middle-choice Failed at
  N, 0435's Failed at K, 0434's Failed at I, 0429's Failed at B, 0428's
  Failed at C, and 0415's unreachable-next-hop test; it would prove the
  `Failed` classification at a late non-final choice, the chosen-slot
  penalty at N, the upstream `Forwarded` no-ops, the contribution
  sequence stopping at N, and the non-chosen non-contact/
  non-multiplication. It would not prove a sixteenth-choice or longer
  chain, the convergence/recovery horizon (0407), pad persistence, the
  client policy (0417/0419/0422/0424/0426), or `Forwarded` propagation
  beyond the tested hops.
- New N/O pruning — non-chosen forwarder subtrees: N's chosen O is
  the live path; N's non-chosen X14 is a forwarder to Z14 (Z14
  answers); O's chosen P is the live path; O's non-chosen X15 is a
  forwarder to Z15 (Z15 answers); X1–X13 are non-chosen
  answerers/leaves as applicable. N's computed choice must be O, not
  X14; O's computed choice must be P, not X15. The chosen path
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P is active; P answers. X14/Z14 and
  X15/Z15 are viable alternatives but are not chosen; they must not
  appear in the contributions or be contacted. N's chosen/other ratio
  is ~exp(0.1) after O is `Answered`; O's is ~exp(0.1) after P is
  `Answered`; the upstream A/B/C/D/E/F/G/H/I/J/K/L/M/P chosen/other
  ratios are ~exp(0.1) as the chosen path is answered. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P with answer P; X14/Z14 and X15/Z15
  are absent. This proves the route choice prunes viable forwarder
  subtrees at N and O: N chose O over X14, O chose P over X15, the
  chosen path reached P, and X14/Z14/X15/Z15 were never contacted. It
  would not prove a sixteenth-choice or longer chain, the
  convergence/recovery horizon (0407), pad persistence, the client
  policy (0417/0419/0422/0424/0426), or `Forwarded` propagation beyond
  the tested hops.
- Assertions: for the middle-choice Failed at N, keep the A–N
  `Arc<Mutex<Engine>>` clones outside `serve_on` (O is dead, so there
  is no O engine); snapshot the fourteen pre-forward pads A–N; after
  `send` returns, read all fourteen; then abort. The response is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N with no answer; O/P are absent;
  X1–X15 are absent. N's ratio ~exp(-0.1); M/L/K/J/I/H/G/F/E/D/C/B/A
  ~1.0. For the N/O pruning, keep the chosen-path engines A–P outside
  `serve_on`; X14/Z14 and X15/Z15 are served but not contacted. If
  their pads are asserted, keep their clones outside too, but the core
  assertion is the absence of X14/Z14 and X15/Z15 from the contributions
  and the presence of the chosen path. Snapshot the chosen-path
  pre-forward pads A–P; after `send` returns, read them; then abort.
  The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P with answer P; no
  X14/Z14/X15/Z15; N/O chosen/other ~exp(0.1); upstream
  A/B/C/D/E/F/G/H/I/J/K/L/M/P ~exp(0.1). The test must assert the
  expected choice at N is O, not X14, and at O is P, not X15. For the
  base fifteenth-choice cases, keep A–O clones outside for the
  Answered/Failed-last-choice cases and snapshot A–O; for the
  last-choice Forwarded, P is alive and its pad can be snapshotted
  too, but P's chosen slot is the `Forwarded` no-op; the key assertions
  are A–O. Each pad is 32 slots; the first two are routing and the rest
  padding; assert the chosen/other ratio and the whole-pad mean at
  each choosing node, not the non-chosen slot's absolute pre-send
  value (normalization can rescale it). Use f32-relative tolerance
  (0416's values are f64 derivations and the code stores f32). The
  `Answered`/`Failed` ratios are exp(0.1)/exp(-0.1); the `Forwarded`
  case is ~1.0 on an already normalized/floored pad; the floor (0.01)
  should not bind in these one-hop-per-node cases, and floor/recovery
  belongs to 0407. Assert the response answer, the contribution
  sequence, and the absence of X1–X15 and unreachable targets:
  Answered A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P answer P; last-choice
  Forwarded A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P no answer; last-choice
  Failed A/B/C/D/E/F/G/H/I/J/K/L/M/N/O no answer and no P;
  middle-choice Failed at N A/B/C/D/E/F/G/H/I/J/K/L/M/N no answer and
  no O/P; N/O pruning A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P answer P and no
  X14/Z14/X15/Z15. The existing 50ms sleep is not a readiness barrier;
  the source has no readiness API in the inspected path; note the
  flakiness risk.
- What it proves/doesn't: the fifteenth-choice Answered proves the
  fifteen choices and the chosen-slot updates at A–O; the last-choice
  Failed/Forwarded prove the last-choice classification and the upstream
  `Forwarded` no-ops; the middle-choice Failed at N proves the
  `Failed` classification at the twelfth choice, with the response
  stopping at N (before O); the N/O pruning case proves the route
  choice prunes viable forwarder subtrees at N and O (X14/Z14 and
  X15/Z15 absent) while the chosen path is present. They would not
  prove a sixteenth-choice or longer chain, the convergence/recovery
  horizon (0407), pad persistence, the client policy (0417/0419/
  0422/0424/0426), or `Forwarded` propagation beyond the tested
  hops; they would not replace 0407's unit tests/convergence or 0420/
  0421/0423/0425/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436's one-/two-/
  three-/four-/five-/six-/seven-/eight-/nine-/ten-/eleven-/twelve-/
  thirteen-/fourteen-choice scenarios.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification, the one-neighbor
  current tests, and the absence of a fifteenth-choice, late
  middle-choice (N) `Failed`, or N/O non-chosen forwarder-subtree
  multi-hop test; the one-/two-/three-/four-/five-/six-/seven-/
  eight-/nine-/ten-/eleven-/twelve-/thirteen-/fourteen-choice designs
  are Proposed, not current source tests. Documented intent for the
  `route`/`observe_hop`/`forward_and_observe` comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal. Proposed for the fifteenth-choice
  topology, the fixed-source/expected-route control, the
  fifteenth-engine (or twelve-engine for the middle-choice Failed at
  N, or fifteenth-plus-four-engine for the N/O pruning)
  snapshot/read-after-response pattern, the base scenarios, the
  middle-choice Failed at N, the N/O pruning case, and the assertions
  (none present in the source repo; the source repo is not modified).
  Inferred for the f32 tolerance and exact stored last-bit differences,
  fixed-source reproducibility, the non-chosen
  non-multiplication/normalization rescaling, the expected-route
  computation, N choosing O over X14 and O choosing P over X15, the
  middle-choice failure being observed by N while M sees `Forwarded`,
  the Failed response stopping at N (before O) while the N/O pruning
  response includes the chosen path through P and excludes
  X14/Z14/X15/Z15, and determinism with fixed sources. Unknown for
  whether to add the test, the exact pads/fixed sources, whether to
  assert only the first two slots or all 32, whether to add a
  sixteenth choice or a longer chain, whether the `Forwarded`
  scenario should use `NoRoute` or `TooManyHops`, whether the pruning
  subtrees should use live answerers Z14/Z15 or dead leaves, and
  whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0436: no source head moved; 0437 documents the
fifteenth-choice/late middle-choice `Failed` at N and N/O pruning multi-hop/multi-choice
pad/route test named by 0436's next investigation as Proposed and does
not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/
0427/0428/0429/0430/0431/0432/0433/0434/0435/0436. The source repository
is not modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was
`SCORE: -1323`, exit 1 by design.

## Next investigation

Named next file/symbol: a sixteenth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
fifteenth-choice/late middle-choice and N/O pruning design is closed as
documentation; the next mechanism is a longer chain, another pruning
position, or an adopted client-policy implementation.

SCORE: -1323

## 2026-12-07 — finding 0438: cyclic two-hop TooManyHops test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0438 adds
`findings/0438-cyclic-two-hop-toomanyhops-test.md` and records the
cyclic two-hop TooManyHops test, a different mechanism from the linear
chain series named by 0437's next investigation as the alternative
longer-cycle/pruning direction:

- The cyclic topology: A (origin) neighbors B and X1, pad favors B;
  B neighbors A and X2, pad favors A; X1/X2 are non-chosen answerers
  or leaves. A and B each have independent 32-slot pads, first two
  slots routing, the rest normalization padding. The test keeps the
  A/B `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts. The expected choices are computed with `route`
  from the pre-forward pads and the contribution chain values: A's seed
  is A's own contribution (first in the response), B's is B's own
  (second). Fixed `RandomSource` values or the real source can be used;
  the test should not assume the first neighbor is chosen, and the
  pads/fixed sources should be chosen/verified so the expected choices
  are B at A and A at B. If `route` says X1 or X2 at either node, the
  pad/fixed source is wrong and the case is not a cycle.
- Hop order and the budget: A receives the request, appends A (1),
  resolves to `None`, checks `1 >= 64` (false), routes to B, and
  returns `RouteTo(B)`; A's `forward_and_observe` writes the request
  to B, reads B's response, classifies B's `answer: None` response as
  `Forwarded`, calls `observe_hop(B, Forwarded)`, and relays the
  response to the client; the pad observation at A is a `Forwarded`
  no-op. B receives the request, appends B (2), resolves to `None`,
  checks `2 >= 64` (false), routes to A, and returns `RouteTo(A)`; B's
  forward observes A as `Forwarded` and relays. The cycle repeats;
  the response grows A, B, A, B, ... by two contributions per cycle.
  When B receives a request already carrying 63 contributions, it
  appends B (64), resolves to `None`, checks `64 >= 64` (true), and
  returns `TooManyHops` without routing. The response from that B
  carries 64 contributions, alternating A/B and ending with B. The
  response is relayed back through A and B; each observes the next hop
  as `Forwarded` (the response has `answer: None`) and relays it. The
  client receives the 64-contribution request with `answer: None`.
  The budget is checked after the resolver attempt, so a node that
  could answer would answer regardless of the chain length; here
  neither A nor B has an answering resolver, so the budget decides.
  The `Forwarded` classification is the answer-absent case, not a
  failure; the pad is not multiplied. The non-chosen X1/X2 are never
  contacted, so the request cannot terminate there.
- Response and pad assertions: the response is a `Request` with
  `answer: None`; exactly 64 contributions, alternating A/B:
  A, B, A, B, ..., B (64 contributions; B is the node that reaches
  the budget); no X1/X2 contributions; and the final response's last
  contribution is B (the node that returned `TooManyHops`). The pads
  at A and B are updated by `Forwarded` no-ops at every relay; on an
  already normalized/floored pad, a `Forwarded` no-op leaves the pad
  unchanged, so the chosen/other ratio and whole-pad mean at A and B
  should be ~1.0, not exact f64 equality. The floor (0.01) should not
  bind in these one-hop-per-cycle cases; floor/recovery belongs to
  0407. The non-chosen X1/X2 slots are not multiplied by the outcome;
  normalization can rescale them, so assert the chosen/other ratio and
  mean, not the non-chosen slot's absolute pre-send value. Use
  f32-relative tolerance (the code stores `f32`; 0416's values are
  f64 derivations).
- The test would prove: the 64-contribution budget is reached and
  returns `TooManyHops` under a pad-chosen cycle; the response
  alternates A/B for exactly 64 contributions and ends with B; the
  non-chosen X1/X2 are not contacted and do not appear; every forward
  is classified `Forwarded`, so the A/B pads are effectively unchanged
  on the already normalized/floored pad; and the `TooManyHops`
  classification is distinct from a `NoRoute` or a `Failed` forward
  (the connections succeed, so it is not a failure). It would not prove
  a linear 64-hop chain (0414 covers the budget in that shape),
  convergence/recovery (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or a cycle that terminates by a different
  mechanism. It would not replace 0414's TooManyHops tests or the
  0420–0437 chain designs.
- Assertion boundaries: keep the A/B `Arc<Mutex<Engine>>` clones outside
  `serve_on` (there are only two engines; both are live). Snapshot the
  A/B pre-forward pads; after `send` returns, read both; then abort. Do
  not abort before the reads. The first two slots at A and B are
  routing slots; the rest are normalization padding. Do not treat slots
  past the first two as routing slots. Assert the chosen/other ratio
  and the whole-pad mean at A and B, not the non-chosen slot's absolute
  pre-send value (normalization can rescale it). The response's
  contribution sequence must be exactly 64 entries and alternate A/B;
  the answer must be `None`; X1/X2 must be absent. If the sequence is
  not 64 or does not alternate, the pad/fixed source did not produce
  the intended cycle and the case is invalid. The existing 50ms sleep
  is not a readiness barrier; the proposed test can use the existing
  pattern but should not depend on the sleep as a guarantee; note the
  flakiness risk. The source has no readiness API in the inspected path.
  The cycle is 64 contributions deep, so a test timeout should be
  generous; the current `UPSTREAM_TIMEOUT` is 30s per connection/hop,
  not an overall request deadline. The source has no overall request
  deadline in the inspected path; the test should use a client timeout
  that comfortably exceeds 64 hops. The test would prove the cycle and
  the budget boundary, not a longer cycle or a different budget. The 64
  is `MAX_ROUTE_HOPS`; a test that changes the budget would test a
  different constant.
- Labels: Implemented for the 64-contribution budget
  (`engine.rs:544-546`), the `TooManyHops`/`NoRoute`/`RouteTo`
  classification (`engine.rs:454-466`, `548-557`), the `Forwarded`
  no-op (`engine.rs:571-584`), the `forward_and_observe` classification
  and relay (`socket.rs:617-654`), and the absence of a
  cycle/TooManyHops multi-choice test; the 0420–0437 chain designs are
  Proposed, not current source tests. Documented intent for the
  `route`/`observe_hop`/`forward_and_observe` comments about weighted
  preference, the floor/exploration guarantee, and the carrier being
  the only learning signal. Proposed for the cyclic topology, the
  fixed-source/expected-route control, the two-engine
  snapshot/read-after-response pattern, the TooManyHops scenario, and
  the assertions (none present in the source repo; the source repo is
  not modified). Inferred for the 64 alternating contributions ending
  with B, the every-forward `Forwarded` no-op and unchanged pads on
  the already normalized/floored pad, the non-chosen X1/X2 non-contact,
  the response being `TooManyHops` rather than `NoRoute` or `Failed`,
  the 64 being `MAX_ROUTE_HOPS`, and determinism with fixed sources.
  Unknown for whether to add the test, the exact pads/fixed sources,
  whether to assert only the first two slots or all 32, whether to use
  a 64-contribution cycle or a different budget, and whether the source
  repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0437: no source head moved; 0438 documents the cyclic
two-hop TooManyHops multi-choice pad/route test, a different mechanism
from the linear chain series, named by 0437's next investigation as the
alternative longer-cycle/pruning direction. It does not supersede
0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/
0430/0431/0432/0433/0434/0435/0436/0437. The source repository is
not modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was
`SCORE: -1342`, exit 1 by design.

## Next investigation

Named next file/symbol: a sixteenth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
or a client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
cyclic two-hop TooManyHops design is closed as documentation; the next
mechanism is a longer chain, another cycle/budget case, or an adopted
client-policy implementation.

SCORE: -1342

## 2026-12-07 — finding 0439: dead non-chosen neighbor vs live chosen forwarder test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0439 adds
`findings/0439-dead-non-chosen-vs-live-forwarder-test.md` and records the
dead non-chosen neighbor vs live chosen forwarder test, a different mechanism
from the linear chain and the 2-cycle named by 0438's next investigation as
the alternative multi-choice classification direction:

- 0415's unreachable test has A with one dead neighbor and a `None`
  resolver; the dead neighbor is the chosen hop, so A observes `Failed`
  and writes the local request back with one contribution. 0420–0438
  documented chosen forwarders and non-chosen answerers, but not a
  dead non-chosen neighbor at the origin while a live chosen forwarder
  carries the request. The topology: A neighbors B (live forwarder to
  C) and X1 (dead address), A's pad favors B; B has one neighbor C
  and no resolver; C answers `"answer-from-c"`; X1 is not an engine.
  The pads at A/B are independent 32-slot pads, first two routing, the
  rest normalization padding. The test keeps the A/B/C
  `Arc<Mutex<Engine>>` clones outside `serve_on`, snapshots the A/B
  pre-forward pads, sends one request, reads the pads after `send`
  returns, then aborts; C's pad can be snapshotted too, but C has no
  neighbors and answers. X1 is only a dead address in A's neighbor
  list. The expected choices are computed with `route` from the
  pre-forward pads and the contribution chain values: A's seed is A's
  own contribution (first in the response), B's is B's own (second).
  Fixed `RandomSource` values or the real source can be used; the test
  should not assume the first neighbor is chosen, and the pads/fixed
  sources should be chosen/verified so the expected choices are B at A
  and C at B. If `route` says X1 at A, the pad/fixed source is wrong
  and the case is not a dead non-chosen avoidance.
- Hop order: A appends A (1), resolves to `None`, checks
  `1 >= 64` (false), routes to B (computed), and returns
  `RouteTo(B)`. A's `forward_and_observe` writes to B, reads C's
  answer response, classifies it as `Answered` (it has
  `answer == "answer-from-c"`), calls `observe_hop(B, Answered)`, and
  relays. B appends B (2), resolves to `None`, checks
  `2 >= 64` (false), routes to C (computed), and returns
  `RouteTo(C)`. B's forward to C reads C's answer, classifies it as
  `Answered`, calls `observe_hop(C, Answered)`, and relays. C appends
  C (3), resolves to `Some("answer-from-c")`, sets the answer, records
  the dream, and returns `Answered`; C does not call `observe_hop` for
  itself. The response to the client is the original request with three
  contributions (A/B/C), `answer == "answer-from-c"`, and no X1
  contribution. A observed B `Answered`, so A's B slot gains
  `exp(HOP_STEP)`; B observed C `Answered`, so B's C slot gains
  `exp(HOP_STEP)`. A's X1 slot is not multiplied because X1 was never
  contacted; normalization can still rescale it. B's non-chosen
  padding is not multiplied; normalization can rescale it. The floor
  (0.01) should not bind in these one-hop-per-node cases; floor/recovery
  belongs to 0407.
- The key contrast with 0415: 0415's dead neighbor is the chosen hop,
  so the `Failed` observation is applied to it and the response has one
  contribution and no answer. Here X1 is non-chosen and never
  contacted, so there is no `Failed` observation for X1; the chosen B
  is observed `Answered` and gains. The response has the full A/B/C
  chain and the answer. The dead non-chosen neighbor's presence in the
  neighbor list does not by itself produce a failure; only contacting
  it would.
- Assertions: keep the A/B/C `Arc<Mutex<Engine>>` clones outside
  `serve_on`. Snapshot the A/B pre-forward pads; after `send` returns,
  read A/B (and C if the test wants to assert C's unchanged pad); then
  abort. Do not abort before the reads. X1 is not an engine, so there
  is no X1 clone; X1 is a dead address in A's neighbor list. The first
  two slots at A and B are routing slots; the rest are normalization
  padding. Assert the chosen/other ratio and the whole-pad mean at A
  (B vs X1) and B (C vs padding), not the non-chosen slot's absolute
  pre-send value (normalization can rescale it). Use f32-relative
  tolerance; the code stores `f32` and 0416's values are f64
  derivations. The `Answered` ratios are `exp(0.1)`; the floor (0.01)
  should not bind; floor/recovery belongs to 0407. Assert the response's
  contribution sequence is A/B/C, the answer is `"answer-from-c"`, and
  X1 is absent. If the sequence includes X1 or the answer is absent,
  the pad/fixed source did not choose B or C and the case is invalid.
  If A's chosen/other ratio is not ~`exp(0.1)`, the dead X1 was
  contacted or the pad logic differs from the inspected source; stop
  and re-check the source, not the test's arithmetic. The existing 50ms
  sleep is not a readiness barrier; the source has no readiness API in
  the inspected path; note the flakiness risk. The test would prove A
  chooses B over dead X1, X1 is not contacted and receives no `Failed`
  observation, B observes C `Answered`, the response is A/B/C with the
  C answer, and the chosen/other ratios move on the chosen live hops.
  It would not prove a multi-choice chain, convergence/recovery (0407),
  pad persistence, the client policy (0417/0419/0422/0424/0426), or a
  dead chosen neighbor (0415 covers that). It would not replace 0415's
  unreachable test or the 0420–0438 chain/cycle designs.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0415 single-dead-neighbor test
  (`socket.rs:798-837`), and the absence of a dead non-chosen neighbor
  vs live chosen forwarder multi-choice test; the 0420–0438 chain and
  cycle designs are Proposed, not current source tests. Documented
  intent for the `route`/`observe_hop`/`forward_and_observe` comments
  about weighted preference, the floor/exploration guarantee, and the
  carrier being the only learning signal. Proposed for the topology,
  the fixed-source/expected-route control, the three-engine
  snapshot/read-after-response pattern, the dead non-chosen case, and
  the assertions (none present in the source repo; the source repo is
  not modified). Inferred for the f32 tolerance and exact stored
  last-bit differences, fixed-source reproducibility, the non-chosen X1
  slot not being multiplied (normalization may rescale it), the
  expected-route computation, A choosing B over X1 and B choosing C,
  A observing B `Answered` and B observing C `Answered`, the response
  being A/B/C with the C answer and X1 absent, and determinism with
  fixed sources. Unknown for whether to add the test, the exact
  pads/fixed sources, whether to assert only the first two slots or
  all 32, whether to use a dead non-chosen neighbor at the origin only
  or at multiple positions, and whether the source repo should adopt
  the pattern. No test/engine/server/client/database was run.

Change since 0438: no source head moved; 0439 documents the dead
non-chosen neighbor vs live chosen forwarder multi-choice pad/route
test, a different mechanism from the linear chain and the 2-cycle.
0438's next investigation named a longer chain, another cycle/budget
case, or an adopted client-policy implementation; this finding takes
the real-mechanism alternative: a dead non-chosen neighbor is still
undocumented and closes a gap in the 0415/0420 lineage. It does not
supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/
0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438. The source
repository is not modified; no test/engine/server/client/database was
run. The `goal-check.sh` run after this journal entry was
`SCORE: -1361`, exit 1 by design.

## Next investigation

Named next file/symbol: a sixteenth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
a dead non-chosen neighbor at another position, or a client-policy
implementation if the source team adopts the proposed 0426 harness,
using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and
`socket::forward_and_observe` for the chain/classification cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
dead non-chosen vs live chosen forwarder design is closed as
documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.

SCORE: -1361

## 2026-12-07 — finding 0440: middle dead non-chosen vs live chosen forwarder test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0440 adds
`findings/0440-middle-dead-non-chosen-vs-live-forwarder-test.md` and records the
middle dead non-chosen vs live chosen forwarder test, extending 0439 from the origin to a
middle position named by 0439's next investigation as the another-classification branch:

- The topology: A (origin) neighbors B (live chosen forwarder to C) and
  XA (dead); B neighbors C (live chosen forwarder to D) and X2 (dead);
  C has one neighbor D; D answers "answer-from-d"; XA/X2 are dead
  addresses, not engines. The pads at A/B/C are independent 32-slot
  pads, first two routing, the rest normalization padding. The test
  keeps the A/B/C/D `Arc<Mutex<Engine>>` clones outside `serve_on`,
  snapshots the A/B/C pre-forward pads, sends one request, reads the
  pads after `send` returns, then aborts; D's pad can be snapshotted
  too, but D has no neighbors and answers. XA/X2 are only neighbor-list
  entries. The expected choices are computed with `route` from the
  pre-forward pads and the contribution chain values: A's seed is A's
  own contribution (first in the response), B's is B's own (second),
  and C's is C's own (third). Fixed `RandomSource` values or the real
  source can be used; the test should not assume the first neighbor is
  chosen, and the pads/fixed sources should be chosen/verified so the
  expected choices are B at A, C at B, and D at C. If `route` says XA
  at A or X2 at B, the pad/fixed source is wrong and the case is not a
  dead non-chosen avoidance.
- Hop order: A appends A (1), resolves to `None`, checks
  `1 >= 64` (false), routes to B (computed), and returns
  `RouteTo(B)`. B appends B (2), resolves to `None`, checks
  `2 >= 64` (false), routes to C (computed, not X2), and returns
  `RouteTo(C)`. B's forward to C reads C's response, which after C
  relays D's answer carries `answer == "answer-from-d"`; it classifies
  C as `Answered`, calls `observe_hop(C, Answered)`, and relays. B's X2
  slot is not multiplied because X2 was never contacted. C appends C
  (3), resolves to `None`, checks `3 >= 64` (false), routes to D
  (computed), and returns `RouteTo(D)`. C's forward to D reads D's
  response, which carries the answer, classifies it as `Answered`,
  calls `observe_hop(D, Answered)`, and relays the answer back to B.
  D appends D (4), resolves to `Some("answer-from-d")`, sets the
  answer, records the dream, and returns `Answered`; D does not call
  `observe_hop` for itself. The response to the client is the original
  request with four contributions (A/B/C/D), `answer ==
  "answer-from-d"`, and no X2. A observed B `Answered` (B's response
  carried D's answer), so A's B slot gains `exp(HOP_STEP)`. B observed
  C `Answered` (C's response carried D's answer), so B's C slot gains
  `exp(HOP_STEP)`. C observed D `Answered` (D's response carried the
  answer), so C's D slot gains `exp(HOP_STEP)`. B's X2 slot is not
  multiplied (not contacted); normalization may rescale it. C's
  non-chosen padding is not multiplied; normalization may rescale it.
  The floor (0.01) should not bind in these one-hop-per-node cases;
  floor/recovery belongs to 0407.
- The key contrast with 0439: 0439's dead non-chosen was at the
  origin, and the origin observed the chosen forwarder `Answered`.
  Here the dead non-chosen is at B, a middle node; B observes C
  `Answered`, A observes B `Answered`, and C observes D `Answered`.
  The response includes the full A/B/C/D chain and D's answer; X2 is
  absent. The dead non-chosen does not break the chain, and no node
  observes `Failed` for it.
- Assertions: keep the A/B/C/D `Arc<Mutex<Engine>>` clones outside
  `serve_on`. Snapshot the A/B/C pre-forward pads; after `send` returns,
  read A/B/C (and D if the test wants to assert D's unchanged pad);
  then abort. Do not abort before the reads. XA/X2 are dead addresses,
  not engines; there are no XA/X2 clones. The first two slots at A/B/C
  are routing slots; the rest are normalization padding. Assert the
  chosen/other ratio and the whole-pad mean at A (B vs XA), B (C vs
  X2), and C (D vs padding), not the non-chosen slot's absolute
  pre-send value (normalization can rescale it). Use f32-relative
  tolerance; the code stores `f32` and 0416's values are f64
  derivations. The `Answered` ratios are `exp(0.1)`; the floor (0.01)
  should not bind; floor/recovery belongs to 0407. Assert the response's
  contribution sequence is A/B/C/D, the answer is `"answer-from-d"`,
  and X2 is absent. If the sequence includes X2 or the answer is
  absent, the pad/fixed source did not choose C or D and the case is
  invalid. If B's chosen/other ratio is not ~`exp(0.1)`, the dead X2
  was contacted or the pad logic differs from the inspected source;
  stop and re-check the source, not the test's arithmetic. The same
  check applies at A and C for their chosen slots. The existing 50ms
  sleep is not a readiness barrier; the source has no readiness API in
  the inspected path; note the flakiness risk. The test would prove B
  chooses C over dead X2, X2 is not contacted and receives no `Failed`
  observation, A/B/C observe the chosen `Answered` hops, the response
  is A/B/C/D with D's answer and no X2, and the chosen/other ratios
  move on the chosen live hops. It would not prove a longer chain,
  convergence/recovery (0407), pad persistence, the client policy
  (0417/0419/0422/0424/0426), or a dead chosen neighbor
  (0415/0429–0437 cover that). It would not replace 0439 or the
  0420–0438 chain/cycle designs.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0439 origin dead non-chosen case, the
  0415 single-dead-neighbor test (`socket.rs:798-837`), and the absence
  of a middle dead non-chosen vs live chosen forwarder multi-choice
  test; the 0420–0438 chain/cycle designs are Proposed, not current
  source tests. Documented intent for the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal. Proposed for the topology, the fixed-source/expected-route
  control, the four-engine snapshot/read-after-response pattern, the
  middle dead non-chosen case, and the assertions (none present in the
  source repo; the source repo is not modified). Inferred for the f32
  tolerance and exact stored last-bit differences, fixed-source
  reproducibility, the non-chosen X2 slot not being multiplied
  (normalization may rescale it), the expected-route computation,
  A choosing B/B choosing C/C choosing D, A/B/C observing the chosen
  `Answered` hops, the response being A/B/C/D with D's answer and X2
  absent, and determinism with fixed sources. Unknown for whether to
  add the test, the exact pads/fixed sources, whether to assert only
  the first two slots or all 32, whether to use a dead non-chosen
  neighbor at a middle position only or at multiple positions, and
  whether the source repo should adopt the pattern. No
  test/engine/server/client/database was run.

Change since 0439: no source head moved; 0440 documents the middle
dead non-chosen neighbor vs live chosen forwarder multi-choice pad/route
test, extending 0439 from the origin to a middle position. 0439's next
investigation named a longer chain, another classification at another
position, or an adopted client-policy implementation; this takes the
another-classification branch. It does not supersede
0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/
0430/0431/0432/0433/0434/0435/0436/0437/0438/0439. The source
repository is not modified; no test/engine/server/client/database was
run. The `goal-check.sh` run after this journal entry was
`SCORE: -1380`, exit 1 by design.

## Next investigation

Named next file/symbol: a sixteenth-choice or longer chain with pruning
at another position, a middle-choice classification at another position,
a dead non-chosen neighbor at another position, or a client-policy
implementation if the source team adopts the proposed 0426 harness,
using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and
`socket::forward_and_observe` for the chain/classification cases and
the test-only `decide`/`Action`/stub transport for the policy case. The
middle dead non-chosen design is closed as documentation; the next
mechanism is a longer chain, another classification at another
position, or an adopted client-policy implementation.

SCORE: -1380

## 2026-12-07 — finding 0441: sixteenth-choice chain with a middle dead non-chosen test

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0441 adds
`findings/0441-sixteenth-choice-middle-dead-non-chosen-test.md` and records the
sixteenth-choice chain with a middle dead non-chosen at M, extending 0440 from a short chain to a long chain named by 0440's next investigation as the longer-chain branch:

- The topology: a sixteenth-choice chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q,
  with Q the leaf and X1–X16 non-chosen answerers. M (the thirteenth choice)
  neighbors N (the chosen live forwarder to O) and X13 (dead); M's pad
  favors N; M never contacts X13. The chosen path
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q is active and Q answers
  "answer-from-q". X1–X12 and X14–X16 are non-chosen live
  answerers/leaves; X13 is a dead address, not an engine. The pads at
  A..P are independent 32-slot pads, first two routing, the rest
  normalization padding. The test keeps the A..Q `Arc<Mutex<Engine>>`
  clones outside `serve_on`, snapshots the A..P pre-forward pads, sends
  one request, reads the pads after `send` returns, then aborts; Q's
  pad can be snapshotted too, but Q has no neighbors and answers. X13
  is only a dead address in M's neighbor list. The expected choices are
  computed with `route` from the pre-forward pads and the contribution
  chain values: A's seed is A's own contribution (first in the
  response), B's is B's own (second), ..., M's is M's own (thirteenth),
  N's is N's own (fourteenth), O's is O's own (fifteenth), and P's is
  P's own (sixteenth). Fixed `RandomSource` values or the real source
  can be used; the test should not assume the first neighbor is chosen,
  and the pads/fixed sources should be chosen/verified so the expected
  choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G,
  I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, and
  Q at P. If `route` says X13 at M, the pad/fixed source is wrong and
  the case is not a dead non-chosen avoidance.
- Base sixteenth-choice scenarios (the 0437 fifteenth-choice pattern
  extended by P->Q): Answered A->...->Q with Q answering and
  X1–X16 not chosen; the last-choice Forwarded chain with Q having no
  neighbors/`None` resolver and returning `NoRoute`, so Q is in the
  response and every upstream hop is `Forwarded`; and the last-choice
  Failed chain with Q dead, so P observes `Failed` on Q, penalizes Q's
  slot, writes the local A..P request back, and the response stops at P
  with no Q. The base chosen/other ratios are ~exp(0.1) for Answered,
  ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed
  with the upstream ~1.0. The base assertions are the response answer,
  the contribution sequence, and the absence of X1–X16 and unreachable
  targets. These base scenarios would prove the sixteen choices, the
  chosen-slot updates at A..P, and the last-choice classification plus
  the upstream `Forwarded` no-ops; they do not close the middle dead
  non-chosen at M.
- New middle dead non-chosen at M: A chooses B, B chooses C, C chooses
  D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I,
  I chooses J, J chooses K, K chooses L, L chooses M; M chooses N, not
  X13; N chooses O, O chooses P, P chooses Q. X1–X12 and X14–X16 are
  non-chosen live answerers/leaves; X13 is dead and is not contacted.
  The expected choices are ... L chooses M, and M chooses N. M's
  computed choice must be N, not X13. M's `forward_and_observe` to N
  reads N's response, which after N relays O/P/Q's answer carries
  `answer == "answer-from-q"`; it classifies N as `Answered`, calls
  `observe_hop(N, Answered)`, and relays. M's X13 slot is not
  multiplied because X13 was never contacted; normalization may rescale
  it. N's X14 slot is not multiplied (not chosen); O's X15 slot is not
  multiplied (not chosen); P's X16 slot is not multiplied (not chosen).
  The chosen/other ratios at A..P are ~exp(0.1) for their chosen slots;
  the non-chosen slots are not multiplied, though normalization can
  rescale them. The response to the client is the original request with
  seventeen contributions (A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q),
  `answer == "answer-from-q"`, and no X13. The observed hops are
  A->B, B->C, ..., L->M, M->N, N->O, O->P, P->Q, all `Answered`. M
  observed N `Answered`, so M's N slot gains `exp(HOP_STEP)`; M's X13
  slot is not multiplied. The upstream A..L and downstream N/P chosen
  slots also gain `exp(HOP_STEP)` as the chosen path is answered. The
  floor (0.01) should not bind in these one-hop-per-node cases;
  floor/recovery belongs to 0407. The key contrast with 0439/0440:
  those had a dead non-chosen at the origin or at B in a short chain.
  Here it is at M in a sixteenth-choice chain, and the chain continues
  through N/O/P/Q. The response has the full seventeen contributions
  and Q's answer; X13 is absent. The dead non-chosen does not stop the
  chain, and no node observes `Failed` for it.
- Assertions: keep the A..Q `Arc<Mutex<Engine>>` clones outside
  `serve_on`. Snapshot the A..P pre-forward pads; after `send` returns,
  read A..P (and Q if the test wants to assert Q's unchanged pad); then
  abort. Do not abort before the reads. X13 is a dead address, not an
  engine; there is no X13 clone. The first two slots at A..P are
  routing slots; the rest are normalization padding. Assert the
  chosen/other ratio and the whole-pad mean at A..P (each chosen slot
  vs its non-chosen slot or padding), not the non-chosen slot's
  absolute pre-send value (normalization can rescale it). Use
  f32-relative tolerance; the code stores `f32` and 0416's values are
  f64 derivations. The `Answered` ratios are `exp(0.1)`; the floor
  (0.01) should not bind; floor/recovery belongs to 0407. Assert the
  response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q,
  the answer is `"answer-from-q"`, and X13 is absent. If the sequence
  includes X13 or the answer is absent, the pad/fixed source did not
  choose N at M or Q at P and the case is invalid. If M's chosen/other
  ratio is not ~`exp(0.1)`, the dead X13 was contacted or the pad logic
  differs from the inspected source; stop and re-check the source, not
  the test's arithmetic. The same check applies at the other nodes for
  their chosen slots. The existing 50ms sleep is not a readiness
  barrier; the source has no readiness API in the inspected path; note
  the flakiness risk. The chain is 16 choices deep, so a test timeout
  should be generous; the current `UPSTREAM_TIMEOUT` is 30s per
  connection/hop, not an overall request deadline. The source has no
  overall request deadline in the inspected path; the test should use a
  client timeout that comfortably exceeds 16 hops. The test would prove
  M chooses N over dead X13, X13 is not contacted and receives no
  `Failed` observation, the full A..P/Q chain is answered, the response
  has seventeen contributions and Q's answer, and the chosen/other
  ratios move on the chosen live hops. It would not prove a
  seventeenth-choice or longer chain, convergence/recovery (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or a dead
  chosen neighbor (0415/0429–0437 cover that). It would not replace
  0439/0440 or the 0420–0437 chain designs.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0439/0440 dead non-chosen cases, the 0415
  single-dead-neighbor test (`socket.rs:798-837`), and the absence of
  a long-chain dead non-chosen vs live chosen forwarder test; the
  0420–0437 chain/cycle designs are Proposed, not current source
  tests. Documented intent for the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal. Proposed for the sixteenth-choice topology, the
  fixed-source/expected-route control, the seventeen-engine
  snapshot/read-after-response pattern, the middle dead non-chosen
  case, and the assertions (none present in the source repo; the source
  repo is not modified). Inferred for the f32 tolerance and exact stored
  last-bit differences, fixed-source reproducibility, the non-chosen
  X13 slot not being multiplied (normalization may rescale it), the
  expected-route computation, A..P choosing the chosen path and M
  choosing N over X13, A..Q observing the chosen `Answered` hops, the
  response being seventeen contributions with Q's answer and X13 absent,
  and determinism with fixed sources. Unknown for whether to add the
  test, the exact pads/fixed sources, whether to assert only the first
  two slots or all 32, whether to use a dead non-chosen at M only or at
  multiple positions in the long chain, and whether the source repo
  should adopt the pattern. No test/engine/server/client/database was
  run.

Change since 0440: no source head moved; 0441 documents the
sixteenth-choice chain with a middle dead non-chosen at M, extending
0440 from a short chain to a long chain. 0440's next investigation named
a longer chain, another classification at another position, or an
adopted client-policy implementation; this takes the longer-chain branch
with the dead non-chosen classification. It does not supersede
0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/
0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440. The source
repository is not modified; no test/engine/server/client/database was
run. The `goal-check.sh` run after this journal entry was
`SCORE: -1399`, exit 1 by design.

## Next investigation

Named next file/symbol: a seventeenth-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, a dead non-chosen neighbor at another position, or a
client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain/
classification cases and the test-only `decide`/`Action`/stub transport
for the policy case. The sixteenth-choice dead non-chosen design is
closed as documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.

SCORE: -1399

## 2026-12-07 — finding 0442: seventeenth-choice chain with a middle dead non-chosen at O

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0442 adds
`findings/0442-seventeenth-choice-middle-dead-non-chosen-test.md` and records the
seventeenth-choice chain with a middle dead non-chosen at O, extending 0441 from sixteen choices/M to
seventeen choices/O named by 0441's next investigation as the longer-chain/dead-non-chosen branch:

- The topology: a seventeenth-choice chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R,
  with R the leaf and X1–X17 non-chosen answerers. O (the fifteenth choice)
  neighbors P (the chosen live forwarder to Q) and X15 (dead); O's pad
  favors P; O never contacts X15. The chosen path
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R is active and R answers
  "answer-from-r". X1–X14 and X16–X17 are non-chosen live
  answerers/leaves; X15 is a dead address, not an engine. The pads at
  A..Q are independent 32-slot pads, first two routing, the rest
  normalization padding. The test keeps the A..R `Arc<Mutex<Engine>>`
  clones outside `serve_on`, snapshots the A..Q pre-forward pads, sends
  one request, reads the pads after `send` returns, then aborts; R's
  pad can be snapshotted too, but R has no neighbors and answers. X15
  is only a dead address in O's neighbor list. The expected choices are
  computed with `route` from the pre-forward pads and the contribution
  chain values: A's seed is A's own contribution (first in the
  response), B's is B's own (second), ..., O's is O's own (fifteenth),
  P's is P's own (sixteenth), and Q's is Q's own (seventeenth). Fixed
  `RandomSource` values or the real source can be used; the test should
  not assume the first neighbor is chosen, and the pads/fixed sources
  should be chosen/verified so the expected choices are B at A, C at B,
  D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J,
  L at K, M at L, N at M, O at N, P at O, Q at P, and R at Q. If
  `route` says X15 at O, the pad/fixed source is wrong and the case is
  not a dead non-chosen avoidance.
- Base seventeenth-choice scenarios (the 0441 sixteenth-choice pattern
  extended by Q->R): Answered A->...->R with R answering and
  X1–X17 not chosen; the last-choice Forwarded chain with R having no
  neighbors/`None` resolver and returning `NoRoute`, so R is in the
  response and every upstream hop is `Forwarded`; and the last-choice
  Failed chain with R dead, so Q observes `Failed` on R, penalizes R's
  slot, writes the local A..Q request back, and the response stops at Q
  with no R. The base chosen/other ratios are ~exp(0.1) for Answered,
  ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed
  with the upstream ~1.0. The base assertions are the response answer,
  the contribution sequence, and the absence of X1–X17 and unreachable
  targets. These base scenarios would prove the seventeen choices, the
  chosen-slot updates at A..Q, and the last-choice classification plus
  the upstream `Forwarded` no-ops; they do not close the middle dead
  non-chosen at O.
- New middle dead non-chosen at O: A chooses B, B chooses C, C chooses
  D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I,
  I chooses J, J chooses K, K chooses L, L chooses M, M chooses N,
  N chooses O; O chooses P, not X15; P chooses Q, Q chooses R.
  X1–X14 and X16–X17 are non-chosen live answerers/leaves; X15 is
  dead and is not contacted. The expected choices are ... N chooses O,
  and O chooses P. O's computed choice must be P, not X15. O's
  `forward_and_observe` to P reads P's response, which after P relays
  Q/R's answer carries `answer == "answer-from-r"`; it classifies P as
  `Answered`, calls `observe_hop(P, Answered)`, and relays. O's X15
  slot is not multiplied because X15 was never contacted; normalization
  may rescale it. P's X16 slot is not multiplied (not chosen); Q's X17
  slot is not multiplied (not chosen). The chosen/other ratios at A..Q
  are ~exp(0.1) for their chosen slots; the non-chosen slots are not
  multiplied, though normalization can rescale them. The response to
  the client is the original request with eighteen contributions
  (A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R), `answer ==
  "answer-from-r"`, and no X15. The observed hops are A->B, B->C,
  ..., N->O, O->P, P->Q, Q->R, all `Answered`. O observed P `Answered`,
  so O's P slot gains `exp(HOP_STEP)`; O's X15 slot is not multiplied.
  The upstream A..N and downstream P/Q chosen slots also gain
  `exp(HOP_STEP)` as the chosen path is answered. The floor (0.01)
  should not bind in these one-hop-per-node cases; floor/recovery
  belongs to 0407. The key contrast with 0441: 0441's dead non-chosen
  was at M in a sixteen-choice chain. Here it is at O in a
  seventeenth-choice chain. The response has the full eighteen
  contributions and R's answer; X15 is absent. The dead non-chosen
  does not stop the chain, and no node observes `Failed` for it.
- Assertions: keep the A..R `Arc<Mutex<Engine>>` clones outside
  `serve_on`. Snapshot the A..Q pre-forward pads; after `send` returns,
  read A..Q (and R if the test wants to assert R's unchanged pad); then
  abort. Do not abort before the reads. X15 is a dead address, not an
  engine; there is no X15 clone. The first two slots at A..Q are
  routing slots; the rest are normalization padding. Assert the
  chosen/other ratio and the whole-pad mean at A..Q (each chosen slot
  vs its non-chosen slot or padding), not the non-chosen slot's
  absolute pre-send value (normalization can rescale it). Use
  f32-relative tolerance; the code stores `f32` and 0416's values are
  f64 derivations. The `Answered` ratios are `exp(0.1)`; the floor
  (0.01) should not bind; floor/recovery belongs to 0407. Assert the
  response's contribution sequence is
  A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R, the answer is
  `"answer-from-r"`, and X15 is absent. If the sequence includes X15
  or the answer is absent, the pad/fixed source did not choose P at O
  or R at Q and the case is invalid. If O's chosen/other ratio is not
  ~`exp(0.1)`, the dead X15 was contacted or the pad logic differs
  from the inspected source; stop and re-check the source, not the
  test's arithmetic. The same check applies at the other nodes for
  their chosen slots. The existing 50ms sleep is not a readiness
  barrier; the source has no readiness API in the inspected path; note
  the flakiness risk. The chain is 17 choices deep, so a test timeout
  should be generous; the current `UPSTREAM_TIMEOUT` is 30s per
  connection/hop, not an overall request deadline. The source has no
  overall request deadline in the inspected path; the test should use a
  client timeout that comfortably exceeds 17 hops. The test would prove
  O chooses P over dead X15, X15 is not contacted and receives no
  `Failed` observation, the full A..Q/R chain is answered, the response
  has eighteen contributions and R's answer, and the chosen/other
  ratios move on the chosen live hops. It would not prove an
  eighteenth-choice or longer chain, convergence/recovery (0407), pad
  persistence, the client policy (0417/0419/0422/0424/0426), or a dead
  chosen neighbor (0415/0429–0437 cover that). It would not replace
  0441 or 0439/0440.
- Labels: Implemented for the per-node `route`/`handle`/`observe_hop`
  order, the `forward_and_observe` classification and relay
  (`socket.rs:617-654`), the 0439/0440/0441 dead non-chosen cases, the
  0415 single-dead-neighbor test (`socket.rs:798-837`), and the absence
  of a long-chain dead non-chosen vs live chosen forwarder test; the
  0420–0437 chain/cycle designs are Proposed, not current source
  tests. Documented intent for the `route`/`observe_hop`/
  `forward_and_observe` comments about weighted preference, the
  floor/exploration guarantee, and the carrier being the only learning
  signal. Proposed for the seventeenth-choice topology, the
  fixed-source/expected-route control, the eighteen-engine
  snapshot/read-after-response pattern, the middle dead non-chosen at
  O, and the assertions (none present in the source repo; the source
  repo is not modified). Inferred for the f32 tolerance and exact stored
  last-bit differences, fixed-source reproducibility, the non-chosen
  X15 slot not being multiplied (normalization may rescale it), the
  expected-route computation, A..Q choosing the chosen path and O
  choosing P over X15, A..R observing the chosen `Answered` hops, the
  response being eighteen contributions with R's answer and X15 absent,
  and determinism with fixed sources. Unknown for whether to add the
  test, the exact pads/fixed sources, whether to assert only the first
  two slots or all 32, whether to use a dead non-chosen at O only or at
  multiple positions in the long chain, and whether the source repo
  should adopt the pattern. No test/engine/server/client/database was
  run.

Change since 0441: no source head moved; 0442 documents the
seventeenth-choice chain with a middle dead non-chosen at O, extending
0441 from sixteen choices/M to seventeen choices/O. 0441's next
investigation named a longer chain, another classification at another
position, or an adopted client-policy implementation; this takes the
longer-chain/dead-non-chosen branch. It does not supersede
0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/
0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441. The
source repository is not modified; no test/engine/server/client/
database was run. The `goal-check.sh` run after this journal entry was
`SCORE: -1418`, exit 1 by design.

## Next investigation

Named next file/symbol: an eighteenth-choice or longer chain with
pruning at another position, a middle-choice classification at another
position, a dead non-chosen neighbor at another position, or a
client-policy implementation if the source team adopts the proposed
0426 harness, using `Engine::route`/`Engine::handle`/`Engine::
observe_hop` and `socket::forward_and_observe` for the chain/
classification cases and the test-only `decide`/`Action`/stub transport
for the policy case. The seventeenth-choice dead non-chosen design is
closed as documentation; the next mechanism is a longer chain, another
classification at another position, or an adopted client-policy
implementation.

SCORE: -1418

## 2026-12-07 — finding 0443: eighteenth-choice chain with a middle Failed at O

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0443 adds
`findings/0443-eighteenth-choice-middle-failed-at-o-test.md` and records the
eighteenth-choice chain with a middle Failed at O and a live non-chosen X15,
extending 0442 from seventeen choices/O dead non-chosen to eighteen choices/O middle Failed, named by 0442's next investigation as the middle-choice classification branch:

- The topology: an eighteenth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S, with S the leaf and X1–X18 non-chosen answerers. O (the fifteenth choice) has neighbors P (dead chosen forwarder) and X15 (live answerer); O's pad favors P, not X15. O's connect to P fails, so O observes Failed on P, applies exp(-0.1) to P's slot, and writes the local A..O request back unanswered. N observes O Forwarded (1.0, not Failed); M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with answer None; P/Q/R/S are not in the contributions; X15 is not contacted. P is a dead address, not an engine. X1–X14 and X16–X18 are non-chosen live answerers/leaves; X15 is a live answerer, not contacted. Q/R/S are not started because P is dead. The pads at A..O are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..O Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..O pre-forward pads, sends one request, reads the pads after send returns, then aborts. P is a dead address, not an engine; there is no P clone. X15 is a live non-chosen answerer; if the test keeps an X15 clone outside, it can assert no X15 contribution and no Failed observation for X15, but the response absence is the main check. Q/R/S are not started because P is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., N's is N's own (fourteenth), and O's is O's own (fifteenth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen, and the pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, and O at N. O's computed choice must be P, the chosen dead forwarder, not X15. If route says X15 at O, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen P.
- Base eighteenth-choice scenarios (the 0442 seventeenth-choice pattern extended by R->S): Answered A->...->S with S answering and X1–X18 not chosen; the last-choice Forwarded chain with S having no neighbors/None resolver and returning NoRoute, so S is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with S dead, so R observes Failed on S, penalizes S's slot, writes the local A..R request back, and the response stops at R with no S. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X18 and unreachable targets. These base scenarios would prove the eighteen nominal choices, the chosen-slot updates at A..R, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at O.
- New middle Failed at O: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O; O chooses P (dead), not X15; P's intended Q is not started; Q/R/S are not reached. X1–X14 and X16–X18 are non-chosen live answerers/leaves; X15 is a live answerer but is not chosen and is not contacted. P is a dead address, not an engine. The expected choices are ... N chooses O, and O chooses P. O's computed choice must be P, not X15. O's connect to P fails, so O observes Failed on P and applies exp(-0.1) to P's slot; O writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O request back unanswered. N observes O Forwarded (1.0, not Failed); M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O with answer None; P/Q/R/S are not in the contributions because O's connect to P failed. X15 is not contacted. O's chosen/other ratio is ~exp(-0.1); N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0436/0437: those had a middle Failed at M/N in shorter chains. Here the Failed is at O in an eighteen-choice nominal chain, and the non-chosen X15 is live (not a dead non-chosen). The response stops at O, before P; the live non-chosen X15 is not contacted and not penalized. The failure is observed by O, the fifteenth choice, while N..A only see Forwarded; the Failed response stops at O. This would prove the Failed classification at a late non-final choice, the chosen-slot penalty at O, the upstream Forwarded no-ops, the contribution sequence stopping at O, and the non-chosen live X15 non-contact/non-multiplication. It would not prove a nineteenth-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..O Arc<Mutex<Engine>> clones outside serve_on. P is a dead address, not an engine; there is no P clone. Snapshot the A..O pre-forward pads; after send returns, read A..O; then abort. Do not abort before the reads. X15 is a live non-chosen answerer; if the test keeps an X15 clone outside, it can assert no X15 contribution and no Failed observation for X15, but the response absence is the main check. Q/R/S are not started because P is dead. The first two slots at A..O are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..O (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at O is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O, the answer is None, and P/Q/R/S and X15 are absent. If the sequence includes P or X15, the pad/fixed source did not choose the intended dead P or the test did not isolate the intended non-chosen; the case is invalid. If O's chosen/other ratio is not ~exp(-0.1), the dead P was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at O (15 hops), so a client timeout should comfortably exceed 15 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove O chooses dead P over live X15, P is not contacted successfully and receives a Failed observation, X15 is not contacted and receives no Failed observation, N..A observe Forwarded (1.0), the response is A..O with no answer, P/Q/R/S and X15 are absent, and O's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a nineteenth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at O (0442 covers that). It would not replace 0436/0437 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437 middle-Failed pattern (Proposed, not current source tests), the 0439–0442 dead non-chosen cases (Proposed), and the absence of an eighteen-choice middle Failed at O with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the eighteen-choice topology, the fixed-source/expected-route control, the fifteen-engine snapshot/read-after-response pattern (plus an optional X15 clone to assert non-contact), the middle Failed at O, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X15 slot not being multiplied (normalization may rescale it), the expected-route computation, N..O choosing the chosen path and O choosing P (dead) over X15, O observing Failed on P and N..A observing Forwarded, the response being A..O with no answer and P/Q/R/S and X15 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at O only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0442: no source head moved; 0443 documents the
eighteenth-choice chain with a middle Failed at O and a live non-chosen X15,
extending 0442 from seventeen choices/O dead non-chosen to eighteen choices/O middle Failed. 0442's next
investigation named an eighteen-choice or longer chain with pruning at another position,
a middle-choice classification at another position, a dead non-chosen at another position, or an adopted client-policy implementation; this takes the middle-choice classification branch. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1437`, exit 1 by design.

## Next investigation

Named next file/symbol: a nineteenth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The eighteenth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1437

## 2026-12-07 — finding 0444: nineteenth-choice chain with a middle Failed at Q

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0444 adds
`findings/0444-nineteenth-choice-middle-failed-at-q-test.md` and records the
nineteenth-choice chain with a middle Failed at Q and a live non-chosen X17,
extending 0443 from eighteen choices/O middle Failed to nineteen choices/Q middle Failed, named by 0443's next investigation as the middle-choice classification branch:

- The topology: a nineteenth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T, with T the leaf and X1–X19 non-chosen answerers. Q (the seventeenth choice) has neighbors R (dead chosen forwarder) and X17 (live answerer); Q's pad favors R, not X17. Q's connect to R fails, so Q observes Failed on R, applies exp(-0.1) to R's slot, and writes the local A..Q request back unanswered. P observes Q Forwarded (1.0, not Failed); O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q with answer None; R/S/T are not in the contributions; X17 is not contacted. R is a dead address, not an engine. X1–X16 and X18–X19 are non-chosen live answerers/leaves as applicable; X17 is Q's live non-chosen, not contacted; R is dead, not an engine; X18/X19 are nominal on R/S, which are not started. The pads at A..Q are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..Q Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..Q pre-forward pads, sends one request, reads the pads after send returns, then aborts. R is a dead address, not an engine; there is no R clone. X17 is a live non-chosen answerer; if the test keeps an X17 clone outside, it can assert no X17 contribution and no Failed observation for X17, but the response absence is the main check. S/T are not started because R is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., P's is P's own (sixteenth), and Q's is Q's own (seventeenth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen, and the pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, and Q at P. Q's computed choice must be R, the chosen dead forwarder, not X17. If route says X17 at Q, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen R.
- Base nineteenth-choice scenarios (the 0443 eighteenth-choice pattern extended by S->T): Answered A->...->T with T answering and X1–X19 not chosen; the last-choice Forwarded chain with T having no neighbors/None resolver and returning NoRoute, so T is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with T dead, so S observes Failed on T, penalizes T's slot, writes the local A..S request back, and the response stops at S with no T. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X19 and unreachable targets. These base scenarios would prove the nineteen nominal choices, the chosen-slot updates at A..S, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at Q.
- New middle Failed at Q: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q; Q chooses R (dead), not X17; R's intended S is not started; S/T are not reached. X1–X16 and X18–X19 are non-chosen live answerers/leaves as applicable; X17 is a live answerer but is not chosen and is not contacted. R is a dead address, not an engine; X18/X19 are nominal on R/S, which are not started. The expected choices are ... P chooses Q, and Q chooses R. Q's computed choice must be R, not X17. Q's connect to R fails, so Q observes Failed on R and applies exp(-0.1) to R's slot; Q writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q request back unanswered. P observes Q Forwarded (1.0, not Failed); O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q with answer None; R/S/T are not in the contributions because Q's connect to R failed. X17 is not contacted. Q's chosen/other ratio is ~exp(-0.1); P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0443: 0443 had the Failed at O (the fifteenth choice) in an eighteen-choice nominal chain. Here the Failed is at Q (the seventeenth choice) in a nineteenth-choice nominal chain. The response stops at Q, before R; the live non-chosen X17 is not contacted and not penalized. The failure is observed by Q, the seventeenth choice, while P..A only see Forwarded; the Failed response stops at Q. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at Q, the upstream Forwarded no-ops, the contribution sequence stopping at Q, and the non-chosen live X17 non-contact/non-multiplication. It would not prove a twentieth-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..Q Arc<Mutex<Engine>> clones outside serve_on. R is a dead address, not an engine; there is no R clone. Snapshot the A..Q pre-forward pads; after send returns, read A..Q; then abort. Do not abort before the reads. X17 is a live non-chosen answerer; if the test keeps an X17 clone outside, it can assert no X17 contribution and no Failed observation for X17, but the response absence is the main check. S/T are not started because R is dead. The first two slots at A..Q are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..Q (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at Q is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q, the answer is None, and R/S/T and X17 are absent. If the sequence includes R or X17, the pad/fixed source did not choose the intended dead R or the test did not isolate the intended non-chosen; the case is invalid. If Q's chosen/other ratio is not ~exp(-0.1), the dead R was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at Q (17 hops), so a client timeout should comfortably exceed 17 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove Q chooses dead R over live X17, R is not contacted successfully and receives a Failed observation, X17 is not contacted and receives no Failed observation, P..A observe Forwarded (1.0), the response is A..Q with no answer, R/S/T and X17 are absent, and Q's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a twentieth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at Q (0442 covers dead non-chosen at O; a dead non-chosen at Q would be a different case). It would not replace 0436/0437/0443 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443 middle-Failed pattern (Proposed, not current source tests), the 0439–0442 dead non-chosen cases (Proposed), and the absence of a nineteenth-choice middle Failed at Q with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the nineteenth-choice topology, the fixed-source/expected-route control, the seventeen-engine snapshot/read-after-response pattern (plus an optional X17 clone to assert non-contact), the middle Failed at Q, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X17 slot not being multiplied (normalization may rescale it), the expected-route computation, P..Q choosing the chosen path and Q choosing R (dead) over X17, Q observing Failed on R and P..A observing Forwarded, the response being A..Q with no answer and R/S/T and X17 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at Q only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0443: no source head moved; 0444 documents the
nineteenth-choice chain with a middle Failed at Q and a live non-chosen X17,
extending 0443 from eighteen choices/O middle Failed to nineteen choices/Q middle Failed. 0443's next
investigation named a nineteenth-choice or longer chain with pruning at another position,
a middle-choice classification at another position, a dead non-chosen at another position, or an adopted client-policy implementation; this takes the middle-choice classification branch. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1456`, exit 1 by design.

## Next investigation

Named next file/symbol: a twentieth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The nineteenth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1456

## 2026-12-07 — finding 0445: twentieth-choice chain with a middle Failed at S

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0445 adds
`findings/0445-twentieth-choice-middle-failed-at-s-test.md` and records the
twentieth-choice chain with a middle Failed at S and a live non-chosen X19,
extending 0444 from nineteen choices/Q middle Failed to twenty choices/S middle Failed, named by 0444's next investigation as the middle-choice classification branch:

- The topology: a twentieth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U, with U the leaf and X1–X20 non-chosen answerers. S (the nineteenth choice) has neighbors T (dead chosen forwarder) and X19 (live answerer); S's pad favors T, not X19. S's connect to T fails, so S observes Failed on T, applies exp(-0.1) to T's slot, and writes the local A..S request back unanswered. R observes S Forwarded (1.0, not Failed); Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S with answer None; T/U are not in the contributions; X19 is not contacted. T is a dead address, not an engine. X1–X18 and X20 are non-chosen live answerers/leaves as applicable; X19 is S's live non-chosen, not contacted; T is dead, not an engine; X20 is nominal on T, which is not started. The pads at A..S are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..S Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..S pre-forward pads, sends one request, reads the pads after send returns, then aborts. T is a dead address, not an engine; there is no T clone. X19 is a live non-chosen answerer; if the test keeps an X19 clone outside, it can assert no X19 contribution and no Failed observation for X19, but the response absence is the main check. U is not started because T is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., R's is R's own (eighteenth), and S's is S's own (nineteenth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen, and the pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, and S at R. S's computed choice must be T, the chosen dead forwarder, not X19. If route says X19 at S, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen T.
- Base twentieth-choice scenarios (the 0444 nineteenth-choice pattern extended by T->U): Answered A->...->U with U answering and X1–X20 not chosen; the last-choice Forwarded chain with U having no neighbors/None resolver and returning NoRoute, so U is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with U dead, so T observes Failed on U, penalizes U's slot, writes the local A..T request back, and the response stops at T with no U. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X20 and unreachable targets. These base scenarios would prove the twenty nominal choices, the chosen-slot updates at A..T, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at S.
- New middle Failed at S: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S; S chooses T (dead), not X19; T's intended U is not started; U is not reached. X1–X18 and X20 are non-chosen live answerers/leaves as applicable; X19 is a live answerer but is not chosen and is not contacted. T is a dead address, not an engine; X20 is nominal on T, which is not started. The expected choices are ... R chooses S, and S chooses T. S's computed choice must be T, not X19. S's connect to T fails, so S observes Failed on T and applies exp(-0.1) to T's slot; S writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S request back unanswered. R observes S Forwarded (1.0, not Failed); Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S with answer None; T/U are not in the contributions because S's connect to T failed. X19 is not contacted. S's chosen/other ratio is ~exp(-0.1); R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0444: 0444 had the Failed at Q (the seventeenth choice) in a nineteenth-choice nominal chain. Here the Failed is at S (the nineteenth choice) in a twentieth-choice nominal chain. The response stops at S, before T; the live non-chosen X19 is not contacted and not penalized. The failure is observed by S, the nineteenth choice, while R..A only see Forwarded; the Failed response stops at S. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at S, the upstream Forwarded no-ops, the contribution sequence stopping at S, and the non-chosen live X19 non-contact/non-multiplication. It would not prove a twenty-first-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..S Arc<Mutex<Engine>> clones outside serve_on. T is a dead address, not an engine; there is no T clone. Snapshot the A..S pre-forward pads; after send returns, read A..S; then abort. Do not abort before the reads. X19 is a live non-chosen answerer; if the test keeps an X19 clone outside, it can assert no X19 contribution and no Failed observation for X19, but the response absence is the main check. U is not started because T is dead. The first two slots at A..S are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..S (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at S is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S, the answer is None, and T/U and X19 are absent. If the sequence includes T or X19, the pad/fixed source did not choose the intended dead T or the test did not isolate the intended non-chosen; the case is invalid. If S's chosen/other ratio is not ~exp(-0.1), the dead T was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at S (19 hops), so a client timeout should comfortably exceed 19 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove S chooses dead T over live X19, T is not contacted successfully and receives a Failed observation, X19 is not contacted and receives no Failed observation, R..A observe Forwarded (1.0), the response is A..S with no answer, T/U and X19 are absent, and S's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a twenty-first-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at S (0442 covers dead non-chosen at O; a dead non-chosen at S would be a different case). It would not replace 0436/0437/0443/0444 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443/0444 middle-Failed pattern (Proposed, not current source tests), the 0439–0442 dead non-chosen cases (Proposed), and the absence of a twentieth-choice middle Failed at S with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twentieth-choice topology, the fixed-source/expected-route control, the nineteen-engine snapshot/read-after-response pattern (plus an optional X19 clone to assert non-contact), the middle Failed at S, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X19 slot not being multiplied (normalization may rescale it), the expected-route computation, R..S choosing the chosen path and S choosing T (dead) over X19, S observing Failed on T and R..A observing Forwarded, the response being A..S with no answer and T/U and X19 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at S only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0444: no source head moved; 0445 documents the
twentieth-choice chain with a middle Failed at S and a live non-chosen X19,
extending 0444 from nineteen choices/Q middle Failed to twenty choices/S middle Failed. 0444's next
investigation named a twentieth-choice or longer chain with pruning at another position,
a middle-choice classification at another position, a dead non-chosen at another position, or an adopted client-policy implementation; this takes the middle-choice classification branch. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1475`, exit 1 by design.

## Next investigation

Named next file/symbol: a twenty-first-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twentieth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1475

## 2026-12-07 — finding 0446: twenty-first-choice chain with a middle Failed at T

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0446 adds
`findings/0446-twentyfirst-choice-middle-failed-at-t-test.md` and records the
twenty-first-choice chain with a middle Failed at T and a live non-chosen X20,
extending 0445 from twenty choices/S middle Failed to twenty-one choices/T middle Failed, named by 0445's next investigation as the middle-choice classification branch:

- The topology: a twenty-first-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V, with V the leaf and X1–X21 non-chosen answerers. T (the twentieth choice) has neighbors U (dead chosen forwarder) and X20 (live answerer); T's pad favors U, not X20. T's connect to U fails, so T observes Failed on U, applies exp(-0.1) to U's slot, and writes the local A..T request back unanswered. S observes T Forwarded (1.0, not Failed); R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T with answer None; U/V/W are not in the contributions; X20 is not contacted. U is a dead address, not an engine. X1–X19 and X21 are non-chosen live answerers/leaves as applicable; X20 is T's live non-chosen, not contacted; U is dead, not an engine; X21 is nominal on U, which is not started. The pads at A..T are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..T Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..T pre-forward pads, sends one request, reads the pads after send returns, then aborts. U is a dead address, not an engine; there is no U clone. X20 is a live non-chosen answerer; if the test keeps an X20 clone outside, it can assert no X20 contribution and no Failed observation for X20, but the response absence is the main check. V/W are not started because U is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., S's is S's own (nineteenth), and T's is T's own (twentieth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen, and the pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, and T at S. T's computed choice must be U, the chosen dead forwarder, not X20. If route says X20 at T, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen U.
- Base twenty-first-choice scenarios (the 0445 twentieth-choice pattern extended by U->V): Answered A->...->V with V answering and X1–X21 not chosen; the last-choice Forwarded chain with V having no neighbors/None resolver and returning NoRoute, so V is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with V dead, so U observes Failed on V, penalizes V's slot, writes the local A..U request back, and the response stops at U with no V. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X21 and unreachable targets. These base scenarios would prove the twenty-one nominal choices, the chosen-slot updates at A..U, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at T.
- New middle Failed at T: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T; T chooses U (dead), not X20; U's intended V is not started; V/W are not reached. X1–X19 and X21 are non-chosen live answerers/leaves as applicable; X20 is a live answerer but is not chosen and is not contacted. U is a dead address, not an engine; X21 is nominal on U, which is not started. The expected choices are ... S chooses T, and T chooses U. T's computed choice must be U, not X20. T's connect to U fails, so T observes Failed on U and applies exp(-0.1) to U's slot; T writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T request back unanswered. S observes T Forwarded (1.0, not Failed); R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T with answer None; U/V/W are not in the contributions because T's connect to U failed. X20 is not contacted. T's chosen/other ratio is ~exp(-0.1); S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0445: 0445 had the Failed at S (the nineteenth choice) in a twentieth-choice nominal chain. Here the Failed is at T (the twentieth choice) in a twenty-first-choice nominal chain. The response stops at T, before U; the live non-chosen X20 is not contacted and not penalized. The failure is observed by T, the twentieth choice, while S..A only see Forwarded; the Failed response stops at T. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at T, the upstream Forwarded no-ops, the contribution sequence stopping at T, and the non-chosen live X20 non-contact/non-multiplication. It would not prove a twenty-second-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..T Arc<Mutex<Engine>> clones outside serve_on. U is a dead address, not an engine; there is no U clone. Snapshot the A..T pre-forward pads; after send returns, read A..T; then abort. Do not abort before the reads. X20 is a live non-chosen answerer; if the test keeps an X20 clone outside, it can assert no X20 contribution and no Failed observation for X20, but the response absence is the main check. V/W are not started because U is dead. The first two slots at A..T are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..T (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at T is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T, the answer is None, and U/V/W and X20 are absent. If the sequence includes U or X20, the pad/fixed source did not choose the intended dead U or the test did not isolate the intended non-chosen; the case is invalid. If T's chosen/other ratio is not ~exp(-0.1), the dead U was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at T (20 hops), so a client timeout should comfortably exceed 20 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove T chooses dead U over live X20, U is not contacted successfully and receives a Failed observation, X20 is not contacted and receives no Failed observation, S..A observe Forwarded (1.0), the response is A..T with no answer, U/V/W and X20 are absent, and T's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a twenty-second-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at T (0442 covers dead non-chosen at O; a dead non-chosen at T would be a different case). It would not replace 0436/0437/0443/0444/0445 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443/0444/0445 middle-Failed pattern (Proposed, not current source tests), the 0439–0442 dead non-chosen cases (Proposed), and the absence of a twenty-first-choice middle Failed at T with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twenty-first-choice topology, the fixed-source/expected-route control, the twenty-engine snapshot/read-after-response pattern (plus an optional X20 clone to assert non-contact), the middle Failed at T, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X20 slot not being multiplied (normalization may rescale it), the expected-route computation, S..T choosing the chosen path and T choosing U (dead) over X20, T observing Failed on U and S..A observing Forwarded, the response being A..T with no answer and U/V/W and X20 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at T only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0445: no source head moved; 0446 documents the
twenty-first-choice chain with a middle Failed at T and a live non-chosen X20,
extending 0445 from twenty choices/S middle Failed to twenty-one choices/T middle Failed. 0445's next
investigation named a twenty-first-choice or longer chain with pruning at another position,
a middle-choice classification at another position, a dead non-chosen at another position, or an adopted client-policy implementation; this takes the middle-choice classification branch. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1494`, exit 1 by design.

## Next investigation

Named next file/symbol: a twenty-second-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twenty-first-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1494

## 2026-12-07 — finding 0447: twenty-second-choice chain with a middle Failed at U

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0447 adds
`findings/0447-twentysecond-choice-middle-failed-at-u-test.md` and records the
twenty-second-choice chain with a middle Failed at U and a live non-chosen X21,
extending 0446 from twenty-one choices/T middle Failed to twenty-two choices/U middle Failed, named by 0446's next investigation as the middle-choice classification branch:

- The topology: a twenty-second-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X, with X the leaf and X1–X22 non-chosen answerers. U (the twenty-first choice) has neighbors V (dead chosen forwarder) and X21 (live answerer); U's pad favors V, not X21. U's connect to V fails, so U observes Failed on V, applies exp(-0.1) to V's slot, and writes the local A..U request back unanswered. T observes U Forwarded (1.0, not Failed); S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U with answer None; V/W/X are not in the contributions; X21 is not contacted. V is a dead address, not an engine. X1–X20 and X22 are non-chosen live answerers/leaves as applicable; X21 is U's live non-chosen, not contacted; V is dead, not an engine; X22 is nominal on V, which is not started. The pads at A..U are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..U Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..U pre-forward pads, sends one request, reads the pads after send returns, then aborts. V is a dead address, not an engine; there is no V clone. X21 is a live non-chosen answerer; if the test keeps an X21 clone outside, it can assert no X21 contribution and no Failed observation for X21, but the response absence is the main check. W/X are not started because V is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., T's is T's own (twentieth), and U's is U's own (twenty-first). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen, and the pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, and U at T. U's computed choice must be V, the chosen dead forwarder, not X21. If route says X21 at U, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen V.
- Base twenty-second-choice scenarios (the 0446 twenty-first-choice pattern extended by V->W): Answered A->...->X with X answering and X1–X22 not chosen; the last-choice Forwarded chain with X having no neighbors/None resolver and returning NoRoute, so X is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with X dead, so W observes Failed on X, penalizes X's slot, writes the local A..W request back, and the response stops at W with no X. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X22 and unreachable targets. These base scenarios would prove the twenty-two nominal choices, the chosen-slot updates at A..W, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at U.
- New middle Failed at U: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U; U chooses V (dead), not X21; V's intended W is not started; W/X are not reached. X1–X20 and X22 are non-chosen live answerers/leaves as applicable; X21 is a live answerer but is not chosen and is not contacted. V is a dead address, not an engine; X22 is nominal on V, which is not started. The expected choices are ... T chooses U, and U chooses V. U's computed choice must be V, not X21. U's connect to V fails, so U observes Failed on V and applies exp(-0.1) to V's slot; U writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U request back unanswered. T observes U Forwarded (1.0, not Failed); S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U with answer None; V/W/X are not in the contributions because U's connect to V failed. X21 is not contacted. U's chosen/other ratio is ~exp(-0.1); T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0446: 0446 had the Failed at T (the twentieth choice) in a twenty-first-choice nominal chain. Here the Failed is at U (the twenty-first choice) in a twenty-second-choice nominal chain. The response stops at U, before V; the live non-chosen X21 is not contacted and not penalized. The failure is observed by U, the twenty-first choice, while T..A only see Forwarded; the Failed response stops at U. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at U, the upstream Forwarded no-ops, the contribution sequence stopping at U, and the non-chosen live X21 non-contact/non-multiplication. It would not prove a twenty-third-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..U Arc<Mutex<Engine>> clones outside serve_on. V is a dead address, not an engine; there is no V clone. Snapshot the A..U pre-forward pads; after send returns, read A..U; then abort. Do not abort before the reads. X21 is a live non-chosen answerer; if the test keeps an X21 clone outside, it can assert no X21 contribution and no Failed observation for X21, but the response absence is the main check. W/X are not started because V is dead. The first two slots at A..U are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..U (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at U is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U, the answer is None, and V/W/X and X21 are absent. If the sequence includes V or X21, the pad/fixed source did not choose the intended dead V or the test did not isolate the intended non-chosen; the case is invalid. If U's chosen/other ratio is not ~exp(-0.1), the dead V was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at U (21 hops), so a client timeout should comfortably exceed 21 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove U chooses dead V over live X21, V is not contacted successfully and receives a Failed observation, X21 is not contacted and receives no Failed observation, T..A observe Forwarded (1.0), the response is A..U with no answer, V/W/X and X21 are absent, and U's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a twenty-third-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at U (0442 covers dead non-chosen at O; a dead non-chosen at U would be a different case). It would not replace 0436/0437/0443–0446 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443/0444/0445/0446 middle-Failed pattern (Proposed, not current source tests), the 0439–0442 dead non-chosen cases (Proposed), and the absence of a twenty-second-choice middle Failed at U with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twenty-second-choice topology, the fixed-source/expected-route control, the twenty-one-engine snapshot/read-after-response pattern (plus an optional X21 clone to assert non-contact), the middle Failed at U, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X21 slot not being multiplied (normalization may rescale it), the expected-route computation, T..U choosing the chosen path and U choosing V (dead) over X21, U observing Failed on V and T..A observing Forwarded, the response being A..U with no answer and V/W/X and X21 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at U only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0446: no source head moved; 0447 documents the
twenty-second-choice chain with a middle Failed at U and a live non-chosen X21,
extending 0446 from twenty-one choices/T middle Failed to twenty-two choices/U middle Failed. 0446's next
investigation named a twenty-second-choice or longer chain with pruning at another position,
a middle-choice classification at another position, a dead non-chosen at another position, or an adopted client-policy implementation; this takes the middle-choice classification branch. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1513`, exit 1 by design.

## Next investigation

Named next file/symbol: a twenty-third-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twenty-second-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1513

## 2026-12-07 — finding 0448: twenty-third-choice chain with a middle Failed at V

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0448 adds
`findings/0448-twentythird-choice-middle-failed-at-v-test.md` and records the
twenty-third-choice chain with a middle Failed at V and a live non-chosen X22,
extending 0447 from twenty-two choices/U middle Failed to twenty-three choices/V middle Failed, named by 0447's next investigation as the middle-choice classification branch:

- The topology: a twenty-third-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y, with Y the leaf and X1–X23 non-chosen answerers. V (the twenty-second choice) has neighbors W (dead chosen forwarder) and X22 (live answerer); V's pad favors W, not X22. V's connect to W fails, so V observes Failed on W, applies exp(-0.1) to W's slot, and writes the local A..V request back unanswered. U observes V Forwarded (1.0, not Failed); T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V with answer None; W/X/Y are not in the contributions; X22 is not contacted. W is a dead address, not an engine. X1–X21 and X23 are non-chosen live answerers/leaves as applicable; X22 is V's live non-chosen, not contacted; W is dead, not an engine; X23 is nominal on W, which is not started. The pads at A..V are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..V Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..V pre-forward pads, sends one request, reads the pads after send returns, then aborts. W is a dead address, not an engine; there is no W clone. X22 is a live non-chosen answerer; if the test keeps an X22 clone outside, it can assert no X22 contribution and no Failed observation for X22, but the response absence is the main check. X/Y are not started because W is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., U's is U's own (twenty-first), and V's is V's own (twenty-second). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen, and the pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, and V at U. V's computed choice must be W, the chosen dead forwarder, not X22. If route says X22 at V, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen W.
- Base twenty-third-choice scenarios (the 0447 twenty-second-choice pattern extended by W->X): Answered A->...->Y with Y answering and X1–X23 not chosen; the last-choice Forwarded chain with Y having no neighbors/None resolver and returning NoRoute, so Y is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with Y dead, so X observes Failed on Y, penalizes Y's slot, writes the local A..X request back, and the response stops at X with no Y. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X23 and unreachable targets. These base scenarios would prove the twenty-three nominal choices, the chosen-slot updates at A..X, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at V.
- New middle Failed at V: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V; V chooses W (dead), not X22; W's intended X is not started; X/Y are not reached. X1–X21 and X23 are non-chosen live answerers/leaves as applicable; X22 is a live answerer but is not chosen and is not contacted. W is a dead address, not an engine; X23 is nominal on W, which is not started. The expected choices are ... U chooses V, and V chooses W. V's computed choice must be W, not X22. V's connect to W fails, so V observes Failed on W and applies exp(-0.1) to W's slot; V writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V request back unanswered. U observes V Forwarded (1.0, not Failed); T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V with answer None; W/X/Y are not in the contributions because V's connect to W failed. X22 is not contacted. V's chosen/other ratio is ~exp(-0.1); U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0447: 0447 had the Failed at U (the twenty-first choice) in a twenty-second-choice nominal chain. Here the Failed is at V (the twenty-second choice) in a twenty-third-choice nominal chain. The response stops at V, before W; the live non-chosen X22 is not contacted and not penalized. The failure is observed by V, the twenty-second choice, while U..A only see Forwarded; the Failed response stops at V. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at V, the upstream Forwarded no-ops, the contribution sequence stopping at V, and the non-chosen live X22 non-contact/non-multiplication. It would not prove a twenty-fourth-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..V Arc<Mutex<Engine>> clones outside serve_on. W is a dead address, not an engine; there is no W clone. Snapshot the A..V pre-forward pads; after send returns, read A..V; then abort. Do not abort before the reads. X22 is a live non-chosen answerer; if the test keeps an X22 clone outside, it can assert no X22 contribution and no Failed observation for X22, but the response absence is the main check. X/Y are not started because W is dead. The first two slots at A..V are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..V (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at V is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V, the answer is None, and W/X/Y and X22 are absent. If the sequence includes W or X22, the pad/fixed source did not choose the intended dead W or the test did not isolate the intended non-chosen; the case is invalid. If V's chosen/other ratio is not ~exp(-0.1), the dead W was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at V (22 hops), so a client timeout should comfortably exceed 22 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove V chooses dead W over live X22, W is not contacted successfully and receives a Failed observation, X22 is not contacted and receives no Failed observation, U..A observe Forwarded (1.0), the response is A..V with no answer, W/X/Y and X22 are absent, and V's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a twenty-fourth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at V (0442 covers dead non-chosen at O; a dead non-chosen at V would be a different case). It would not replace 0436/0437/0443–0447 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0447 middle-Failed pattern (Proposed, not current source tests), the 0439–0442 dead non-chosen cases (Proposed), and the absence of a twenty-third-choice middle Failed at V with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twenty-third-choice topology, the fixed-source/expected-route control, the twenty-two-engine snapshot/read-after-response pattern (plus an optional X22 clone to assert non-contact), the middle Failed at V, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X22 slot not being multiplied (normalization may rescale it), the expected-route computation, U..V choosing the chosen path and V choosing W (dead) over X22, V observing Failed on W and U..A observing Forwarded, the response being A..V with no answer and W/X/Y and X22 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at V only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0447: no source head moved; 0448 documents the
twenty-third-choice chain with a middle Failed at V and a live non-chosen X22,
extending 0447 from twenty-two choices/U middle Failed to twenty-three choices/V middle Failed. 0447's next
investigation named a twenty-third-choice or longer chain with pruning at another position,
a middle-choice classification at another position, a dead non-chosen at another position, or an adopted client-policy implementation; this takes the middle-choice classification branch. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1532`, exit 1 by design.

## Next investigation

Named next file/symbol: a twenty-fourth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twenty-third-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1532

## 2026-12-07 — finding 0449: twenty-fourth-choice chain with a middle Failed at W

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0449 adds
`findings/0449-twentyfourth-choice-middle-failed-at-w-test.md` and records the
twenty-fourth-choice chain with a middle Failed at W and a live non-chosen X23,
extending 0448 from twenty-three choices/V middle Failed to twenty-four choices/W middle Failed, named by 0448's next investigation as the middle-choice classification branch:

- The topology: a twenty-fourth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y, with Y the leaf and X1–X24 non-chosen answerers. W (the twenty-third choice) has neighbors X (dead chosen forwarder) and X23 (live answerer); W's pad favors X, not X23. W's connect to X fails, so W observes Failed on X, applies exp(-0.1) to X's slot, and writes the local A..W request back unanswered. V observes W Forwarded (1.0, not Failed); U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W with answer None; X/Y are not in the contributions; X23 is not contacted. X is a dead address, not an engine. X1–X22 and X24 are non-chosen live answerers/leaves as applicable; X23 is W's live non-chosen, not contacted; X is dead, not an engine; X24 is nominal on X, which is not started. The pads at A..W are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..W Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..W pre-forward pads, sends one request, reads the pads after send returns, then aborts. X is a dead address, not an engine; there is no X clone. X23 is a live non-chosen answerer; if the test keeps an X23 clone outside, it can assert no X23 contribution and no Failed observation for X23, but the response absence is the main check. Y is not started because X is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., V's is V's own (twenty-second), and W's is W's own (twenty-third). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen, and the pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, and W at V. W's computed choice must be X, the chosen dead forwarder, not X23. If route says X23 at W, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen X.
- Base twenty-fourth-choice scenarios (the 0448 twenty-third-choice pattern extended by X->Y): Answered A->...->Y with Y answering and X1–X24 not chosen; the last-choice Forwarded chain with Y having no neighbors/None resolver and returning NoRoute, so Y is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with Y dead, so X observes Failed on Y, penalizes Y's slot, writes the local A..X request back, and the response stops at X with no Y. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X24 and unreachable targets. These base scenarios would prove the twenty-four nominal choices, the chosen-slot updates at A..Y, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at W.
- New middle Failed at W: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W; W chooses X (dead), not X23; X's intended Y is not started; Y is not reached. X1–X22 and X24 are non-chosen live answerers/leaves as applicable; X23 is a live answerer but is not chosen and is not contacted. X is a dead address, not an engine; X24 is nominal on X, which is not started. The expected choices are ... V chooses W, and W chooses X. W's computed choice must be X, not X23. W's connect to X fails, so W observes Failed on X and applies exp(-0.1) to X's slot; W writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W request back unanswered. V observes W Forwarded (1.0, not Failed); U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W with answer None; X/Y are not in the contributions because W's connect to X failed. X23 is not contacted. W's chosen/other ratio is ~exp(-0.1); V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0448: 0448 had the Failed at V (the twenty-second choice) in a twenty-third-choice nominal chain. Here the Failed is at W (the twenty-third choice) in a twenty-fourth-choice nominal chain. The response stops at W, before X; the live non-chosen X23 is not contacted and not penalized. The failure is observed by W, the twenty-third choice, while V..A only see Forwarded; the Failed response stops at W. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at W, the upstream Forwarded no-ops, the contribution sequence stopping at W, and the non-chosen live X23 non-contact/non-multiplication. It would not prove a twenty-fifth-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..W Arc<Mutex<Engine>> clones outside serve_on. X is a dead address, not an engine; there is no X clone. Snapshot the A..W pre-forward pads; after send returns, read A..W; then abort. Do not abort before the reads. X23 is a live non-chosen answerer; if the test keeps an X23 clone outside, it can assert no X23 contribution and no Failed observation for X23, but the response absence is the main check. Y is not started because X is dead. The first two slots at A..W are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..W (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at W is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W, the answer is None, and X/Y and X23 are absent. If the sequence includes X or X23, the pad/fixed source did not choose the intended dead X or the test did not isolate the intended non-chosen; the case is invalid. If W's chosen/other ratio is not ~exp(-0.1), the dead X was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at W (23 hops), so a client timeout should comfortably exceed 23 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove W chooses dead X over live X23, X is not contacted successfully and receives a Failed observation, X23 is not contacted and receives no Failed observation, V..A observe Forwarded (1.0), the response is A..W with no answer, X/Y and X23 are absent, and W's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a twenty-fifth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at W (0442 covers dead non-chosen at O; a dead non-chosen at W would be a different case). It would not replace 0436/0437/0443–0448 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0448 middle-Failed pattern (Proposed, not current source tests), the 0439–0442 dead non-chosen cases (Proposed), and the absence of a twenty-fourth-choice middle Failed at W with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twenty-fourth-choice topology, the fixed-source/expected-route control, the twenty-three-engine snapshot/read-after-response pattern (plus an optional X23 clone to assert non-contact), the middle Failed at W, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X23 slot not being multiplied (normalization may rescale it), the expected-route computation, V..W choosing the chosen path and W choosing X (dead) over X23, W observing Failed on X and V..A observing Forwarded, the response being A..W with no answer and X/Y and X23 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at W only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0448: no source head moved; 0449 documents the
twenty-fourth-choice chain with a middle Failed at W and a live non-chosen X23,
extending 0448 from twenty-three choices/V middle Failed to twenty-four choices/W middle Failed. 0448's next
investigation named a twenty-fourth-choice or longer chain with pruning at another position,
a middle-choice classification at another position, a dead non-chosen at another position, or an adopted client-policy implementation; this takes the middle-choice classification branch. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1551`, exit 1 by design.

## Next investigation

Named next file/symbol: a twenty-fifth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twenty-fourth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1551

## 2026-12-07 — finding 0450: twenty-fifth-choice chain with a middle Failed at X

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0450 adds
`findings/0450-twentyfifth-choice-middle-failed-at-x-test.md` and records the
twenty-fifth-choice chain with a middle Failed at X and a live non-chosen X24,
extending 0449 from twenty-four choices/W middle Failed to twenty-five choices/X
middle Failed, named by 0449's next investigation as the middle-choice
classification branch:

- The topology: a twenty-fifth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z, with Z the leaf and X1–X25 non-chosen answerers. X (the twenty-fourth choice) has neighbors Y (dead chosen forwarder) and X24 (live answerer); X's pad favors Y, not X24. X's connect to Y fails, so X observes Failed on Y, applies exp(-0.1) to Y's slot, and writes the local A..X request back unanswered. W observes X Forwarded (1.0, not Failed); V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X with answer None; Y/Z are not in the contributions; X24 is not contacted. Y is a dead address, not an engine. X1–X23 and X25 are non-chosen live answerers/leaves as applicable; X24 is X's live non-chosen, not contacted; Y is dead, not an engine; X25 is nominal on Y, which is not started. The pads at A..X are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..X Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..X pre-forward pads, sends one request, reads the pads after send returns, then aborts. Y is a dead address, not an engine; there is no Y clone. X24 is a live non-chosen answerer; if the test keeps an X24 clone outside, it can assert no X24 contribution and no Failed observation for X24, but the response absence is the main check. Z is not started because Y is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., W's is W's own (twenty-third), and X's is X's own (twenty-fourth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen, and the pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, and X at W. X's computed choice must be Y, the chosen dead forwarder, not X24. If route says X24 at X, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen Y.
- Base twenty-fifth-choice scenarios (the 0449 twenty-fourth-choice pattern extended by Y->Z): Answered A->...->Z with Z answering and X1–X25 not chosen; the last-choice Forwarded chain with Z having no neighbors/None resolver and returning NoRoute, so Z is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with Z dead, so Y observes Failed on Z, penalizes Z's slot, writes the local A..Y request back, and the response stops at Y with no Z. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X25 and unreachable targets. These base scenarios would prove the twenty-five nominal choices, the chosen-slot updates at A..Z, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at X.
- New middle Failed at X: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X; X chooses Y (dead), not X24; Y's intended Z is not started; Z is not reached. X1–X23 and X25 are non-chosen live answerers/leaves as applicable; X24 is a live answerer but is not chosen and is not contacted. Y is a dead address, not an engine; X25 is nominal on Y, which is not started. The expected choices are ... W chooses X, and X chooses Y. X's computed choice must be Y, not X24. X's connect to Y fails, so X observes Failed on Y and applies exp(-0.1) to Y's slot; X writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X request back unanswered. W observes X Forwarded (1.0, not Failed); V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X with answer None; Y/Z are not in the contributions because X's connect to Y failed. X24 is not contacted. X's chosen/other ratio is ~exp(-0.1); W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0449: 0449 had the Failed at W (the twenty-third choice) in a twenty-fourth-choice nominal chain. Here the Failed is at X (the twenty-fourth choice) in a twenty-fifth-choice nominal chain. The response stops at X, before Y; the live non-chosen X24 is not contacted and not penalized. The failure is observed by X, the twenty-fourth choice, while W..A only see Forwarded; the Failed response stops at X. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at X, the upstream Forwarded no-ops, the contribution sequence stopping at X, and the non-chosen live X24 non-contact/non-multiplication. It would not prove a twenty-sixth-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..X Arc<Mutex<Engine>> clones outside serve_on. Y is a dead address, not an engine; there is no Y clone. Snapshot the A..X pre-forward pads; after send returns, read A..X; then abort. Do not abort before the reads. X24 is a live non-chosen answerer; if the test keeps an X24 clone outside, it can assert no X24 contribution and no Failed observation for X24, but the response absence is the main check. Z is not started because Y is dead. The first two slots at A..X are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..X (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at X is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X, the answer is None, and Y/Z and X24 are absent. If the sequence includes Y or X24, the pad/fixed source did not choose the intended dead Y or the test did not isolate the intended non-chosen; the case is invalid. If X's chosen/other ratio is not ~exp(-0.1), the dead Y was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at X (24 hops), so a client timeout should comfortably exceed 24 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove X chooses dead Y over live X24, Y is not contacted successfully and receives a Failed observation, X24 is not contacted and receives no Failed observation, W..A observe Forwarded (1.0), the response is A..X with no answer, Y/Z and X24 are absent, and X's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a twenty-sixth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at X (0442 covers dead non-chosen at O; a dead non-chosen at X would be a different case). It would not replace 0436/0437/0443–0449 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0449 middle-Failed pattern (Proposed, not current source tests), the 0439–0442 dead non-chosen cases (Proposed), and the absence of a twenty-fifth-choice middle Failed at X with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twenty-fifth-choice topology, the fixed-source/expected-route control, the twenty-four-engine snapshot/read-after-response pattern (plus an optional X24 clone to assert non-contact), the middle Failed at X, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X24 slot not being multiplied (normalization may rescale it), the expected-route computation, W..X choosing the chosen path and X choosing Y (dead) over X24, X observing Failed on Y and W..A observing Forwarded, the response being A..X with no answer and Y/Z and X24 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at X only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0449: no source head moved; 0450 documents the
twenty-fifth-choice chain with a middle Failed at X and a live non-chosen X24,
extending 0449 from twenty-four choices/W middle Failed to twenty-five choices/X middle Failed. 0449's next
investigation named a twenty-fifth-choice or longer chain with pruning at another position,
a middle-choice classification at another position, a dead non-chosen at another position, or an adopted client-policy implementation; this takes the middle-choice classification branch. It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449. The source repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1570`, exit 1 by design.

## Next investigation

Named next file/symbol: a twenty-sixth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twenty-fifth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1570

## 2026-12-07 — finding 0451: twenty-fifth-choice chain with a middle dead non-chosen at W

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0451 adds
`findings/0451-twentyfifth-choice-middle-dead-non-chosen-at-w-test.md` and records the
twenty-fifth-choice chain with a middle dead non-chosen at W and a live chosen path X/Y/Z,
extending 0450 from a middle `Failed` at X (the twenty-fourth choice) to the dead non-chosen
branch named by 0450's next investigation:

- The topology: a twenty-fifth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z, with Z the leaf and X1–X25 non-chosen answerers. W (the twenty-third choice) has neighbors X (chosen live forwarder to Y) and X23 (dead non-chosen); W's pad favors X. The chosen path A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z is active and Z answers. X1–X22 and X24–X25 are non-chosen live answerers/leaves; X23 is a dead address, not an engine. The pads at A..Y are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..Z Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..W pre-forward pads (and optionally Z's pad), sends one request, reads the pads after send returns, then aborts. X23 is not an engine; it is only a dead address in W's neighbor list. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., W's is W's own (twenty-third), X's is X's own (twenty-fourth), and Y's is Y's own (twenty-fifth); Z has no forwarding choice. Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, and Y at X. If route says X23 at W, the pad/fixed source is wrong and the case would not be a dead non-chosen avoidance.
- Base twenty-fifth-choice scenarios (the 0449 twenty-fourth-choice pattern extended by X->Y->Z): Answered A->...->Z with Z answering and X1–X25 not chosen; the last-choice Forwarded chain with Z having no neighbors/None resolver and returning NoRoute, so Z is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with Z dead, so Y observes Failed on Z, penalizes Z's slot, writes the local A..Y request back, and the response stops at Y with no Z. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X25 and unreachable targets. These base scenarios would prove the twenty-five choices, the chosen-slot updates at A..Y, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle dead non-chosen at W.
- New middle dead non-chosen at W: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W; W chooses X, not X23; X chooses Y, Y chooses Z; Z answers. X1–X22 and X24–X25 are non-chosen live answerers/leaves; X23 is dead and is not contacted. The expected choices are ... V chooses W, and W chooses X. W's computed choice must be X, not X23. W's forward_and_observe to X reads X's response, which after X/Y/Z carries answer "answer-from-z"; it classifies X as Answered, calls observe_hop(X, Answered), and relays. W's X23 slot is not multiplied because X23 was never contacted; normalization may rescale it. X's X24 slot is not multiplied (not chosen); Y's X25 slot is not multiplied (not chosen). The chosen/other ratios at A..Y are ~exp(0.1) for their chosen slots; the non-chosen slots are not multiplied, though normalization can rescale them. The response is the original request with twenty-six contributions (A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z), answer "answer-from-z", and no X23. The observed hops are the chosen path only; W's X23 slot is not multiplied and no X23 contribution appears. No Failed is observed at any hop, because the dead X23 was never contacted. The response is the full chain, so the chain did not stop at the dead non-chosen. The key contrast with 0442: 0442 had a dead non-chosen at O (the fifteenth choice) in a seventeen-choice chain. Here the dead non-chosen is at W (the twenty-third choice) in a twenty-fifth-choice chain. The response is the full A..Z chain with Z's answer; X23 is absent; there is no Failed. This would prove the dead non-chosen avoidance at a later position in a longer chain, the chosen path's completion, the absence of a Failed at any hop, and the X23 non-contact/non-multiplication. It would not prove a dead non-chosen at another position, a middle Failed, a twenty-sixth-choice or longer chain, convergence/recovery (0407), pad persistence, or the client policy (0417/0419/0422/0424/0426). It would not replace 0441/0442 or 0443–0450.
- Assertions: keep the A..Z Arc<Mutex<Engine>> clones outside serve_on. X23 is a dead address, not an engine; there is no X23 clone. Snapshot the A..W pre-forward pads (and optionally Z's pad); after send returns, read the A..W pads; then abort. Do not abort before the reads. If the test wants to assert non-contact, it can keep an X23 clone outside only if the dead address is actually an engine; otherwise X23 is just an address and the response absence is the main check. The first two slots at A..Y are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..Y (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Answered chosen/other ratios are ~exp(0.1); the upstream ratios are ~1.0 (the chosen path is Answered at every hop); the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z, the answer is "answer-from-z", and X23 is absent. If the sequence includes X23, the pad/fixed source did not choose the intended live X or the test did not isolate the intended non-chosen; the case is invalid. If W's chosen/other ratio is not ~exp(0.1), the live X was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If any upstream ratio is not ~1.0, an upstream observed Failed or a different classification instead of the expected Answered, which would mean the dead X23 was contacted or the path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is a 25-hop answered path, so a client timeout should comfortably exceed 25 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove W chooses live X over dead X23, X23 is not contacted and receives no Failed observation, the chosen path A..Z answers, the response is A..Z with Z's answer and no X23, W's chosen/other is ~exp(0.1) with the X23 slot not multiplied (normalization may rescale it), and the upstream ~1.0. It would not prove a dead non-chosen at another position, a middle Failed, a twenty-sixth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen neighbor (0415 covers the origin; the 0429–0450 middle-Failed designs cover chosen dead forwarders at later positions). It would not replace 0441/0442 or 0443–0450.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0441/0442 dead non-chosen cases (Proposed, not current source tests), and the absence of a twenty-fifth-choice middle dead non-chosen at W; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twenty-fifth-choice topology, the fixed-source/expected-route control, the twenty-five-engine snapshot/read-after-response pattern (the A..Z clones outside; X23 is a dead address, not an engine), the dead non-chosen at W, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X23 slot not being multiplied (normalization may rescale it), the expected-route computation, W..Z choosing the chosen path and W choosing X (live) over X23 (dead), W observing Answered on X and every upstream observing Answered, the response being A..Z with Z's answer and no X23, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a dead non-chosen at W only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0450: no source head moved; 0451 documents the
twenty-fifth-choice chain with a middle dead non-chosen at W (X23
dead; the chosen path X/Y/Z is live), extending 0450 from a middle
Failed at X (the twenty-fourth choice) to the dead non-chosen branch
named by 0450's next investigation. It does not supersede 0413/0416/
0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/
0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/
0445/0446/0447/0448/0449/0450. The source repository is not modified;
no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1589`, exit 1 by design.

## Next investigation

Named next file/symbol: a twenty-sixth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twenty-fifth-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1589

## 2026-12-07 — finding 0452: twenty-sixth-choice chain with a middle dead non-chosen at X

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0452 adds
`findings/0452-twenty-sixth-choice-middle-dead-non-chosen-at-x-test.md` and records the
twenty-sixth-choice chain with a middle dead non-chosen at X and a live chosen path Y/Z/AA,
extending 0451 from a dead non-chosen at W (the twenty-third choice) in a twenty-fifth-choice
chain to a dead non-chosen at X (the twenty-fourth choice) in a twenty-sixth-choice chain,
the later-position dead non-chosen branch named by 0451's next investigation:

- The topology: a twenty-sixth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA, with AA the leaf and X1–X26 non-chosen answerers. X (the twenty-fourth choice) has neighbors Y (chosen live forwarder to Z) and X24 (dead non-chosen); X's pad favors Y. The chosen path A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA is active and AA answers. X1–X23 and X25–X26 are non-chosen live answerers/leaves; X24 is a dead address, not an engine. The pads at A..Z are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AA Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..X pre-forward pads (and optionally AA's pad), sends one request, reads the pads after send returns, then aborts. X24 is not an engine; it is only a dead address in X's neighbor list. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., X's is X's own (twenty-fourth), Y's is Y's own (twenty-fifth), and Z's is Z's own (twenty-sixth); AA has no forwarding choice. Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, and AA at Z. If route says X24 at X, the pad/fixed source is wrong and the case would not be a dead non-chosen avoidance.
- Base twenty-sixth-choice scenarios (the 0451 twenty-fifth-choice pattern extended by Z->AA): Answered A->...->AA with AA answering and X1–X26 not chosen; the last-choice Forwarded chain with AA having no neighbors/None resolver and returning NoRoute, so AA is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AA dead, so Z observes Failed on AA, penalizes AA's slot, writes the local A..Z request back, and the response stops at Z with no AA. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X26 and unreachable targets. These base scenarios would prove the twenty-six choices, the chosen-slot updates at A..Z, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle dead non-chosen at X.
- New middle dead non-chosen at X: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X; X chooses Y, not X24; Y chooses Z, Z chooses AA; AA answers. X1–X23 and X25–X26 are non-chosen live answerers/leaves; X24 is dead and is not contacted. The expected choices are ... W chooses X, and X chooses Y. X's computed choice must be Y, not X24. X's forward_and_observe to Y reads Y's response, which after Y/Z/AA carries answer "answer-from-aa"; it classifies Y as Answered, calls observe_hop(Y, Answered), and relays. X's X24 slot is not multiplied because X24 was never contacted; normalization may rescale it. Y's X25 slot is not multiplied (not chosen); Z's X26 slot is not multiplied (not chosen). The chosen/other ratios at A..Z are ~exp(0.1) for their chosen slots; the non-chosen slots are not multiplied, though normalization can rescale them. The response is the original request with twenty-seven contributions (A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA), answer "answer-from-aa", and no X24. The observed hops are the chosen path only; X's X24 slot is not multiplied and no X24 contribution appears. No Failed is observed at any hop, because the dead X24 was never contacted. The response is the full chain, so the chain did not stop at the dead non-chosen. The key contrast with 0451: 0451 had a dead non-chosen at W (the twenty-third choice) in a twenty-fifth-choice chain. Here the dead non-chosen is at X (the twenty-fourth choice) in a twenty-sixth-choice chain. The response is the full A..AA chain with AA's answer; X24 is absent; there is no Failed. This would prove the dead non-chosen avoidance at the next position in a longer chain, the chosen path's completion, the absence of a Failed at any hop, and the X24 non-contact/non-multiplication. It would not prove a dead non-chosen at another position, a middle Failed, a twenty-seventh-choice or longer chain, convergence/recovery (0407), pad persistence, or the client policy (0417/0419/0422/0424/0426). It would not replace 0441/0442/0451 or 0443–0450.
- Assertions: keep the A..AA Arc<Mutex<Engine>> clones outside serve_on. X24 is a dead address, not an engine; there is no X24 clone. Snapshot the A..X pre-forward pads (and optionally AA's pad); after send returns, read the A..X pads; then abort. Do not abort before the reads. If the test wants to assert non-contact, it can keep an X24 clone outside only if the dead address is actually an engine; otherwise X24 is just an address and the response absence is the main check. The first two slots at A..Z are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..Z (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Answered chosen/other ratios are ~exp(0.1); the upstream ratios are ~1.0 (the chosen path is Answered at every hop); the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA, the answer is "answer-from-aa", and X24 is absent. If the sequence includes X24, the pad/fixed source did not choose the intended live Y or the test did not isolate the intended non-chosen; the case is invalid. If X's chosen/other ratio is not ~exp(0.1), the live Y was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If any upstream ratio is not ~1.0, an upstream observed Failed or a different classification instead of the expected Answered, which would mean the dead X24 was contacted or the path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is a 26-hop answered path, so a client timeout should comfortably exceed 26 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove X chooses live Y over dead X24, X24 is not contacted and receives no Failed observation, the chosen path A..AA answers, the response is A..AA with AA's answer and no X24, X's chosen/other is ~exp(0.1) with the X24 slot not multiplied (normalization may rescale it), and the upstream ~1.0. It would not prove a dead non-chosen at another position, a middle Failed, a twenty-seventh-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen neighbor (0415 covers the origin; the 0429–0450 middle-Failed designs cover chosen dead forwarders at later positions). It would not replace 0441/0442/0451 or 0443–0450.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0441/0442/0451 dead non-chosen cases (Proposed, not current source tests), and the absence of a twenty-sixth-choice middle dead non-chosen at X; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twenty-sixth-choice topology, the fixed-source/expected-route control, the twenty-six-engine snapshot/read-after-response pattern (the A..AA clones outside; X24 is a dead address, not an engine), the dead non-chosen at X, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X24 slot not being multiplied (normalization may rescale it), the expected-route computation, W..Z choosing the chosen path and X choosing Y (live) over X24 (dead), X observing Answered on Y and every upstream observing Answered, the response being A..AA with AA's answer and no X24, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a dead non-chosen at X only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0451: no source head moved; 0452 documents the
twenty-sixth-choice chain with a middle dead non-chosen at X (X24
dead; the chosen path Y/Z/AA live), extending 0451 from a dead
non-chosen at W (the twenty-third choice) in a twenty-fifth-choice
chain to a dead non-chosen at X (the twenty-fourth choice) in a
twenty-sixth-choice chain, the later-position dead non-chosen branch
named by 0451's next investigation. It does not supersede 0413/0416/
0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/
0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/
0445/0446/0447/0448/0449/0450/0451. The source repository is not
modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was `SCORE: -1608`, exit 1 by design.

## Next investigation

Named next file/symbol: a twenty-seventh-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twenty-sixth-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1608

## 2026-12-07 — finding 0453: twenty-seventh-choice chain with a middle Failed at Y

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0453 adds
`findings/0453-twentyseventh-choice-middle-failed-at-y-test.md` and records the
twenty-seventh-choice chain with a middle Failed at Y and a live non-chosen X25,
extending 0452 from a dead non-chosen at X (the twenty-fourth choice) in a
twenty-sixth-choice chain to a middle Failed at Y (the twenty-fifth choice) in a
twenty-seventh-choice chain, the middle-classification branch named by 0452's next
investigation:

- The topology: a twenty-seventh-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB, with AB the leaf and X1–X27 non-chosen answerers. Y (the twenty-fifth choice) has neighbors Z (dead chosen forwarder) and X25 (live answerer); Y's pad favors Z, not X25. Y's connect to Z fails, so Y observes Failed on Z, applies exp(-0.1) to Z's slot, and writes the local A..Y request back unanswered. X observes Y Forwarded (1.0, not Failed); W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y with answer None; Z/AA/AB are not in the contributions; X25 is not contacted. Z is a dead address, not an engine. X1–X24 and X26–X27 are non-chosen live answerers/leaves as applicable; X25 is Y's live non-chosen, not contacted; Z is dead, not an engine; X26–X27 are nominal on Z, which is not started. The pads at A..Y are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..Y Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..Y pre-forward pads, sends one request, reads the pads after send returns, then aborts. Z is a dead address, not an engine; there is no Z clone. X25 is a live non-chosen answerer; if the test keeps an X25 clone outside, it can assert no X25 contribution and no Failed observation for X25, but the response absence is the main check. AA/AB are not started because Z is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., X's is X's own (twenty-fourth), and Y's is Y's own (twenty-fifth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, and Y at X. If route says X25 at Y, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen Z.
- Base twenty-seventh-choice scenarios (the 0450 twenty-fifth-choice pattern extended by Z->AA->AB): Answered A->...->AB with AB answering and X1–X27 not chosen; the last-choice Forwarded chain with AB having no neighbors/None resolver and returning NoRoute, so AB is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AB dead, so AA observes Failed on AB, penalizes AB's slot, writes the local A..AA request back, and the response stops at AA with no AB. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X27 and unreachable targets. These base scenarios would prove the twenty-seven nominal choices, the chosen-slot updates at A..AA, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at Y.
- New middle Failed at Y: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y; Y chooses Z (dead), not X25; Z's intended AA is not started; AA/AB are not reached. X1–X24 and X26–X27 are non-chosen live answerers/leaves as applicable; X25 is a live answerer but is not chosen and is not contacted. Z is a dead address, not an engine; X26–X27 are nominal on Z, which is not started. The expected choices are ... X chooses Y, and Y chooses Z. Y's computed choice must be Z, not X25. Y's connect to Z fails, so Y observes Failed on Z and applies exp(-0.1) to Z's slot; Y writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y request back unanswered. X observes Y Forwarded (1.0, not Failed); W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's X is a live forwarder to Y; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y with answer None; Z/AA/AB are not in the contributions because Y's connect to Z failed. X25 is not contacted. Y's chosen/other ratio is ~exp(-0.1); X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0450: 0450 had the Failed at X (the twenty-fourth choice) in a twenty-fifth-choice nominal chain. Here the Failed is at Y (the twenty-fifth choice) in a twenty-seventh-choice nominal chain. The response stops at Y, before Z; the live non-chosen X25 is not contacted and not penalized. The failure is observed by Y, the twenty-fifth choice, while X..A only see Forwarded; the Failed response stops at Y. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at Y, the upstream Forwarded no-ops, the contribution sequence stopping at Y, and the non-chosen live X25 non-contact/non-multiplication. It would not prove a twenty-eighth-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..Y Arc<Mutex<Engine>> clones outside serve_on. Z is a dead address, not an engine; there is no Z clone. Snapshot the A..Y pre-forward pads; after send returns, read A..Y; then abort. Do not abort before the reads. X25 is a live non-chosen answerer; if the test keeps an X25 clone outside, it can assert no X25 contribution and no Failed observation for X25, but the response absence is the main check. AA/AB are not started because Z is dead. The first two slots at A..Y are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..Y (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at Y is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y, the answer is None, and Z/AA/AB and X25 are absent. If the sequence includes Z or X25, the pad/fixed source did not choose the intended dead Z or the test did not isolate the intended non-chosen; the case is invalid. If Y's chosen/other ratio is not ~exp(-0.1), the dead Z was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at Y (25 hops), so a client timeout should comfortably exceed 25 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove Y chooses dead Z over live X25, Z is not contacted successfully and receives a Failed observation, X25 is not contacted and receives no Failed observation, X..A observe Forwarded (1.0), the response is A..Y with no answer, Z/AA/AB and X25 are absent, and Y's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a twenty-eighth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at Y (0442 covers dead non-chosen at O; a dead non-chosen at Y would be a different case). It would not replace 0436/0437/0443–0450 or 0451/0452.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0450 middle-Failed pattern (Proposed, not current source tests), the 0451/0452 dead non-chosen cases (Proposed), and the absence of a twenty-seventh-choice middle Failed at Y with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twenty-seventh-choice topology, the fixed-source/expected-route control, the twenty-five-engine snapshot/read-after-response pattern (plus an optional X25 clone to assert non-contact), the middle Failed at Y, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X25 slot not being multiplied (normalization may rescale it), the expected-route computation, X..Y choosing the chosen path and Y choosing Z (dead) over X25, Y observing Failed on Z and X..A observing Forwarded, the response being A..Y with no answer and Z/AA/AB and X25 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at Y only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0452: no source head moved; 0453 documents the
twenty-seventh-choice chain with a middle Failed at Y and a live
non-chosen X25, extending 0452 from a dead non-chosen at X (the
twenty-fourth choice) in a twenty-sixth-choice chain to a middle
Failed at Y (the twenty-fifth choice) in a twenty-seventh-choice
chain, the middle-classification branch named by 0452's next
investigation. It does not supersede 0413/0416/0418/0420/0421/0422/
0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/
0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/
0449/0450/0451/0452. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1627`, exit 1 by design.

## Next investigation

Named next file/symbol: a twenty-eighth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twenty-seventh-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1627

## 2026-12-07 — finding 0454: twenty-eighth-choice chain with a middle dead non-chosen at Z

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0454 adds
`findings/0454-twentyeighth-choice-middle-dead-non-chosen-at-z-test.md` and records the
twenty-eighth-choice chain with a middle dead non-chosen at Z and a live chosen path AA/AB/AC,
extending 0453 from a middle Failed at Y (the twenty-fifth choice) in a twenty-seventh-choice
chain to a dead non-chosen at Z (the twenty-sixth choice) in a twenty-eighth-choice chain,
the later-position dead non-chosen branch named by 0453's next investigation:

- The topology: a twenty-eighth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC, with AC the leaf and X1–X28 non-chosen answerers. Z (the twenty-sixth choice) has neighbors AA (chosen live forwarder to AB) and X26 (dead non-chosen); Z's pad favors AA, not X26. The chosen path A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC is active and AC answers. X1–X25 and X27–X28 are non-chosen live answerers/leaves; X26 is a dead address, not an engine. The pads at A..AB are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AC Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..Z pre-forward pads (and optionally AC's pad), sends one request, reads the pads after send returns, then aborts. X26 is not an engine; it is only a dead address in Z's neighbor list. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., Z's is Z's own (twenty-sixth), AA's is AA's own (twenty-seventh), and AB's is AB's own (twenty-eighth); AC has no forwarding choice. Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, and AB at AA. If route says X26 at Z, the pad/fixed source is wrong and the case would not be a dead non-chosen avoidance.
- Base twenty-eighth-choice scenarios (the 0452 twenty-sixth-choice pattern extended by AA->AB->AC): Answered A->...->AC with AC answering and X1–X28 not chosen; the last-choice Forwarded chain with AC having no neighbors/None resolver and returning NoRoute, so AC is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AC dead, so AB observes Failed on AC, penalizes AC's slot, writes the local A..AB request back, and the response stops at AB with no AC. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X28 and unreachable targets. These base scenarios would prove the twenty-eight nominal choices, the chosen-slot updates at A..AB, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle dead non-chosen at Z.
- New middle dead non-chosen at Z: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z; Z chooses AA, not X26; AA chooses AB, AB chooses AC; AC answers. X1–X25 and X27–X28 are non-chosen live answerers/leaves; X26 is dead and is not contacted. The expected choices are ... Y chooses Z, and Z chooses AA. Z's computed choice must be AA, not X26. Z's forward_and_observe to AA reads AA's response, which after AA/AB/AC carries answer "answer-from-ac"; it classifies AA as Answered, calls observe_hop(AA, Answered), and relays. Z's X26 slot is not multiplied because X26 was never contacted; normalization may rescale it. AA's X27 slot is not multiplied (not chosen); AB's X28 slot is not multiplied (not chosen). The chosen/other ratios at A..AB are ~exp(0.1) for their chosen slots; the non-chosen slots are not multiplied, though normalization can rescale them. The response is the original request with twenty-nine contributions (A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC), answer "answer-from-ac", and no X26. The observed hops are the chosen path only; Z's X26 slot is not multiplied and no X26 contribution appears. No Failed is observed at any hop, because the dead X26 was never contacted. The response is the full chain, so the chain did not stop at the dead non-chosen. The key contrast with 0452: 0452 had a dead non-chosen at X (the twenty-fourth choice) in a twenty-sixth-choice chain. Here the dead non-chosen is at Z (the twenty-sixth choice) in a twenty-eighth-choice chain. The response is the full A..AC chain with AC's answer; X26 is absent; there is no Failed. This would prove the dead non-chosen avoidance at a later position in a longer chain, the chosen path's completion, the absence of a Failed at any hop, and the X26 non-contact/non-multiplication. It would not prove a dead non-chosen at another position, a middle Failed, a twenty-ninth-choice or longer chain, convergence/recovery (0407), pad persistence, or the client policy (0417/0419/0422/0424/0426). It would not replace 0441/0442/0451/0452/0453 or 0443–0450.
- Assertions: keep the A..AC Arc<Mutex<Engine>> clones outside serve_on. X26 is a dead address, not an engine; there is no X26 clone. Snapshot the A..Z pre-forward pads (and optionally AC's pad); after send returns, read the A..Z pads; then abort. Do not abort before the reads. If the test wants to assert non-contact, it can keep an X26 clone outside only if the dead address is actually an engine; otherwise X26 is just an address and the response absence is the main check. The first two slots at A..AB are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AB (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Answered chosen/other ratios are ~exp(0.1); the upstream ratios are ~1.0 (the chosen path is Answered at every hop); the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC, the answer is "answer-from-ac", and X26 is absent. If the sequence includes X26, the pad/fixed source did not choose the intended live AA or the test did not isolate the intended non-chosen; the case is invalid. If Z's chosen/other ratio is not ~exp(0.1), the live AA was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. If any upstream ratio is not ~1.0, an upstream observed Failed or a different classification instead of the expected Answered, which would mean the dead X26 was contacted or the path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is a 28-hop answered path, so a client timeout should comfortably exceed 28 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove Z chooses live AA over dead X26, X26 is not contacted and receives no Failed observation, the chosen path A..AC answers, the response is A..AC with AC's answer and no X26, Z's chosen/other is ~exp(0.1) with the X26 slot not multiplied (normalization may rescale it), and the upstream ~1.0. It would not prove a dead non-chosen at another position, a middle Failed, a twenty-ninth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen neighbor (0415 covers the origin; the 0429–0453 middle-Failed designs cover chosen dead forwarders at later positions). It would not replace 0441/0442/0451/0452/0453 or 0443–0450.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0441/0442/0451/0452 dead non-chosen cases (Proposed, not current source tests), and the absence of a twenty-eighth-choice middle dead non-chosen at Z; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twenty-eighth-choice topology, the fixed-source/expected-route control, the twenty-eight-engine snapshot/read-after-response pattern (the A..AC clones outside; X26 is a dead address, not an engine), the dead non-chosen at Z, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X26 slot not being multiplied (normalization may rescale it), the expected-route computation, Y..AB choosing the chosen path and Z choosing AA (live) over X26 (dead), Z observing Answered on AA and every upstream observing Answered, the response being A..AC with AC's answer and no X26, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a dead non-chosen at Z only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0453: no source head moved; 0454 documents the
twenty-eighth-choice chain with a middle dead non-chosen at Z (X26
dead; the chosen path AA/AB/AC live), extending 0453 from a middle
Failed at Y (the twenty-fifth choice) in a twenty-seventh-choice
chain to a dead non-chosen at Z (the twenty-sixth choice) in a
twenty-eighth-choice chain, the later-position dead non-chosen branch
named by 0453's next investigation. It does not supersede 0413/0416/
0418/0420/0421/0422/0423/0424/0425/0426/0427/0428/0429/0430/0431/
0432/0433/0434/0435/0436/0437/0438/0439/0440/0441/0442/0443/0444/
0445/0446/0447/0448/0449/0450/0451/0452/0453. The source repository
is not modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was `SCORE: -1646`, exit 1 by design.

## Next investigation

Named next file/symbol: a twenty-ninth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twenty-eighth-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1646

## 2026-12-07 — finding 0455: twenty-ninth-choice chain with a middle Failed at AA

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0455 adds
`findings/0455-twentyninth-choice-middle-failed-at-aa-test.md` and records the
twenty-ninth-choice chain with a middle Failed at AA and a live non-chosen X27,
extending 0454 from a dead non-chosen at Z (the twenty-sixth choice) in a
twenty-eighth-choice chain to a middle Failed at AA (the twenty-seventh choice) in a
twenty-ninth-choice chain, the middle-classification branch named by 0454's next
investigation:

- The topology: a twenty-ninth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD, with AD the leaf and X1–X29 non-chosen answerers. AA (the twenty-seventh choice) has neighbors AB (dead chosen forwarder) and X27 (live answerer); AA's pad favors AB, not X27. AA's connect to AB fails, so AA observes Failed on AB, applies exp(-0.1) to AB's slot, and writes the local A..AA request back unanswered. Z observes AA Forwarded (1.0, not Failed); Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA with answer None; AB/AC/AD are not in the contributions; X27 is not contacted. AB is a dead address, not an engine. X1–X26 and X28–X29 are non-chosen live answerers/leaves as applicable; X27 is AA's live non-chosen, not contacted; AB is dead, not an engine; X28–X29 are nominal on AB, which is not started. The pads at A..AA are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AA Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AA pre-forward pads, sends one request, reads the pads after send returns, then aborts. AB is a dead address, not an engine; there is no AB clone. X27 is a live non-chosen answerer; if the test keeps an X27 clone outside, it can assert no X27 contribution and no Failed observation for X27, but the response absence is the main check. AC/AD are not started because AB is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., Z's is Z's own (twenty-sixth), and AA's is AA's own (twenty-seventh). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, and AA at Z. If route says X27 at AA, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AB.
- Base twenty-ninth-choice scenarios (the 0453 twenty-seventh-choice pattern extended by AB->AC->AD): Answered A->...->AD with AD answering and X1–X29 not chosen; the last-choice Forwarded chain with AD having no neighbors/None resolver and returning NoRoute, so AD is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AD dead, so AC observes Failed on AD, penalizes AD's slot, writes the local A..AC request back, and the response stops at AC with no AD. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X29 and unreachable targets. These base scenarios would prove the twenty-ninth nominal choices, the chosen-slot updates at A..AC, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AA.
- New middle Failed at AA: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA; AA chooses AB (dead), not X27; AB's intended AC is not started; AC/AD are not reached. X1–X26 and X28–X29 are non-chosen live answerers/leaves as applicable; X27 is a live answerer but is not chosen and is not contacted. AB is a dead address, not an engine; X28–X29 are nominal on AB, which is not started. The expected choices are ... Z chooses AA, and AA chooses AB. AA's computed choice must be AB, not X27. AA's connect to AB fails, so AA observes Failed on AB and applies exp(-0.1) to AB's slot; AA writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA request back unanswered. Z observes AA Forwarded (1.0, not Failed); Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's Z is a live forwarder to AA; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA with answer None; AB/AC/AD are not in the contributions because AA's connect to AB failed. X27 is not contacted. AA's chosen/other ratio is ~exp(-0.1); Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0453: 0453 had the Failed at Y (the twenty-fifth choice) in a twenty-seventh-choice nominal chain. Here the Failed is at AA (the twenty-seventh choice) in a twenty-ninth-choice nominal chain. The response stops at AA, before AB; the live non-chosen X27 is not contacted and not penalized. The failure is observed by AA, the twenty-seventh choice, while Z..A only see Forwarded; the Failed response stops at AA. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at AA, the upstream Forwarded no-ops, the contribution sequence stopping at AA, and the non-chosen live X27 non-contact/non-multiplication. It would not prove a thirty-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AA Arc<Mutex<Engine>> clones outside serve_on. AB is a dead address, not an engine; there is no AB clone. Snapshot the A..AA pre-forward pads; after send returns, read A..AA; then abort. Do not abort before the reads. X27 is a live non-chosen answerer; if the test keeps an X27 clone outside, it can assert no X27 contribution and no Failed observation for X27, but the response absence is the main check. AC/AD are not started because AB is dead. The first two slots at A..AA are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AA (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AA is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA, the answer is None, and AB/AC/AD and X27 are absent. If the sequence includes AB or X27, the pad/fixed source did not choose the intended dead AB or the test did not isolate the intended non-chosen; the case is invalid. If AA's chosen/other ratio is not ~exp(-0.1), the dead AB was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AA (27 hops), so a client timeout should comfortably exceed 27 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AA chooses dead AB over live X27, AB is not contacted successfully and receives a Failed observation, X27 is not contacted and receives no Failed observation, Z..A observe Forwarded (1.0), the response is A..AA with no answer, AB/AC/AD and X27 are absent, and AA's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a thirty-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AA (0442 covers dead non-chosen at O; a dead non-chosen at AA would be a different case). It would not replace 0436/0437/0443–0453/0454 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0453 middle-Failed pattern (Proposed, not current source tests), the 0451/0452/0454 dead non-chosen cases (Proposed), and the absence of a twenty-ninth-choice middle Failed at AA with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the twenty-ninth-choice topology, the fixed-source/expected-route control, the twenty-seven-engine snapshot/read-after-response pattern (plus an optional X27 clone to assert non-contact), the middle Failed at AA, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X27 slot not being multiplied (normalization may rescale it), the expected-route computation, Z..AA choosing the chosen path and AA choosing AB (dead) over X27, AA observing Failed on AB and Z..A observing Forwarded, the response being A..AA with no answer and AB/AC/AD and X27 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AA only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0454: no source head moved; 0455 documents the
twenty-ninth-choice chain with a middle Failed at AA and a live
non-chosen X27, extending 0454 from a dead non-chosen at Z (the
twenty-sixth choice) in a twenty-eighth-choice chain to a middle
Failed at AA (the twenty-seventh choice) in a twenty-ninth-choice
chain, the middle-classification branch named by 0454's next
investigation. It does not supersede 0413/0416/0418/0420/0421/0422/
0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/
0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/
0449/0450/0451/0452/0453/0454. The source repository is not modified;
no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1665`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirty-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The twenty-ninth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1665

## 2026-12-07 — finding 0456: thirtieth-choice chain with a middle Failed at AB

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0456 adds
`findings/0456-thirtieth-choice-middle-failed-at-ab-test.md` and records the
thirtieth-choice chain with a middle Failed at AB and a live non-chosen X28,
extending 0455 from a middle Failed at AA (the twenty-seventh choice) in a
twenty-ninth-choice chain to a middle Failed at AB (the twenty-eighth choice)
in a thirtieth-choice chain, the middle-classification branch named by 0455's
next investigation:

- The topology: a thirtieth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE, with AE the leaf and X1–X30 non-chosen answerers. AB (the twenty-eighth choice) has neighbors AC (dead chosen forwarder) and X28 (live answerer); AB's pad favors AC, not X28. AB's connect to AC fails, so AB observes Failed on AC, applies exp(-0.1) to AC's slot, and writes the local A..AB request back unanswered. AA observes AB Forwarded (1.0, not Failed); Z/AA? No: Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB with answer None; AC/AD/AE are not in the contributions; X28 is not contacted. AC is a dead address, not an engine. X1–X27 and X29–X30 are non-chosen live answerers/leaves as applicable; X28 is AB's live non-chosen, not contacted; AC is dead, not an engine; X29–X30 are nominal on AC, which is not started. The pads at A..AB are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AB Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AB pre-forward pads, sends one request, reads the pads after send returns, then aborts. AC is a dead address, not an engine; there is no AC clone. X28 is a live non-chosen answerer; if the test keeps an X28 clone outside, it can assert no X28 contribution and no Failed observation for X28, but the response absence is the main check. AD/AE are not started because AC is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AA's is AA's own (twenty-seventh), and AB's is AB's own (twenty-eighth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, and AB at AA. If route says X28 at AB, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AC.
- Base thirtieth-choice scenarios (the 0455 twenty-ninth-choice pattern extended by AD->AE): Answered A->...->AE with AE answering and X1–X30 not chosen; the last-choice Forwarded chain with AE having no neighbors/None resolver and returning NoRoute, so AE is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AE dead, so AD observes Failed on AE, penalizes AE's slot, writes the local A..AD request back, and the response stops at AD with no AE. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X30 and unreachable targets. These base scenarios would prove the thirtieth nominal choices, the chosen-slot updates at A..AD, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AB.
- New middle Failed at AB: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB; AB chooses AC (dead), not X28; AC's intended AD is not started; AD/AE are not reached. X1–X27 and X29–X30 are non-chosen live answerers/leaves as applicable; X28 is a live answerer but is not chosen and is not contacted. AC is a dead address, not an engine; X29–X30 are nominal on AC, which is not started. The expected choices are ... AA chooses AB, and AB chooses AC. AB's computed choice must be AC, not X28. AB's connect to AC fails, so AB observes Failed on AC and applies exp(-0.1) to AC's slot; AB writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB request back unanswered. AA observes AB Forwarded (1.0, not Failed); Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AA is a live forwarder to AB; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB with answer None; AC/AD/AE are not in the contributions because AB's connect to AC failed. X28 is not contacted. AB's chosen/other ratio is ~exp(-0.1); AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0455: 0455 had the Failed at AA (the twenty-seventh choice) in a twenty-ninth-choice nominal chain. Here the Failed is at AB (the twenty-eighth choice) in a thirtieth-choice nominal chain. The response stops at AB, before AC; the live non-chosen X28 is not contacted and not penalized. The failure is observed by AB, the twenty-eighth choice, while AA..A only see Forwarded; the Failed response stops at AB. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at AB, the upstream Forwarded no-ops, the contribution sequence stopping at AB, and the non-chosen live X28 non-contact/non-multiplication. It would not prove a thirty-one-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AB Arc<Mutex<Engine>> clones outside serve_on. AC is a dead address, not an engine; there is no AC clone. Snapshot the A..AB pre-forward pads; after send returns, read A..AB; then abort. Do not abort before the reads. X28 is a live non-chosen answerer; if the test keeps an X28 clone outside, it can assert no X28 contribution and no Failed observation for X28, but the response absence is the main check. AD/AE are not started because AC is dead. The first two slots at A..AB are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AB (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AB is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB, the answer is None, and AC/AD/AE and X28 are absent. If the sequence includes AC or X28, the pad/fixed source did not choose the intended dead AC or the test did not isolate the intended non-chosen; the case is invalid. If AB's chosen/other ratio is not ~exp(-0.1), the dead AC was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AB (28 hops), so a client timeout should comfortably exceed 28 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AB chooses dead AC over live X28, AC is not contacted successfully and receives a Failed observation, X28 is not contacted and receives no Failed observation, AA..A observe Forwarded (1.0), the response is A..AB with no answer, AC/AD/AE and X28 are absent, and AB's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a thirty-one-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AB (0442 covers dead non-chosen at O; a dead non-chosen at AB would be a different case). It would not replace 0436/0437/0443–0455 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0455 middle-Failed pattern (Proposed, not current source tests), the 0451/0452/0454 dead non-chosen cases (Proposed), and the absence of a thirtieth-choice middle Failed at AB with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the thirtieth-choice topology, the fixed-source/expected-route control, the twenty-eight-engine snapshot/read-after-response pattern (plus an optional X28 clone to assert non-contact), the middle Failed at AB, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X28 slot not being multiplied (normalization may rescale it), the expected-route computation, AA..AB choosing the chosen path and AB choosing AC (dead) over X28, AB observing Failed on AC and AA..A observing Forwarded, the response being A..AB with no answer and AC/AD/AE and X28 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AB only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0455: no source head moved; 0456 documents the
thirtieth-choice chain with a middle Failed at AB and a live
non-chosen X28, extending 0455 from a middle Failed at AA (the
twenty-seventh choice) in a twenty-ninth-choice chain to a middle
Failed at AB (the twenty-eighth choice) in a thirtieth-choice chain,
the middle-classification branch named by 0455's next investigation.
It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1684`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirty-one-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirtieth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1684

## 2026-12-07 — finding 0457: thirty-first-choice chain with a middle Failed at AC

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0457 adds
`findings/0457-thirtyfirst-choice-middle-failed-at-ac-test.md` and records the
thirty-first-choice chain with a middle Failed at AC and a live non-chosen X29,
extending 0456 from a middle Failed at AB (the twenty-eighth choice) in a
thirtieth-choice chain to a middle Failed at AC (the twenty-ninth choice) in a
thirty-first-choice chain, the middle-classification branch named by 0456's next
investigation:

- The topology: a thirty-first-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF, with AF the leaf and X1–X31 non-chosen answerers. AC (the twenty-ninth choice) has neighbors AD (dead chosen forwarder) and X29 (live answerer); AC's pad favors AD, not X29. AC's connect to AD fails, so AC observes Failed on AD, applies exp(-0.1) to AD's slot, and writes the local A..AC request back unanswered. AB observes AC Forwarded (1.0, not Failed); AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC with answer None; AD/AE/AF are not in the contributions; X29 is not contacted. AD is a dead address, not an engine. X1–X28 and X30–X31 are non-chosen live answerers/leaves as applicable; X29 is AC's live non-chosen, not contacted; AD is dead, not an engine; X30–X31 are nominal on AD, which is not started. The pads at A..AC are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AC Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AC pre-forward pads, sends one request, reads the pads after send returns, then aborts. AD is a dead address, not an engine; there is no AD clone. X29 is a live non-chosen answerer; if the test keeps an X29 clone outside, it can assert no X29 contribution and no Failed observation for X29, but the response absence is the main check. AE/AF are not started because AD is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AB's is AB's own (twenty-seventh), and AC's is AC's own (twenty-ninth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, and AC at AB. If route says X29 at AC, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AD.
- Base thirty-first-choice scenarios (the 0456 thirtieth-choice pattern extended by AE->AF): Answered A->...->AF with AF answering and X1–X31 not chosen; the last-choice Forwarded chain with AF having no neighbors/None resolver and returning NoRoute, so AF is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AF dead, so AE observes Failed on AF, penalizes AF's slot, writes the local A..AE request back, and the response stops at AE with no AF. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X31 and unreachable targets. These base scenarios would prove the thirty-first nominal choices, the chosen-slot updates at A..AE, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AC.
- New middle Failed at AC: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC; AC chooses AD (dead), not X29; AD's intended AE is not started; AE/AF are not reached. X1–X28 and X30–X31 are non-chosen live answerers/leaves as applicable; X29 is a live answerer but is not chosen and is not contacted. AD is a dead address, not an engine; X30–X31 are nominal on AD, which is not started. The expected choices are ... AB chooses AC, and AC chooses AD. AC's computed choice must be AD, not X29. AC's connect to AD fails, so AC observes Failed on AD and applies exp(-0.1) to AD's slot; AC writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC request back unanswered. AB observes AC Forwarded (1.0, not Failed); AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AB is a live forwarder to AC; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC with answer None; AD/AE/AF are not in the contributions because AC's connect to AD failed. X29 is not contacted. AC's chosen/other ratio is ~exp(-0.1); AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0456: 0456 had the Failed at AB (the twenty-eighth choice) in a thirtieth-choice nominal chain. Here the Failed is at AC (the twenty-ninth choice) in a thirty-first-choice nominal chain. The response stops at AC, before AD; the live non-chosen X29 is not contacted and not penalized. The failure is observed by AC, the twenty-ninth choice, while AB..A only see Forwarded; the Failed response stops at AC. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at AC, the upstream Forwarded no-ops, the contribution sequence stopping at AC, and the non-chosen live X29 non-contact/non-multiplication. It would not prove a thirty-two-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AC Arc<Mutex<Engine>> clones outside serve_on. AD is a dead address, not an engine; there is no AD clone. Snapshot the A..AC pre-forward pads; after send returns, read A..AC; then abort. Do not abort before the reads. X29 is a live non-chosen answerer; if the test keeps an X29 clone outside, it can assert no X29 contribution and no Failed observation for X29, but the response absence is the main check. AE/AF are not started because AD is dead. The first two slots at A..AC are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AC (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AC is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC, the answer is None, and AD/AE/AF and X29 are absent. If the sequence includes AD or X29, the pad/fixed source did not choose the intended dead AD or the test did not isolate the intended non-chosen; the case is invalid. If AC's chosen/other ratio is not ~exp(-0.1), the dead AD was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AC (29 hops), so a client timeout should comfortably exceed 29 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AC chooses dead AD over live X29, AD is not contacted successfully and receives a Failed observation, X29 is not contacted and receives no Failed observation, AB..A observe Forwarded (1.0), the response is A..AC with no answer, AD/AE/AF and X29 are absent, and AC's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a thirty-two-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AC (0442 covers dead non-chosen at O; a dead non-chosen at AC would be a different case). It would not replace 0436/0437/0443–0456 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0456 middle-Failed pattern (Proposed, not current source tests), the 0451/0452/0454 dead non-chosen cases (Proposed), and the absence of a thirty-first-choice middle Failed at AC with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the thirty-first-choice topology, the fixed-source/expected-route control, the twenty-nine-engine snapshot/read-after-response pattern (plus an optional X29 clone to assert non-contact), the middle Failed at AC, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X29 slot not being multiplied (normalization may rescale it), the expected-route computation, AB..AC choosing the chosen path and AC choosing AD (dead) over X29, AC observing Failed on AD and AB..A observing Forwarded, the response being A..AC with no answer and AD/AE/AF and X29 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AC only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0456: no source head moved; 0457 documents the
thirty-first-choice chain with a middle Failed at AC and a live
non-chosen X29, extending 0456 from a middle Failed at AB (the
twenty-eighth choice) in a thirtieth-choice chain to a middle
Failed at AC (the twenty-ninth choice) in a thirty-first-choice
chain, the middle-classification branch named by 0456's next
investigation. It does not supersede 0413/0416/0418/0420/0421/0422/
0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/
0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/
0449/0450/0451/0452/0453/0454/0455/0456. The source repository is
not modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was `SCORE: -1703`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirty-two-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirty-first-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1703

## 2026-12-07 — finding 0458: thirty-second-choice chain with a middle Failed at AD

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0458 adds
`findings/0458-thirtysecond-choice-middle-failed-at-ad-test.md` and records the
thirty-second-choice chain with a middle Failed at AD and a live non-chosen X30,
extending 0457 from a middle Failed at AC (the twenty-ninth choice) in a
thirty-first-choice chain to a middle Failed at AD (the thirtieth choice) in a
thirty-second-choice chain, the middle-classification branch named by 0457's next
investigation:

- The topology: a thirty-second-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG, with AG the leaf and X1–X32 non-chosen answerers. AD (the thirtieth choice) has neighbors AE (dead chosen forwarder) and X30 (live answerer); AD's pad favors AE, not X30. AD's connect to AE fails, so AD observes Failed on AE, applies exp(-0.1) to AE's slot, and writes the local A..AD request back unanswered. AC observes AD Forwarded (1.0, not Failed); AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD with answer None; AE/AF/AG are not in the contributions; X30 is not contacted. AE is a dead address, not an engine. X1–X29 and X31–X32 are non-chosen live answerers/leaves as applicable; X30 is AD's live non-chosen, not contacted; AE is dead, not an engine; X31–X32 are nominal on AE, which is not started. The pads at A..AD are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AD Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AD pre-forward pads, sends one request, reads the pads after send returns, then aborts. AE is a dead address, not an engine; there is no AE clone. X30 is a live non-chosen answerer; if the test keeps an X30 clone outside, it can assert no X30 contribution and no Failed observation for X30, but the response absence is the main check. AF/AG are not started because AE is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AC's is AC's own (twenty-ninth), and AD's is AD's own (thirtieth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, and AD at AC. If route says X30 at AD, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AE.
- Base thirty-second-choice scenarios (the 0457 thirty-first-choice pattern extended by AF->AG): Answered A->...->AG with AG answering and X1–X32 not chosen; the last-choice Forwarded chain with AG having no neighbors/None resolver and returning NoRoute, so AG is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AG dead, so AF observes Failed on AG, penalizes AG's slot, writes the local A..AF request back, and the response stops at AF with no AG. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X32 and unreachable targets. These base scenarios would prove the thirty-second nominal choices, the chosen-slot updates at A..AF, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AD.
- New middle Failed at AD: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD; AD chooses AE (dead), not X30; AE's intended AF is not started; AF/AG are not reached. X1–X29 and X31–X32 are non-chosen live answerers/leaves as applicable; X30 is a live answerer but is not chosen and is not contacted. AE is a dead address, not an engine; X31–X32 are nominal on AE, which is not started. The expected choices are ... AC chooses AD, and AD chooses AE. AD's computed choice must be AE, not X30. AD's connect to AE fails, so AD observes Failed on AE and applies exp(-0.1) to AE's slot; AD writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD request back unanswered. AC observes AD Forwarded (1.0, not Failed); AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AC is a live forwarder to AD; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD with answer None; AE/AF/AG are not in the contributions because AD's connect to AE failed. X30 is not contacted. AD's chosen/other ratio is ~exp(-0.1); AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0457: 0457 had the Failed at AC (the twenty-ninth choice) in a thirty-first-choice nominal chain. Here the Failed is at AD (the thirtieth choice) in a thirty-second-choice nominal chain. The response stops at AD, before AE; the live non-chosen X30 is not contacted and not penalized. The failure is observed by AD, the thirtieth choice, while AC..A only see Forwarded; the Failed response stops at AD. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at AD, the upstream Forwarded no-ops, the contribution sequence stopping at AD, and the non-chosen live X30 non-contact/non-multiplication. It would not prove a thirty-three-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AD Arc<Mutex<Engine>> clones outside serve_on. AE is a dead address, not an engine; there is no AE clone. Snapshot the A..AD pre-forward pads; after send returns, read A..AD; then abort. Do not abort before the reads. X30 is a live non-chosen answerer; if the test keeps an X30 clone outside, it can assert no X30 contribution and no Failed observation for X30, but the response absence is the main check. AF/AG are not started because AE is dead. The first two slots at A..AD are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AD (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AD is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD, the answer is None, and AE/AF/AG and X30 are absent. If the sequence includes AE or X30, the pad/fixed source did not choose the intended dead AE or the test did not isolate the intended non-chosen; the case is invalid. If AD's chosen/other ratio is not ~exp(-0.1), the dead AE was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AD (30 hops), so a client timeout should comfortably exceed 30 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AD chooses dead AE over live X30, AE is not contacted successfully and receives a Failed observation, X30 is not contacted and receives no Failed observation, AC..A observe Forwarded (1.0), the response is A..AD with no answer, AE/AF/AG and X30 are absent, and AD's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a thirty-three-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AD (0442 covers dead non-chosen at O; a dead non-chosen at AD would be a different case). It would not replace 0436/0437/0443–0457 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0457 middle-Failed pattern (Proposed, not current source tests), the 0451/0452/0454 dead non-chosen cases (Proposed), and the absence of a thirty-second-choice middle Failed at AD with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the thirty-second-choice topology, the fixed-source/expected-route control, the thirty-engine snapshot/read-after-response pattern (plus an optional X30 clone to assert non-contact), the middle Failed at AD, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X30 slot not being multiplied (normalization may rescale it), the expected-route computation, AC..AD choosing the chosen path and AD choosing AE (dead) over X30, AD observing Failed on AE and AC..A observing Forwarded, the response being A..AD with no answer and AE/AF/AG and X30 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AD only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0457: no source head moved; 0458 documents the
thirty-second-choice chain with a middle Failed at AD and a live
non-chosen X30, extending 0457 from a middle Failed at AC (the
twenty-ninth choice) in a thirty-first-choice chain to a middle
Failed at AD (the thirtieth choice) in a thirty-second-choice chain,
the middle-classification branch named by 0457's next investigation.
It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457. The source repository is not modified;
no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1722`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirty-three-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirty-second-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1722

## 2026-12-07 — finding 0459: thirty-third-choice chain with a middle Failed at AE

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0459 adds
`findings/0459-thirtythird-choice-middle-failed-at-ae-test.md` and records the
thirty-third-choice chain with a middle Failed at AE and a live non-chosen X31,
extending 0458 from a middle Failed at AD (the thirtieth choice) in a
thirty-second-choice chain to a middle Failed at AE (the thirty-first choice) in a
thirty-third-choice chain, the middle-classification branch named by 0458's next
investigation:

- The topology: a thirty-third-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH, with AH the leaf and X1–X33 non-chosen answerers. AE (the thirty-first choice) has neighbors AF (dead chosen forwarder) and X31 (live answerer); AE's pad favors AF, not X31. AE's connect to AF fails, so AE observes Failed on AF, applies exp(-0.1) to AF's slot, and writes the local A..AE request back unanswered. AD observes AE Forwarded (1.0, not Failed); AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE with answer None; AF/AG/AH are not in the contributions; X31 is not contacted. AF is a dead address, not an engine. X1–X30 and X32–X33 are non-chosen live answerers/leaves as applicable; X31 is AE's live non-chosen, not contacted; AF is dead, not an engine; X32–X33 are nominal on AF, which is not started. The pads at A..AE are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AE Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AE pre-forward pads, sends one request, reads the pads after send returns, then aborts. AF is a dead address, not an engine; there is no AF clone. X31 is a live non-chosen answerer; if the test keeps an X31 clone outside, it can assert no X31 contribution and no Failed observation for X31, but the response absence is the main check. AG/AH are not started because AF is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AD's is AD's own (thirtieth), and AE's is AE's own (thirty-first). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, and AE at AD. If route says X31 at AE, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AF.
- Base thirty-third-choice scenarios (the 0458 thirty-second-choice pattern extended by AG->AH): Answered A->...->AH with AH answering and X1–X33 not chosen; the last-choice Forwarded chain with AH having no neighbors/None resolver and returning NoRoute, so AH is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AH dead, so AG observes Failed on AH, penalizes AH's slot, writes the local A..AG request back, and the response stops at AG with no AH. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X33 and unreachable targets. These base scenarios would prove the thirty-third nominal choices, the chosen-slot updates at A..AG, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AE.
- New middle Failed at AE: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE; AE chooses AF (dead), not X31; AF's intended AG is not started; AG/AH are not reached. X1–X30 and X32–X33 are non-chosen live answerers/leaves as applicable; X31 is a live answerer but is not chosen and is not contacted. AF is a dead address, not an engine; X32–X33 are nominal on AF, which is not started. The expected choices are ... AD chooses AE, and AE chooses AF. AE's computed choice must be AF, not X31. AE's connect to AF fails, so AE observes Failed on AF and applies exp(-0.1) to AF's slot; AE writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE request back unanswered. AD observes AE Forwarded (1.0, not Failed); AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AD is a live forwarder to AE; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE with answer None; AF/AG/AH are not in the contributions because AE's connect to AF failed. X31 is not contacted. AE's chosen/other ratio is ~exp(-0.1); AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0458: 0458 had the Failed at AD (the thirtieth choice) in a thirty-second-choice nominal chain. Here the Failed is at AE (the thirty-first choice) in a thirty-third-choice nominal chain. The response stops at AE, before AF; the live non-chosen X31 is not contacted and not penalized. The failure is observed by AE, the thirty-first choice, while AD..A only see Forwarded; the Failed response stops at AE. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at AE, the upstream Forwarded no-ops, the contribution sequence stopping at AE, and the non-chosen live X31 non-contact/non-multiplication. It would not prove a thirty-four-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AE Arc<Mutex<Engine>> clones outside serve_on. AF is a dead address, not an engine; there is no AF clone. Snapshot the A..AE pre-forward pads; after send returns, read A..AE; then abort. Do not abort before the reads. X31 is a live non-chosen answerer; if the test keeps an X31 clone outside, it can assert no X31 contribution and no Failed observation for X31, but the response absence is the main check. AG/AH are not started because AF is dead. The first two slots at A..AE are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AE (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AE is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE, the answer is None, and AF/AG/AH and X31 are absent. If the sequence includes AF or X31, the pad/fixed source did not choose the intended dead AF or the test did not isolate the intended non-chosen; the case is invalid. If AE's chosen/other ratio is not ~exp(-0.1), the dead AF was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AE (31 hops), so a client timeout should comfortably exceed 31 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AE chooses dead AF over live X31, AF is not contacted successfully and receives a Failed observation, X31 is not contacted and receives no Failed observation, AD..A observe Forwarded (1.0), the response is A..AE with no answer, AF/AG/AH and X31 are absent, and AE's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a thirty-four-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AE (0442 covers dead non-chosen at O; a dead non-chosen at AE would be a different case). It would not replace 0436/0437/0443–0458 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0458 middle-Failed pattern (Proposed, not current source tests), the 0451/0452/0454 dead non-chosen cases (Proposed), and the absence of a thirty-third-choice middle Failed at AE with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the thirty-third-choice topology, the fixed-source/expected-route control, the thirty-one-engine snapshot/read-after-response pattern (plus an optional X31 clone to assert non-contact), the middle Failed at AE, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X31 slot not being multiplied (normalization may rescale it), the expected-route computation, AD..AE choosing the chosen path and AE choosing AF (dead) over X31, AE observing Failed on AF and AD..A observing Forwarded, the response being A..AE with no answer and AF/AG/AH and X31 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AE only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0458: no source head moved; 0459 documents the
thirty-third-choice chain with a middle Failed at AE and a live
non-chosen X31, extending 0458 from a middle Failed at AD (the
thirtieth choice) in a thirty-second-choice chain to a middle
Failed at AE (the thirty-first choice) in a thirty-third-choice chain,
the middle-classification branch named by 0458's next investigation.
It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458. The source repository is not
modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was `SCORE: -1741`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirty-four-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirty-third-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1741

## 2026-12-07 — finding 0460: thirty-fourth-choice chain with a middle Failed at AF

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0460 adds
`findings/0460-thirtyfourth-choice-middle-failed-at-af-test.md` and records the
thirty-fourth-choice chain with a middle Failed at AF and a live non-chosen X32,
extending 0459 from a middle Failed at AE (the thirty-first choice) in a
thirty-third-choice chain to a middle Failed at AF (the thirty-second choice) in a
thirty-fourth-choice chain, the middle-classification branch named by 0459's next
investigation:

- The topology: a thirty-fourth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI, with AI the leaf and X1–X34 non-chosen answerers. AF (the thirty-second choice) has neighbors AG (dead chosen forwarder) and X32 (live answerer); AF's pad favors AG, not X32. AF's connect to AG fails, so AF observes Failed on AG, applies exp(-0.1) to AG's slot, and writes the local A..AF request back unanswered. AE observes AF Forwarded (1.0, not Failed); AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF with answer None; AG/AH/AI are not in the contributions; X32 is not contacted. AG is a dead address, not an engine. X1–X31 and X33–X34 are non-chosen live answerers/leaves as applicable; X32 is AF's live non-chosen, not contacted; AG is dead, not an engine; X33–X34 are nominal on AG, which is not started. The pads at A..AF are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AF Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AF pre-forward pads, sends one request, reads the pads after send returns, then aborts. AG is a dead address, not an engine; there is no AG clone. X32 is a live non-chosen answerer; if the test keeps an X32 clone outside, it can assert no X32 contribution and no Failed observation for X32, but the response absence is the main check. AH/AI are not started because AG is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AE's is AE's own (thirty-first), and AF's is AF's own (thirty-second). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, and AF at AE. If route says X32 at AF, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AG.
- Base thirty-fourth-choice scenarios (the 0459 thirty-third-choice pattern extended by AH->AI): Answered A->...->AI with AI answering and X1–X34 not chosen; the last-choice Forwarded chain with AI having no neighbors/None resolver and returning NoRoute, so AI is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AI dead, so AH observes Failed on AI, penalizes AI's slot, writes the local A..AH request back, and the response stops at AH with no AI. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X34 and unreachable targets. These base scenarios would prove the thirty-fourth nominal choices, the chosen-slot updates at A..AH, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AF.
- New middle Failed at AF: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF; AF chooses AG (dead), not X32; AG's intended AH is not started; AH/AI are not reached. X1–X31 and X33–X34 are non-chosen live answerers/leaves as applicable; X32 is a live answerer but is not chosen and is not contacted. AG is a dead address, not an engine; X33–X34 are nominal on AG, which is not started. The expected choices are ... AE chooses AF, and AF chooses AG. AF's computed choice must be AG, not X32. AF's connect to AG fails, so AF observes Failed on AG and applies exp(-0.1) to AG's slot; AF writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF request back unanswered. AE observes AF Forwarded (1.0, not Failed); AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AE is a live forwarder to AF; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF with answer None; AG/AH/AI are not in the contributions because AF's connect to AG failed. X32 is not contacted. AF's chosen/other ratio is ~exp(-0.1); AE/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0459: 0459 had the Failed at AE (the thirty-first choice) in a thirty-third-choice nominal chain. Here the Failed is at AF (the thirty-second choice) in a thirty-fourth-choice nominal chain. The response stops at AF, before AG; the live non-chosen X32 is not contacted and not penalized. The failure is observed by AF, the thirty-second choice, while AE..A only see Forwarded; the Failed response stops at AF. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at AF, the upstream Forwarded no-ops, the contribution sequence stopping at AF, and the non-chosen live X32 non-contact/non-multiplication. It would not prove a thirty-five-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AF Arc<Mutex<Engine>> clones outside serve_on. AG is a dead address, not an engine; there is no AG clone. Snapshot the A..AF pre-forward pads; after send returns, read A..AF; then abort. Do not abort before the reads. X32 is a live non-chosen answerer; if the test keeps an X32 clone outside, it can assert no X32 contribution and no Failed observation for X32, but the response absence is the main check. AH/AI are not started because AG is dead. The first two slots at A..AF are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AF (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AF is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF, the answer is None, and AG/AH/AI and X32 are absent. If the sequence includes AG or X32, the pad/fixed source did not choose the intended dead AG or the test did not isolate the intended non-chosen; the case is invalid. If AF's chosen/other ratio is not ~exp(-0.1), the dead AG was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AF (32 hops), so a client timeout should comfortably exceed 32 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AF chooses dead AG over live X32, AG is not contacted successfully and receives a Failed observation, X32 is not contacted and receives no Failed observation, AE..A observe Forwarded (1.0), the response is A..AF with no answer, AG/AH/AI and X32 are absent, and AF's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a thirty-five-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AF (0442 covers dead non-chosen at O; a dead non-chosen at AF would be a different case). It would not replace 0436/0437/0443–0459 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0459 middle-Failed pattern (Proposed, not current source tests), the 0451/0452/0454 dead non-chosen cases (Proposed), and the absence of a thirty-fourth-choice middle Failed at AF with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the thirty-fourth-choice topology, the fixed-source/expected-route control, the thirty-two-engine snapshot/read-after-response pattern (plus an optional X32 clone to assert non-contact), the middle Failed at AF, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X32 slot not being multiplied (normalization may rescale it), the expected-route computation, AE..AF choosing the chosen path and AF choosing AG (dead) over X32, AF observing Failed on AG and AE..A observing Forwarded, the response being A..AF with no answer and AG/AH/AI and X32 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AF only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0459: no source head moved; 0460 documents the
thirty-fourth-choice chain with a middle Failed at AF and a live
non-chosen X32, extending 0459 from a middle Failed at AE (the
thirty-first choice) in a thirty-third-choice chain to a middle
Failed at AF (the thirty-second choice) in a thirty-fourth-choice
chain, the middle-classification branch named by 0459's next
investigation. It does not supersede 0413/0416/0418/0420/0421/0422/
0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/
0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/
0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459. The source
repository is not modified; no test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1760`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirty-five-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirty-fourth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1760

## 2026-12-07 — finding 0461: thirty-fifth-choice chain with a middle Failed at AG

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0461 adds
`findings/0461-thirtyfifth-choice-middle-failed-at-ag-test.md` and records the
thirty-fifth-choice chain with a middle Failed at AG and a live non-chosen X33,
extending 0460 from a middle Failed at AF (the thirty-second choice) in a
thirty-fourth-choice chain to a middle Failed at AG (the thirty-third choice) in a
thirty-fifth-choice chain, the middle-classification branch named by 0460's next
investigation:

- The topology: a thirty-fifth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ, with AJ the leaf and X1–X35 non-chosen answerers. AG (the thirty-third choice) has neighbors AH (dead chosen forwarder) and X33 (live answerer); AG's pad favors AH, not X33. AG's connect to AH fails, so AG observes Failed on AH, applies exp(-0.1) to AH's slot, and writes the local A..AG request back unanswered. AF observes AG Forwarded (1.0, not Failed); AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG with answer None; AH/AI/AJ are not in the contributions; X33 is not contacted. AH is a dead address, not an engine. X1–X32 and X34–X35 are non-chosen live answerers/leaves as applicable; X33 is AG's live non-chosen, not contacted; AH is dead, not an engine; X34–X35 are nominal on AH, which is not started. The pads at A..AG are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AG Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AG pre-forward pads, sends one request, reads the pads after send returns, then aborts. AH is a dead address, not an engine; there is no AH clone. X33 is a live non-chosen answerer; if the test keeps an X33 clone outside, it can assert no X33 contribution and no Failed observation for X33, but the response absence is the main check. AI/AJ are not started because AH is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AF's is AF's own (thirty-second), and AG's is AG's own (thirty-third). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, and AG at AF. If route says X33 at AG, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AH.
- Base thirty-fifth-choice scenarios (the 0460 thirty-fourth-choice pattern extended by AI->AJ): Answered A->...->AJ with AJ answering and X1–X35 not chosen; the last-choice Forwarded chain with AJ having no neighbors/None resolver and returning NoRoute, so AJ is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AJ dead, so AI observes Failed on AJ, penalizes AJ's slot, writes the local A..AI request back, and the response stops at AI with no AJ. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X35 and unreachable targets. These base scenarios would prove the thirty-fifth nominal choices, the chosen-slot updates at A..AI, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AG.
- New middle Failed at AG: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG; AG chooses AH (dead), not X33; AH's intended AI is not started; AI/AJ are not reached. X1–X32 and X34–X35 are non-chosen live answerers/leaves as applicable; X33 is a live answerer but is not chosen and is not contacted. AH is a dead address, not an engine; X34–X35 are nominal on AH, which is not started. The expected choices are ... AF chooses AG, and AG chooses AH. AG's computed choice must be AH, not X33. AG's connect to AH fails, so AG observes Failed on AH and applies exp(-0.1) to AH's slot; AG writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG request back unanswered. AF observes AG Forwarded (1.0, not Failed); AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AF is a live forwarder to AG; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG with answer None; AH/AI/AJ are not in the contributions because AG's connect to AH failed. X33 is not contacted. AG's chosen/other ratio is ~exp(-0.1); AF/AE/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0460: 0460 had the Failed at AF (the thirty-second choice) in a thirty-fourth-choice nominal chain. Here the Failed is at AG (the thirty-third choice) in a thirty-fifth-choice nominal chain. The response stops at AG, before AH; the live non-chosen X33 is not contacted and not penalized. The failure is observed by AG, the thirty-third choice, while AF..A only see Forwarded; the Failed response stops at AG. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at AG, the upstream Forwarded no-ops, the contribution sequence stopping at AG, and the non-chosen live X33 non-contact/non-multiplication. It would not prove a thirty-six-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AG Arc<Mutex<Engine>> clones outside serve_on. AH is a dead address, not an engine; there is no AH clone. Snapshot the A..AG pre-forward pads; after send returns, read A..AG; then abort. Do not abort before the reads. X33 is a live non-chosen answerer; if the test keeps an X33 clone outside, it can assert no X33 contribution and no Failed observation for X33, but the response absence is the main check. AI/AJ are not started because AH is dead. The first two slots at A..AG are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AG (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AG is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG, the answer is None, and AH/AI/AJ and X33 are absent. If the sequence includes AH or X33, the pad/fixed source did not choose the intended dead AH or the test did not isolate the intended non-chosen; the case is invalid. If AG's chosen/other ratio is not ~exp(-0.1), the dead AH was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AG (33 hops), so a client timeout should comfortably exceed 33 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AG chooses dead AH over live X33, AH is not contacted successfully and receives a Failed observation, X33 is not contacted and receives no Failed observation, AF..A observe Forwarded (1.0), the response is A..AG with no answer, AH/AI/AJ and X33 are absent, and AG's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a thirty-six-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AG (0442 covers dead non-chosen at O; a dead non-chosen at AG would be a different case). It would not replace 0436/0437/0443–0460 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0460 middle-Failed pattern (Proposed, not current source tests), the 0451/0452/0454 dead non-chosen cases (Proposed), and the absence of a thirty-fifth-choice middle Failed at AG with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the thirty-fifth-choice topology, the fixed-source/expected-route control, the thirty-three-engine snapshot/read-after-response pattern (plus an optional X33 clone to assert non-contact), the middle Failed at AG, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X33 slot not being multiplied (normalization may rescale it), the expected-route computation, AF..AG choosing the chosen path and AG choosing AH (dead) over X33, AG observing Failed on AH and AF..A observing Forwarded, the response being A..AG with no answer and AH/AI/AJ and X33 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AG only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0460: no source head moved; 0461 documents the
thirty-fifth-choice chain with a middle Failed at AG and a live
non-chosen X33, extending 0460 from a middle Failed at AF (the
thirty-second choice) in a thirty-fourth-choice chain to a middle
Failed at AG (the thirty-third choice) in a thirty-fifth-choice chain,
the middle-classification branch named by 0460's next investigation.
It does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460. The source repository
is not modified; no test/engine/server/client/database was run. The
`goal-check.sh` run after this journal entry was `SCORE: -1779`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirty-six-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirty-fifth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1779

## 2026-12-07 — finding 0462: thirty-sixth-choice chain with a middle Failed at AH

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0462 adds
`findings/0462-thirty-sixth-choice-middle-failed-at-ah-test.md` and records the
thirty-sixth-choice chain with a middle Failed at AH and a live non-chosen X34,
extending 0461 from a middle Failed at AG (the thirty-third choice) in a
thirty-fifth-choice chain to a middle Failed at AH (the thirty-fourth choice) in a
thirty-sixth-choice chain, the middle-classification branch named by 0461's next
investigation:

- The topology: a thirty-sixth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK, with AK the leaf and X1–X36 non-chosen answerers. AH (the thirty-fourth choice) has neighbors AI (dead chosen forwarder) and X34 (live answerer); AH's pad favors AI, not X34. AH's connect to AI fails, so AH observes Failed on AI, applies exp(-0.1) to AI's slot, and writes the local A..AH request back unanswered. AG observes AH Forwarded (1.0, not Failed); AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH with answer None; AI/AJ/AK are not in the contributions; X34 is not contacted. AI is a dead address, not an engine. X1–X33 and X35–X36 are non-chosen live answerers/leaves as applicable; X34 is AH's live non-chosen, not contacted; AI is dead, not an engine; X35–X36 are nominal on AI, which is not started. The pads at A..AH are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AH Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AH pre-forward pads, sends one request, reads the pads after send returns, then aborts. AI is a dead address, not an engine; there is no AI clone. X34 is a live non-chosen answerer; if the test keeps an X34 clone outside, it can assert no X34 contribution and no Failed observation for X34, but the response absence is the main check. AJ/AK are not started because AI is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AG's is AG's own (thirty-third), and AH's is AH's own (thirty-fourth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, and AH at AG. If route says X34 at AH, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AI.
- Base thirty-sixth-choice scenarios (the 0461 thirty-fifth-choice pattern extended by AJ->AK): Answered A->...->AK with AK answering and X1–X36 not chosen; the last-choice Forwarded chain with AK having no neighbors/None resolver and returning NoRoute, so AK is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AK dead, so AJ observes Failed on AK, penalizes AK's slot, writes the local A..AJ request back, and the response stops at AJ with no AK. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X36 and unreachable targets. These base scenarios would prove the thirty-sixth nominal choices, the chosen-slot updates at A..AJ, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AH.
- New middle Failed at AH: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH; AH chooses AI (dead), not X34; AI's intended AJ is not started; AJ/AK are not reached. X1–X33 and X35–X36 are non-chosen live answerers/leaves as applicable; X34 is a live answerer but is not chosen and is not contacted. AI is a dead address, not an engine; X35–X36 are nominal on AI, which is not started. The expected choices are ... AG chooses AH, and AH chooses AI. AH's computed choice must be AI, not X34. AH's connect to AI fails, so AH observes Failed on AI and applies exp(-0.1) to AI's slot; AH writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH request back unanswered. AG observes AH Forwarded (1.0, not Failed); AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AG is a live forwarder to AH; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH with answer None; AI/AJ/AK are not in the contributions because AH's connect to AI failed. X34 is not contacted. AH's chosen/other ratio is ~exp(-0.1); AG/AF/AE/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0461: 0461 had the Failed at AG (the thirty-third choice) in a thirty-fifth-choice nominal chain. Here the Failed is at AH (the thirty-fourth choice) in a thirty-sixth-choice nominal chain. The response stops at AH, before AI; the live non-chosen X34 is not contacted and not penalized. The failure is observed by AH, the thirty-fourth choice, while AG..A only see Forwarded; the Failed response stops at AH. This would prove the Failed classification at a later non-final choice, the chosen-slot penalty at AH, the upstream Forwarded no-ops, the contribution sequence stopping at AH, and the non-chosen live X34 non-contact/non-multiplication. It would not prove a thirty-seven-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AH Arc<Mutex<Engine>> clones outside serve_on. AI is a dead address, not an engine; there is no AI clone. Snapshot the A..AH pre-forward pads; after send returns, read A..AH; then abort. Do not abort before the reads. X34 is a live non-chosen answerer; if the test keeps an X34 clone outside, it can assert no X34 contribution and no Failed observation for X34, but the response absence is the main check. AJ/AK are not started because AI is dead. The first two slots at A..AH are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AH (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AH is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH, the answer is None, and AI/AJ/AK and X34 are absent. If the sequence includes AI or X34, the pad/fixed source did not choose the intended dead AI or the test did not isolate the intended non-chosen; the case is invalid. If AH's chosen/other ratio is not ~exp(-0.1), the dead AI was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AH (34 hops), so a client timeout should comfortably exceed 34 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AH chooses dead AI over live X34, AI is not contacted successfully and receives a Failed observation, X34 is not contacted and receives no Failed observation, AG..A observe Forwarded (1.0), the response is A..AH with no answer, AI/AJ/AK and X34 are absent, and AH's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a thirty-seven-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AH (0442 covers dead non-chosen at O; a dead non-chosen at AH would be a different case). It would not replace 0436/0437/0443–0461 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0461 middle-Failed pattern (Proposed, not current source tests), the 0451/0452/0454 dead non-chosen cases (Proposed), and the absence of a thirty-sixth-choice middle Failed at AH with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the thirty-sixth-choice topology, the fixed-source/expected-route control, the thirty-four-engine snapshot/read-after-response pattern (plus an optional X34 clone to assert non-contact), the middle Failed at AH, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X34 slot not being multiplied (normalization may rescale it), the expected-route computation, AG..AH choosing the chosen path and AH choosing AI (dead) over X34, AH observing Failed on AI and AG..A observing Forwarded, the response being A..AH with no answer and AI/AJ/AK and X34 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AH only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0461: no source head moved; 0462 documents the
thirty-sixth-choice chain with a middle Failed at AH and a live
non-chosen X34, extending 0461 from a middle Failed at AG (the
thirty-third choice) in a thirty-fifth-choice chain to a middle
Failed at AH (the thirty-fourth choice) in a thirty-sixth-choice
chain, the middle-classification branch named by 0461's next
investigation. It does not supersede 0413/0416/0418/0420/0421/0422/
0423/0424/0425/0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/
0436/0437/0438/0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/
0449/0450/0451/0452/0453/0454/0455/0456/0457/0458/0459/0460/0461. The
source repository is not modified; no test/engine/server/client/database
was run. The `goal-check.sh` run after this journal entry was `SCORE: -1798`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirty-seven-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirty-sixth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1798

## 2026-12-07 — finding 0463: thirty-seventh-choice chain with a dead non-chosen at AI

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0463 adds
`findings/0463-thirtyseventh-choice-dead-non-chosen-at-ai-test.md` and records the
thirty-seventh-choice chain with a dead non-chosen at AI and a live chosen AJ,
extending 0462 from a middle Failed at AH (the thirty-fourth choice) in a
thirty-sixth-choice chain to a dead non-chosen at AI (the thirty-fifth choice) in a
thirty-seventh-choice chain, the non-chosen branch named by 0462's next
investigation:

- The topology: a thirty-seventh-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL, with AL the leaf and X1–X37 non-chosen answerers. AI (the thirty-fifth choice) has neighbors AJ (chosen live) and X35 (dead non-chosen); AI's pad favors AJ, not X35. AI's connect to AJ succeeds, so AI relays the chosen path to AL and the answer propagates back. X35 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL with the leaf answer; AI..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. AI is not dead; its chosen AJ is live. X35 is a dead address, not an engine. X1–X34 and X36–X37 are non-chosen live answerers/leaves as applicable; X35 is a dead address, not an engine; X36–X37 are non-chosen live answerers/leaves as applicable. The pads at A..AK are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AK Arc<Mutex<Engine>> clones outside serve_on, plus the AL engine, snapshots the A..AK pre-forward pads, sends one request, reads the pads after send returns, then aborts. X35 is a dead address, not an engine; there is no X35 clone. AI..AK are live forwarders; AL is the live leaf. X35 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X35 clone are the checks; there is no X35 observation to read. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AK's is AK's own (thirty-seventh), and AL's answer does not choose a next hop. Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, and AK at AJ. If route says X35 at AI, the pad/fixed source is wrong and the case would not be a dead non-chosen at AI.
- Base thirty-seventh-choice scenarios (the 0462 thirty-sixth-choice pattern extended by AK->AL): Answered A->...->AL with AL answering and X1–X37 not chosen; the last-choice Forwarded chain with AL having no neighbors/None resolver and returning NoRoute, so AL is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AL dead, so AK observes Failed on AL, penalizes AL's slot, writes the local A..AK request back, and the response stops at AK with no AL. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X37 and unreachable targets. These base scenarios would prove the thirty-seventh nominal choices, the chosen-slot updates at A..AK, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the dead non-chosen at AI.
- New dead non-chosen at AI: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI; AI chooses AJ (live), not X35; AJ chooses AK, AK chooses AL, and AL answers. X1–X34 and X36–X37 are non-chosen live answerers/leaves as applicable; X35 is a dead address, not an engine, and is not chosen; X36–X37 are non-chosen live answerers/leaves as applicable. The expected choices are ... AH chooses AI, and AI chooses AJ. AI's computed choice must be AJ, not X35. AI's connect to AJ succeeds, so AI relays the chosen request to AJ. X35 is never contacted. AJ observes AI Forwarded (1.0, not Failed); AK observes AJ Forwarded; AL observes AK Forwarded; upstream observe Forwarded (1.0). There is no Failed at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL with the leaf answer; X35 is absent. AI's chosen/other ratio is ~exp(0.1); AJ/AK/AH/.../A's chosen/other ratios are ~1.0; the X35 slot at AI is not multiplied (X35 is not contacted), though normalization may rescale it. The key contrast with 0462: 0462 had the chosen Failed at AH (the thirty-fourth choice) in a thirty-sixth-choice nominal chain, so the chain stopped at AH with no answer. Here the non-chosen X35 is dead at AI (the thirty-fifth choice) in a thirty-seventh-choice nominal chain, so the chosen AJ path is live, AL answers, and the response is A..AL with no Failed and no X35 contribution. The dead non-chosen leaves the live chosen path and the answer intact. This would prove the dead non-chosen classification at AI (the thirty-fifth choice), the live chosen path unaffected, no Failed observation, the full A..AL contribution sequence with the leaf answer, X35 absent, AI's chosen/other ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AI (0462 covers a chosen Failure at AH, a different choice/position), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AI (a 35th-position chosen Failure would be a different case).
- Assertions: keep the A..AK Arc<Mutex<Engine>> clones outside serve_on, plus the AL engine. X35 is a dead address, not an engine; there is no X35 clone. Snapshot the A..AK pre-forward pads; after send returns, read A..AK; then abort. Do not abort before the reads. AI..AK are live forwarders; AL is the live leaf. X35 is never contacted. If the test keeps any X35-related artifact, it should be a dead address only; do not start an engine at X35. The first two slots at A..AK are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AK (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The chosen-path ratios are ~exp(0.1) at AI and ~1.0 upstream; the X35 slot at AI is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL, the answer is the leaf answer, and X35 is absent. If the sequence includes X35, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If AI's chosen/other ratio is not ~exp(0.1), AI chose X35 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed Failed or Answered unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AL (38 hops), so a client timeout should comfortably exceed 38 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AI's chosen AJ is live and chosen over dead X35, X35 is not contacted, no Failed occurs at any hop, the response is A..AL with the leaf answer, X35 is absent, AI's chosen/other is ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AI (0462's chosen Failure is at AH, the thirty-fourth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AI (a 35th-position chosen Failure would be a different case). It would not replace 0436/0437/0443–0462 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0462 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at AI in a thirty-seventh-choice chain; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the thirty-seventh-choice topology, the fixed-source/expected-route control, the thirty-eight-engine snapshot/read-after-response pattern (plus the dead X35 address with no clone), the dead non-chosen at AI, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the X35 slot not being multiplied (normalization may rescale it), the expected-route computation, AJ..AL choosing the chosen path and AI choosing AJ (live) over X35 (dead), AI..A observing Forwarded (1.0) with no Failed, the response being A..AL with the leaf answer and X35 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a dead non-chosen at AI only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0462: no source head moved; 0463 documents the
thirty-seventh-choice chain with a dead non-chosen at AI and a live
chosen AJ, extending 0462 from a middle Failed at AH (the
thirty-fourth choice) in a thirty-sixth-choice chain to a dead
non-chosen at AI (the thirty-fifth choice) in a thirty-seventh-choice
chain, the non-chosen branch named by 0462's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462. The source
repository is not modified; no test/engine/server/client/database
was run. The `goal-check.sh` run after this journal entry was `SCORE: -1817`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirty-eight-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirty-seventh-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1817

## 2026-12-07 — finding 0464: thirty-eighth-choice chain with a middle Failed at AI

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0464 adds
`findings/0464-thirtyeighth-choice-middle-failed-at-ai-test.md` and records the
thirty-eighth-choice chain with a middle Failed at AI and a live non-chosen X35,
extending 0463 from a dead non-chosen at AI (the thirty-fifth choice) in a
thirty-seventh-choice chain to a middle Failed at AI (the thirty-fifth choice) in a
thirty-eighth-choice chain, the chosen-Failure branch named by 0463's next
investigation:

- The topology: a thirty-eighth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AN, with AN the leaf and X1–X38 non-chosen answerers. AI (the thirty-fifth choice) has neighbors AJ (chosen dead) and X35 (live non-chosen); AI's pad favors AJ, not X35. AI's connect to AJ fails, so AI observes Failed on AJ, applies exp(-0.1) to AJ's slot, and writes the local A..AI request back unanswered. AH observes AI Forwarded (1.0, not Failed); AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI with answer None; AJ/AK/AL/AN are not in the contributions; X35 is not contacted. AJ is a dead address, not an engine. X1–X34 and X36–X38 are non-chosen live answerers/leaves as applicable; X35 is AH/AI's live non-chosen, not contacted; AJ is a dead address, not an engine; X36–X38 are nominal on AJ, which is not started. The pads at A..AI are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AI Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AI pre-forward pads, sends one request, reads the pads after send returns, then aborts. AJ is a dead address, not an engine; there is no AJ clone. X35 is a live non-chosen answerer; if the test keeps an X35 clone outside, it can assert no X35 contribution and no Failed observation for X35, but the response absence is the main check. AK/AL/AN are not started because AJ is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AH's is AH's own (thirty-third), and AI's is AI's own (thirty-fifth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, and AI at AH. If route says X35 at AI, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AJ.
- Base thirty-eighth-choice scenarios (the 0463 thirty-seventh-choice pattern extended by AL->AN): Answered A->...->AN with AN answering and X1–X38 not chosen; the last-choice Forwarded chain with AN having no neighbors/None resolver and returning NoRoute, so AN is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AN dead, so AL observes Failed on AN, penalizes AN's slot, writes the local A..AL request back, and the response stops at AL with no AN. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X38 and unreachable targets. These base scenarios would prove the thirty-eighth nominal choices, the chosen-slot updates at A..AL, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AI.
- New middle Failed at AI: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI; AI chooses AJ (dead), not X35; AJ's intended AK is not started; AK/AL/AN are not reached. X1–X34 and X36–X38 are non-chosen live answerers/leaves as applicable; X35 is a live answerer but is not chosen and is not contacted. AJ is a dead address, not an engine; X36–X38 are nominal on AJ, which is not started. The expected choices are ... AH chooses AI, and AI chooses AJ. AI's computed choice must be AJ, not X35. AI's connect to AJ fails, so AI observes Failed on AJ and applies exp(-0.1) to AJ's slot; AI writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI request back unanswered. AH observes AI Forwarded (1.0, not Failed); AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AH is a live forwarder to AI; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI with answer None; AJ/AK/AL/AN are not in the contributions because AI's connect to AJ failed. X35 is not contacted. AI's chosen/other ratio is ~exp(-0.1); AH/AG/AF/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0463: 0463 had the dead non-chosen X35 at AI (the thirty-fifth choice) in a thirty-seventh-choice nominal chain, so the chosen AJ path was live, AL answered, and the response was A..AL. Here the chosen AJ is dead at AI (the thirty-fifth choice) in a thirty-eighth-choice nominal chain, so the chain stops at AI with no answer; the live non-chosen X35 is not contacted and not penalized. The response stops at AI, before AJ. This would prove the Failed classification at the same choice AI in a longer chain, the chosen-slot penalty at AI, the upstream Forwarded no-ops, the contribution sequence stopping at AI, and the non-chosen live X35 non-contact/non-multiplication. It would not prove a thirty-nine-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AI Arc<Mutex<Engine>> clones outside serve_on. AJ is a dead address, not an engine; there is no AJ clone. Snapshot the A..AI pre-forward pads; after send returns, read A..AI; then abort. Do not abort before the reads. X35 is a live non-chosen answerer; if the test keeps an X35 clone outside, it can assert no X35 contribution and no Failed observation for X35, but the response absence is the main check. AK/AL/AN are not started because AJ is dead. The first two slots at A..AI are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AI (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AI is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI, the answer is None, and AJ/AK/AL/AN and X35 are absent. If the sequence includes AJ or X35, the pad/fixed source did not choose the intended dead AJ or the test did not isolate the intended non-chosen; the case is invalid. If AI's chosen/other ratio is not ~exp(-0.1), the dead AJ was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AI (35 hops), so a client timeout should comfortably exceed 35 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AI chooses dead AJ over live X35, AJ is not contacted successfully and receives a Failed observation, X35 is not contacted and receives no Failed observation, AH..A observe Forwarded (1.0), the response is A..AI with no answer, AJ/AK/AL/AN and X35 are absent, and AI's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a thirty-nine-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AI (0463 covers the dead non-chosen at AI in a thirty-seventh-choice chain; a dead non-chosen at AI in a thirty-eighth-choice chain would be a different case). It would not replace 0436/0437/0443–0463 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0463 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463 dead non-chosen cases (Proposed), and the absence of a thirty-eighth-choice middle Failed at AI with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the thirty-eighth-choice topology, the fixed-source/expected-route control, the thirty-five-engine snapshot/read-after-response pattern (plus an optional X35 clone to assert non-contact), the middle Failed at AI, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X35 slot not being multiplied (normalization may rescale it), the expected-route computation, AH..AI choosing the chosen path and AI choosing AJ (dead) over X35, AI observing Failed on AJ and AH..A observing Forwarded, the response being A..AI with no answer and AJ/AK/AL/AN and X35 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AI only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0463: no source head moved; 0464 documents the
thirty-eighth-choice chain with a middle Failed at AI and a live
non-chosen X35, extending 0463 from a dead non-chosen at AI (the
thirty-fifth choice) in a thirty-seventh-choice chain to a middle
Failed at AI (the thirty-fifth choice) in a thirty-eighth-choice
chain, the chosen-Failure branch named by 0463's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463. The
source repository is not modified; no test/engine/server/client/database
was run. The `goal-check.sh` run after this journal entry was `SCORE: -1836`, exit 1 by design.

## Next investigation

Named next file/symbol: a thirty-nine-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirty-eighth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1836

## 2026-12-07 — finding 0465: thirty-ninth-choice chain with a dead non-chosen at AJ

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0465 adds
`findings/0465-thirtyninth-choice-dead-non-chosen-at-aj-test.md` and records the
thirty-ninth-choice chain with a dead non-chosen at AJ and a live chosen AK,
extending 0464 from a middle Failed at AI (the thirty-fifth choice) in a
thirty-eighth-choice chain to a dead non-chosen at AJ (the thirty-sixth choice) in a
thirty-ninth-choice chain, the non-chosen branch named by 0464's next
investigation:

- The topology: a thirty-ninth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN, with AN the leaf and X1–X39 non-chosen answerers. AJ (the thirty-sixth choice) has neighbors AK (chosen live) and X36 (dead non-chosen); AJ's pad favors AK, not X36. AJ's connect to AK succeeds, so AJ relays the chosen path to AN and the answer propagates back. X36 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN with the leaf answer; AJ..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. AJ is not dead; its chosen AK is live. X36 is a dead address, not an engine. X1–X35 and X37–X39 are non-chosen live answerers/leaves as applicable; X36 is a dead address, not an engine; X37–X39 are non-chosen live answerers/leaves as applicable. The pads at A..AM are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AM Arc<Mutex<Engine>> clones outside serve_on, plus the AN engine, snapshots the A..AM pre-forward pads, sends one request, reads the pads after send returns, then aborts. X36 is a dead address, not an engine; there is no X36 clone. AJ..AM are live forwarders; AN is the live leaf. X36 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X36 clone are the checks; there is no X36 observation to read. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AM's is AM's own (thirty-ninth), and AN's answer does not choose a next hop. Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, and AL at AK. If route says X36 at AJ, the pad/fixed source is wrong and the case would not be a dead non-chosen at AJ.
- Base thirty-ninth-choice scenarios (the 0464 thirty-eighth-choice pattern extended by AM->AN): Answered A->...->AN with AN answering and X1–X39 not chosen; the last-choice Forwarded chain with AN having no neighbors/None resolver and returning NoRoute, so AN is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AN dead, so AM observes Failed on AN, penalizes AN's slot, writes the local A..AM request back, and the response stops at AM with no AN. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X39 and unreachable targets. These base scenarios would prove the thirty-ninth nominal choices, the chosen-slot updates at A..AM, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the dead non-chosen at AJ.
- New dead non-chosen at AJ: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ; AJ chooses AK (live), not X36; AK chooses AL, AL chooses AM, AM chooses AN, and AN answers. X1–X35 and X37–X39 are non-chosen live answerers/leaves as applicable; X36 is a dead address, not an engine, and is not chosen; X37–X39 are non-chosen live answerers/leaves as applicable. The expected choices are ... AI chooses AJ, and AJ chooses AK. AJ's computed choice must be AK, not X36. AJ's connect to AK succeeds, so AJ relays the chosen request to AK. X36 is never contacted. AK observes AJ Forwarded (1.0, not Failed); AL observes AK Forwarded; AM observes AL Forwarded; AN observes AM Forwarded; upstream observe Forwarded (1.0). There is no Failed at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN with the leaf answer; X36 is absent. AJ's chosen/other ratio is ~exp(0.1); AK/AL/AM/AI/AH/.../A's chosen/other ratios are ~1.0; the X36 slot at AJ is not multiplied (X36 is not contacted), though normalization may rescale it. The key contrast with 0464: 0464 had the chosen Failed at AI (the thirty-fifth choice) in a thirty-eighth-choice nominal chain, so the chain stopped at AI with no answer. Here the non-chosen X36 is dead at AJ (the thirty-sixth choice) in a thirty-ninth-choice nominal chain, so the chosen AK path is live, AN answers, and the response is A..AN with no Failed and no X36 contribution. The dead non-chosen leaves the live chosen path and the answer intact. This would prove the dead non-chosen classification at AJ (the thirty-sixth choice), the live chosen path unaffected, no Failed observation, the full A..AN contribution sequence with the leaf answer, X36 absent, AJ's chosen/other ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AJ (0464's chosen Failure is at AI, the thirty-fifth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AJ (a 36th-position chosen Failure would be a different case).
- Assertions: keep the A..AM Arc<Mutex<Engine>> clones outside serve_on, plus the AN engine. X36 is a dead address, not an engine; there is no X36 clone. Snapshot the A..AM pre-forward pads; after send returns, read A..AM; then abort. Do not abort before the reads. AJ..AM are live forwarders; AN is the live leaf. X36 is never contacted. If the test keeps any X36-related artifact, it should be a dead address only; do not start an engine at X36. The first two slots at A..AM are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AM (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The chosen-path ratios are ~exp(0.1) at AJ and ~1.0 upstream; the X36 slot at AJ is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN, the answer is the leaf answer, and X36 is absent. If the sequence includes X36, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If AJ's chosen/other ratio is not ~exp(0.1), AJ chose X36 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed Failed or Answered unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AN (40 hops), so a client timeout should comfortably exceed 40 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AJ's chosen AK is live and chosen over dead X36, X36 is not contacted, no Failed occurs at any hop, the response is A..AN with the leaf answer, X36 is absent, AJ's chosen/other is ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AJ (0464's chosen Failure is at AI, the thirty-fifth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AJ (a 36th-position chosen Failure would be a different case). It would not replace 0436/0437/0443–0464 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0464 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at AJ in a thirty-ninth-choice chain; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the thirty-ninth-choice topology, the fixed-source/expected-route control, the forty-engine snapshot/read-after-response pattern (plus the dead X36 address with no clone), the dead non-chosen at AJ, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the X36 slot not being multiplied (normalization may rescale it), the expected-route computation, AK..AN and AI..AJ choosing the chosen path and AJ choosing AK (live) over X36 (dead), AJ..A observing Forwarded (1.0) with no Failed, the response being A..AN with the leaf answer and X36 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a dead non-chosen at AJ only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0464: no source head moved; 0465 documents the
thirty-ninth-choice chain with a dead non-chosen at AJ and a live
chosen AK, extending 0464 from a middle Failed at AI (the
thirty-fifth choice) in a thirty-eighth-choice chain to a dead
non-chosen at AJ (the thirty-sixth choice) in a thirty-ninth-choice
chain, the non-chosen branch named by 0464's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464. The
source repository is not modified; no test/engine/server/client/database
was run. The `goal-check.sh` run after this journal entry was `SCORE: -1855`, exit 1 by design.

## Next investigation

Named next file/symbol: a forty-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The thirty-ninth-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1855

## 2026-12-07 — finding 0466: fortieth-choice chain with a middle Failed at AJ

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0466 adds
`findings/0466-fortieth-choice-middle-failed-at-aj-test.md` and records the
fortieth-choice chain with a middle Failed at AJ and a live non-chosen X36,
extending 0465 from a dead non-chosen at AJ (the thirty-sixth choice) in a
thirty-ninth-choice chain to a middle Failed at AJ (the thirty-sixth choice) in a
fortieth-choice chain, the chosen-Failure branch named by 0465's next
investigation:

- The topology: a fortieth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO, with AO the leaf and X1–X40 non-chosen answerers. AJ (the thirty-sixth choice) has neighbors AK (chosen dead) and X36 (live non-chosen); AJ's pad favors AK, not X36. AJ's connect to AK fails, so AJ observes Failed on AK, applies exp(-0.1) to AK's slot, and writes the local A..AJ request back unanswered. AI observes AJ Forwarded (1.0, not Failed); AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ with answer None; AK/AL/AM/AN/AO are not in the contributions; X36 is not contacted. AK is a dead address, not an engine. X1–X35 and X37–X40 are non-chosen live answerers/leaves as applicable; X36 is AJ's live non-chosen, not contacted; AK is a dead address, not an engine; X37–X40 are nominal on AK, which is not started. The pads at A..AJ are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AJ Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AJ pre-forward pads, sends one request, reads the pads after send returns, then aborts. AK is a dead address, not an engine; there is no AK clone. X36 is a live non-chosen answerer; if the test keeps an X36 clone outside, it can assert no X36 contribution and no Failed observation for X36, but the response absence is the main check. AL/AM/AN/AO are not started because AK is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AI's is AI's own (thirty-fourth), and AJ's is AJ's own (thirty-sixth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, and AJ at AI. If route says X36 at AJ, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AK.
- Base fortieth-choice scenarios (the 0465 thirty-ninth-choice pattern extended by AN->AO): Answered A->...->AO with AO answering and X1–X40 not chosen; the last-choice Forwarded chain with AO having no neighbors/None resolver and returning NoRoute, so AO is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AO dead, so AN observes Failed on AO, penalizes AO's slot, writes the local A..AN request back, and the response stops at AN with no AO. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X40 and unreachable targets. These base scenarios would prove the fortieth nominal choices, the chosen-slot updates at A..AN, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AJ.
- New middle Failed at AJ: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ; AJ chooses AK (dead), not X36; AK's intended AL is not started; AL/AM/AN/AO are not reached. X1–X35 and X37–X40 are non-chosen live answerers/leaves as applicable; X36 is a live answerer but is not chosen and is not contacted. AK is a dead address, not an engine; X37–X40 are nominal on AK, which is not started. The expected choices are ... AI chooses AJ, and AJ chooses AK. AJ's computed choice must be AK, not X36. AJ's connect to AK fails, so AJ observes Failed on AK and applies exp(-0.1) to AK's slot; AJ writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ request back unanswered. AI observes AJ Forwarded (1.0, not Failed); AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AI is a live forwarder to AJ; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ with answer None; AK/AL/AM/AN/AO are not in the contributions because AJ's connect to AK failed. X36 is not contacted. AJ's chosen/other ratio is ~exp(-0.1); AI/AH/AG/AF/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0465: 0465 had the dead non-chosen X36 at AJ (the thirty-sixth choice) in a thirty-ninth-choice nominal chain, so the chosen AK path was live, AN answered, and the response was A..AN. Here the chosen AK is dead at AJ (the thirty-sixth choice) in a fortieth-choice nominal chain, so the chain stops at AJ with no answer; the live non-chosen X36 is not contacted and not penalized. The response stops at AJ, before AK. This would prove the Failed classification at the same choice AJ in a longer chain, the chosen-slot penalty at AJ, the upstream Forwarded no-ops, the contribution sequence stopping at AJ, and the non-chosen live X36 non-contact/non-multiplication. It would not prove a forty-first-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AJ Arc<Mutex<Engine>> clones outside serve_on. AK is a dead address, not an engine; there is no AK clone. Snapshot the A..AJ pre-forward pads; after send returns, read A..AJ; then abort. Do not abort before the reads. X36 is a live non-chosen answerer; if the test keeps an X36 clone outside, it can assert no X36 contribution and no Failed observation for X36, but the response absence is the main check. AL/AM/AN/AO are not started because AK is dead. The first two slots at A..AJ are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AJ (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AJ is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ, the answer is None, and AK/AL/AM/AN/AO and X36 are absent. If the sequence includes AK or X36, the pad/fixed source did not choose the intended dead AK or the test did not isolate the intended non-chosen; the case is invalid. If AJ's chosen/other ratio is not ~exp(-0.1), the dead AK was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AJ (36 hops), so a client timeout should comfortably exceed 36 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AJ chooses dead AK over live X36, AK is not contacted successfully and receives a Failed observation, X36 is not contacted and receives no Failed observation, AI..A observe Forwarded (1.0), the response is A..AJ with no answer, AK/AL/AM/AN/AO and X36 are absent, and AJ's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a forty-first-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AJ (0465 covers the dead non-chosen at AJ in a thirty-ninth-choice chain; a dead non-chosen at AJ in a fortieth-choice chain would be a different case). It would not replace 0436/0437/0443–0465 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0465 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465 dead non-chosen cases (Proposed), and the absence of a fortieth-choice middle Failed at AJ with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the fortieth-choice topology, the fixed-source/expected-route control, the thirty-six-engine snapshot/read-after-response pattern (plus an optional X36 clone to assert non-contact), the middle Failed at AJ, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X36 slot not being multiplied (normalization may rescale it), the expected-route computation, AI..AJ choosing the chosen path and AJ choosing AK (dead) over X36, AJ observing Failed on AK and AI..A observing Forwarded, the response being A..AJ with no answer and AK/AL/AM/AN/AO and X36 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AJ only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0465: no source head moved; 0466 documents the
fortieth-choice chain with a middle Failed at AJ and a live
non-chosen X36, extending 0465 from a dead non-chosen at AJ (the
thirty-sixth choice) in a thirty-ninth-choice chain to a middle
Failed at AJ (the thirty-sixth choice) in a fortieth-choice chain,
the chosen-Failure branch named by 0465's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1874`, exit 1 by design.

## Next investigation

Named next file/symbol: a forty-first-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The fortieth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1874

## 2026-12-07 — finding 0467: forty-first-choice chain with a dead non-chosen at AK

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0467 adds
`findings/0467-fortyfirst-choice-dead-non-chosen-at-ak-test.md` and records the
forty-first-choice chain with a dead non-chosen at AK and a live chosen AL,
extending 0466 from a middle Failed at AJ (the thirty-sixth choice) in a
fortieth-choice chain to a dead non-chosen at AK (the thirty-seventh choice) in a
forty-first-choice chain, the non-chosen branch named by 0466's next
investigation:

- The topology: a forty-first-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP, with AP the leaf and X1–X41 non-chosen answerers. AK (the thirty-seventh choice) has neighbors AL (chosen live) and X37 (dead non-chosen); AK's pad favors AL, not X37. AK's connect to AL succeeds, so AK relays the chosen path to AP and the answer propagates back. X37 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP with the leaf answer; AK..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. AK is not dead; its chosen AL is live. X37 is a dead address, not an engine. X1–X36 and X38–X41 are non-chosen live answerers/leaves as applicable; X37 is a dead address, not an engine; X38–X41 are non-chosen live answerers/leaves as applicable. The pads at A..AO are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AO Arc<Mutex<Engine>> clones outside serve_on, plus the AP engine, snapshots the A..AO pre-forward pads, sends one request, reads the pads after send returns, then aborts. X37 is a dead address, not an engine; there is no X37 clone. AK..AO are live forwarders; AP is the live leaf. X37 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X37 clone are the checks; there is no X37 observation to read. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AO's is AO's own (forty-first), and AP's answer does not choose a next hop. Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, and AL at AK. If route says X37 at AK, the pad/fixed source is wrong and the case would not be a dead non-chosen at AK.
- Base forty-first-choice scenarios (the 0466 fortieth-choice pattern extended by AO->AP): Answered A->...->AP with AP answering and X1–X41 not chosen; the last-choice Forwarded chain with AP having no neighbors/None resolver and returning NoRoute, so AP is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AP dead, so AO observes Failed on AP, penalizes AP's slot, writes the local A..AO request back, and the response stops at AO with no AP. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X41 and unreachable targets. These base scenarios would prove the forty-first nominal choices, the chosen-slot updates at A..AO, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the dead non-chosen at AK.
- New dead non-chosen at AK: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ, AJ chooses AK; AK chooses AL (live), not X37; AL chooses AM, AM chooses AN, AN chooses AO, AO chooses AP, and AP answers. X1–X36 and X38–X41 are non-chosen live answerers/leaves as applicable; X37 is a dead address, not an engine, and is not chosen; X38–X41 are non-chosen live answerers/leaves as applicable. The expected choices are ... AJ chooses AK, and AK chooses AL. AK's computed choice must be AL, not X37. AK's connect to AL succeeds, so AK relays the chosen request to AL. X37 is never contacted. AL observes AK Forwarded (1.0, not Failed); AM observes AL Forwarded; AN observes AM Forwarded; AO observes AN Forwarded; AP observes AO Forwarded; upstream observe Forwarded (1.0). There is no Failed at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP with the leaf answer; X37 is absent. AK's chosen/other ratio is ~exp(0.1); AL/AM/AN/AO/AJ/AI/.../A's chosen/other ratios are ~1.0; the X37 slot at AK is not multiplied (X37 is not contacted), though normalization may rescale it. The key contrast with 0466: 0466 had the chosen Failed at AJ (the thirty-sixth choice) in a fortieth-choice nominal chain, so the chain stopped at AJ with no answer. Here the non-chosen X37 is dead at AK (the thirty-seventh choice) in a forty-first-choice nominal chain, so the chosen AL path is live, AP answers, and the response is A..AP with no Failed and no X37 contribution. The dead non-chosen leaves the live chosen path and the answer intact. This would prove the dead non-chosen classification at AK (the thirty-seventh choice), the live chosen path unaffected, no Failed observation, the full A..AP contribution sequence with the leaf answer, X37 absent, AK's chosen/other ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AK (0466's chosen Failure is at AJ, the thirty-sixth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AK (a 37th-position chosen Failure would be a different case).
- Assertions: keep the A..AO Arc<Mutex<Engine>> clones outside serve_on, plus the AP engine. X37 is a dead address, not an engine; there is no X37 clone. Snapshot the A..AO pre-forward pads; after send returns, read A..AO; then abort. Do not abort before the reads. AK..AO are live forwarders; AP is the live leaf. X37 is never contacted. If the test keeps any X37-related artifact, it should be a dead address only; do not start an engine at X37. The first two slots at A..AO are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AO (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The chosen-path ratios are ~exp(0.1) at AK and ~1.0 upstream; the X37 slot at AK is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP, the answer is the leaf answer, and X37 is absent. If the sequence includes X37, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If AK's chosen/other ratio is not ~exp(0.1), AK chose X37 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed Failed or Answered unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AP (42 hops), so a client timeout should comfortably exceed 42 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AK's chosen AL is live and chosen over dead X37, X37 is not contacted, no Failed occurs at any hop, the response is A..AP with the leaf answer, X37 is absent, AK's chosen/other is ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AK (0466's chosen Failure is at AJ, the thirty-sixth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AK (a 37th-position chosen Failure would be a different case). It would not replace 0436/0437/0443–0466 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0466 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at AK in a forty-first-choice chain; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the forty-first-choice topology, the fixed-source/expected-route control, the forty-two-engine snapshot/read-after-response pattern (plus the dead X37 address with no clone), the dead non-chosen at AK, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the X37 slot not being multiplied (normalization may rescale it), the expected-route computation, AL..AP and AJ..AK choosing the chosen path and AK choosing AL (live) over X37 (dead), AK..A observing Forwarded (1.0) with no Failed, the response being A..AP with the leaf answer and X37 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a dead non-chosen at AK only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0466: no source head moved; 0467 documents the
forty-first-choice chain with a dead non-chosen at AK and a live
chosen AL, extending 0466 from a middle Failed at AJ (the
thirty-sixth choice) in a fortieth-choice chain to a dead
non-chosen at AK (the thirty-seventh choice) in a forty-first-choice
chain, the non-chosen branch named by 0466's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1893`, exit 1 by design.

## Next investigation

Named next file/symbol: a forty-second-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The forty-first-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1893

## 2026-12-07 — finding 0468: forty-second-choice chain with a middle Failed at AK

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0468 adds
`findings/0468-fortyth-second-choice-middle-failed-at-ak-test.md` and records the
forty-second-choice chain with a middle Failed at AK and a live non-chosen X37,
extending 0467 from a dead non-chosen at AK (the thirty-seventh choice) in a
forty-first-choice chain to a middle Failed at AK (the thirty-seventh choice) in a
forty-second-choice chain, the chosen-Failure branch named by 0467's next
investigation:

- The topology: a forty-second-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ, with AQ the leaf and X1–X42 non-chosen answerers. AK (the thirty-seventh choice) has neighbors AL (chosen dead) and X37 (live non-chosen); AK's pad favors AL, not X37. AK's connect to AL fails, so AK observes Failed on AL, applies exp(-0.1) to AL's slot, and writes the local A..AK request back unanswered. AJ observes AK Forwarded (1.0, not Failed); AI observes AJ Forwarded; AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK with answer None; AL/AM/AN/AO/AP/AQ are not in the contributions; X37 is not contacted. AL is a dead address, not an engine. X1–X36 and X38–X42 are non-chosen live answerers/leaves as applicable; X37 is AK's live non-chosen, not contacted; AL is a dead address, not an engine; X38–X42 are nominal on AL, which is not started. The pads at A..AK are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AK Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AK pre-forward pads, sends one request, reads the pads after send returns, then aborts. AL is a dead address, not an engine; there is no AL clone. X37 is a live non-chosen answerer; if the test keeps an X37 clone outside, it can assert no X37 contribution and no Failed observation for X37, but the response absence is the main check. AM/AN/AO/AP/AQ are not started because AL is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AJ's is AJ's own (thirty-fifth), and AK's is AK's own (thirty-seventh). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, and AK at AJ. If route says X37 at AK, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AL.
- Base forty-second-choice scenarios (the 0467 forty-first-choice pattern extended by AP->AQ): Answered A->...->AQ with AQ answering and X1–X42 not chosen; the last-choice Forwarded chain with AQ having no neighbors/None resolver and returning NoRoute, so AQ is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AQ dead, so AP observes Failed on AQ, penalizes AQ's slot, writes the local A..AP request back, and the response stops at AP with no AQ. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X42 and unreachable targets. These base scenarios would prove the forty-second nominal choices, the chosen-slot updates at A..AP, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AK.
- New middle Failed at AK: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ, AJ chooses AK; AK chooses AL (dead), not X37; AL's intended AM is not started; AM/AN/AO/AP/AQ are not reached. X1–X36 and X38–X42 are non-chosen live answerers/leaves as applicable; X37 is a live answerer but is not chosen and is not contacted. AL is a dead address, not an engine; X38–X42 are nominal on AL, which is not started. The expected choices are ... AJ chooses AK, and AK chooses AL. AK's computed choice must be AL, not X37. AK's connect to AL fails, so AK observes Failed on AL and applies exp(-0.1) to AL's slot; AK writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK request back unanswered. AJ observes AK Forwarded (1.0, not Failed); AI observes AJ Forwarded; AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AJ is a live forwarder to AK; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK with answer None; AL/AM/AN/AO/AP/AQ are not in the contributions because AK's connect to AL failed. X37 is not contacted. AK's chosen/other ratio is ~exp(-0.1); AJ/AI/AH/AG/AF/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0467: 0467 had the dead non-chosen X37 at AK (the thirty-seventh choice) in a forty-first-choice nominal chain, so the chosen AL path was live, AP answered, and the response was A..AP. Here the chosen AL is dead at AK (the thirty-seventh choice) in a forty-second-choice nominal chain, so the chain stops at AK with no answer; the live non-chosen X37 is not contacted and not penalized. The response stops at AK, before AL. This would prove the Failed classification at the same choice AK in a longer chain, the chosen-slot penalty at AK, the upstream Forwarded no-ops, the contribution sequence stopping at AK, and the non-chosen live X37 non-contact/non-multiplication. It would not prove a forty-third-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AK Arc<Mutex<Engine>> clones outside serve_on. AL is a dead address, not an engine; there is no AL clone. Snapshot the A..AK pre-forward pads; after send returns, read A..AK; then abort. Do not abort before the reads. X37 is a live non-chosen answerer; if the test keeps an X37 clone outside, it can assert no X37 contribution and no Failed observation for X37, but the response absence is the main check. AM/AN/AO/AP/AQ are not started because AL is dead. The first two slots at A..AK are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AK (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AK is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK, the answer is None, and AL/AM/AN/AO/AP/AQ and X37 are absent. If the sequence includes AL or X37, the pad/fixed source did not choose the intended dead AL or the test did not isolate the intended non-chosen; the case is invalid. If AK's chosen/other ratio is not ~exp(-0.1), the dead AL was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AK (37 hops), so a client timeout should comfortably exceed 37 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AK chooses dead AL over live X37, AL is not contacted successfully and receives a Failed observation, X37 is not contacted and receives no Failed observation, AJ..A observe Forwarded (1.0), the response is A..AK with no answer, AL/AM/AN/AO/AP/AQ and X37 are absent, and AK's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a forty-third-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AK (0467 covers the dead non-chosen at AK in a forty-first-choice chain; a dead non-chosen at AK in a forty-second-choice chain would be a different case). It would not replace 0436/0437/0443–0467 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0467 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467 dead non-chosen cases (Proposed), and the absence of a forty-second-choice middle Failed at AK with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the forty-second-choice topology, the fixed-source/expected-route control, the thirty-seven-engine snapshot/read-after-response pattern (plus an optional X37 clone to assert non-contact), the middle Failed at AK, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X37 slot not being multiplied (normalization may rescale it), the expected-route computation, AJ..AK choosing the chosen path and AK choosing AL (dead) over X37, AK observing Failed on AL and AJ..A observing Forwarded, the response being A..AK with no answer and AL/AM/AN/AO/AP/AQ and X37 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AK only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0467: no source head moved; 0468 documents the
forty-second-choice chain with a middle Failed at AK and a live
non-chosen X37, extending 0467 from a dead non-chosen at AK (the
thirty-seventh choice) in a forty-first-choice chain to a middle
Failed at AK (the thirty-seventh choice) in a forty-second-choice
chain, the chosen-Failure branch named by 0467's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1912`, exit 1 by design.

## Next investigation

Named next file/symbol: a forty-third-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The forty-second-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1912

## 2026-12-07 — finding 0469: forty-third-choice chain with a dead non-chosen at AL

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0469 adds
`findings/0469-fortythird-choice-dead-non-chosen-at-al-test.md` and records the
forty-third-choice chain with a dead non-chosen at AL and a live chosen AM,
extending 0468 from a middle Failed at AK (the thirty-seventh choice) in a
forty-second-choice chain to a dead non-chosen at AL (the thirty-eighth choice) in a
forty-third-choice chain, the non-chosen branch named by 0468's next
investigation:

- The topology: a forty-third-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ->AR, with AR the leaf and X1–X43 non-chosen answerers. AL (the thirty-eighth choice) has neighbors AM (chosen live) and X38 (dead non-chosen); AL's pad favors AM, not X38. AL's connect to AM succeeds, so AL relays the chosen path to AR and the answer propagates back. X38 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR with the leaf answer; AL..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. AL is not dead; its chosen AM is live. X38 is a dead address, not an engine. X1–X37 and X39–X43 are non-chosen live answerers/leaves as applicable; X38 is a dead address, not an engine; X39–X43 are non-chosen live answerers/leaves as applicable. The pads at A..AQ are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AQ Arc<Mutex<Engine>> clones outside serve_on, plus the AR engine, snapshots the A..AQ pre-forward pads, sends one request, reads the pads after send returns, then aborts. X38 is a dead address, not an engine; there is no X38 clone. AL..AQ are live forwarders; AR is the live leaf. X38 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X38 clone are the checks; there is no X38 observation to read. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AQ's is AQ's own (forty-third), and AR's answer does not choose a next hop. Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, and AL at AK. If route says X38 at AL, the pad/fixed source is wrong and the case would not be a dead non-chosen at AL.
- Base forty-third-choice scenarios (the 0468 forty-second-choice pattern extended by AQ->AR): Answered A->...->AR with AR answering and X1–X43 not chosen; the last-choice Forwarded chain with AR having no neighbors/None resolver and returning NoRoute, so AR is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AR dead, so AQ observes Failed on AR, penalizes AR's slot, writes the local A..AQ request back, and the response stops at AQ with no AR. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X43 and unreachable targets. These base scenarios would prove the forty-third nominal choices, the chosen-slot updates at A..AQ, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the dead non-chosen at AL.
- New dead non-chosen at AL: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL; AL chooses AM (live), not X38; AM chooses AN, AN chooses AO, AO chooses AP, AP chooses AQ, AQ chooses AR, and AR answers. X1–X37 and X39–X43 are non-chosen live answerers/leaves as applicable; X38 is a dead address, not an engine, and is not chosen; X39–X43 are non-chosen live answerers/leaves as applicable. The expected choices are ... AK chooses AL, and AL chooses AM. AL's computed choice must be AM, not X38. AL's connect to AM succeeds, so AL relays the chosen request to AM. X38 is never contacted. AM observes AL Forwarded (1.0, not Failed); AN observes AM Forwarded; AO observes AN Forwarded; AP observes AO Forwarded; AQ observes AP Forwarded; AR observes AQ Forwarded; upstream observe Forwarded (1.0). There is no Failed at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR with the leaf answer; X38 is absent. AL's chosen/other ratio is ~exp(0.1); AM/AN/AO/AP/AQ/AK/AJ/.../A's chosen/other ratios are ~1.0; the X38 slot at AL is not multiplied (X38 is not contacted), though normalization may rescale it. The key contrast with 0468: 0468 had the chosen Failed at AK (the thirty-seventh choice) in a forty-second-choice nominal chain, so the chain stopped at AK with no answer. Here the non-chosen X38 is dead at AL (the thirty-eighth choice) in a forty-third-choice nominal chain, so the chosen AM path is live, AR answers, and the response is A..AR with no Failed and no X38 contribution. The dead non-chosen leaves the live chosen path and the answer intact. This would prove the dead non-chosen classification at AL (the thirty-eighth choice), the live chosen path unaffected, no Failed observation, the full A..AR contribution sequence with the leaf answer, X38 absent, AL's chosen/other ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AL (0468's chosen Failure is at AK, the thirty-seventh choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AL (a 38th-position chosen Failure would be a different case).
- Assertions: keep the A..AQ Arc<Mutex<Engine>> clones outside serve_on, plus the AR engine. X38 is a dead address, not an engine; there is no X38 clone. Snapshot the A..AQ pre-forward pads; after send returns, read A..AQ; then abort. Do not abort before the reads. AL..AQ are live forwarders; AR is the live leaf. X38 is never contacted. If the test keeps any X38-related artifact, it should be a dead address only; do not start an engine at X38. The first two slots at A..AQ are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AQ (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The chosen-path ratios are ~exp(0.1) at AL and ~1.0 upstream; the X38 slot at AL is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR, the answer is the leaf answer, and X38 is absent. If the sequence includes X38, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If AL's chosen/other ratio is not ~exp(0.1), AL chose X38 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed Failed or Answered unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AR (44 hops), so a client timeout should comfortably exceed 44 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AL's chosen AM is live and chosen over dead X38, X38 is not contacted, no Failed occurs at any hop, the response is A..AR with the leaf answer, X38 is absent, AL's chosen/other is ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AL (0468's chosen Failure is at AK, the thirty-seventh choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AL (a 38th-position chosen Failure would be a different case). It would not replace 0436/0437/0443–0468 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0468 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at AL in a forty-third-choice chain; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the forty-third-choice topology, the fixed-source/expected-route control, the forty-four-engine snapshot/read-after-response pattern (plus the dead X38 address with no clone), the dead non-chosen at AL, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the X38 slot not being multiplied (normalization may rescale it), the expected-route computation, AM..AR and AK..AL choosing the chosen path and AL choosing AM (live) over X38 (dead), AL..A observing Forwarded (1.0) with no Failed, the response being A..AR with the leaf answer and X38 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a dead non-chosen at AL only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0468: no source head moved; 0469 documents the
forty-third-choice chain with a dead non-chosen at AL and a live
chosen AM, extending 0468 from a middle Failed at AK (the
thirty-seventh choice) in a forty-second-choice chain to a dead
non-chosen at AL (the thirty-eighth choice) in a forty-third-choice
chain, the non-chosen branch named by 0468's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1931`, exit 1 by design.

## Next investigation

Named next file/symbol: a forty-fourth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The forty-third-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1931

## 2026-12-07 — finding 0470: forty-fourth-choice chain with a middle Failed at AL

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0470 adds
`findings/0470-44th-choice-middle-failed-at-al-test.md` and records the
forty-fourth-choice chain with a middle Failed at AL and a live non-chosen X38,
extending 0469 from a dead non-chosen at AL (the thirty-eighth choice) in a
forty-third-choice chain to a middle Failed at AL (the thirty-eighth choice) in a
forty-fourth-choice chain, the chosen-Failure branch named by 0469's next
investigation:

- The topology: a forty-fourth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ->AR->AS, with AS the leaf and X1–X44 non-chosen answerers. AL (the thirty-eighth choice) has neighbors AM (chosen dead) and X38 (live non-chosen); AL's pad favors AM, not X38. AL's connect to AM fails, so AL observes Failed on AM, applies exp(-0.1) to AM's slot, and writes the local A..AL request back unanswered. AK observes AL Forwarded (1.0, not Failed); AJ observes AK Forwarded; AI observes AJ Forwarded; AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL with answer None; AM/AN/AO/AP/AQ/AR/AS are not in the contributions; X38 is not contacted. AM is a dead address, not an engine. X1–X37 and X39–X44 are non-chosen live answerers/leaves as applicable; X38 is AL's live non-chosen, not contacted; AM is a dead address, not an engine; X39–X44 are nominal on AM, which is not started. The pads at A..AL are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AL Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AL pre-forward pads, sends one request, reads the pads after send returns, then aborts. AM is a dead address, not an engine; there is no AM clone. X38 is a live non-chosen answerer; if the test keeps an X38 clone outside, it can assert no X38 contribution and no Failed observation for X38, but the response absence is the main check. AN/AO/AP/AQ/AR/AS are not started because AM is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AK's is AK's own (thirty-sixth), and AL's is AL's own (thirty-eighth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, and AL at AK. If route says X38 at AL, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AM.
- Base forty-fourth-choice scenarios (the 0469 forty-third-choice pattern extended by AR->AS): Answered A->...->AS with AS answering and X1–X44 not chosen; the last-choice Forwarded chain with AS having no neighbors/None resolver and returning NoRoute, so AS is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AS dead, so AR observes Failed on AS, penalizes AS's slot, writes the local A..AR request back, and the response stops at AR with no AS. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X44 and unreachable targets. These base scenarios would prove the forty-fourth nominal choices, the chosen-slot updates at A..AR, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AL.
- New middle Failed at AL: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL; AL chooses AM (dead), not X38; AM's intended AN is not started; AN/AO/AP/AQ/AR/AS are not reached. X1–X37 and X39–X44 are non-chosen live answerers/leaves as applicable; X38 is a live answerer but is not chosen and is not contacted. AM is a dead address, not an engine; X39–X44 are nominal on AM, which is not started. The expected choices are ... AK chooses AL, and AL chooses AM. AL's computed choice must be AM, not X38. AL's connect to AM fails, so AL observes Failed on AM and applies exp(-0.1) to AM's slot; AL writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL request back unanswered. AK observes AL Forwarded (1.0, not Failed); AJ observes AK Forwarded; AI observes AJ Forwarded; AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AK is a live forwarder to AL; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL with answer None; AM/AN/AO/AP/AQ/AR/AS are not in the contributions because AL's connect to AM failed. X38 is not contacted. AL's chosen/other ratio is ~exp(-0.1); AK/AJ/AI/AH/AG/AF/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0469: 0469 had the dead non-chosen X38 at AL (the thirty-eighth choice) in a forty-third-choice nominal chain, so the chosen AM path was live, AR answered, and the response was A..AR. Here the chosen AM is dead at AL (the thirty-eighth choice) in a forty-fourth-choice nominal chain, so the chain stops at AL with no answer; the live non-chosen X38 is not contacted and not penalized. The response stops at AL, before AM. This would prove the Failed classification at the same choice AL in a longer chain, the chosen-slot penalty at AL, the upstream Forwarded no-ops, the contribution sequence stopping at AL, and the non-chosen live X38 non-contact/non-multiplication. It would not prove a forty-fifth-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AL Arc<Mutex<Engine>> clones outside serve_on. AM is a dead address, not an engine; there is no AM clone. Snapshot the A..AL pre-forward pads; after send returns, read A..AL; then abort. Do not abort before the reads. X38 is a live non-chosen answerer; if the test keeps an X38 clone outside, it can assert no X38 contribution and no Failed observation for X38, but the response absence is the main check. AN/AO/AP/AQ/AR/AS are not started because AM is dead. The first two slots at A..AL are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AL (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AL is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL, the answer is None, and AM/AN/AO/AP/AQ/AR/AS and X38 are absent. If the sequence includes AM or X38, the pad/fixed source did not choose the intended dead AM or the test did not isolate the intended non-chosen; the case is invalid. If AL's chosen/other ratio is not ~exp(-0.1), the dead AM was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AL (38 hops), so a client timeout should comfortably exceed 38 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AL chooses dead AM over live X38, AM is not contacted successfully and receives a Failed observation, X38 is not contacted and receives no Failed observation, AK..A observe Forwarded (1.0), the response is A..AL with no answer, AM/AN/AO/AP/AQ/AR/AS and X38 are absent, and AL's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a forty-fifth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AL (0469 covers the dead non-chosen at AL in a forty-third-choice chain; a dead non-chosen at AL in a forty-fourth-choice chain would be a different case). It would not replace 0436/0437/0443–0469 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0469 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469 dead non-chosen cases (Proposed), and the absence of a forty-fourth-choice middle Failed at AL with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the forty-fourth-choice topology, the fixed-source/expected-route control, the thirty-eight-engine snapshot/read-after-response pattern (plus an optional X38 clone to assert non-contact), the middle Failed at AL, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X38 slot not being multiplied (normalization may rescale it), the expected-route computation, AK..AL choosing the chosen path and AL choosing AM (dead) over X38, AL observing Failed on AM and AK..A observing Forwarded, the response being A..AL with no answer and AM/AN/AO/AP/AQ/AR/AS and X38 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AL only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0469: no source head moved; 0470 documents the
forty-fourth-choice chain with a middle Failed at AL and a live
non-chosen X38, extending 0469 from a dead non-chosen at AL (the
thirty-eighth choice) in a forty-third-choice chain to a middle
Failed at AL (the thirty-eighth choice) in a forty-fourth-choice
chain, the chosen-Failure branch named by 0469's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1950`, exit 1 by design.

## Next investigation

Named next file/symbol: a forty-fifth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The forty-fourth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1950

## 2026-12-07 — finding 0471: forty-fifth-choice chain with a dead non-chosen at AM

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0471 adds
`findings/0471-45th-choice-dead-non-chosen-at-am-test.md` and records the
forty-fifth-choice chain with a dead non-chosen at AM and a live chosen AN,
extending 0470 from a middle Failed at AL (the thirty-eighth choice) in a
forty-fourth-choice chain to a dead non-chosen at AM (the thirty-ninth choice) in a
forty-fifth-choice chain, the non-chosen branch named by 0470's next
investigation:

- The topology: a forty-fifth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ->AR->AS->AT, with AT the leaf and X1–X45 non-chosen answerers. AM (the thirty-ninth choice) has neighbors AN (chosen live) and X39 (dead non-chosen); AM's pad favors AN, not X39. AM's connect to AN succeeds, so AM relays the chosen path to AT and the answer propagates back. X39 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT with the leaf answer; AM..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. AM is not dead; its chosen AN is live. X39 is a dead address, not an engine. X1–X38 and X40–X45 are non-chosen live answerers/leaves as applicable; X39 is a dead address, not an engine; X40–X45 are non-chosen live answerers/leaves as applicable. The pads at A..AS are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AS Arc<Mutex<Engine>> clones outside serve_on, plus the AT engine, snapshots the A..AS pre-forward pads, sends one request, reads the pads after send returns, then aborts. X39 is a dead address, not an engine; there is no X39 clone. AM..AS are live forwarders; AT is the live leaf. X39 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X39 clone are the checks; there is no X39 observation to read. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AS's is AS's own (forty-fifth), and AT's answer does not choose a next hop. Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, AL at AK, and AM at AL. If route says X39 at AM, the pad/fixed source is wrong and the case would not be a dead non-chosen at AM.
- Base forty-fifth-choice scenarios (the 0470 forty-fourth-choice pattern extended by AS->AT): Answered A->...->AT with AT answering and X1–X45 not chosen; the last-choice Forwarded chain with AT having no neighbors/None resolver and returning NoRoute, so AT is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AT dead, so AS observes Failed on AT, penalizes AT's slot, writes the local A..AS request back, and the response stops at AS with no AT. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X45 and unreachable targets. These base scenarios would prove the forty-fifth nominal choices, the chosen-slot updates at A..AS, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the dead non-chosen at AM.
- New dead non-chosen at AM: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL chooses AM; AM chooses AN (live), not X39; AN chooses AO, AO chooses AP, AP chooses AQ, AQ chooses AR, AR chooses AS, AS chooses AT, and AT answers. X1–X38 and X40–X45 are non-chosen live answerers/leaves as applicable; X39 is a dead address, not an engine, and is not chosen; X40–X45 are non-chosen live answerers/leaves as applicable. The expected choices are ... AL chooses AM, and AM chooses AN. AM's computed choice must be AN, not X39. AM's connect to AN succeeds, so AM relays the chosen request to AN. X39 is never contacted. AN observes AM Forwarded (1.0, not Failed); AO observes AN Forwarded; AP observes AO Forwarded; AQ observes AP Forwarded; AR observes AQ Forwarded; AS observes AR Forwarded; AT observes AS Forwarded; upstream observe Forwarded (1.0). There is no Failed at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT with the leaf answer; X39 is absent. AM's chosen/other ratio is ~exp(0.1); AN/AO/AP/AQ/AR/AS/AL/AK/.../A's chosen/other ratios are ~1.0; the X39 slot at AM is not multiplied (X39 is not contacted), though normalization may rescale it. The key contrast with 0470: 0470 had the chosen Failed at AL (the thirty-eighth choice) in a forty-fourth-choice nominal chain, so the chain stopped at AL with no answer. Here the non-chosen X39 is dead at AM (the thirty-ninth choice) in a forty-fifth-choice nominal chain, so the chosen AN path is live, AT answers, and the response is A..AT with no Failed and no X39 contribution. The dead non-chosen leaves the live chosen path and the answer intact. This would prove the dead non-chosen classification at AM (the thirty-ninth choice), the live chosen path unaffected, no Failed observation, the full A..AT contribution sequence with the leaf answer, X39 absent, AM's chosen/other ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AM (0470's chosen Failure is at AL, the thirty-eighth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AM (a 39th-position chosen Failure would be a different case).
- Assertions: keep the A..AS Arc<Mutex<Engine>> clones outside serve_on, plus the AT engine. X39 is a dead address, not an engine; there is no X39 clone. Snapshot the A..AS pre-forward pads; after send returns, read A..AS; then abort. Do not abort before the reads. AM..AS are live forwarders; AT is the live leaf. X39 is never contacted. If the test keeps any X39-related artifact, it should be a dead address only; do not start an engine at X39. The first two slots at A..AS are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AS (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The chosen-path ratios are ~exp(0.1) at AM and ~1.0 upstream; the X39 slot at AM is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT, the answer is the leaf answer, and X39 is absent. If the sequence includes X39, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If AM's chosen/other ratio is not ~exp(0.1), AM chose X39 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed Failed or Answered unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AT (46 hops), so a client timeout should comfortably exceed 46 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AM's chosen AN is live and chosen over dead X39, X39 is not contacted, no Failed occurs at any hop, the response is A..AT with the leaf answer, X39 is absent, AM's chosen/other is ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AM (0470's chosen Failure is at AL, the thirty-eighth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AM (a 39th-position chosen Failure would be a different case). It would not replace 0436/0437/0443–0470 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0470 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at AM in a forty-fifth-choice chain; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the forty-fifth-choice topology, the fixed-source/expected-route control, the forty-six-engine snapshot/read-after-response pattern (plus the dead X39 address with no clone), the dead non-chosen at AM, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the X39 slot not being multiplied (normalization may rescale it), the expected-route computation, AN..AT and AL..AM choosing the chosen path and AM choosing AN (live) over X39 (dead), AM..A observing Forwarded (1.0) with no Failed, the response being A..AT with the leaf answer and X39 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a dead non-chosen at AM only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0470: no source head moved; 0471 documents the
forty-fifth-choice chain with a dead non-chosen at AM and a live
chosen AN, extending 0470 from a middle Failed at AL (the
thirty-eighth choice) in a forty-fourth-choice chain to a dead
non-chosen at AM (the thirty-ninth choice) in a forty-fifth-choice
chain, the non-chosen branch named by 0470's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1969`, exit 1 by design.

## Next investigation

Named next file/symbol: a forty-sixth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The forty-fifth-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1969

## 2026-12-07 — finding 0472: forty-sixth-choice chain with a middle Failed at AM

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0472 adds
`findings/0472-46th-choice-middle-failed-at-am-test.md` and records the
forty-sixth-choice chain with a middle Failed at AM and a live non-chosen X39,
extending 0471 from a dead non-chosen at AM (the thirty-ninth choice) in a
forty-fifth-choice chain to a middle Failed at AM (the thirty-ninth choice) in a
forty-sixth-choice chain, the chosen-Failure branch named by 0471's next
investigation:

- The topology: a forty-sixth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ->AR->AS->AT->AU, with AU the leaf and X1–X46 non-chosen answerers. AM (the thirty-ninth choice) has neighbors AN (chosen dead) and X39 (live non-chosen); AM's pad favors AN, not X39. AM's connect to AN fails, so AM observes Failed on AN, applies exp(-0.1) to AN's slot, and writes the local A..AM request back unanswered. AL observes AM Forwarded (1.0, not Failed); AK observes AL Forwarded; AJ observes AK Forwarded; AI observes AJ Forwarded; AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM with answer None; AN/AO/AP/AQ/AR/AS/AT/AU are not in the contributions; X39 is not contacted. AN is a dead address, not an engine. X1–X38 and X40–X46 are non-chosen live answerers/leaves as applicable; X39 is AM's live non-chosen, not contacted; AN is a dead address, not an engine; X40–X46 are nominal on AN, which is not started. The pads at A..AM are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AM Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AM pre-forward pads, sends one request, reads the pads after send returns, then aborts. AN is a dead address, not an engine; there is no AN clone. X39 is a live non-chosen answerer; if the test keeps an X39 clone outside, it can assert no X39 contribution and no Failed observation for X39, but the response absence is the main check. AO/AP/AQ/AR/AS/AT/AU are not started because AN is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AL's is AL's own (thirty-seventh), and AM's is AM's own (thirty-ninth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, AL at AK, and AM at AL. If route says X39 at AM, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AN.
- Base forty-sixth-choice scenarios (the 0471 forty-fifth-choice pattern extended by AT->AU): Answered A->...->AU with AU answering and X1–X46 not chosen; the last-choice Forwarded chain with AU having no neighbors/None resolver and returning NoRoute, so AU is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AU dead, so AT observes Failed on AU, penalizes AU's slot, writes the local A..AT request back, and the response stops at AT with no AU. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X46 and unreachable targets. These base scenarios would prove the forty-sixth nominal choices, the chosen-slot updates at A..AT, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AM.
- New middle Failed at AM: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL chooses AM; AM chooses AN (dead), not X39; AN's intended AO is not started; AO/AP/AQ/AR/AS/AT/AU are not reached. X1–X38 and X40–X46 are non-chosen live answerers/leaves as applicable; X39 is a live answerer but is not chosen and is not contacted. AN is a dead address, not an engine; X40–X46 are nominal on AN, which is not started. The expected choices are ... AL chooses AM, and AM chooses AN. AM's computed choice must be AN, not X39. AM's connect to AN fails, so AM observes Failed on AN and applies exp(-0.1) to AN's slot; AM writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM request back unanswered. AL observes AM Forwarded (1.0, not Failed); AK observes AL Forwarded; AJ observes AK Forwarded; AI observes AJ Forwarded; AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AL is a live forwarder to AM; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM with answer None; AN/AO/AP/AQ/AR/AS/AT/AU are not in the contributions because AM's connect to AN failed. X39 is not contacted. AM's chosen/other ratio is ~exp(-0.1); AL/AK/AJ/AI/AH/AG/AF/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0471: 0471 had the dead non-chosen X39 at AM (the thirty-ninth choice) in a forty-fifth-choice nominal chain, so the chosen AN path was live, AT answered, and the response was A..AT. Here the chosen AN is dead at AM (the thirty-ninth choice) in a forty-sixth-choice nominal chain, so the chain stops at AM with no answer; the live non-chosen X39 is not contacted and not penalized. The response stops at AM, before AN. This would prove the Failed classification at the same choice AM in a longer chain, the chosen-slot penalty at AM, the upstream Forwarded no-ops, the contribution sequence stopping at AM, and the non-chosen live X39 non-contact/non-multiplication. It would not prove a forty-seventh-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AM Arc<Mutex<Engine>> clones outside serve_on. AN is a dead address, not an engine; there is no AN clone. Snapshot the A..AM pre-forward pads; after send returns, read A..AM; then abort. Do not abort before the reads. X39 is a live non-chosen answerer; if the test keeps an X39 clone outside, it can assert no X39 contribution and no Failed observation for X39, but the response absence is the main check. AO/AP/AQ/AR/AS/AT/AU are not started because AN is dead. The first two slots at A..AM are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AM (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AM is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM, the answer is None, and AN/AO/AP/AQ/AR/AS/AT/AU and X39 are absent. If the sequence includes AN or X39, the pad/fixed source did not choose the intended dead AN or the test did not isolate the intended non-chosen; the case is invalid. If AM's chosen/other ratio is not ~exp(-0.1), the dead AN was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AM (39 hops), so a client timeout should comfortably exceed 39 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AM chooses dead AN over live X39, AN is not contacted successfully and receives a Failed observation, X39 is not contacted and receives no Failed observation, AL..A observe Forwarded (1.0), the response is A..AM with no answer, AN/AO/AP/AQ/AR/AS/AT/AU and X39 are absent, and AM's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a forty-seventh-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AM (0471 covers the dead non-chosen at AM in a forty-fifth-choice chain; a dead non-chosen at AM in a forty-sixth-choice chain would be a different case). It would not replace 0436/0437/0443–0471 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0471 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471 dead non-chosen cases (Proposed), and the absence of a forty-sixth-choice middle Failed at AM with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the forty-sixth-choice topology, the fixed-source/expected-route control, the thirty-nine-engine snapshot/read-after-response pattern (plus an optional X39 clone to assert non-contact), the middle Failed at AM, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X39 slot not being multiplied (normalization may rescale it), the expected-route computation, AL..AM choosing the chosen path and AM choosing AN (dead) over X39, AM observing Failed on AN and AL..A observing Forwarded, the response being A..AM with no answer and AN/AO/AP/AQ/AR/AS/AT/AU and X39 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AM only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0471: no source head moved; 0472 documents the
forty-sixth-choice chain with a middle Failed at AM and a live
non-chosen X39, extending 0471 from a dead non-chosen at AM (the
thirty-ninth choice) in a forty-fifth-choice chain to a middle
Failed at AM (the thirty-ninth choice) in a forty-sixth-choice
chain, the chosen-Failure branch named by 0471's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -1988`, exit 1 by design.

## Next investigation

Named next file/symbol: a forty-seventh-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The forty-sixth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -1988

## 2026-12-07 — finding 0473: forty-seventh-choice chain with a dead non-chosen at AN

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0473 adds
`findings/0473-47th-choice-dead-non-chosen-at-an-test.md` and records the
forty-seventh-choice chain with a dead non-chosen at AN and a live chosen AO,
extending 0472 from a middle Failed at AM (the thirty-ninth choice) in a
forty-sixth-choice chain to a dead non-chosen at AN (the fortieth choice) in a
forty-seventh-choice chain, the non-chosen branch named by 0472's next
investigation:

- The topology: a forty-seventh-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ->AR->AS->AT->AU->AV, with AV the leaf and X1–X47 non-chosen answerers. AN (the fortieth choice) has neighbors AO (chosen live) and X40 (dead non-chosen); AN's pad favors AO, not X40. AN's connect to AO succeeds, so AN relays the chosen path to AV and the answer propagates back. X40 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV with the leaf answer; AN..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. AN is not dead; its chosen AO is live. X40 is a dead address, not an engine. X1–X39 and X41–X47 are non-chosen live answerers/leaves as applicable; X40 is a dead address, not an engine; X41–X47 are non-chosen live answerers/leaves as applicable. The pads at A..AU are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AU Arc<Mutex<Engine>> clones outside serve_on, plus the AV engine, snapshots the A..AU pre-forward pads, sends one request, reads the pads after send returns, then aborts. X40 is a dead address, not an engine; there is no X40 clone. AN..AU are live forwarders; AV is the live leaf. X40 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X40 clone are the checks; there is no X40 observation to read. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AU's is AU's own (forty-seventh), and AV's answer does not choose a next hop. Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, AL at AK, AM at AL, and AN at AM. If route says X40 at AN, the pad/fixed source is wrong and the case would not be a dead non-chosen at AN.
- Base forty-seventh-choice scenarios (the 0472 forty-sixth-choice pattern extended by AU->AV): Answered A->...->AV with AV answering and X1–X47 not chosen; the last-choice Forwarded chain with AV having no neighbors/None resolver and returning NoRoute, so AV is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AV dead, so AU observes Failed on AV, penalizes AV's slot, writes the local A..AU request back, and the response stops at AU with no AV. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X47 and unreachable targets. These base scenarios would prove the forty-seventh nominal choices, the chosen-slot updates at A..AU, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the dead non-chosen at AN.
- New dead non-chosen at AN: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL chooses AM, AM chooses AN; AN chooses AO (live), not X40; AO chooses AP, AP chooses AQ, AQ chooses AR, AR chooses AS, AS chooses AT, AT chooses AU, AU chooses AV, and AV answers. X1–X39 and X41–X47 are non-chosen live answerers/leaves as applicable; X40 is a dead address, not an engine, and is not chosen; X41–X47 are non-chosen live answerers/leaves as applicable. The expected choices are ... AM chooses AN, and AN chooses AO. AN's computed choice must be AO, not X40. AN's connect to AO succeeds, so AN relays the chosen request to AO. X40 is never contacted. AO observes AN Forwarded (1.0, not Failed); AP observes AO Forwarded; AQ observes AP Forwarded; AR observes AQ Forwarded; AS observes AR Forwarded; AT observes AS Forwarded; AU observes AT Forwarded; AV observes AU Forwarded; upstream observe Forwarded (1.0). There is no Failed at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV with the leaf answer; X40 is absent. AN's chosen/other ratio is ~exp(0.1); AO/AP/AQ/AR/AS/AT/AU/AM/AL/.../A's chosen/other ratios are ~1.0; the X40 slot at AN is not multiplied (X40 is not contacted), though normalization may rescale it. The key contrast with 0472: 0472 had the chosen Failed at AM (the thirty-ninth choice) in a forty-sixth-choice nominal chain, so the chain stopped at AM with no answer. Here the non-chosen X40 is dead at AN (the fortieth choice) in a forty-seventh-choice nominal chain, so the chosen AO path is live, AV answers, and the response is A..AV with no Failed and no X40 contribution. The dead non-chosen leaves the live chosen path and the answer intact. This would prove the dead non-chosen classification at AN (the fortieth choice), the live chosen path unaffected, no Failed observation, the full A..AV contribution sequence with the leaf answer, X40 absent, AN's chosen/other ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AN (0472's chosen Failure is at AM, the thirty-ninth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AN (a 40th-position chosen Failure would be a different case).
- Assertions: keep the A..AU Arc<Mutex<Engine>> clones outside serve_on, plus the AV engine. X40 is a dead address, not an engine; there is no X40 clone. Snapshot the A..AU pre-forward pads; after send returns, read A..AU; then abort. Do not abort before the reads. AN..AU are live forwarders; AV is the live leaf. X40 is never contacted. If the test keeps any X40-related artifact, it should be a dead address only; do not start an engine at X40. The first two slots at A..AU are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AU (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The chosen-path ratios are ~exp(0.1) at AN and ~1.0 upstream; the X40 slot at AN is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV, the answer is the leaf answer, and X40 is absent. If the sequence includes X40, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If AN's chosen/other ratio is not ~exp(0.1), AN chose X40 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed Failed or Answered unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AV (48 hops), so a client timeout should comfortably exceed 48 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AN's chosen AO is live and chosen over dead X40, X40 is not contacted, no Failed occurs at any hop, the response is A..AV with the leaf answer, X40 is absent, AN's chosen/other is ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AN (0472's chosen Failure is at AM, the thirty-ninth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AN (a 40th-position chosen Failure would be a different case). It would not replace 0436/0437/0443–0472 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0472 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at AN in a forty-seventh-choice chain; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the forty-seventh-choice topology, the fixed-source/expected-route control, the forty-eight-engine snapshot/read-after-response pattern (plus the dead X40 address with no clone), the dead non-chosen at AN, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the X40 slot not being multiplied (normalization may rescale it), the expected-route computation, AO..AV and AM..AN choosing the chosen path and AN choosing AO (live) over X40 (dead), AN..A observing Forwarded (1.0) with no Failed, the response being A..AV with the leaf answer and X40 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a dead non-chosen at AN only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0472: no source head moved; 0473 documents the
forty-seventh-choice chain with a dead non-chosen at AN and a live
chosen AO, extending 0472 from a middle Failed at AM (the
thirty-ninth choice) in a forty-sixth-choice chain to a dead
non-chosen at AN (the fortieth choice) in a forty-seventh-choice
chain, the non-chosen branch named by 0472's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -2007`, exit 1 by design.

## Next investigation

Named next file/symbol: a forty-eighth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The forty-seventh-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -2007

## 2026-12-07 — finding 0474: forty-eighth-choice chain with a middle Failed at AN

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0474 adds
`findings/0474-48th-choice-middle-failed-at-an-test.md` and records the
forty-eighth-choice chain with a middle Failed at AN and a live non-chosen X40,
extending 0473 from a dead non-chosen at AN (the fortieth choice) in a
forty-seventh-choice chain to a middle Failed at AN (the fortieth choice) in a
forty-eighth-choice chain, the chosen-Failure branch named by 0473's next
investigation:

- The topology: a forty-eighth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ->AR->AS->AT->AU->AV->AW, with AW the leaf and X1–X48 non-chosen answerers. AN (the fortieth choice) has neighbors AO (chosen dead) and X40 (live non-chosen); AN's pad favors AO, not X40. AN's connect to AO fails, so AN observes Failed on AO, applies exp(-0.1) to AO's slot, and writes the local A..AN request back unanswered. AM observes AN Forwarded (1.0, not Failed); AL observes AM Forwarded; AK observes AL Forwarded; AJ observes AK Forwarded; AI observes AJ Forwarded; AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN with answer None; AO/AP/AQ/AR/AS/AT/AU/AV/AW are not in the contributions; X40 is not contacted. AO is a dead address, not an engine. X1–X39 and X41–X48 are non-chosen live answerers/leaves as applicable; X40 is AN's live non-chosen, not contacted; AO is a dead address, not an engine; X41–X48 are nominal on AO, which is not started. The pads at A..AN are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AN Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AN pre-forward pads, sends one request, reads the pads after send returns, then aborts. AO is a dead address, not an engine; there is no AO clone. X40 is a live non-chosen answerer; if the test keeps an X40 clone outside, it can assert no X40 contribution and no Failed observation for X40, but the response absence is the main check. AP/AQ/AR/AS/AT/AU/AV/AW are not started because AO is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AM's is AM's own (thirty-seventh), and AN's is AN's own (fortieth). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, AL at AK, AM at AL, and AN at AM. If route says X40 at AN, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AO.
- Base forty-eighth-choice scenarios (the 0473 forty-seventh-choice pattern extended by AV->AW): Answered A->...->AW with AW answering and X1–X48 not chosen; the last-choice Forwarded chain with AW having no neighbors/None resolver and returning NoRoute, so AW is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AW dead, so AV observes Failed on AW, penalizes AW's slot, writes the local A..AV request back, and the response stops at AV with no AW. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X48 and unreachable targets. These base scenarios would prove the forty-eighth nominal choices, the chosen-slot updates at A..AV, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AN.
- New middle Failed at AN: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL chooses AM, AM chooses AN; AN chooses AO (dead), not X40; AO's intended AP is not started; AP/AQ/AR/AS/AT/AU/AV/AW are not reached. X1–X39 and X41–X48 are non-chosen live answerers/leaves as applicable; X40 is a live answerer but is not chosen and is not contacted. AO is a dead address, not an engine; X41–X48 are nominal on AO, which is not started. The expected choices are ... AM chooses AN, and AN chooses AO. AN's computed choice must be AO, not X40. AN's connect to AO fails, so AN observes Failed on AO and applies exp(-0.1) to AO's slot; AN writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN request back unanswered. AM observes AN Forwarded (1.0, not Failed); AL observes AM Forwarded; AK observes AL Forwarded; AJ observes AK Forwarded; AI observes AJ Forwarded; AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AM is a live forwarder to AN; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN with answer None; AO/AP/AQ/AR/AS/AT/AU/AV/AW are not in the contributions because AN's connect to AO failed. X40 is not contacted. AN's chosen/other ratio is ~exp(-0.1); AM/AL/AK/AJ/AI/AH/AG/AF/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0473: 0473 had the dead non-chosen X40 at AN (the fortieth choice) in a forty-seventh-choice nominal chain, so the chosen AO path was live, AV answered, and the response was A..AV. Here the chosen AO is dead at AN (the fortieth choice) in a forty-eighth-choice nominal chain, so the chain stops at AN with no answer; the live non-chosen X40 is not contacted and not penalized. The response stops at AN, before AO. This would prove the Failed classification at the same choice AN in a longer chain, the chosen-slot penalty at AN, the upstream Forwarded no-ops, the contribution sequence stopping at AN, and the non-chosen live X40 non-contact/non-multiplication. It would not prove a forty-ninth-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AN Arc<Mutex<Engine>> clones outside serve_on. AO is a dead address, not an engine; there is no AO clone. Snapshot the A..AN pre-forward pads; after send returns, read A..AN; then abort. Do not abort before the reads. X40 is a live non-chosen answerer; if the test keeps an X40 clone outside, it can assert no X40 contribution and no Failed observation for X40, but the response absence is the main check. AP/AQ/AR/AS/AT/AU/AV/AW are not started because AO is dead. The first two slots at A..AN are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AN (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AN is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN, the answer is None, and AO/AP/AQ/AR/AS/AT/AU/AV/AW and X40 are absent. If the sequence includes AO or X40, the pad/fixed source did not choose the intended dead AO or the test did not isolate the intended non-chosen; the case is invalid. If AN's chosen/other ratio is not ~exp(-0.1), the dead AO was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AN (40 hops), so a client timeout should comfortably exceed 40 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AN chooses dead AO over live X40, AO is not contacted successfully and receives a Failed observation, X40 is not contacted and receives no Failed observation, AM..A observe Forwarded (1.0), the response is A..AN with no answer, AO/AP/AQ/AR/AS/AT/AU/AV/AW and X40 are absent, and AN's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a forty-ninth-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AN (0473 covers the dead non-chosen at AN in a forty-seventh-choice chain; a dead non-chosen at AN in a forty-eighth-choice chain would be a different case). It would not replace 0436/0437/0443–0473 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0473 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473 dead non-chosen cases (Proposed), and the absence of a forty-eighth-choice middle Failed at AN with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the forty-eighth-choice topology, the fixed-source/expected-route control, the forty-engine snapshot/read-after-response pattern (plus an optional X40 clone to assert non-contact), the middle Failed at AN, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X40 slot not being multiplied (normalization may rescale it), the expected-route computation, AM..AN choosing the chosen path and AN choosing AO (dead) over X40, AN observing Failed on AO and AM..A observing Forwarded, the response being A..AN with no answer and AO/AP/AQ/AR/AS/AT/AU/AV/AW and X40 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AN only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0473: no source head moved; 0474 documents the
forty-eighth-choice chain with a middle Failed at AN and a live
non-chosen X40, extending 0473 from a dead non-chosen at AN (the
fortieth choice) in a forty-seventh-choice chain to a middle
Failed at AN (the fortieth choice) in a forty-eighth-choice chain,
the chosen-Failure branch named by 0473's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -2026`, exit 1 by design.

## Next investigation

Named next file/symbol: a forty-ninth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The forty-eighth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -2026

## 2026-12-07 — finding 0475: forty-ninth-choice chain with a dead non-chosen at AO

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0475 adds
`findings/0475-49th-choice-dead-non-chosen-at-ao-test.md` and records the
forty-ninth-choice chain with a dead non-chosen at AO and a live chosen AP,
extending 0474 from a middle Failed at AN (the fortieth choice) in a
forty-eighth-choice chain to a dead non-chosen at AO (the forty-first choice) in a
forty-ninth-choice chain, the non-chosen branch named by 0474's next
investigation:

- The topology: a forty-ninth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ->AR->AS->AT->AU->AV->AW->AX, with AX the leaf and X1–X49 non-chosen answerers. AO (the forty-first choice) has neighbors AP (chosen live) and X41 (dead non-chosen); AO's pad favors AP, not X41. AO's connect to AP succeeds, so AO relays the chosen path to AX and the answer propagates back. X41 is never contacted and leaves no Failed observation. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX with the leaf answer; AO..A observe Forwarded (1.0, not Failed); no Failed occurs at any hop. AO is not dead; its chosen AP is live. X41 is a dead address, not an engine. X1–X40 and X42–X49 are non-chosen live answerers/leaves as applicable; X41 is a dead address, not an engine; X42–X49 are non-chosen live answerers/leaves as applicable. The pads at A..AW are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AW Arc<Mutex<Engine>> clones outside serve_on, plus the AX engine, snapshots the A..AW pre-forward pads, sends one request, reads the pads after send returns, then aborts. X41 is a dead address, not an engine; there is no X41 clone. AO..AW are live forwarders; AX is the live leaf. X41 is never contacted. If the test wants to assert non-contact, the response absence and the absence of an X41 clone are the checks; there is no X41 observation to read. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AW's is AW's own (forty-ninth), and AX's answer does not choose a next hop. Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, AL at AK, AM at AL, AN at AM, and AO at AN. If route says X41 at AO, the pad/fixed source is wrong and the case would not be a dead non-chosen at AO.
- Base forty-ninth-choice scenarios (the 0474 forty-eighth-choice pattern extended by AW->AX): Answered A->...->AX with AX answering and X1–X49 not chosen; the last-choice Forwarded chain with AX having no neighbors/None resolver and returning NoRoute, so AX is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AX dead, so AW observes Failed on AX, penalizes AX's slot, writes the local A..AW request back, and the response stops at AW with no AX. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X49 and unreachable targets. These base scenarios would prove the forty-ninth nominal choices, the chosen-slot updates at A..AW, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the dead non-chosen at AO.
- New dead non-chosen at AO: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL chooses AM, AM chooses AN, AN chooses AO; AO chooses AP (live), not X41; AP chooses AQ, AQ chooses AR, AR chooses AS, AS chooses AT, AT chooses AU, AU chooses AV, AV chooses AW, AW chooses AX, and AX answers. X1–X40 and X42–X49 are non-chosen live answerers/leaves as applicable; X41 is a dead address, not an engine, and is not chosen; X42–X49 are non-chosen live answerers/leaves as applicable. The expected choices are ... AN chooses AO, and AO chooses AP. AO's computed choice must be AP, not X41. AO's connect to AP succeeds, so AO relays the chosen request to AP. X41 is never contacted. AP observes AO Forwarded (1.0, not Failed); AQ observes AP Forwarded; AR observes AQ Forwarded; AS observes AR Forwarded; AT observes AS Forwarded; AU observes AT Forwarded; AV observes AU Forwarded; AW observes AV Forwarded; AX observes AW Forwarded; upstream observe Forwarded (1.0). There is no Failed at any hop. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX with the leaf answer; X41 is absent. AO's chosen/other ratio is ~exp(0.1); AP/AQ/AR/AS/AT/AU/AV/AW/AN/AM/.../A's chosen/other ratios are ~1.0; the X41 slot at AO is not multiplied (X41 is not contacted), though normalization may rescale it. The key contrast with 0474: 0474 had the chosen Failed at AN (the fortieth choice) in a forty-eighth-choice nominal chain, so the chain stopped at AN with no answer. Here the non-chosen X41 is dead at AO (the forty-first choice) in a forty-ninth-choice nominal chain, so the chosen AP path is live, AX answers, and the response is A..AX with no Failed and no X41 contribution. The dead non-chosen leaves the live chosen path and the answer intact. This would prove the dead non-chosen classification at AO (the forty-first choice), the live chosen path unaffected, no Failed observation, the full A..AX contribution sequence with the leaf answer, X41 absent, AO's chosen/other ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AO (0474's chosen Failure is at AN, the fortieth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AO (a 41st-position chosen Failure would be a different case).
- Assertions: keep the A..AW Arc<Mutex<Engine>> clones outside serve_on, plus the AX engine. X41 is a dead address, not an engine; there is no X41 clone. Snapshot the A..AW pre-forward pads; after send returns, read A..AW; then abort. Do not abort before the reads. AO..AW are live forwarders; AX is the live leaf. X41 is never contacted. If the test keeps any X41-related artifact, it should be a dead address only; do not start an engine at X41. The first two slots at A..AW are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AW (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The chosen-path ratios are ~exp(0.1) at AO and ~1.0 upstream; the X41 slot at AO is not multiplied, but normalization may rescale it; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO/AP/AQ/AR/AS/AT/AU/AV/AW/AX, the answer is the leaf answer, and X41 is absent. If the sequence includes X41, the pad/fixed source chose the dead non-chosen or the test did not isolate the intended non-chosen; the case is invalid. If AO's chosen/other ratio is not ~exp(0.1), AO chose X41 or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, an upstream observed Failed or Answered unexpectedly, which would mean the dead non-chosen was chosen or the path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response is A..AX (50 hops), so a client timeout should comfortably exceed 50 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AO's chosen AP is live and chosen over dead X41, X41 is not contacted, no Failed occurs at any hop, the response is A..AX with the leaf answer, X41 is absent, AO's chosen/other is ~exp(0.1), and the upstream ~1.0. It would not prove a middle Failed at AO (0474's chosen Failure is at AN, the fortieth choice), the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead chosen node at AO (a 41st-position chosen Failure would be a different case). It would not replace 0436/0437/0443–0474 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0474 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473 dead non-chosen cases (Proposed), and the absence of a dead non-chosen at AO in a forty-ninth-choice chain; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the forty-ninth-choice topology, the fixed-source/expected-route control, the fifty-engine snapshot/read-after-response pattern (plus the dead X41 address with no clone), the dead non-chosen at AO, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the X41 slot not being multiplied (normalization may rescale it), the expected-route computation, AP..AX and AN..AO choosing the chosen path and AO choosing AP (live) over X41 (dead), AO..A observing Forwarded (1.0) with no Failed, the response being A..AX with the leaf answer and X41 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a dead non-chosen at AO only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0474: no source head moved; 0475 documents the
forty-ninth-choice chain with a dead non-chosen at AO and a live
chosen AP, extending 0474 from a middle Failed at AN (the
fortieth choice) in a forty-eighth-choice chain to a dead
non-chosen at AO (the forty-first choice) in a forty-ninth-choice
chain, the non-chosen branch named by 0474's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -2045`, exit 1 by design.

## Next investigation

Named next file/symbol: a fiftieth-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The forty-ninth-choice dead non-chosen design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -2045

## 2026-12-07 — finding 0476: fiftieth-choice chain with a middle Failed at AO

Fetch: all six source branches were fetched successfully this invocation; no
source head moved: open-agent-graph `fb54e431332a030a566099c76fb2558084765422`,
oag-mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`, oag-listend
`b87dcac9a3c9e0059d90e698e2ec40fb2769ec41`, oag-collisions
`b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b`, oag-imagination
`73fadb3ccdc6249fb21d0410e1b5a794be70fe40`, and data-roads
`b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e`.

Finding 0476 adds
`findings/0476-50th-choice-middle-failed-at-ao-test.md` and records the
fiftieth-choice chain with a middle Failed at AO and a live non-chosen X41,
extending 0475 from a dead non-chosen at AO (the forty-first choice) in a
forty-ninth-choice chain to a middle Failed at AO (the forty-first choice) in a
fiftieth-choice chain, the chosen-Failure branch named by 0475's next
investigation:

- The topology: a fiftieth-choice nominal chain A->B->C->D->E->F->G->H->I->J->K->L->M->N->O->P->Q->R->S->T->U->V->W->X->Y->Z->AA->AB->AC->AD->AE->AF->AG->AH->AI->AJ->AK->AL->AM->AN->AO->AP->AQ->AR->AS->AT->AU->AV->AW->AX->AY, with AY the leaf and X1–X50 non-chosen answerers. AO (the forty-first choice) has neighbors AP (chosen dead) and X41 (live non-chosen); AO's pad favors AP, not X41. AO's connect to AP fails, so AO observes Failed on AP, applies exp(-0.1) to AP's slot, and writes the local A..AO request back unanswered. AN observes AO Forwarded (1.0, not Failed); AM observes AN Forwarded; AL observes AM Forwarded; AK observes AL Forwarded; AJ observes AK Forwarded; AI observes AJ Forwarded; AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded. The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO with answer None; AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY are not in the contributions; X41 is not contacted. AP is a dead address, not an engine. X1–X40 and X42–X50 are non-chosen live answerers/leaves as applicable; X41 is AO's live non-chosen, not contacted; AP is a dead address, not an engine; X42–X50 are nominal on AP, which is not started. The pads at A..AO are independent 32-slot pads, first two routing, the rest normalization padding. The test keeps the A..AO Arc<Mutex<Engine>> clones outside serve_on, snapshots the A..AO pre-forward pads, sends one request, reads the pads after send returns, then aborts. AP is a dead address, not an engine; there is no AP clone. X41 is a live non-chosen answerer; if the test keeps an X41 clone outside, it can assert no X41 contribution and no Failed observation for X41, but the response absence is the main check. AQ/AR/AS/AT/AU/AV/AW/AX/AY are not started because AP is dead. The expected choices are computed with route from the pre-forward pads and the contribution chain values: A's seed is A's own contribution (first in the response), B's is B's own (second), ..., AN's is AN's own (thirty-ninth), and AO's is AO's own (forty-first). Fixed RandomSource values or the real source can be used; the test should not assume the first neighbor is chosen. The pads/fixed sources should be chosen/verified so the expected choices are B at A, C at B, D at C, E at D, F at E, G at F, H at G, I at H, J at I, K at J, L at K, M at L, N at M, O at N, P at O, Q at P, R at Q, S at R, T at S, U at T, V at U, W at V, X at W, Y at X, Z at Y, AA at Z, AB at AA, AC at AB, AD at AC, AE at AD, AF at AE, AG at AF, AH at AG, AI at AH, AJ at AI, AK at AJ, AL at AK, AM at AL, AN at AM, and AO at AN. If route says X41 at AO, the pad/fixed source is wrong and the case would not be a middle Failed on the chosen AP.
- Base fiftieth-choice scenarios (the 0475 forty-ninth-choice pattern extended by AX->AY): Answered A->...->AY with AY answering and X1–X50 not chosen; the last-choice Forwarded chain with AY having no neighbors/None resolver and returning NoRoute, so AY is in the response and every upstream hop is Forwarded; and the last-choice Failed chain with AY dead, so AX observes Failed on AY, penalizes AY's slot, writes the local A..AX request back, and the response stops at AX with no AY. The base chosen/other ratios are ~exp(0.1) for Answered, ~1.0 for Forwarded, and ~exp(-0.1) at the last choice for Failed with the upstream ~1.0. The base assertions are the response answer, the contribution sequence, and the absence of X1–X50 and unreachable targets. These base scenarios would prove the fiftieth nominal choices, the chosen-slot updates at A..AX, and the last-choice classification plus the upstream Forwarded no-ops; they do not close the middle Failed at AO.
- New middle Failed at AO: A chooses B, B chooses C, C chooses D, D chooses E, E chooses F, F chooses G, G chooses H, H chooses I, I chooses J, J chooses K, K chooses L, L chooses M, M chooses N, N chooses O, O chooses P, P chooses Q, Q chooses R, R chooses S, S chooses T, T chooses U, U chooses V, V chooses W, W chooses X, X chooses Y, Y chooses Z, Z chooses AA, AA chooses AB, AB chooses AC, AC chooses AD, AD chooses AE, AE chooses AF, AF chooses AG, AG chooses AH, AH chooses AI, AI chooses AJ, AJ chooses AK, AK chooses AL, AL chooses AM, AM chooses AN, AN chooses AO; AO chooses AP (dead), not X41; AP's intended AQ is not started; AQ/AR/AS/AT/AU/AV/AW/AX/AY are not reached. X1–X40 and X42–X50 are non-chosen live answerers/leaves as applicable; X41 is a live answerer but is not chosen and is not contacted. AP is a dead address, not an engine; X42–X50 are nominal on AP, which is not started. The expected choices are ... AN chooses AO, and AO chooses AP. AO's computed choice must be AP, not X41. AO's connect to AP fails, so AO observes Failed on AP and applies exp(-0.1) to AP's slot; AO writes the local A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO request back unanswered. AN observes AO Forwarded (1.0, not Failed); AM observes AN Forwarded; AL observes AM Forwarded; AK observes AL Forwarded; AJ observes AK Forwarded; AI observes AJ Forwarded; AH observes AI Forwarded; AG observes AH Forwarded; AF observes AG Forwarded; AE observes AF Forwarded; AD observes AE Forwarded; AC observes AD Forwarded; AB observes AC Forwarded; AA observes AB Forwarded; Z observes AA Forwarded; Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A observe Forwarded (1.0). (The chosen path's AN is a live forwarder to AO; it observes Forwarded, not Failed.) The response is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO with answer None; AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY are not in the contributions because AO's connect to AP failed. X41 is not contacted. AO's chosen/other ratio is ~exp(-0.1); AN/AM/AL/AK/AJ/AI/AH/AG/AF/AD/AC/AB/AA/Z/Y/X/W/V/U/T/S/R/Q/P/O/N/M/L/K/J/I/H/G/F/E/D/C/B/A's chosen/other ratios are ~1.0. The key contrast with 0475: 0475 had the dead non-chosen X41 at AO (the forty-first choice) in a forty-ninth-choice nominal chain, so the chosen AP path was live, AX answered, and the response was A..AX. Here the chosen AP is dead at AO (the forty-first choice) in a fiftieth-choice nominal chain, so the chain stops at AO with no answer; the live non-chosen X41 is not contacted and not penalized. The response stops at AO, before AP. This would prove the Failed classification at the same choice AO in a longer chain, the chosen-slot penalty at AO, the upstream Forwarded no-ops, the contribution sequence stopping at AO, and the non-chosen live X41 non-contact/non-multiplication. It would not prove a fifty-first-choice or longer chain, the convergence/recovery horizon (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or Forwarded propagation beyond the tested hops.
- Assertions: keep the A..AO Arc<Mutex<Engine>> clones outside serve_on. AP is a dead address, not an engine; there is no AP clone. Snapshot the A..AO pre-forward pads; after send returns, read A..AO; then abort. Do not abort before the reads. X41 is a live non-chosen answerer; if the test keeps an X41 clone outside, it can assert no X41 contribution and no Failed observation for X41, but the response absence is the main check. AQ/AR/AS/AT/AU/AV/AW/AX/AY are not started because AP is dead. The first two slots at A..AO are routing slots; the rest are normalization padding. Assert the chosen/other ratio and the whole-pad mean at A..AO (each chosen slot vs its non-chosen slot or padding), not the non-chosen slot's absolute pre-send value (normalization can rescale it). Use f32-relative tolerance; the code stores f32 and 0416's values are f64 derivations. The Failed ratio at AO is exp(-0.1); the Forwarded upstream ratios are ~1.0; the floor (0.01) should not bind; floor/recovery belongs to 0407. Assert the response's contribution sequence is A/B/C/D/E/F/G/H/I/J/K/L/M/N/O/P/Q/R/S/T/U/V/W/X/Y/Z/AA/AB/AC/AD/AE/AF/AG/AH/AI/AJ/AK/AL/AM/AN/AO, the answer is None, and AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY and X41 are absent. If the sequence includes AP or X41, the pad/fixed source did not choose the intended dead AP or the test did not isolate the intended non-chosen; the case is invalid. If AO's chosen/other ratio is not ~exp(-0.1), the dead AP was not the chosen neighbor or the pad logic differs from the inspected source; stop and re-check the source, not the test's arithmetic. The upstream ~1.0 ratios should hold; if an upstream ratio is not ~1.0, the upstream observed Failed instead of Forwarded, which would mean the failure path differs from the inspected source. The existing 50ms sleep is not a readiness barrier; the source has no readiness API in the inspected path; note the flakiness risk. The response stops at AO (41 hops), so a client timeout should comfortably exceed 41 hops; the current UPSTREAM_TIMEOUT is 30s per connection/hop, not an overall request deadline. The source has no overall request deadline in the inspected path. The test would prove AO chooses dead AP over live X41, AP is not contacted successfully and receives a Failed observation, X41 is not contacted and receives no Failed observation, AN..A observe Forwarded (1.0), the response is A..AO with no answer, AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY and X41 are absent, and AO's chosen/other ratio is ~exp(-0.1) with the upstream ~1.0. It would not prove a fifty-first-choice or longer chain, convergence/recovery (0407), pad persistence, the client policy (0417/0419/0422/0424/0426), or a dead non-chosen at AO (0475 covers the dead non-chosen at AO in a forty-ninth-choice chain; a dead non-chosen at AO in a fiftieth-choice chain would be a different case). It would not replace 0436/0437/0443–0475 or 0439–0442.
- Labels: Implemented for the per-node route/handle/observe_hop order, the forward_and_observe classification and relay (socket.rs:617-654), the 0415 single-dead-neighbor test (socket.rs:798-837), the 0436/0437/0443–0475 middle-Failed pattern (Proposed, not current source tests), the 0439–0442/0451/0452/0454/0463/0465/0467/0469/0471/0473/0475 dead non-chosen cases (Proposed), and the absence of a fiftieth-choice middle Failed at AO with a live non-chosen; the 0420–0437 chain/cycle designs are Proposed, not current source tests. Documented intent for the route/observe_hop/forward_and_observe comments about weighted preference, the floor/exploration guarantee, and the carrier being the only learning signal. Proposed for the fiftieth-choice topology, the fixed-source/expected-route control, the forty-one-engine snapshot/read-after-response pattern (plus an optional X41 clone to assert non-contact), the middle Failed at AO, and the assertions (none present in the source repo; the source repo is not modified). Inferred for the f32 tolerance and exact stored last-bit differences, fixed-source reproducibility, the non-chosen X41 slot not being multiplied (normalization may rescale it), the expected-route computation, AN..AO choosing the chosen path and AO choosing AP (dead) over X41, AO observing Failed on AP and AN..A observing Forwarded, the response being A..AO with no answer and AP/AQ/AR/AS/AT/AU/AV/AW/AX/AY and X41 absent, and determinism with fixed sources. Unknown for whether to add the test, the exact pads/fixed sources, whether to assert only the first two slots or all 32, whether to use a middle Failed at AO only or at multiple positions, and whether the source repo should adopt the pattern. No test/engine/server/client/database was run.

Change since 0475: no source head moved; 0476 documents the
fiftieth-choice chain with a middle Failed at AO and a live
non-chosen X41, extending 0475 from a dead non-chosen at AO (the
forty-first choice) in a forty-ninth-choice chain to a middle
Failed at AO (the forty-first choice) in a fiftieth-choice chain,
the chosen-Failure branch named by 0475's next investigation. It
does not supersede 0413/0416/0418/0420/0421/0422/0423/0424/0425/
0426/0427/0428/0429/0430/0431/0432/0433/0434/0435/0436/0437/0438/
0439/0440/0441/0442/0443/0444/0445/0446/0447/0448/0449/0450/0451/
0452/0453/0454/0455/0456/0457/0458/0459/0460/0461/0462/0463/0464/
0465/0466/0467/0468/0469/0470/0471/0472/0473/0474/0475. The source repository is not modified; no
test/engine/server/client/database was run. The `goal-check.sh` run after this journal entry was `SCORE: -2064`, exit 1 by design.

## Next investigation

Named next file/symbol: a fifty-first-choice or longer chain with pruning at another position, a middle-choice classification at another position, a dead non-chosen neighbor at another position, or a client-policy implementation if the source team adopts the proposed 0426 harness, using `Engine::route`/`Engine::handle`/`Engine::observe_hop` and `socket::forward_and_observe` for the chain/classification cases and the test-only `decide`/`Action`/stub transport for the policy case. The fiftieth-choice middle Failed design is closed as documentation; the next mechanism is a longer chain, another classification at another position, or an adopted client-policy implementation.

SCORE: -2064
