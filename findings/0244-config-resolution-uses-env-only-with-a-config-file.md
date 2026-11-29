# 0244 — Config env overrides apply only when a config file is supplied

Claim `B-0244`: at core `fb54e431332a030a566099c76fb2558084765422`,
`oag_cli::config::resolve` merges `OAG_`-prefixed environment variables over a
TOML file, but only extracts that Figment when `config_path` is `Some`. With no
config path, it returns `FileConfig::default()` and the merged environment is
never read.

## Order of behavior

1. `resolve` starts an empty Figment, merges `Toml::file(path)` when a path was
   supplied, then merges `figment::providers::Env::prefixed("OAG_").split("_")`.
2. If `config_path` is `Some`, the combined Figment is extracted into
   `FileConfig`; otherwise `FileConfig::default()` is used directly.
3. `data_dir` comes from the explicit override, then
   `file.data.directory`, then `./data`. `listen` uses the explicit override or
   `file.server.listen`.
4. It derives federation policy, IPFS pinning provider, bootstrap peers,
   identity/trust/cluster settings, search provider, crawler config, LLM
   extractor, transfer relays, gateway peers, and gateway front-end settings
   from the extracted sections.
5. `serve` always calls `to_crawler_config(false)`: a remotely triggered crawl
   cannot widen the peer's SSRF policy; only config can enable private networks.

## What is durable, rejected, and left behind

Durable: `ResolvedConfig` is process configuration, not stored state. Rejected:
invalid TOML/extraction, policy conversion errors, peer parse errors, and
provider setup failures abort startup. No config file means built-in defaults
even if `OAG_*` variables are present.

This surprising env behavior is an implemented consequence of the branch at
lines 768–772, not a documented policy claim. `resolve_crawler_config` and
`resolve_search_section` use the same Figment pattern, so one-shot commands
inherit it. No CLI command was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0244a | Implemented Figment merge and extraction branch | `crates/oag-cli/src/config.rs:755-776` |
| B-0244b | Implemented resolved field mapping | `crates/oag-cli/src/config.rs:777-815` |
| B-0244c | Implemented serve SSRF flag | `crates/oag-cli/src/config.rs:797-805` |
| B-0244d | Implemented narrower resolvers | `crates/oag-cli/src/config.rs:824-870` |
| B-0244e | Unchanged since explained commit | `git diff 87f9e8c1..fb54e431 -- crates/oag-cli/src/config.rs` (no output) |

Verification: source inspection via `git show origin/main:<path>` and a scoped
diff. No config resolution or CLI command was executed.

## Change since the previously explained commit

Config resolution is unchanged between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`. Finding 0243 records doctor's use
of this resolver; this finding records its merge rules.

## Next investigation

Re-fetch on the next invocation, then choose the largest remaining gap from
the journal and revision table.
