# 0351 — README baseline table corrected to the current branch heads

Claim `B-0351`: the README's "Baseline inputs already explained" table listed six
commits as the "already explained" baselines. Five of those six were stale —
they are not the currently fetched branch heads.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0351a | Stale baseline | `README.md:22-31` (old table) |
| B-0351b | Current heads | `git rev-parse HEAD` per repository, after `git fetch --all --prune` |
| B-0351c | Corrective edit | `README.md:22-31` (new table) |
| B-0351d | Authoritative tracking | `specs/revisions.md` (latest == explained) |

## What changed

| Repository | Stale baseline cited by README | Current head |
| --- | --- | --- |
| open-agent-graph | `87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` | `fb54e431332a030a566099c76fb2558084765422` |
| oag-mesh | `9f5d89e9fcf944dc16eff61f17543e83fc6ad20c` | `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574` |
| oag-listend | `aad2d9b2cc763239764fa8ba11ec7e871be00e11` | `b87dcac9a3c9e0059d90e698e2ec40fb2769ec41` |
| oag-collisions | `dfc8ca95ce9641c29dec6bebe1586936b113c883` | `b19fc44d76c975f22cdd07cfa3bc2e4f60cc4c0b` |
| oag-imagination-random-data-compute | `7b7dcb8eae70b2df2fa1329fdb7b2dd928e76d29` | `73fadb3ccdc6249fb21d0410e1b5a794be70fe40` |
| data-roads | `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e` | `b5cd2f4e8618f955eb06dd1c4d3edc7234041a7e` |

## Verification

`git fetch --all --prune` on all six repositories, then `git rev-parse HEAD` for
each. The authoritative tracking table is `specs/revisions.md`; the README table
now matches it. Earlier findings 0001-0349 remain valid.

## Next investigation

Verify the "Current coverage" paragraph of README.md against findings 0001-0351
to confirm no stale claims remain, and record it as a new finding if it is not.
