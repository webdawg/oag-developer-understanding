# 0250 — `gateway query` runs the front-end engine without its startup guard

Claim `B-0250`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag gateway query` builds a throwaway `AppState` and calls the same resolver a
real NTP/HTTP front end would call, with a fresh empty relay path. It does not
call `require_quorum_capable`, so this manual command can run even when too few
`query_peers` are configured for a real listener. It prints metadata only; the
HTTP body and any quorum-verified cache entry are discarded when the command
exits.

## Order of behavior

1. `--service` must be `ntp` or `http`. `http` additionally requires `--url`;
   an unknown service fails before graph or config work.
2. `open_graph(data_dir)` creates the data directory, loads/generates
   `identity.key`, and opens/migrates SQLite. `config::resolve` then builds the
   full resolved config, which can also start an embedded IPFS node if that
   provider is selected (finding 0245).
3. A fresh `AppState` is created around the graph and given only gateway query
   peers, relay peers, and gateway config. Its cache, rate limiters, crawler,
   pinning provider, and HTTP client retain `AppState::new` defaults.
4. `resolve_for_front_end` calls `resolve_gateway_query` with this peer's
   identity, configured hop budget, and an empty path. The resolver checks the
   in-memory cache first, then fans out to configured query peers and requires
   agreement, then tries direct NTP/HTTP origin resolution, then relays, and
   finally returns `CannotResolve`. A quorum result is cached in the throwaway
   state with a protocol-derived TTL.
5. For `ntp`, the CLI prints only `estimated_unix_time_ms`. For `http`, it
   prints status, BLAKE3 `content_hash`, byte size, and `cache_control`, but not
   the body. Any resolver error becomes a CLI failure.

## What is durable, rejected, and left behind

Durable: the data directory, identity file, and migrated database created by
`open_graph`; possibly IPFS state started by config resolution. The command
itself writes no graph assertion and no receipt, and its gateway cache is an
in-memory `Arc` inside the discarded `AppState`. The HTTP response body is
fetched into memory for hashing and then omitted from stdout.

Rejected: an unknown service, `http` without a URL, a config/graph failure, no
quorum when query peers are configured, blocked or failed upstream access, and
no usable origin/relay. The code comment says a real front-end listener must
refuse to start unless it has enough query peers for its quorum threshold;
`require_quorum_capable` is defined in the gateway module but is not called by
this CLI function. The manual command therefore does not enforce that structural
guard. No query, listener, or graph write was executed here.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0250a | Implemented CLI arguments and dispatch | `crates/oag-cli/src/main.rs:190-214`, `727-730` |
| B-0250b | Implemented command body and metadata output | `crates/oag-cli/src/commands.rs:141-194` |
| B-0250c | Implemented local/config side effects | `crates/oag-cli/src/commands.rs:8-13`, `161-162`; `crates/oag-cli/src/config.rs:779` |
| B-0250d | Implemented throwaway state defaults | `crates/oag-api/src/state.rs:112-151` |
| B-0250e | Implemented front-end resolver call | `crates/oag-api/src/gateway.rs:483-488` |
| B-0250f | Implemented four-step resolution precedence | `crates/oag-api/src/gateway.rs:445-481` |
| B-0250g | Implemented quorum fan-out and relay | `crates/oag-api/src/gateway.rs:618-680` |
| B-0250h | Documented listener guard and implemented guard function | `crates/oag-api/src/gateway.rs:25-29`, `490-504` |
| B-0250i | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-cli/src/commands.rs crates/oag-cli/src/main.rs` has no gateway-command hunk |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and scoped diffs. No CLI command,
gateway listener, upstream request, or peer query was run.

## Change since the previously explained commit

The gateway CLI command and `resolve_for_front_end` are unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. `gateway.rs` changed only by moving
`prefer_ipv4` into the crawler module. Earlier gateway findings therefore still
describe the resolution logic; this finding records the manual entry point's
different guard and its output boundary.

## Next investigation

Trace `oag_api::gateway::aggregate_quorum` at the current head: how NTP
tolerance and HTTP content hashes decide agreement, what `quorum_min_agree`
actually counts, and what a partial fan-out leaves behind.
