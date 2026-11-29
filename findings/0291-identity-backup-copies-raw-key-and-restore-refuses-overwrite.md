# 0291 — Identity backup copies the raw key; restore refuses overwrite

Claim `B-0291`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag identity backup` copies the raw `identity.key` file to an operator-chosen
path, creating an identity first if needed. `oag identity restore` copies a
backup into the data directory, refuses to replace an existing identity unless
`--force`, sets Unix mode `0600`, and prints the restored peer ID.

## Order of behavior

1. `identity_backup` points at `<data_dir>/identity.key`. If absent, it calls
   `open_graph`, which creates the data directory, generates an identity, and
   migrates the SQLite database.
2. It copies the source bytes with `std::fs::copy`, prints the destination, and
   warns that anyone holding the file can sign as this peer. The function does
   not set restrictive permissions on the backup destination.
3. `identity_restore` first requires the backup file to exist, then creates the
   data directory.
4. If `<data_dir>/identity.key` exists and `--force` was not passed, it refuses
   with a warning that swapping keys desynchronizes the peer ID from every
   event signed under the old key.
5. With force or no existing destination, it copies the backup over the
   destination, sets mode `0600` on Unix, loads the key with
   `PeerIdentity::load_or_generate`, and prints the resulting peer ID.
6. No database rewrite or event re-signing occurs on restore.

## What is durable, rejected, and left behind

Durable: a raw private-key file at the backup path and, on restore, at
`<data_dir>/identity.key`. Restore changes the identity used for future local
signing; previously signed events keep their old peer ID and are not repaired.

Rejected: a missing backup file, an existing destination without `--force`,
copy errors, and a backup that `PeerIdentity` cannot load. Because the copy
happens before load validation, a bad backup supplied with `--force` can leave
the invalid file at the destination after the command fails. This follows from
the statement order; no restore was executed.

Backup is local filesystem trust, like the other direct data-directory
commands. No API key or graph permission is involved. No key material was read
or copied here.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0291a | Implemented backup creation/copy/warning | `crates/oag-cli/src/commands.rs:475-488` |
| B-0291b | Implemented restore checks, copy, permissions, load | `crates/oag-cli/src/commands.rs:490-516` |
| B-0291c | Implemented CLI arguments and overwrite warning | `crates/oag-cli/src/main.rs:432-460`, `678-686` |
| B-0291d | Implemented open_graph side effects | `crates/oag-cli/src/commands.rs:8-13` |
| B-0291e | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-cli/src/commands.rs crates/oag-cli/src/main.rs` (no identity hunk) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No identity
file was read or written.

## Change since the previously explained commit

The identity backup/restore functions are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. This finding records the exact
copy/permission/overwrite order and the missing backup-directory permission
step.

## Next investigation

Trace `oag tensor show` and `oag gravity show` at the current head: what state
each command derives, what it persists, and why these are separate operator
views.
