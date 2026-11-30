# 0312 — Onion layers use derived X25519 and ChaCha20-Poly1305

Claim `B-0312`: at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`oag_mesh::onion` builds one encrypted layer per relay. Each relay's X25519 key
is derived from its existing Ed25519 identity, and each layer carries an
ephemeral public key, nonce, and ciphertext from which the relay derives a
BLAKE3 key and decrypts with ChaCha20-Poly1305.

## Order of behavior

1. `x25519_static_secret` uses the Ed25519 signing scalar; `x25519_public_key`
   uses the Montgomery u-coordinate of the verifying key. No separate key
   directory is needed.
2. `wrap_layer` generates a fresh X25519 ephemeral secret, computes a shared
   secret with the relay's static key, derives a 32-byte key as
   `BLAKE3("OAG-MESH:ONION:v1:" || shared_secret)`, and encrypts the inner JSON
   with a random 12-byte ChaCha20-Poly1305 nonce and no AAD.
3. `OnionPayload` is either another `OnionLayer` or the final anonymous event
   submission. `OnionInner` pairs that payload with `next_hop`.
4. `build_onion` requires a non-empty path and one key per path entry. It
   starts with the final submission and target, then wraps in reverse path
   order. Each new layer's `next_hop` becomes the relay whose address is being
   wrapped, and the returned outermost layer goes to the guard.
5. `peel_layer` decodes the ephemeral key and nonce, derives the shared secret
   with the relay's own identity, decrypts, and deserializes `OnionInner`.
6. Decryption failure, bad lengths, invalid hex, or invalid JSON are errors;
   they do not yield a partial next hop.

## What is durable, rejected, and left behind

Durable: nothing in `onion.rs`; layers are in transit, and a relay forwards and
forgets after peeling. The next hop and payload exist only inside the decrypted
layer.

Rejected: empty paths, path/key length mismatch, malformed hex or lengths,
key derivation/encryption/decryption failures, and JSON errors. A failed peel
gives the relay no address to forward to.

This is neither traffic-analysis resistance nor a hidden path: the source says
timing/volume correlation and relay addresses remain visible, and a global
adversary controlling enough relays is outside the guarantee. No onion was
built or peeled.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0312a | Implemented identity-derived X25519 keys | `crates/oag-mesh/src/onion.rs:1-12`, `76-85` |
| B-0312b | Implemented layer key/nonce/encryption | `crates/oag-mesh/src/onion.rs:27-29`, `87-127` |
| B-0312c | Implemented payload and inner shapes | `crates/oag-mesh/src/onion.rs:49-74` |
| B-0312d | Implemented build and peel order | `crates/oag-mesh/src/onion.rs:129-177` |
| B-0312e | Unchanged since explained commit | `git diff 9f5d89e9..45f9fa8a -- crates/oag-mesh/src/onion.rs` |

All source locations are at mesh `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`.
Verification: source inspection via `git show` and a scoped diff. No layer was
created or decrypted.

## Change since the previously explained commit

`onion.rs` is unchanged between
`9f5d89e9fcf944dc16eff61f17543e83fc6ad20c` and
`45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`. Finding 0161 describes the HTTP
endpoint and rate limit; this finding records the layer construction and
cryptographic bindings.

## Next investigation

Trace `oag_mesh::node::MeshNodeAdapter` at the current head: how the base peer
directory is read, what bridge declarations are emitted, and what remains a
declared connection rather than shared state.
