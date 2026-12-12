---
id: decision-2026-12-12-setup-profile-brief-filed
title: "Decision Log — setup-profile Primer Brief Filed"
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
  - "[[sp-setup-profile]]"
  - "[[db-copilot-engine-runtime-design]]"
---

# Decision Log — 2026-12-12 — setup-profile Primer Brief Filed

**What was decided:** file `sp-setup-profile` in `backlog-skill-starters/`. Nothing is built yet.
**By whom:** the agent, on the operator's instruction ("let's file").
**Close call resolved:** who picks the memory fields. Operator chose *declared floor, open
ceiling*: HUBs list required keys from one shared registry; other memory is usable only as a
labeled assumption, and enters a commit packet only if the user confirms it at the checkpoint.
The orchestrator picking freely was rejected because memory has no audit trail, so required
values must trace to a declared key.
**Non-obvious calls:**
- One global registry inside the skill text; HUBs reference keys only.
- Prefix plus month stamp encoding (`flow-profile · key: value (set YYYY-MM)`): memory is free
  text, so the convention is the schema.
- The run never blocks on setup; missing required fields are asked inline once.
- One HUB runtime block shared with T1 and T4, rather than three separate declarations.
**Next:** four tenant tests in the brief, then build on the operator's go-ahead.
