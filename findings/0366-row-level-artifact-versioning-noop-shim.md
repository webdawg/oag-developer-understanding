# 0366 — Row-level artifact versioning is a no-op shim wired into every read; convert-perm is an Admin/CLI hook

Claim `B-0366`: at `open-agent-graph` `fb54e431332a030a566099c76fb2558084765422`,
`oag-storage` has a generic, pure row-level versioning shim. Every
projection row type implements `HasSchemaVersion`/`Versioned` with
`CURRENT_VERSION = 1` and an empty `MIGRATIONS` chain, so today the shim
is an honest no-op. Every `row_to_*` conversion calls
`row.migrate_to_current()` before building the domain type, so every
normal read gets current-shape data in memory without changing the
stored bytes. The explicit "convert perm" functions
(`repo::nodes/edges/assertions/evidence/actors::migrate_to_current`)
look up one row, return `MigrationOutcome::AlreadyCurrent` if the stored
version is current, otherwise apply the chain and `UPDATE ... SET
schema_version`; with empty chains they always return `AlreadyCurrent`
for an existing row and `StorageError::NotFound` for a missing id.
`GraphService::migrate_node/edge/assertion/evidence/actor` require
`Permission::Admin`, call those functions, and are direct storage
mutations outside the event log (not new signed facts). The CLI
`oag migrate <node|edge|assertion|evidence|actor> <id> --force` requires
`--force` unconditionally, even when the outcome is `AlreadyCurrent`.
Aliases/disputes/retractions/observations get only the automatic shim;
`assertion_supersessions` is excluded because its row type is dead code
with no typed read path. Rebuild replays through the projector, so rows
it produces are at the current schema version; the spec calls that a free
re-normalization as long as the projector does not need per-historical-event
handling. `UnsignedEvent::version` is permanently 1 and inert; payload
evolution uses `Option<T>`/`#[serde(default)]` until a breaking change.

## Why it matters

The versioning mechanism looks more capable than it is: it is wired into
every read and has an explicit convert-perm path, but every real row is
already at version 1 and every migration chain is empty. The shim cannot
change a row today, and the explicit convert-perm cannot either; its
value is the future hook and the guaranteed in-memory current-shape read
on every conversion. The `schema_version` columns added by the SQL
migrations are real columns defaulting to 1, but the shim is a separate
mechanism from the SQL migration runner: the SQL migrations create/alter
tables, while the shim walks an in-memory row chain and (in the explicit
path) writes the column. The Admin gating and `--force` requirement are
real, even though today they only change a no-op outcome; they matter
because the convert-perm path is a direct storage mutation that is not
event-logged and must stay operator-triggered. The `assertion_supersessions`
exclusion is a scope decision: the row type is dead code with no typed
read path, so there is nothing to attach a shim to. Rebuild is a separate
path: it replays events through the projector and does not call the
row-level shim; the spec says the result is already current-shaped as
long as the projector is current. The reserved event `version` field is
not used by this shim; it is for a future breaking payload change.

## Order of behavior

### The pure shim

`oag_storage::versioning` (`crates/oag-storage/src/versioning.rs:1-54`)
defines `HasSchemaVersion` (a row returns its stored `schema_version`),
`Versioned` (a type declares `CURRENT_VERSION` and
`MIGRATIONS: &'static [(i64, fn(Self) -> Self)]`), and
`migrate_to_version`, which walks the chain from the row's current
version to the target, returning the row unchanged when it is already
current or when no step matches the current version (it does not panic).
`Versioned::migrate_to_current` calls `migrate_to_version` with the type's
current version. `MigrationOutcome` is `AlreadyCurrent { version }` or
`Migrated { from, to }`.

The real row types implement the trait with `CURRENT_VERSION = 1` and an
empty `MIGRATIONS`:
`NodeRow`/`NodeAliasRow` in `repo/nodes.rs:10-30`, `EdgeRow` in
`repo/edges.rs:8-17`, `AssertionRow`/`EvidenceRow`/`ObservationRow`/
`DisputeRow`/`RetractionRow` in `repo/assertions.rs:11-63`, and
`ActorRow` in `repo/actors.rs:8-17`. The SQL migrations
`0012_artifact_schema_version.sql:7-10` and
`0013_remaining_artifact_schema_version.sql:1-5` add the
`schema_version` columns defaulting to 1; the shim is separate from
those SQL migrations.

### The automatic shim on every read

Each `row_to_*` conversion calls `row.migrate_to_current()` before
building the domain type. Examples: `nodes.rs:44-61` (`row_to_alias`,
`row_to_node`), `edges.rs:19-32`, `assertions.rs:69`, `:142`, `:260`,
`:280`, `:331`, and `actors.rs:19-20`. Because every `repo::*` read funnels
through these conversions, every normal read (REST, MCP, CLI, and internal
service use) gets current-shape data in memory, but the stored row and
its `schema_version` column are not changed by a read. The shim is a
true no-op today because the chain is empty; it is the "leave it as is
and use the API interface to access it" mode from spec/27.

### The explicit convert-perm path

The repo functions `repo::nodes::migrate_to_current`
(`nodes.rs:342-369`), `repo::edges::migrate_to_current`
(`edges.rs:126-151`), `repo::assertions::migrate_to_current`
(`assertions.rs:215-240`), `repo::assertions::migrate_evidence_to_current`
(`assertions.rs:242-268`), and `repo::actors::migrate_to_current`
(`actors.rs:82-105`) fetch the row by id, return
`MigrationOutcome::AlreadyCurrent { version }` if
`from >= CURRENT_VERSION`, otherwise apply `migrate_to_current`, update
the row's `schema_version`, and return `Migrated { from, to }`. A missing
id is `StorageError::NotFound`, not a silent `AlreadyCurrent`. With the
empty real chains, an existing row always returns `AlreadyCurrent`; the
`UPDATE` is unreachable for a current row. The storage test
(`oag-storage/src/tests.rs:353-381`) asserts `AlreadyCurrent { version:
1 }` for a normally inserted node, edge, assertion, evidence, and actor,
and `NotFound` for a bogus node id.

The `GraphService` methods (`oag-graph/src/redaction.rs:170-223`) are
Admin-gated: `migrate_node`, `migrate_edge`, `migrate_assertion`,
`migrate_evidence`, and `migrate_actor` call `auth.require(Permission::Admin)?`
and then the repo function. They return the `MigrationOutcome`. The
doc says this is a direct, irreversible storage mutation outside the event
log, not a new signed fact; it is not routed through `commit_event`. The
CLI `oag migrate <node|edge|assertion|evidence|actor> <id> --force`
(`oag-cli/src/commands.rs:676-719`) calls `require_migrate_force(force)?`
before opening the graph, so `--force` is required unconditionally even
when the outcome is `AlreadyCurrent`; it parses the id, calls the
Admin-gated service method, and prints the JSON outcome. The CLI has
commands for all five types; the spec/27 scope says aliases, disputes,
retractions, and observations get only the automatic shim because they
lack a pre-existing singular get-by-id to extend, and
`assertion_supersessions` is excluded because `SupersessionRow` is dead
code with no typed read path (spec/27:29-36).

### Rebuild and the reserved event version

The graph rebuild (`oag-graph/src/rebuild.rs`, documented in 0365)
replays the event log through `oag_events::projector::project`; it does
not call the row-level `migrate_to_current` shim or the explicit
convert-perm functions. Because the projector writes current-shaped rows,
the spec/27 says rebuild is already a full re-normalization to current
shape as an emergent side effect, as long as the projector does not need
per-historical-event handling to reproduce an old row. That condition is
the stated limit. The event envelope's `UnsignedEvent::version` is
`u16` and permanently 1/inert (`oag-events/src/envelope.rs:6`); spec/27
says it is the reserved hook for a future breaking payload change, while
today additive payload evolution uses `Option<T>`/`#[serde(default)]`.
The row-level shim is not that hook.

## What is durable, rejected, and left behind

Durable:

- The `schema_version` columns are real columns, default 1, added by the
  SQL migrations. The shim does not change stored rows on read. The
  explicit convert-perm path can update a row's `schema_version` only if
  the row is older than `CURRENT_VERSION`; with the empty real chains,
  it does not update any existing row. A future second shape would make
  the same code write the new version.
- The Admin-gated service methods and the CLI `--force` path are real
  entry points, but today they only report `AlreadyCurrent` for an
  existing id or `NotFound` for a missing one. The read shim is always
  active and returns current-shaped data in memory.

Rejected:

- A missing id in an explicit convert-perm call is `StorageError::NotFound`,
  not `AlreadyCurrent`. The CLI parses the id and reports an invalid-id
  error for a malformed id; the service method returns `NotFound` for a
  well-formed but absent id. A non-admin caller is rejected by
  `Permission::Admin` before the repo call. A missing `--force` is
  rejected by `require_migrate_force` before any work.
- The shim does not migrate on read; it only converts in memory. It does
  not write the stored row or update `schema_version`. The explicit
  convert-perm does not run automatically on read.
- Rebuild does not call the shim; it replays through the projector. If
  the projector itself needs per-historical-event handling, the spec's
  "free re-normalization" assumption no longer holds and Part A (versioned
  payload variants) would be needed.

Left behind / failure scenarios:

- A row with an incomplete migration chain (a current version with no
  matching step) is returned as-is by `migrate_to_version` rather than
  panicking; the explicit convert-perm would then report `Migrated` only
  if the version changed, but the chain is empty today. The shim's
  "stop rather than panic" behavior is a deliberate fail-open for a
  half-migrated row read by old code.
- The explicit convert-perm is a direct `UPDATE` outside the event log;
  it is Admin-gated and not signed. If a future real migration chain
  exists, this is the path that permanently rewrites a row; today it is
  a no-op. A failure between the in-memory migration and the `UPDATE`
  leaves the row unchanged; the `UPDATE` is a single statement.
- The `assertion_supersessions` exclusion means that table has no row-level
  shim and no explicit migrate action; the spec says its row type is dead
  code with no typed read path. If a typed read path is added later, the
  same four-line pattern applies. The `SupersessionRow` dead code is
  recorded as a scope exclusion, not as a supported migration target.
- The backup/restore side of the persistence surface is a separate gap:
  `oag backup` has one production caller (the CLI) and `backup_to` has a
  test caller; the repo has no database-restore command/function, and
  `identity_restore` restores only `identity.key`, not `oag.sqlite`.
  The backup is a `VACUUM INTO` snapshot; opening it with `open_pool` is
  how the test validates it, but that is not a repo-provided restore
  command. The next gap is that restore path.

## Evidence labels

- `Implemented`: the pure shim, the `Versioned` impls and empty chains,
  the `row_to_*` call sites, the explicit repo convert-perm functions,
  the Admin-gated service methods, the CLI `--force` path, the storage
  and graph tests, and the rebuild/re-normalization statement in the
  spec. Source-level facts only; no target test, server, migration, or
  client was run.
- `Inferred`: that the shim is currently a true no-op for every real row
  because all chains are empty (the code shows empty chains and the
  tests assert `AlreadyCurrent`); that the explicit convert-perm writes
  only the `schema_version` column in the future-migration case; and
  that the rebuild is a re-normalization as long as the projector is
  current. These follow from the code/spec; no migration was run.
- `Unknown`: whether any future second schema shape is planned, whether
  the `assertion_supersessions` dead row type will get a typed read path,
  and whether any deployment uses `oag migrate` today (the code path is
  real but the outcome is a no-op). The backup/restore path is the next
  gap.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0366a | Pure shim: `HasSchemaVersion`, `Versioned`, `migrate_to_version`, `MigrationOutcome`; empty real chains; stop rather than panic | `oag-storage/src/versioning.rs:1-54` |
| B-0366b | `Versioned` impls for all row types with `CURRENT_VERSION = 1` and empty `MIGRATIONS`; `schema_version` columns added by SQL migrations 0012/0013 | `oag-storage/src/repo/nodes.rs:10-30`, `edges.rs:8-17`, `assertions.rs:11-63`, `actors.rs:8-17`; `0012_artifact_schema_version.sql:7-10`; `0013_remaining_artifact_schema_version.sql:1-5` |
| B-0366c | Automatic shim on every `row_to_*` conversion; explicit convert-perm functions with `AlreadyCurrent`/`Migrated`/`NotFound`; Admin-gated service methods; CLI `--force`/five types; aliases/disputes/retractions/observations shim-only; supersession exclusion | `oag-storage/src/repo/nodes.rs:44-61,342-369`; `edges.rs:19-32,126-151`; `assertions.rs:69,142,215-268,280,331`; `actors.rs:19-20,82-105`; `oag-graph/src/redaction.rs:170-223`; `oag-cli/src/commands.rs:676-719`; spec/27:29-36,58-90 |
| B-0366d | Rebuild re-normalization via the projector; reserved event `version` permanently 1/inert; storage/graph tests assert `AlreadyCurrent`/Admin/NotFound | `oag-graph/src/rebuild.rs:31-82`; `oag-events/src/envelope.rs:6`; `oag-storage/src/tests.rs:353-381`; `oag-graph/src/redaction.rs:430-500`; spec/27:92-128 |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0365 covered the SQLite pool/migrations and the atomic graph
rebuild boundary, including the row-level shim's existence. This finding
covers what the shim actually does today: every `Versioned` row is at
version 1 with an empty chain, the shim is a no-op on every read, the
explicit convert-perm functions are Admin/CLI-gated no-ops for existing
rows, and rebuild re-normalizes through the projector. No source head
moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the database backup/restore path —
`crates/oag-cli/src/commands.rs:490-550` (`identity_restore`,
`backup`, and the `--pin`/pin-index behavior) and the absence of a
`restore`/replace-database command; then the projector's per-event
writes (`oag_events::projector::project`) and how each event type
populates the wiped tables.
