---
id: decision-2026-12-12-context-harvest-skill-build
title: "Decision Log — context-harvest Skill Build"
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
  - "[[context-harvest]]"
  - "[[sp-context-harvest]]"
  - "[[ai-refinement]]"
  - "[[db-copilot-engine-runtime-design]]"
---

# Decision Log — 2026-12-12 — context-harvest Skill Build

**What was decided:** build `context-harvest` 1.0 from the primer brief
`backlog-skill-starters/sp-context-harvest.md`, stage it in
`review-skills/` at `truth-level: to-review`, and wire `ai-refinement`
Stage 01 step 8 (1.20 to 1.21), Stage 02 (1.11 to 1.12), and Stage 03
(1.10 to 1.11) to use it where an engine has it deployed. The HUB (1.29 to 1.30,
so the provenance label is now `refine-ai-flow-v1.30`) records the change.
The host-context step implements `reference/maturity-paths.md`, "Starting
from what is on screen." **By whom:** agent, on operator instruction to continue
the skills buildout, after the Step 0 restatement and the operator's choice
of defaults. **Triage classification:** skill-primer-brief, clean path.

## Operator decisions carried in (2026-12-12)

- Ship as one shared skill, `ai-refinement` first. Accomplishments, CAB,
  and comms adopt the snapshot shape and freshness lines only.
- Host context comes first: the open Outlook thread, or the Teams chat's
  meeting recap.
- Field coverage of the type's required fields, not word count, is the
  readiness measure. Stakeholder register and conflict axis matter most
  for Feature and above.
- Defaults: Smart Context caps at 10 items over 6 months; Deep Discovery
  at 25 items over 12 months; refresh offered when a fast source is more
  than 4 hours old.

## Build decisions (agent defaults, not yet contested)

1. **Fallback, not replacement.** `reference/supporting-context-research.md`
   stays as the full text for engines without the skill, so a chat session
   or an undeployed agent still runs Stage 01.
2. **Access levels map onto `research_confidence`.** `live` maps to
   `verified`, so Stage 05's completeness scan needs no change.
3. **Rovo runs the Atlassian subset.** No host context and no Microsoft
   365 surfaces there.
4. **No tables in the skill text,** so it reads cleanly through SharePoint
   retrieval. The spec is about 18k characters, under the 20k per-skill
   limit.

## Remaining for the operator (the human gate)

1. Confirm on the tenant that the agent can read the open Outlook item and
   the current Teams chat's recap. The skill's degrade path asks for a
   paste or link if not.
2. Live test on the Copilot agent against the review criteria, with a
   filled return slip.
3. Promotion, catalog row in `produced-skills/CONTEXT.md`, and moving the
   brief to `completed-skill-starters/` are the operator's acts.
