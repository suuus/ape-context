---
name: context-ratify
description: >-
  HUMAN RATIFICATION GATE. USE FOR: Phase 13, approve exact context, ratify ADRP
  Intent, confirm ASRP Structure. DO NOT USE FOR:
  quality review, invention, certification, commits, pushes, or execution.
  REQUIRES: passing quality. INVOKES: ask_user, profile CLIs, helper, state.
license: MIT
metadata:
  version: 0.1.1
  user-invocable: true
---

Load context, changelog, Intent, ADRP drafts/imports, ASRP drafts, and
`context_quality_review`. Validate with `adrp` and `asrp`. Only pass or
pass-with-warnings continues; dry-run writes nothing.

Present sources/standing, decision alternatives and trade-offs, imported record
acceptance, Structure ownership/interfaces/boundaries/gates/entry points/
Evidence duties, autonomy, gaps, each ADRP execution contract and its exact
ASRP gate/Evidence mappings, generated wording, CAFE(S) warnings, and the notice
that approval is not specialist certification. Ask `Approve`, `Revise`, or
`Stop`.

- **Approve:** ask review date; fingerprint context. Require explicit human
  confirmation of every proposed execution contract. Run `adrp ratify
  --confirm-execution-contract` (add `--ratifier-domain` for records with a
  `governance` block; the ratifier must be outside the proposing domain and
  `expires_at` must be set) and render
  new immutable decision versions. Create confirmed immutable ASRP versions,
  run `asrp validate`, `asrp bind-intent` only for confirmed exact pins, and
  `asrp fingerprint`. For an Intent-only change, keep existing Structure unless
  a ratified contract cannot map to existing gates/Evidence or the control
  itself changes. Reuse existing gates and Evidence requirements where they
  cover the decision; do not add a per-rule pin. Write
  `.github/context-ratification.md` only after every command succeeds. Persist
  `decision_records`, `structure_records`, and
  `context_ratification`.
- **Revise:** write nothing; route to Distill, Decisions, Structure,
  Instructions, or Quality.
- **Stop:** leave drafts inactive.

Ratification makes Intent and Structure effective. It is not `isee approve`,
which approves one execution plan whose preflight outcome is `ALWAYS_ASK` or
`UNRESOLVED`. Profile changes mark existing preflight stale. Leave the manifest
to scoped ISEE preflight when there is an actual action to govern; for declared
checks, `isee run` performs that step.

Record exact context/quality/ADRP/ASRP fingerprints, approval meaning, current
user, scope, warnings, gaps, trigger, and review date. Never invent identity or
authority. Partial ratification fails closed.
