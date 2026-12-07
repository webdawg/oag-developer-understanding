# 0354 — Correction: findings 0348, 0349, and 0350 label other repositories' commits as “core”

Claim `B-0354`: findings 0348, 0349, and 0350 each begin “at core
`<sha>`”, but those SHAs are not in open-agent-graph. `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`
is `oag-mesh` `origin/main`; `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b` is
`oag-collisions` `origin/master`. The mechanisms, line references, and
explanations in those findings are correct for the repositories named by
their source paths. The correction is the repository label only; the
findings should be read as `oag-mesh 45f9fa8` and
`oag-collisions b19fc44`. No source behavior is changed.

## Why it matters

A finding’s provenance is its audit trail. “core” has a specific meaning in
this project (the `open-agent-graph` checkout), and these three SHAs do not
exist there. A reader who follows the citation to the wrong repository
finds no such commit and no such file. The mechanism descriptions are not
invented or misdated; only the label that identifies where they live is
wrong. The same is true of the summary lines at the end of the findings.

## Order of the correction

1. Check whether the cited SHA exists in core.
   `git cat-file -e 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574` and
   `git cat-file -e b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b` both fail in
   `/home/webdawg/DATA/CODE/rust-ai`.
2. Resolve each SHA in the repository whose remote it belongs to.
   `oag-mesh` `origin/main` is `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`
   (`fix(scripts): the recent window must not be discarded by a cargo
   horizon`). `oag-collisions` `origin/master` is
   `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b` (same commit subject in
   that repository).
3. Confirm the source paths in the findings belong to those repositories.
   `crates/oag-mesh/src/transport.rs` is mesh code; the `sync_with_all_peers`
   and `pull_and_merge` descriptions are mesh mechanisms.
   `crates/oag-collisions/src/lib.rs` is collisions code. Core has no
   `oag-collisions/src/lib.rs` path
   (`git ls-tree -r --name-only origin/main | grep ...` returns nothing),
   and core does not contain the `b19fc44` object.
4. Re-check the line numbers in the collisions file at the correct commit.
   Finding 0350’s lines 434-623 are present in
   `crates/oag-collisions/src/lib.rs` at `b19fc44`: the `CollisionIndex`
   implementation, the prefix buckets, the eviction loop, and
   `collide`/`collide_by_hamming` all appear at those lines. The mechanism
   and line references stand; only the “at core” sentences are wrong.
5. Do not rewrite findings 0348, 0349, or 0350. This correction records the
   correct attribution without altering the append-only history.

## What this does not change

- Finding 0348: the anti-entropy pull-loop ordering is a mesh mechanism at
  `45f9fa8`. The description and evidence stand; read it as `oag-mesh`.
- Finding 0349: the five-store fallback skip is a mesh mechanism at
  `45f9fa8`. The description and evidence stand; read it as `oag-mesh`.
- Finding 0350: the `CollisionIndex` mechanism is a collisions mechanism at
  `b19fc44`. The description, the evidence table, and the line references
  stand; read it as `oag-collisions`. The finding’s phrase “at core
  `b19fc44`” is the only false part.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0354a | The cited SHAs are absent from core | `git cat-file -e` in `/home/webdawg/DATA/CODE/rust-ai` for both SHAs (both fail) |
| B-0354b | `45f9fa8` is the mesh head and its subject | `git -C /home/webdawg/DATA/CODE/oag-mesh log -1 --format='%H %s' 45f9fa8...`; `git rev-parse origin/main` |
| B-0354c | `b19fc44` is the collisions head and its subject | `git -C /home/webdawg/DATA/CODE/oag-collisions log -1 --format='%H %s' b19fc44...`; `git rev-parse origin/master` |
| B-0354d | Core has no collisions source path | `git ls-tree -r --name-only origin/main` in core; no `oag-collisions/src/lib.rs` |
| B-0354e | 0350’s line numbers are correct at the collisions commit | `git show b19fc44:crates/oag-collisions/src/lib.rs` lines 434-623 |
| B-0354f | The affected claims | `findings/0348-...md:3`, `47`; `findings/0349-...md:3`, `48`; `findings/0350-...md:3`, `49` |

All source locations are at the repository heads named above. Verification: source inspection only. No target test, server, or service was run.

## Next investigation

The citation labels are corrected; no source file changes. The next
substantive gap is the `oag-brain` mechanism documented in finding 0353,
not this correction. If a future pass re-audits the mesh and collisions
findings, it should replace the “core” wording with the repository names,
but it should not alter the mechanisms or the line references.