# Review — Skills (STAGED FOR THE HUMAN GATE)

Finished builds awaiting quick human review and promotion. When the
skill-foundry completes a spec and its agent-side pre-checks, it
moves the skill folder (`<skill-slug>/SKILL.md`) here from
`../backlog-skill-starters/` — at `truth-level: to-review`, never higher.
Staging here is the one queue move the foundry makes itself: it says "built,
pre-checked, ready for your review," so the operator finds review-ready work
without digging through the backlog. The primer brief (`sp-<slug>.md`) stays
in the backlog as the intake record.

Everything leaves this folder by a human hand, one of two ways:

- **Promoted** — the operator confirms the five-point review gate
  (`../foundry-spec.md` §4, including the live test on the target engine), stamps
  `truth-level: verified`, records the review evidence as a decision-log entry
  per `methodology/governance-and-audit.md` §4, and moves the skill to
  `../../produced-skills/`.
- **Returned** — back to `../backlog-skill-starters/` with findings for rework
  (or dropped, with a logged reason).

The foundry never moves anything *out* of this folder.

## Staged now

All at `truth-level: to-review`. Each `SKILL.md` frontmatter is authoritative; this list is a pointer.

| Skill | Version | Demanded by | Primer brief |
|---|---|---|---|
| [`m365-accomplishments-gatherer`](m365-accomplishments-gatherer/SKILL.md) | 1.1 | `accomplishments-digest` Stage 4 | `sp-m365-accomplishments-gatherer` |
| [`servicenow-accomplishments-gatherer`](servicenow-accomplishments-gatherer/SKILL.md) | 1.2 | `accomplishments-digest` Stage 5 | `sp-servicenow-accomplishments-gatherer` |
| [`accomplishments-correlator`](accomplishments-correlator/SKILL.md) | 1.1 | `accomplishments-digest` Stage 6 | `sp-accomplishments-correlator` |
| [`executive-slide-drafter`](executive-slide-drafter/SKILL.md) | 1.1 | `executive-slide-digest` Stage 3 | `sp-executive-slide-drafter` |
| [`comms-context-linker`](comms-context-linker/SKILL.md) | 1.0 | `comms-builder` Stage 2 (also standalone) | `sp-comms-context-linker` |
| [`audience-mapper`](audience-mapper/SKILL.md) | 1.0 | `comms-builder` Stage 3 (also standalone) | `sp-audience-mapper` |
| [`comms-plan-builder`](comms-plan-builder/SKILL.md) | 1.0 | `comms-builder` Stage 4 (also standalone) | `sp-comms-plan-builder` |
| [`comms-drafter`](comms-drafter/SKILL.md) | 1.1 | `comms-builder` Stage 5 (also standalone; reads operator templates by file name) | `sp-comms-drafter` |
| [`deck-stylizer`](deck-stylizer/SKILL.md) | 1.0 | `executive-slide-digest` Stage 5 and `comms-builder` Stage 6 (shared; styles from the design-system binding and brand kit) | `sp-deck-stylizer` |
| [`html-page-renderer`](html-page-renderer/SKILL.md) | 1.0 | `html-page-builder` Stage 3 (fills operator `.html` templates from approved content) | `sp-html-page-renderer` |
| [`executive-slide-pptx-stylizer`](executive-slide-pptx-stylizer/SKILL.md) | 1.2 | Replaced by `deck-stylizer` (`status: replaced`); kept for the record | `sp-executive-slide-pptx-stylizer` |
| [`process-decomposition`](process-decomposition/SKILL.md) | 1.1 | `ai-refinement` Stage 01 (repetitive, procedure-driven parents) | `sp-process-decomposition` |
| [`export-log`](export-log/SKILL.md) | 1.2 | Standalone — a sanitized record of a working session against any flow or skill | `sp-export-log` |
| [`cab-change-manifest`](cab-change-manifest/SKILL.md) | 1.2 | Standalone — a change manifest for an upcoming CAB from ServiceNow | `sp-cab-change-manifest` |
| [`context-harvest`](context-harvest/SKILL.md) | 1.1 | `ai-refinement` Stage 01 step 8 (shared; other flows adopt the snapshot shape only in v1) | `sp-context-harvest` |
| [`setup-profile`](setup-profile/SKILL.md) | 1.1 | Shared — every flow's runtime block (`Profile requires` / `Profile uses`); first adopter `ai-refinement` | `sp-setup-profile` |
| [`commit-packet-check`](commit-packet-check/SKILL.md) | 1.0 | Shared — any flow with a `reference/commit-packet.md` (`ai-refinement`, `documentarian`, `comms-builder` today), before a packet is carried to the executor | `sp-commit-packet-check` |
