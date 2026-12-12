---
id: ai-refinement-confluence-instantiation-guide
title: "Confluence Instantiation Guide — AI Refinement"
type: specification
artifact-version: "1.3"
status: living
truth-level: to-review
created: 2026-07-03
updated: 2026-12-12
owner: operator
source: human+ai
data-class: public
related:
  - "[[ai-refinement]]"
---

# Confluence Instantiation Guide — AI Refinement

**Status: prepared, not executed.** This guide exists because Rovo cannot yet
read the source-repo, so it runs the flow from a **published copy** — a
read-only, version-stamped Confluence page tree (`methodology/source-repo-protocol.md`
§6). The source-repo stays the single source of truth. This document is the
operator's checklist for publishing that copy and for deploying the produced
skills as live Rovo agents. No step in this guide has
been executed by any agent session; publishing to Confluence, creating Rovo
agent definitions, and granting them Jira actions are all actions this repo
cannot take on its own.

## 1. Why this is the operator's act, not an agent's

Per `AGENTS.md` rule 5 and `flow-foundry/foundry-spec.md` §5, promotion and
deployment are human-only gates. Beyond governance, the mechanics require
access this repo-editing environment does not have: a Confluence space to
write to, a Rovo agent-authoring surface, and a target Jira project to grant
actions against. Treat every checkbox below as a manual action log, not
something to script here.

## 2. Published-copy page tree (target shape)

The published copy reproduces this flowspace as follows (the `←` names the
source file each page is made from; pages are never edited in place):

```
AI Refinement (parent page — made from HUB.md; carries its artifact-version)
  ├── Stage 01 — Intake and Guardrails (01-intake-and-guardrails/CONTEXT.md)
  ├── Stage 02 — Context and Problem Framing (02-context-and-problem-framing/CONTEXT.md)
  ├── Stage 03 — Scope and Dependencies (03-scope-and-dependencies/CONTEXT.md)
  ├── Stage 04 — Field-by-Field Refinement (04-field-by-field-refinement/CONTEXT.md)
  ├── Stage 05 — Validation and Formatting (05-validation-and-formatting/CONTEXT.md)
  ├── Stage 06 — Jira Commit and Close (06-jira-commit-and-close/CONTEXT.md)
  ├── Reference
  │   ├── AI Refinement — Hybrid Definition (reference/ai-refinement-hybrid.md)
  │   ├── Work Item Schemas — Refinable Set (reference/work-item-schemas.md)
  │   ├── Platform Stakeholder Register (reference/platform-stakeholder-register.md)
  │   ├── Platform Stakeholder Register — Template (reference/platform-stakeholder-register-template.md)
  │   ├── Confluence Instantiation Guide (this page)
  │   └── On-Engine Validation Checklist (reference/on-engine-validation-checklist.md)
  └── Decision Log
      └── (one child page per icp-flows/ai-refinement/decision-log/ entry)
```

Naming rule: page title and source-repo path both derive from the artifact
`id` in each file's frontmatter. Stamp the parent page with the `HUB.md`
`artifact-version` it was made from (source-repo-protocol §6). Restore the redacted
internal policy link (`reference/ai-refinement-hybrid.md`'s responsibility
notice) at this step — it is safe only in employer tenancy.

## 3. Publish checklist (REC-01)

- [ ] Confluence space chosen and access confirmed.
- [ ] Mermaid-rendering macro installed in the target space, or the
      `HUB.md` diagram gets a "diagram: see source-repo" fallback note (per
      `flow-foundry/foundry-spec.md` §2 question 4).
- [ ] `HUB.md` → parent page, its `artifact-version` shown at the top
      (source-repo-protocol §6). Frontmatter stays literal YAML in the
      source-repo; there is no page-property mapping.
- [ ] Each stage `CONTEXT.md` → numbered child page, section headings
      preserved (Inputs / Process / Outputs / Verify / Review / Data
      boundary).
- [ ] `reference/` files → Reference child page tree, including the two new
      prep artifacts and the stakeholder-register template.
- [ ] `decision-log/` entries → Decision Log child pages, one per entry.
- [ ] Version note in source-repo-protocol §6 updated with the published
      version.
- [ ] Stamped version compared with the source `HUB.md` before any live use;
      repeat on every republish (the commit packet's version check catches a
      stale copy at run time).

## 4. Rovo agent deployment checklist (REC-02)

- [ ] Decide: five separate per-stage agents (one per produced skill, per
      each skill's `SKILL.md` spec), or a single
      orchestrating agent embedding all six stages' logic and reading stage
      contracts from the Confluence pages as its instructions. The
      drift-analysis recommendation is the orchestrating agent, for the
      "hand a document to Rovo" goal — five separate agents require the user
      to invoke each in sequence.
- [ ] If orchestrating: instructions include the trigger phrases, guardrails,
      persona contract (with `communication_style` binding), the full schema
      registry, the maturity-path selection logic
      (`maturity-paths.md`), and stage-transition logic that proceeds only on
      user confirmation at each checkpoint the path defines (respecting the
      named confirms: Stage 02 stakeholder sweep, Stage 03
      coalition/conflict-axis annotation, Stage 04 due-date confirmation,
      Stage 06 parent-mapping confirmation — none of these compress under any
      agent design).
- [ ] `jira-commit`'s agent (whichever deployment shape) is granted exactly
      its stated permitted-action set: create/update Jira issue, create Jira
      issue link, search/query Jira issues, transition Jira issue — in the
      target project only. No other skill's agent gets write actions.
- [ ] Knowledge scoping for each agent matches its `SKILL.md`'s "Knowledge
      scoping" section — the instantiated Confluence page tree only, not the
      whole space.
- [ ] Since the 2026-07-31 supporting-context research revision (Stage 01's
      research step now defaults its proposed scope to the requesting user's
      most recently created/touched Confluence spaces and Jira projects),
      the knowledge scope this agent needs is no longer a fixed,
      originally-approved list — the recency default can surface spaces or
      projects outside whatever was pre-approved at instantiation. Confirm
      with the operator whether a ceiling or allowlist on searchable spaces
      is required, or whether the existing read-only/`internal`-ceiling/
      user-confirmed-before-query controls (Stage 01's Data boundary
      section) are sufficient on their own.
- [ ] Confirm the target Jira project's board configuration actually
      supports what `jira-commit` assumes: a parent-candidate query action,
      a native (or connector) transition-issue action, and the custom fields
      the schema registry names (`type_of_work`, `work_category`,
      `question_to_answer`, `timebox` — see REC-04 / the schema-ratification
      gap in `HUB.md`'s Known gaps).

## 4a. Copilot + Microsoft Graph/OneDrive deployment checklist (new surface)

Only applies where the operator wants the OneDrive/SharePoint research
surface (Stage 01 step 8) live for a Copilot-hosted deployment. Skip this
section entirely for a Rovo-only deployment, or a Copilot deployment that
doesn't grant Graph access.

- [ ] A read-only Microsoft Graph/OneDrive connector is granted to the
      Copilot deployment — no write scope, matching the read-only access
      class the Confluence/Jira research surface already uses.
- [ ] The scope of drives/sites the connector can read is confirmed with the
      operator and matches the same recency-default, user-confirmed-before-
      query discipline as the Confluence/Jira surface — not a blanket grant
      across every drive/site the requesting user can see.
- [ ] `START-HERE.md`'s capability probe correctly detects this connector
      (present only when the host engine is Copilot) so Stage 01 step 8's
      OneDrive/SharePoint proposal fires only when the connector is actually
      live, and degrades cleanly (skip + record as a gap) otherwise.

## 5. Sequencing note

Do §3 before §4 — the Rovo agents' instructions reference Confluence page
IDs, so the page tree needs to exist first. Do §4a, if applicable, alongside
§4 — same sequencing dependency. Do the on-engine validation
checklist (`on-engine-validation-checklist.md`) after both, using the newly
deployed agents.
