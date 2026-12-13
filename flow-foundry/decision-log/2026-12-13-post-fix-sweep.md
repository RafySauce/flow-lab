---
id: decision-2026-12-13-post-fix-sweep
title: "Decision Log — Post-Fix Sweep (Mechanical Corrections After PRs 78–82)"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-13
updated: 2026-12-13
owner: operator
source: human+ai
data-class: public
related:
  - "[[decision-2026-12-12-audit-follow-up-and-operator-promotion]]"
  - "[[decision-2026-12-13-data-class-sweep]]"
  - "[[source-repo-protocol]]"
---

# Decision Log — 2026-12-13 — Post-Fix Sweep

**Trigger:** a re-sweep of main after PRs 78, 80, 81 and 82. The operator
approved the mechanical fixes.

**What changed:**

- `methodology/source-repo-protocol.md` 3.3: removed the pre-3.2 Rules list
  and version table left below §6's new text, and added the ICM paper PDF
  to the SharePoint delete list.
- HUB and catalog citations re-synced to file headers after the PR 81 and 82
  patch bumps (ai-refinement, accomplishments-digest and documentarian HUBs,
  `skill-foundry/review-skills/CONTEXT.md`).
- Two class names were replaced with roles: the accomplishments-digest WR-03
  ("above internal" became "above-ceiling") and the
  `servicenow-accomplishments-gatherer` diagram node (1.2).
- One broken brief path fixed in
  `confluence-activity-history-capability-check.md` (1.1).
- The primer-brief templates now carry `data-class: public`, with the
  tenancy rule in a comment, matching `skill-spec-template.md`.

**Non-obvious call:** a citation-only sync is not a content change, so
those HUBs keep their versions. The ai-refinement HUB stays at 1.30 to keep
the provenance label stable, as in PR 78 and PR 82. The accomplishments-digest
HUB goes to 2.4 because WR-03's wording changed. Truth-levels are unchanged.
