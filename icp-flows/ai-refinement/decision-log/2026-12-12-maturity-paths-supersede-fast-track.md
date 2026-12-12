---
id: decision-2026-12-12-ai-refinement-maturity-paths
title: "Decision Log — Maturity Paths Supersede Fast-Track (ai-refinement)"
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
  - "[[ai-refinement]]"
  - "[[ai-refinement-maturity-paths]]"
  - "[[decision-2026-07-03-fast-track-mode]]"
  - "[[db-copilot-engine-runtime-design]]"
  - "[[decision-2026-12-12-ai-refinement-sharepoint-ready-restructure]]"
---

# Decision Log — 2026-12-12 — Maturity Paths Supersede Fast-Track

**What was decided:** a run takes one need only as far as the maturity path
the user picks: Explore (pre-Jira placement), Scaffold (every required field
present, open questions allowed), Refine (Jira-ready), or Commit. Each path
has one checkpoint, plus the commit gate, plus a framing review for Solution
and Portfolio Epics on Refine. Fast-track mode is retired. Topic T3 of
`flow-foundry/backlog-flow-starters/db-copilot-engine-runtime-design.md`.
**By whom:** the operator decided the design points. The agent wrote the
files after the operator approved the build.

**Why:** a sanitized usage review of four Copilot runs (Oct to Dec 2026)
found stop-and-go execution from per-stage approvals, and found that every
input was fully refined by default, even when the user only needed
placement, a shell, or a breakdown.

**What it affects:**
- New `reference/maturity-paths.md` 1.0, the canonical definition.
- `HUB.md` 1.27 → 1.28: a Maturity paths section, WR-05 and WR-07 wording,
  new WR-11, footnotes ¹ to ³, Topology, Run procedure, and Known gaps.
- Stages 01 to 06: step 10a becomes the path proposal, step 12 becomes the
  intake confirm, Stage 02 adds the Explore exit and path-aware framing,
  Stages 03 and 04 add Scaffold rules and field states, Stage 05 holds the
  path checkpoint, and Stage 06 step 4a adds the scaffold label and comment.
- References: `work-item-schemas.md` 1.10, `commit-packet.md` 1.1,
  `session-continuation-handoff.md` 1.1, `confluence-instantiation-guide.md`
  1.3, `on-engine-validation-checklist.md` 1.5, and a one-sentence change in
  `ai-refinement-hybrid.md` 1.10.
- Skills: `field-refinement-cadence` 1.7, `context-elicitation` 1.8,
  `scope-dependency-mapper` 1.5, `workitem-validation` 1.5, and
  `bulk-child-creation` 1.4. Every verified file touched moves to
  `to-review`.

**Decisions and calls:**

1. **Scaffolds can be committed** as labeled shells
   (`refine-scaffolded-item`), with every required field filled. Open
   questions are allowed in scope, dependencies, and acceptance criteria, and
   a comment lists them on the new item. No aging rule.
2. **The fast-track carve-outs become named confirms.** The agent infers
   first. The due date and parent mapping are confirmed for every type. The
   stakeholder sweep and the conflict-axis annotation are confirmed for
   Feature and above, and shown as inferred lines for smaller types. This
   narrows the 2026-07-03 rule that kept all four interactive in every mode.
3. **Completeness means required fields, not word count.** Soft length
   ceilings keep small items small, and a key detail always wins.
4. **Explore can route elsewhere.** A need that is really a document goes to
   `documentarian`, or to both. The handoff happens in the same session when
   the context budget allows, and through a saved handoff file otherwise.
5. **Intake reads what's on screen first**, meaning the open Outlook thread
   or the Teams meeting summary.
6. **`jira-commit` was not edited.** It is at about 35.7k characters, at the
   SharePoint limit. Stage 06 step 4a, WR-11, and the commit packet carry the
   scaffold label and comment. Fold that rule into the skill once there is
   room. *Agent's call.*
7. **Retired, not deleted.** `2026-07-03-fast-track-mode.md` stays as
   history. This entry supersedes it.

**Open:** a tenant test of whether the agent can read the on-screen context,
a check that the executor can add the comment from the packet, and which
snapshot fields `documentarian`'s intake needs. Nothing moves to `verified`
until one end-to-end run per path, with a filled return slip.
