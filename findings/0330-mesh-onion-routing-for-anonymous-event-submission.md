# 0330 — Mesh onion routing for anonymous-event submission

Claim `OAG-MESH-ONION-001`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
anonymous-event submission is wrapped in an onion of per-relay ChaCha20-Poly1305
layers, one per relay in the caller-supplied path, so no single relay learns both
the reporter and the final target.

## Why it matters

A plain HTTP POST to a relay reveals the submitting connection's source IP to
whoever receives it, exactly as the `transport.rs` module doc says. The onion
forces every relay to peel only its own layer, so a relay sees only the next
relay's address and an inner payload it cannot decrypt. This is a structural
separation, not a secrecy property: the doc comments explicitly say an observer
who can see traffic entering and leaving the mesh can still correlate timing and
volume, and that relay addresses are not hidden from the network.

## What changed since the explained commit

`oag-mesh` explained commit `9f5d89e9fcf944dc16eff61f17543e83fc6ad20c` had no
onion routing at all. Commit `286c5a6` (in the `45f9fa8` tip set) adds a new
`crates/oag-mesh/src/onion.rs` module, plus related changes in
`crates/oag-mesh/src/transport.rs` (`ONION_RATE_LIMIT_CAPACITY`,
`ONION_RATE_LIMIT_PER_SEC`, the `AnonymousEventSubmission` wire shape, and the
`POST /oag-mesh/v1/anonymous-event` handler) and `dispatch.rs`
(persistence for the responder dispatch subscription registry and inbox). This
finding covers the onion module itself.

## The mechanism

### Types

- `OnionLayer` — one layer as it travels between relays. It carries an
  ephemeral X25519 public key (hex string), a 12-byte ChaCha20-Poly1305 nonce
  (hex string), and the ciphertext (hex string).
- `OnionInner` — what a relay recovers after peeling: `next_hop` (the next
  relay's address, or the target's) and `payload` (another layer, or the final
  submission).
- `OnionPayload` — an enum with two variants tagged by serde:
  - `Layer(Box<OnionLayer>)` — a relay-layer that still must be wrapped.
  - `Submission { event: AnonymousEvent, pow: ProofOfWork }` — the final
    anonymous-event submission.

### Key derivation

Each relay's X25519 static secret is derived from its Ed25519 identity:
`StaticSecret::from(identity.signing_key().to_scalar_bytes())`. The X25519
public key is the Montgomery u-coordinate of the Ed25519 verifying key:
`PublicKey::from(identity.verifying_key().to_montgomery().to_bytes())`.

Sharing a layer is built with `derive_key`, which hashes `b"OAG-MESH:ONION:v1:"`
concatenated with the shared secret (from `ephemeral.diffie_hellman(remote)`) to
32 bytes. The shared secret is never persisted; it exists only for the
encryption/decryption of that one layer.

### Building the onion at the reporter (guard)

`build_onion(path, target, event, pow, relay_keys)` walks the path **in reverse**,
wrapping the innermost payload first:

1. Start with `OnionPayload::Submission { event, pow }` and `next_hop = target`.
2. For each relay from last to first: create an `OnionInner { next_hop, payload }`,
   serialize it to JSON bytes, wrap it with `wrap_layer(relay_public, &inner_bytes)`,
   and set that layer as the new `payload`. `next_hop` becomes the current
   relay's address.
3. Return the outermost `OnionLayer`.

So a two-relay path `[relay-1, relay-2]` with target `T` yields: the outermost
layer is wrapped by `relay-1` (the first hop), and its inner payload is
wrapped by `relay-2` (the exit relay).

### Peeling a layer at a relay

`peel_layer(layer, identity)`:

1. Decode the hex fields (ephemeral public key, nonce, ciphertext).
2. Derive the shared secret with `x25519_static_secret(identity).diffie_hellman(&ephemeral_public)`.
3. Derive the same key with `derive_key(shared.as_bytes())`.
4. Decrypt the AEAD ciphertext with ChaCha20-Poly1305 (no AAD).
5. Deserialize the `OnionInner` JSON and return `next_hop` plus the inner payload.

If the key derivation fails, or the ciphertext decryption fails (wrong identity,
truncated ciphertext, malformed hex), the error is `KeyDerivation` or `Decrypt`
respectively. The tests show that a wrong identity cannot peel a layer
(`an_wrong_identity_cannot_peel_the_layer`), and a malformed layer is rejected
at every field (bad hex, wrong nonce length, truncated ciphertext).

### Guarded submission path

The guard that receives the outermost layer:

1. Verifies the caller's key and proof-of-work.
2. Calls `build_onion` (or receives a pre-built onion from elsewhere).
3. Sends it to the first relay in `path`.
4. The first relay peels its layer, sees an `OnionPayload::Layer`, and forwards
   the inner layer to the next hop (the second relay).
5. The second relay peels, sees `OnionPayload::Submission`, and delivers the
   anonymous event to the `AnonymousEventLog`.

So a three-relay path requires three sequential peel+forward operations, each
decrypting only one layer.

## State and failure boundaries

- A failed relay peel leaves no partial state on the relay; the AEAD tag is
  checked before the inner payload is ever parsed.
- The guard does not buffer or retry on a missing relay; the reporter is the
  originator and controls retry semantics.
- `build_onion` rejects an empty path and a mismatched key list size.
- The channel between relays is plaintext HTTP (the wire protocol is `transport.rs`),
  so an on-path observer can correlate timing and volume.

## Evidence

Source: `crates/oag-mesh/src/onion.rs` at `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Relevant lines shown:

- Key derivation: `derive_key` hashes `ONION_KEY_DOMAIN` plus the shared secret.
- Layer construction: `wrap_layer` generates a fresh ephemeral X25519 key, diffs
  it with the relay public key, derives the layer key, and encrypts the inner
  payload.
- Onion building: `build_onion` walks `relay_keys.iter().zip(path.iter()).rev()`,
  wrapping innermost first.
- Peeling: `peel_layer` derives the static secret from `identity`, diffs it with
  the ephemeral public key, derives the key, and decrypts.

Unit tests in the same file (`onion.rs`) round-trip a two-relay onion,
rejects an empty path, rejects a mismatched key count, rejects bad hex,
wrong nonce length, and truncated ciphertext, and assert that a wrong identity
cannot peel the layer.

## Bearing on the original claim

The claim that unknown `corroboration_nonce` values are rejected is replaced by
the new onion routing, which protects the reporter's identity differently: the
relay sees only the next hop, not the reporter's IP (the relay connection is
plain HTTP from the reporter's own perspective). This does not close the
traffic-analysis gap; the module doc says so explicitly.

## Open items

- No default path of relays exists in this code: the reporter must supply the
  `path` and `relay_keys` explicitly.
- The relay-side HTTP endpoint (`POST /oag-mesh/v1/anonymous-event`) is rate
  limited by a token bucket (`ONION_RATE_LIMIT_CAPACITY` = 16 tokens, 0.5/s) to
  prevent the exit relay from being used as an unconstrained proxy for pushing
  anonymous events at arbitrary targets.
- `dispatch.rs` extension persists the responder dispatch subscription registry
  and inbox, but that is a separate mechanism from the onion layer itself.
