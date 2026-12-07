# 0374 — Actor declaration, the local proof, key-derived ids, and the presence-based `identity_assurance` signal

Claim `B-0374`: the actor signing-key proof is a **local,
declaration-time** check in `GraphService::declare_actor`, not a field
of the `ACTOR_DECLARE` event. The service verifies an optional
Ed25519 `PublicKeyProof` over the exact
`{actor_type, name, identity_uri}`, then commits an
`ActorDeclare` event carrying only the actor type, name, optional
32-byte public-key hex, and optional identity URI. The projector
derives a deterministic `ActorId` from the public-key hex (or the
event id when there is no key), inserts the actor with
`INSERT OR IGNORE`, and returns `ActorDeclared`; it does not verify
or store a proof. The `identity_assurance` signal is computed at
read time from the actor row's presence of `public_key` and
`identity_uri` (1.0 / 0.7 / 0.3 / 0.0), then averaged across the
edge's distinct active actors. It is therefore a **presence** score:
a locally proof-verified actor and a remotely origin-asserted actor
with the same public key/identity URI get the same score. The
spec/09 proof section accurately describes the local proof and the
stable key-derived id, but the event table's "key proof" wording
conflates the service-layer proof with the event payload; the
projection/replication layer cannot distinguish a proven key from an
asserted one.

## Why it matters

A developer reading the spec may assume the actor declaration carries
a proof that peers can verify and that the assurance signal reflects
proof provenance. The code splits those concerns: the proof is an
argument to the local `declare_actor` call, consumed before commit,
and never enters the event or the actor row; the projection stores
only the public key and identity URI. The actor id is key-derived
when a key is present, so repeated declarations with the same key
dedupe, but the projector cannot tell whether the key was proven by
the declarer or merely asserted by a trusted origin. The assurance
signal is therefore useful as a ranking input (a key/URI is stronger
than neither) but not as proof of possession at the replication
boundary. The local path does enforce the proof (tampered signature,
wrong label, and wrong-key tests all reject), so the gap is the
projection/replication semantics and the documentation, not the
local check.

## Local declaration and proof

`oag-graph/src/service.rs:13-69,231-284` and
`oag-events/src/payload.rs:119-124`:

- `PublicKeyProof` is `{ public_key: [u8; 32], signature: [u8; 64] }`.
  The domain is `OAG:ACTOR_KEY_PROOF:v1:`. The signed message is
  `ActorKeyProofMessage { actor_type, name, identity_uri }`
  canonicalized; `sign_actor_key_proof` signs it with the caller's
  signing key. The private key never touches the peer; the proof is
  produced by the caller's tooling or in-process
  (`sign_actor_key_proof` for the transfer endpoint's own Peer
  actor).
- `declare_actor(actor_type, name, identity_uri, public_key_proof)`
  first enforces name <= 512 bytes and identity_uri <= 2048 bytes
  (`MAX_ACTOR_NAME_LEN`/`MAX_IDENTITY_URI_LEN`). If a proof is
  present, it parses the 32-byte public key, builds the exact
  `{actor_type, name, identity_uri}` message, canonicalizes it, and
  verifies the Ed25519 signature under the proof domain. A tampered
  signature, a proof signed for a different name/label, or a public
  key that did not produce the signature all return
  `GraphError::InvalidInput` before any commit. If no proof is
  supplied, the declaration proceeds with `public_key: None`; there
  is no implicit proof check.
- It then commits `ActorDeclarePayload { actor_type, name,
  public_key: Some(hex(public_key)) if a proof was supplied, else
  None, identity_uri }` via `commit_local_event`. The proof
  signature itself is **not** in the payload or the event; only the
  public key hex is. The event is signed by the local peer identity,
  not by the actor's Ed25519 key. The function returns
  `ProjectionOutcome::ActorDeclared { actor_id }` and unwraps it; the
  caller gets the id.
- The proof is a local, declaration-time possession check. It is
  not stored, not transmitted, and not re-verifiable by a peer from
  the event. A peer receiving the `ACTOR_DECLARE` event sees only the
  public key and the origin signature; it has no proof to check.

## Projection and deterministic actor id

`oag-events/src/projector.rs:308-349` and
`oag-core/src/ids.rs:136-139`:

- The projector parses the actor type (`ActorType::parse`; an unknown
  type returns `UnknownExtractionMethod`), decodes the optional
  public-key hex and requires exactly 32 bytes (a wrong length
  returns `BadSignatureLength`, a reused error name), and builds the
  seed: the public-key hex string if present, otherwise the event id
  hex. It computes `ActorId::derive(seed)`; `ActorId` is a BLAKE3
  hash under the `OAG:ACTOR:v1:` domain (`ids.rs:136-139`, with the
  `Hash32::derive` domain prefix at `ids.rs:15-24`). It constructs
  `Actor { id, actor_type, name, public_key, identity_uri,
  metadata: {}, created_at }` and inserts with
  `actors::insert` (`INSERT OR IGNORE`), then returns
  `ActorDeclared { actor_id }`.
- The projector does not verify a proof (there is none in the event),
  does not check whether the actor exists, and does not update an
  existing actor. A repeated declaration with the same public key
  derives the same id and the insert is ignored; the old row keeps
  its name/type/public key/identity URI/created_at, and the new
  event still commits with the same `ActorDeclared` id. A repeated
  declaration with the same public key but a different
  `actor_type`/`name`/`identity_uri` also derives the same id (the
  seed is the key hex, not the label), and the old row wins; the
  proof, if the local caller supplied one, was checked against the
  new label, but the projection does not apply the new label. The
  `same_public_key_dedups_to_the_same_actor_id` test covers the
  same-label case; a conflicting-label case is not covered by that
  test. The projector's public-key length check is the only
  structural key check; it accepts any 32 bytes. The local
  `declare_actor` additionally uses `VerifyingKey::from_bytes` and
  the proof, so it rejects an invalid key that the projector/remote
  ingest path might accept if a valid origin signed the event.
- The projector does not enforce the local name/identity-URI length
  limits; those checks are in `GraphService::declare_actor` only.
  The remote ingest/projector path accepts an oversized name or
  identity URI as long as the event signature/chain are valid and
  the actor type parses. The local-only checks are not repeated at
  the projection boundary.

## The `identity_assurance` signal

`oag-graph/src/corroboration.rs:144-157,198-203,351-363` and the
`Actor` struct (`oag-core/src/actor.rs:53-65`):

- `identity_assurance_score(actor)` is a four-tier presence score
  based only on whether `public_key` and `identity_uri` are `Some`:
  both `Some` = 1.0, public key only = 0.7, identity URI only =
  0.3, neither = 0.0. The function has no proof flag, no key
  validity check, and no provenance input; the actor row's
  `public_key`/`identity_uri` are the only inputs. The `Actor`
  struct has no `identity_assurance` field and no proof signature;
  the score is computed on demand.
- `get_edge_corroboration` computes the edge's `identity_assurance`
  as the mean of `identity_assurance_score` across the edge's
  `distinct_actors` (the distinct actors on its active assertions),
  with a missing actor row scoring 0.0; it is a mean, not a max. If
  there are no distinct actors, it is 0.0. The `EdgeCorroboration`
  struct exposes `distinct_actors` and `identity_assurance` separately
  (the mean is documented as not collapsible into one reputation
  number). The `EdgeCorroboration` is returned by
  `GraphService::get_edge_corroboration`; the human UI formats it to
  two decimals (`oag-api/src/human.rs:245,279`), the roadmap template
  displays it (`templates/roadmap.html:31`), and spec/06 documents a
  CLI/REST/MCP exposure. The `authority` PageRank is a separate
  node-level signal, not this actor score.
- The tiers match the spec/06 and docs/data-model tables (1.0 key +
  URI, 0.7 key only, 0.3 URI only, 0.0 neither), but the word
  "verified" in the spec is enforced only by the local
  `declare_actor` proof. A remote actor declaration event with a
  public key and/or identity URI is inserted by the projector without
  any proof, and the same score results. The projection/replication
  layer cannot distinguish a locally proof-verified key from an
  origin-asserted key; the actor row has no proof marker. The spec/09
  "Actor key proofs" section says a verified key raises the signal
  and gives a stable key-derived id; the local path does verify and
  derive, but the event/actor row does not carry the proof, and the
  assurance function does not check proof provenance. The
  `docs/data-model` says the key is "proven" and "the strongest input"
  to the signal; the code's signal is presence-based.
- The `identity_assurance` mean is over distinct actors on active
  assertions; an actor with a key but no URI scores 0.7, an actor
  with a URI but no key 0.3, and a bare actor 0.0. One verified
  actor cannot fully vouch for a chorus of bare actors; the mean
  reflects that (the `identity_assurance_is_the_mean_across_distinct_
  actors_not_the_max` test asserts 0.35 for a 0.0 bare admin and a
  0.7 key-only actor). The signal is a ranking input, not an
  authorization gate; it does not grant permissions by itself.

## Spec/docs distinction and local-only checks

- `spec/09-authentication-and-authorization.md:41-50` describes the
  proof: the domain-separated signature over the exact
  `{actor_type, name, identity_uri}`, no replay onto a different
  label, the private key not touching the peer, a verified key
  raising `identity_assurance`, and a stable key-derived `ActorId`
  that dedups repeat declarations. The local `declare_actor` and
  projector implement the verification, exact-label binding,
  key-derived id, and dedup. The section does not say the proof is
  stored in the event; the event table's `ACTOR_DECLARE` row
  (`spec/02-event-protocol.md:131`, `docs/event-protocol.md:113`)
  says "key proof"/"optional public-key proof," which conflates the
  service-layer proof input with the event payload. The actual
  `ActorDeclarePayload` has `public_key: Option<String>`, not a
  proof. The event carries the public key (or none), not the
  signature.
- `spec/09:47-50` says a verified key raises the assurance signal;
  the code's assurance function checks presence, not verification.
  The local path's proof is a real gate; the remote/projector path
  has no proof to gate on. The `spec/06` table's "verified key +
  identity URI" wording is accurate for a locally verified actor but
  not distinguishable from an asserted one in the actor row. The
  `docs/data-model` says the key is "proven" and the strongest input;
  the code's score tiers match presence, and the proof provenance is
  not represented.
- The local-only checks (name/URI length, `VerifyingKey::from_bytes`,
  proof verification) are in `declare_actor`; the projector checks
  only the actor type and the public-key length (32 bytes) and
  inserts. The remote ingest path inherits the projector, not the
  service's proof/length/key-validity checks. The local tests
  (`declare_actor_rejects_tampered_signature`,
  `..._proof_signed_for_a_different_label`,
  `..._public_key_that_did_not_produce_the_signature`,
  `..._oversized_name`, `..._oversized_identity_uri`) cover the
  local service; the projector/ingest path has no equivalent proof
  test because the event has no proof. This is a code-vs-replication
  distinction, not a claim that the local proof is absent.

## What is durable, rejected, and left behind

Durable:

- A locally proof-verified declaration commits the `ACTOR_DECLARE`
  event and an actor row with the public key/identity URI (or neither)
  and the key-derived or event-derived id. The proof signature is not
  stored. The actor row is a projection and is rebuilt from the
  declaration event; the rebuild replays the same key-derived id and
  `INSERT OR IGNORE`.
- A no-proof declaration with an identity URI still gets 0.3
  assurance; a key-only actor 0.7; both 1.0; neither 0.0. The score
  is recomputed from the actor row when edge corroboration is
  requested; it is not stored and does not change when the actor row
  changes unless the read recomputes it.
- A repeated declaration with the same public key commits a new
  event/origin head but the actor row is unchanged (old row wins); the
  `ActorDeclared` id is the same. A conflicting-label declaration
  with the same key also derives the same id and the old row wins;
  the new label/type/URI is not applied. A no-proof declaration gets
  an event-id-derived id and a new actor each time (unless the event
  id repeats, which it does not for a new event).

Rejected / left behind:

- The local service rejects a tampered proof, a proof for a
  different label, a public key that did not produce the signature,
  an oversized name (>512), or an oversized identity URI (>2048)
  before committing. The projector rejects an unknown actor type and
  a public-key length other than 32 bytes; it does not repeat the
  local proof/length/key-validity checks. A remote actor event with
  a syntactically valid but cryptographically invalid 32-byte public
  key and a valid origin signature can create an actor with that key
  and a high presence score; the local proof would not have accepted
  it, but the projector has no proof to check. This is `Inferred`
  from the code path; no such remote event was executed.
- A repeated conflicting-label declaration is a committed event but
  an ignored actor-row insert; the old actor data remains. The
  `ActorDeclared` outcome returns the same id, so the caller is not
  told the label was not applied. The `same_public_key_dedups` test
  uses the same label and does not cover the conflicting-label case.
- A missing actor row for a distinct actor on an edge scores 0.0 in
  the mean; the mean is not max, so one verified actor does not
  outweigh bare actors. The signal is not stored and does not
  authorize actions.

## Evidence labels

- `Implemented`: the local proof verification/domain/message/exact-
  label binding, the length checks, the commit payload (public key
  only, no proof), the projector's actor-id derivation/seed/INSERT OR
  IGNORE/return, the presence-based assurance tiers, the mean across
  distinct actors, the human/roadmap display, and the local tests
  for proof rejection and dedup. Source-level facts only; no target
  test, server, or client was run.
- `Inferred`: that a remote actor event with a syntactically valid
  but cryptographically invalid key can create a high-presence actor
  (the projector has no proof/key-validity check; not executed); that
  a conflicting-label same-key declaration commits but leaves the old
  actor row (the projector's OR IGNORE and key-derived id; not
  executed as a conflicting-label case); and that the local-only
  length/key checks are not repeated at the projection boundary (the
  code has them only in the service).
- `Unknown`: whether the spec intends the proof to be a replicated
  event field or a local declaration-time check; whether the
  assurance signal should distinguish proof provenance from key
  presence; whether a conflicting-label same-key declaration should
  update/reject rather than silently keep the old row; and whether
  the source event table/spec should be corrected (this repository
  documents the code and the mismatch).

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0374a | Proof type/domain/message, local verification/length checks, commit payload without proof, actor id derivation/projector/INSERT OR IGNORE | `oag-graph/src/service.rs:13-69,231-284`; `oag-events/src/payload.rs:119-124`; `oag-events/src/projector.rs:308-349`; `oag-core/src/ids.rs:15-24,74-139` |
| B-0374b | Presence-based assurance tiers, mean across distinct actors, missing-row 0.0, display; tests | `oag-graph/src/corroboration.rs:144-157,198-203,351-363,415-421`; `oag-graph/src/tests.rs:853-898`; `oag-api/src/human.rs:245,279`; `templates/roadmap.html:31` |
| B-0374c | Spec/09 proof section and event-table wording vs. actual payload/projector; spec/06 and data-model tier tables | `spec/09-authentication-and-authorization.md:41-50`; `spec/02-event-protocol.md:131`; `docs/event-protocol.md:113`; `spec/06-corroboration-and-authority.md:18`; `docs/data-model.md:78-95` |
| B-0374d | CLI/transfer proof usage and the bare bootstrap actor; API key path separation | `oag-cli/src/commands.rs:721-761`; `oag-cli/src/main.rs:481-521`; `oag-api/src/transfer.rs:327-329`; `oag-cli/src/serve.rs:281` |

All source locations are at `open-agent-graph`
`fb54e431332a030a566099c76fb2558084765422`. Verification: source
inspection only. No target test, server, migration, or client was run.

## Change since the previously explained commit

Finding 0373 documented the actor API-key lifecycle and the
spec/docs `ACTOR_KEY_ADD` mismatch. This finding closes the actor
signing-key declaration/proof/`identity_assurance` path: the local
proof is a service-time check, the event/actor row carry only the
public key and identity URI, the actor id is key-derived or
event-derived, the projector does not verify/store a proof and uses
INSERT OR IGNORE, the assurance signal is presence-based and averaged
across distinct actors, and the spec/09 proof section is accurate for
the local path while the event-table wording conflates the proof with
the event. No source head moved; the revision table is unchanged.

## Next investigation

Named next file/symbol: the actor identity-URI redaction path and its
interaction with `identity_assurance`/rebuild —
`oag-graph/src/redaction.rs::redact_actor_identity_uri`, the
`actor_identity_uri_redactions` projection, and whether a redacted
identity URI changes the assurance score or is recomputed from the
post-redaction actor row.
