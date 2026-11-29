# 0251 — Gateway quorum counts successful candidates only

Claim `B-0251`: at core `fb54e431332a030a566099c76fb2558084765422`,
`aggregate_quorum` drops failed and wrong-shaped fan-out responses before it
counts agreement. `quorum_min_agree` is therefore a threshold over successful
candidates, not over configured or queried peers. NTP clusters successful
values by tolerance and returns the median of the largest cluster; HTTP groups
by exact BLAKE3 body hash and returns one response from the largest group.

## Order of behavior

1. `fanout_and_verify` takes all configured query peers when `fanout_count` is
   zero, otherwise the configured count capped by the peer count. It spawns one
   request task per selected peer and collects results in that order.
2. `aggregate_quorum` filters out `Err` results, logging each as a failed
   candidate. No retry is made inside this function.
3. For NTP it keeps only `GatewayResult::Ntp` values. For each value it builds a
   cluster of all values within `ntp_tolerance_ms` of that value and remembers
   the largest cluster; ties leave the earlier cluster in place. If that
   cluster is smaller than `min_agree`, the result is `NoQuorum`; otherwise the
   sorted cluster's median is returned.
4. For HTTP it groups successful `GatewayResult::Http` values by their
   `content_hash` string. Wrong-shaped results are ignored. If the largest
   group is smaller than `min_agree`, the result is `NoQuorum`; otherwise the
   first response in that group is returned.
5. On `NoQuorum`, no value is cached. On success the resolver computes a TTL
   and stores the result in the in-memory `GatewayCache`. A quorum-verified HTTP
   result with `no-store` or `no-cache` gets a zero TTL and is not stored.

## What is durable, rejected, and left behind

Durable only after a successful quorum: an in-memory cache entry for the
service or HTTP URL, with a protocol-derived TTL. Nothing from this function is
written to the graph. Failed fan-out responses are not cached or retried here;
they are logged and omitted from the agreement count.

Rejected: any candidate with a verification/transport error, a response of the
wrong variant for the requested service, an NTP largest cluster below the
threshold, or an HTTP largest hash group below the threshold. The counted vote
is one signed, verified response from a configured peer, not one raw upstream
answer and not one configured peer slot. A failed peer that was queried does not
count toward or against the threshold beyond reducing the pool of candidates.

For HTTP, agreement is on the BLAKE3 hash of the body. The selected result is
one member of the agreeing group, so its status and `Cache-Control` fields come
from that member rather than being independently aggregated. The source does
not compare those fields across the group in this function. No gateway request
was executed.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0251a | Implemented fan-out size and task collection | `crates/oag-api/src/gateway.rs:649-680` |
| B-0251b | Implemented filtering of failed candidates | `crates/oag-api/src/gateway.rs:727-742` |
| B-0251c | Implemented NTP clustering, tie behavior, and median | `crates/oag-api/src/gateway.rs:744-766` |
| B-0251d | Implemented HTTP hash grouping and representative choice | `crates/oag-api/src/gateway.rs:767-781` |
| B-0251e | Implemented quorum-only caching and TTL rejection | `crates/oag-api/src/gateway.rs:452-460`, `311-329`, `287-294` |
| B-0251f | Implemented error mapping to gateway status | `crates/oag-api/src/gateway.rs:184-204` |
| B-0251g | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/gateway.rs` (only `prefer_ipv4` moved to `oag-crawler`) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No fan-out,
peer query, or cache write was executed.

## Change since the previously explained commit

`aggregate_quorum` and `fanout_and_verify` are unchanged from
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` to
`fb54e431332a030a566099c76fb2558084765422`. Finding 0018's quorum summary still
holds; this finding records the exact current aggregation order, tie behavior,
and what constitutes one counted vote.

## Next investigation

Trace `oag_api::gateway::run_ntp_front_end` at the current head: the UDP wire
format it accepts, how it turns a query into `GatewayService::Ntp`, and what it
returns on timeout or resolution failure.
