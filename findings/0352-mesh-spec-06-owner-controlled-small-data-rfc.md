# 0352 — Mesh spec/06 "Owner-Controlled Small-Data Contributions for Cancer Research" is a proposed design, not implemented

Claim `B-0352`: at `oag-mesh` `45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574`,
`spec/06-owner-controlled-cancer-research-data-rfc.md` is a **proposed design RFC**,
not an implemented mechanism. The file opens with "Status: proposed design, not
implemented." and states that no collector, health-data vault, consent registry,
scheduled key release, or research pipeline exists in the tracked repository as a
result of this RFC. The mesh findings 0330-0349 document the implemented mesh
runtime mechanisms; this RFC is a proposed design in the same repository, parallel
to spec/07 (object history), which finding 0035 documents.

## What the RFC proposes

### Founding request

Recorded verbatim: a request to implement data collection techniques that gather
small data about environmental, lifestyle, and genetic factors for cancer — public
data mediated and vault encrypted for release at a certain date and time, with the
creators being the people the data is about, adding something about ownership.

### Ownership

For personal observations in this proposal, **the person the data is about is the
creator and owner**, even when a sensor, app, laboratory, clinician, or researcher
records the measurement. Recording, processing, hosting, paying for, or relaying
the data does not by itself transfer ownership. A technical signing key identifies
an authorization credential, not proof of biological identity or ownership.

### Three owner-selected contribution modes

1. **Public research dedication now** — an explicitly authorized, reviewed subset
   or aggregate for immediate public release; not the default.
2. **Private encrypted vault** — contributions kept encrypted with no scheduled
   public release; restricted research access requires a separate, scoped owner
   authorization.
3. **Scheduled release from the vault** — the owner authorizes a specific
   contribution/version to a specified audience, no earlier than a chosen date
   and time.

The three modes use a per-contribution policy, not an account-wide switch. Public
dedication does not transfer ownership to a platform, custodian, or researcher;
it allows copying that the protocol cannot subsequently undo.

### Vault and scheduled-release requirements

- Encrypt locally before distributing a contribution; use established authenticated
  encryption and independently generated data keys; do not design new cryptography.
- Keep keys separate from ciphertext; redundant custodians must not receive
  decryption keys merely because they store data. Health/genetic values and
  identifying consent metadata must not appear in public OAG assertions, gossip,
  URLs, or operational logs.
- Bind authorization to an exact encrypted object/version and release policy,
  including a UTC `not_before` instant, the owner's original timezone choice,
  audience, permitted scope, and policy version.
- Model at least `private`, `scheduled`, `cancelled`, and `released` states.
- Fail closed on ambiguity; do not use an untrusted relay's clock as authority to
  release a key early. Cancellation or postponement before key disclosure must
  prevent future authorized release; release retries must be idempotent.
- **A timestamp is not a cryptographic lock**; a concrete key-holder/trust model
  must be chosen and threat-modeled before implementation. No trustless
  timed-release guarantee is claimed.
- **Public release cannot reliably be recalled**; withdrawal can stop future
  distribution, not erase copies or make recipients forget.

### Research and privacy requirements

Prefer reviewed aggregates or restricted research access over publishing
individual-level health/genetic histories. Evaluate linkage and re-identification
risk across contributions. Raw genetic publication is not a default. Volunteering
data does not promise a diagnosis. Require research ethics, security, and
jurisdictional review before real collection.

### Relationship to the existing projects

- `oag-mesh` may eventually transport encrypted objects and corroborate
  provenance/availability claims across clusters. Its current push-only HTTP
  transport is not already a health-data vault, durable replication service,
  anonymous research collector, or scheduled-release system.
- `open-agent-graph` may anchor carefully minimized ownership/authorization
  assertions. Its signed append-only records are not a place to publish sensitive
  personal payloads or identifying metadata that later needs deletion.
- [Data Roads](https://github.com/webdawg/data-roads) supplies the related
  owner/custodian and access-agreement design vocabulary; its generator-as-owner
  rule is specialized here to mean the person the personal data concerns.
- The emergency-reporting RFC stays closed-schema and identity-stripped.

### Implementation gates and acceptance criteria

Before collecting real data, settle the record/consent schema, owner
authorization and recovery, key custody and release trust model, retention/deletion
policy, and research review process. Start with synthetic records and a local-only
prototype. Required tests include: no collection without opt-in, category-specific
consent, no plaintext leaks to public logs/graph/transport, explicit
public-release confirmation, no early release, cancel/postpone races and stale
jobs, object/policy-version mismatch, unauthorized audience, clock uncertainty
and timezone boundaries, retries/restarts, and owner/key unavailability.

Open decisions include the collector's repository boundary, permitted study
categories, concrete cryptographic libraries, release service availability,
joint/family rights, succession if an owner dies, and how corrections/withdrawals
propagate without publishing sensitive metadata.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0352a | Proposed design, not implemented | `oag-mesh/spec/06-owner-controlled-cancer-research-data-rfc.md:1-8` |
| B-0352b | Ownership model | `spec/06:10-26` |
| B-0352c | Three contribution modes | `spec/06:34-56` |
| B-0352d | Vault and scheduled-release requirements | `spec/06:58-86` |
| B-0352e | Relationship to OAG, mesh, Data Roads | `spec/06:94-108` |
| B-0352f | Implementation gates | `spec/06:110-130` |
| B-0352g | No finding covers this RFC | findings/ directory listing |

## Verification

`git show 45f9fa8a16f65fc4a2e2fe5238bbbc2a5e462574:spec/06-owner-controlled-cancer-research-data-rfc.md`
read in full. The RFC is a proposed design; no implementation, test, or service
exists as a result of it. The mesh runtime mechanisms are documented by findings
0330-0349; this RFC is a proposed design and should be treated as such.

## Next investigation

The mesh runtime mechanisms at 45f9fa8 are documented by findings 0330-0349. The
only proposed-design RFC in oag-mesh with no finding of its own is this one.
A documentation pass that compares spec/06 with spec/07 (finding 0035) would close
the gap consistently.
