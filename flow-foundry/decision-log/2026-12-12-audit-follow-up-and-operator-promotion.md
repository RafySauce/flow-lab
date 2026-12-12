---
id: decision-2026-12-12-audit-follow-up-and-operator-promotion
title: "Decision Log — 2026-12-12 — Audit Follow-up and Operator Promotion"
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
  - "[[decision-2026-12-12-audit-high-fixes]]"
  - "[[source-repo-protocol]]"
---

# Decision Log — 2026-12-12 — Audit Follow-up and Operator Promotion

**What was decided:** the operator's answers to the 2026-12-12 audit's Medium and Low findings, applied in one change on top of the High fixes. **By whom:** the operator decided each item; the agent applied them.

**What it affects:**
- **Operator promotion.** Every `to-review` file in `icp-flows/`, `produced-skills/`, `methodology/`, `START-HERE.md`, the foundry specs and scaffold templates, both completed-starter queues and the decision logs moved to `verified`. The operator chose this scope ("live flows, skills, method only") on a decision card. Not promoted: `review-skills/`, `review-flowspaces/`, the backlog briefs, the primer-brief templates (new briefs still emit at `to-review`), and `ai-refinement/reference/maturity-paths.md`, which goes from `draft` to `to-review` by operator choice.
- **2.0 promotions.** `accomplishments-drafter` 2.0 and `accomplishments-docx-stylizer` 2.0 moved from `review-skills/` to `produced-skills/` and replace the 1.0 skills. Their revision briefs moved to `completed-skill-starters/`.
- **Retired and removed.** The deprecated `accomplishments-docx-finisher` flow, `repo-context-enricher` and the `ai-refinement-hybrid.md` stub are deleted, and git keeps them. The finisher's three decision logs moved to this folder with a flow prefix, so no decision log was deleted.
- **New queue.** `flow-foundry/completed-flow-starters/` mirrors the skill side. The briefs for portfolio-rationalization, statik-adoption and accomplishments-digest 2.0 moved there. `sp-servicenow-kb-commit` went back to the skill backlog, because its skill is deferred and was never built.
- **SharePoint copy.** `source-repo-protocol.md` §6 (3.2) now describes the whole-repo zip with build history deleted after unzipping, and drops the hand-kept version table. The operator chose a delete list over moving files.
- **Streamlining.** The `supporting_context_research` rule now states the rule only and points to `context-harvest` or the fallback procedure. `work-item-schemas.md` (1.12) keeps runtime content only, and its old notes moved to `ai-refinement-history.md`. Every stage title and H1 now names its flow.
- **accomplishments-digest Stage 8 (2.1, HUB 2.2).** The final document is handed over as copy-ready text or a Stage 9 `.docx`. The flow writes to no external system.
- **Smaller fixes.** These include citations, section numbers, duplicate decision-log ids (now prefixed with their flow), the "Surfaces" heading renamed to "Source-repo", AGENTS rule 0's wording, and the runtime-block "Not from the profile" lines.

**Non-obvious calls:**
- The `ai-refinement` HUB stays at 1.30. A bump would change the Jira label during the operator's tenant tests.
- `ai-refinement-history.md` is now over 36k characters. It is on the SharePoint delete list, so it doesn't reach retrieval.
- Renaming decision-log ids touches append-only files. The operator approved it as cleanup, and file contents are unchanged.

**Open:** data-classification neutrality (Medium 9) is handled in its own change. Wiring `process-decomposition` into Stage 01 and the START-HERE engine notes wait on the operator's confirmation.
