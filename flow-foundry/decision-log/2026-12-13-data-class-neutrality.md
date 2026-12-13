---
id: decision-2026-12-13-data-class-neutrality
title: "Decision Log — flow-lab Made Neutral to Data-Classification Schemes (Method Layer)"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: verified
created: 2026-12-13
updated: 2026-12-13
owner: operator
source: human+ai
data-class: public
related:
  - "[[provenance-spec]]"
  - "[[governance-and-audit]]"
  - "[[classification-binding-template]]"
---

# Decision Log — 2026-12-13 — Data-Classification Neutrality (Method Layer)

**Raised by:** the operator, widening audit finding Medium 9 (context-harvest
carried `data-class: internal`): the repo must not assume it knows the data
classes; the operator provides the source.

**Decision:** option 2 of four (roles plus an operator-supplied binding).
Stages, HUBs, and skills declare a data-handling role (`publishable`,
`ceiling`, `above-ceiling`, `inherits`) and never a class name. The
operator's classification binding, kept in tenancy and located through the
agent's own configuration, maps roles to real classes per engine. Rejected:
labelling the four names as examples (still asserts them), deferring
everything to the matrix (loses per-stage risk), shipping preset schemes
(still assumes, adds upkeep).

**Sub-calls:**
- `data-class: public` stays on every repo file, redefined as a publication
  label for this copy; no 350-file rename.
- The binding location goes in the agent's configuration, as the operator
  chose, so setup-profile gets no new key.
- setup-profile's invented "light internal" becomes the Copilot-memory
  ceiling from the binding.
- With no binding found, every source is treated as above-ceiling until the
  operator confirms it, and the run records `scheme: not bound`.
- provenance-spec and governance-and-audit drop to `to-review` for the
  operator's re-gate (schema and guardrail change).

**This PR (method layer):** provenance-spec 1.3, governance-and-audit 1.4,
new classification-binding-template, five templates, START-HERE 1.4,
AGENTS.md rows, setup-profile 1.1, context-harvest 1.1.

**Next (sweep PR):** the handling-role rewrite of 55 stage contracts, 8 HUBs,
ai-refinement WR-03, about 45 skills, and the packet and handoff templates.
