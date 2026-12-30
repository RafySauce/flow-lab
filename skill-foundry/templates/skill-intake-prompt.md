---
id: skill-intake-prompt
title: "Skill Intake Prompt — From a Conversation to a Primer Brief"
type: template
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-30
updated: 2026-12-30
owner: operator
source: human+ai
data-class: public
related:
  - "[[skill-foundry-spec]]"
---

# Skill Intake Prompt — From a Conversation to a Primer Brief

A saved prompt, not a skill, so it takes no skill slot. Paste it when a
conversation turns toward "we should make a skill for this". It drafts the
brief and stops. Triage, vetting and the decision to build stay with
`skill-foundry/foundry-spec.md` §1 and the operator.

```text
Turn this conversation into a draft skill primer brief. Don't build the
skill, and don't decide whether it should be built.

1. Read skill-foundry/templates/skill-primer-brief-template.md and fill in
   every section from what was said here: purpose, triggering intent with
   near-misses, method sketch, inputs and data boundary, demand source,
   definition of done.
2. Use only what this conversation settled. Mark anything else
   [NEEDS INPUT: what is missing] and list those at the top under "Open
   decisions".
3. Read produced-skills/CONTEXT.md and skill-foundry/review-skills/CONTEXT.md.
   Name any skill that overlaps, and say in one line how this one differs.
   If it doesn't differ, say so plainly.
4. Say whether this is one capability (a skill), several stages with
   reviews between them (a flow, so it goes to the flow foundry), or a
   one-off that needs neither.
5. Say where it would run. If it would take one of the agent's eight skill
   slots, say what it would need to serve beyond one flow to earn it. A
   skill that only one stage uses can be read from the library instead.
6. If the idea came from outside material, name the source and stop there:
   it needs the intake vetting checklist first.
7. Remove names of people, employer details and anything sensitive. If the
   brief can't be written without them, say so.

Give me the brief as Markdown, then the open decisions as a short list.
```
