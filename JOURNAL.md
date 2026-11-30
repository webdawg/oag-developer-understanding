## 2026-11-29 — finding 0343: mesh pull-based anti-entropy heads check

All six source branches re-fetched at 2026-11-29; heads unchanged. Compared
`oag-mesh` `45f9fa8a` with the pre-heads-check state: pull-based anti-entropy
now uses a per-store heads check to skip unchanged stores.

- Learn: heads_changed returns an array of five booleans (one per store:
  bridge_tree, claim_corroboration, membership_registry, anonymous_events,
  responder_acknowledgments). On a first pull, all are true. Otherwise, only
  stores whose content changed are fetched.
- Learn: pull_changed_stores only fetches marked stores; a failed store is
  left at its old state and retried next tick.

Next: trace the mesh pull_changed_stores anchor for all five stores.

No further mechanism to document; the revision table shows all six repositories
at their latest commits with explained == latest. The documentation is complete.