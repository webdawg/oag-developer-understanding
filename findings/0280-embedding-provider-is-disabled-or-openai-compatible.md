# 0280 — The embedding provider is disabled or OpenAI-compatible

Claim `B-0280`: at core `fb54e431332a030a566099c76fb2558084765422`,
config resolves only two effective embedding choices: `DisabledProvider` or an
`OpenAiCompatibleProvider` built from a base URL. The latter posts one text and
a model name to `{base_url}/embeddings`, uses the first returned embedding, and
has fixed 10-second connect / 60-second total request timeouts added since the
explained commit.

## Order of behavior

1. `SearchSection::to_embedding_provider` selects `openai_compatible` only
   when the provider string matches and `embedding_base_url` is present.
   Missing base URL, the default `disabled`, and unknown names all yield
   `DisabledProvider`.
2. `DisabledProvider::embed` always returns `EmbeddingError::Disabled`;
   `recompute_embeddings` and `semantic_search` therefore fail clearly rather
   than silently returning empty results.
3. `OpenAiCompatibleProvider::embed` posts
   `{"input": text, "model": model}` to the trimmed base URL plus
   `/embeddings`, adds a bearer header only when an API key was configured, and
   requires a success status.
4. It deserializes `data[].embedding` and returns the first vector. An empty
   `data` array is `EmptyResponse`; HTTP/JSON/transport errors are typed.
5. `provider_name()` (`openai-compatible`) and `model_name()` are stored beside
   each embedding so a later model change is detectable.
6. The provider uses one request per text; batch embedding recomputation loops
   over nodes and calls it once each. No retries, dimension checks, or vector
   normalization are shown in this provider.

## What is durable, rejected, and left behind

Durable from provider use: provider/model labels and vectors stored by the
batch recompute path. The API key is used only in the request header; this
provider does not persist it.

Rejected: disabled configuration, non-success HTTP status, malformed response
body, empty data array, connect timeout, and total request timeout. A returned
vector with mismatched length or zero norm is not rejected here; cosine
similarity later gives it zero (finding 0279). No endpoint was contacted.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0280a | Implemented config selection and defaults | `crates/oag-cli/src/config.rs:80-124` |
| B-0280b | Implemented provider trait and disabled behavior | `crates/oag-embeddings/src/provider.rs:5-43` |
| B-0280c | Implemented HTTP request/response shape | `crates/oag-embeddings/src/provider.rs:45-55`, `106-143` |
| B-0280d | Implemented timeout constants and client | `crates/oag-embeddings/src/provider.rs:57-79` |
| B-0280e | Implemented provider/model metadata storage call | `crates/oag-graph/src/semantic_search.rs:66-83` |
| B-0280f | Added timeouts since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-embeddings/src/provider.rs` |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show` and a scoped diff. No embedding
request or test was run.

## Change since the previously explained commit

`OpenAiCompatibleProvider::new` previously used `reqwest::Client::new()`. The
current code builds a client with a 10-second connect timeout and a 60-second
total timeout, plus a test-only explicit-timeout constructor. Selection, wire
format, and response handling are unchanged.

## Next investigation

Trace `oag_storage::repo::node_embeddings` at the current head: stored columns,
clear/upsert ordering, vector serialization, and how stale provider/model rows
are handled.
