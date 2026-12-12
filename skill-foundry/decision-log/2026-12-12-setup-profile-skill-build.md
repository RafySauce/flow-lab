---
id: decision-2026-12-12-setup-profile-skill-build
title: "Decision Log — setup-profile Skill Build"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-12
updated: 2026-12-12
owner: operator
source: human+ai
data-class: public
related:
  - "[[setup-profile]]"
  - "[[sp-setup-profile]]"
  - "[[ai-refinement]]"
---

# Decision Log — 2026-12-12 — setup-profile Skill Build

**What was decided:** build `setup-profile` from `backlog-skill-starters/sp-setup-profile.md` v0.4
and stage it in `review-skills/` at `truth-level: to-review`.
**By whom:** agent, on the operator's instruction to continue the skills buildout.
**Triage classification:** skill-primer-brief, clean path.
**Non-obvious calls:**
- `provenance-label` dropped from the registry: the `ai-refinement` runtime block derives the
  label from WR-01 and lists it under "Not from the profile," so a user-set key would only invite
  a conflict.
- The skill reads the runtime block's three lists (requires, uses, not from the profile) rather
  than a flow-specific list, so a new HUB adopts it without a skill change.
- Connector gap-fill reads activity metadata (project and space keys) only, never item content.
- The registry stays in the skill text (about 14k of the 20k limit) so it is always loaded.
**Next:** the operator's live test (fresh profile in tenant, then one end-to-end `ai-refinement`
run with a return slip) before promotion.
