---
id: comms-builder
title: "Comms Builder — Stakeholder Communications from Ask to Ready-to-Send Pack"
type: flowspace
artifact-version: "1.4"
status: living
truth-level: to-review
created: 2026-11-07
updated: 2026-12-30
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.5"
data-class: public
related:
  - "[[fp-comms-builder]]"
  - "[[executive-slide-digest]]"
  - "[[comms-context-linker]]"
  - "[[audience-mapper]]"
  - "[[comms-plan-builder]]"
  - "[[comms-drafter]]"
  - "[[deck-stylizer]]"
  - "[[comms-builder-commit-packet]]"
  - "[[commit-packet-check]]"
  - "[[design-system-binding-template]]"
---

# Comms Builder — Stakeholder Communications from Ask to Ready-to-Send Pack

This flowspace turns "we need to get communications out to <audience> about
<subject>" into a reviewed, ready-to-send pack for application owners,
technical owners, and business users. Subjects include changes to shared
services, platform changes, key projects, and CVE or incident response plans;
changes are the first use case. Stage 1 decides with the user whether the ask
is a **one-off** message or a **campaign**. A campaign adds a comms plan with
a timeline visual, a validation tracker, and implementation meeting
materials. The flow drafts and hands off; it never sends, posts, or messages
anyone. One run = one pack for one subject.

Its sibling `executive-slide-digest` reports where an initiative stands to
executives; this flow prepares people for something that is about to happen
to them. Exec status-deck asks route there. Both style decks through the
same `deck-stylizer`.

## Stage Flow Diagram

```mermaid
flowchart LR
    S1["1. Frame &amp; Triage<br/>review: heavy"]:::heavy --> S2["2. Link Source Records<br/>review: light"]:::gap
    S2 --> S3["3. Audience Design<br/>review: heavy"]:::gap
    S3 --> S4["4. Comms Plan &amp; Timeline<br/>review: light"]:::gap
    S4 --> S5["5. Draft Messages<br/>review: light"]:::gap
    S5 --> S6["6. Meeting Materials<br/>review: light"]:::gap
    S6 --> S7["7. Align &amp; Approve<br/>review: heavy"]:::heavy
    S7 --> S8["8. Publish &amp; Hand Off<br/>review: heavy"]:::heavy

    classDef heavy fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef light fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef gap fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

> Stages 2–6 carry the `gap` color: their skills (`comms-context-linker`,
> `audience-mapper`, `comms-plan-builder`, `comms-drafter`, `deck-stylizer`)
> are built and staged in `skill-foundry/review-skills/` but not promoted. The Stage table carries their real
> review intensity. Lanes (below) decide which stages a run executes; the
> diagram shows the full campaign path.

## Stage table

| # | Stage | Review intensity | Handling role | Sanctioned engines | Layer-3 |
|---|---|---|---|---|---|
| 1 | Frame & Triage | heavy | ceiling | Copilot | inline — human judgment, lane and type proposal per `reference/comms-types-and-lanes.md` |
| 2 | Link Source Records | light | ceiling (read engine) / ceiling (output) | Copilot | `comms-context-linker` (to-review, `skill-foundry/review-skills/`) |
| 3 | Audience Design | heavy | ceiling | Copilot | `audience-mapper` (to-review, `skill-foundry/review-skills/`) |
| 4 | Comms Plan & Timeline | light | ceiling | Copilot | `comms-plan-builder` (to-review, `skill-foundry/review-skills/`) |
| 5 | Draft Messages | light | ceiling | Copilot | `comms-drafter` (to-review, `skill-foundry/review-skills/`); templates per `methodology/design-system-binding-template.md` §6 |
| 6 | Meeting Materials | light | ceiling | Copilot; deck tool's assistant on the brand-kit rung | `deck-stylizer` (to-review, `skill-foundry/review-skills/`) for the deck; agenda and run-of-show inline |
| 7 | Align & Approve | heavy | ceiling | Copilot | inline — human judgment |
| 8 | Publish & Hand Off | heavy | ceiling | Copilot (producer); Rovo (executor of packets) | inline — packet emission per `reference/commit-packet.md`, checked by `commit-packet-check` (to-review, `skill-foundry/review-skills/`); executor runs `confluence-page-commit` |

### Lanes

| Lane | Stages run | Suggested when |
|---|---|---|
| One-off | 1 → 2 (only if records are linked) → 3 (lite: one or two segments) → 5 → 7 → 8 | A single message to one or two audiences, no validation asks, no implementation event |
| Campaign | 1 → 2 → 3 → 4 → 5 → 6 (only with an implementation event) → 7 → 8 | A large-scale change touching many stakeholders; a change that needs specific validation from application teams; a project with many different stakeholders |

The flow proposes the lane with its reasons; the user decides. A one-off can
upgrade to a campaign at Stage 7 without restarting — the run re-enters at
Stage 4 with Stages 1–3 outputs intact.

## Workflow-wide requirements

These rules apply across stages. Whatever runs this flow carries every
entry for the whole run, from where it is set to where it is checked. A
skipped entry is a defect, even when the stage file that applies it was not
retrieved.

- **WR-01 Type and lane.** One comms type and one lane per run, confirmed by
  the user. They decide which stages run. Only a logged Stage 7 upgrade
  changes the lane. Set: Stage 1. Checked: Stage 8. Source:
  `reference/comms-types-and-lanes.md`.
- **WR-02 Provenance label.** A Confluence plan page carries `comms-plan`
  and `comms-builder-flow-v<version>`, where `<version>` is this HUB's
  `artifact-version` (for this version, `comms-builder-flow-v1.4`). Emails,
  chat posts and Jira comments carry no label. Set: known at session start.
  Applied: Stage 8, in the packet header and on the page item. Source:
  `reference/commit-packet.md`.
- **WR-03 Data rule.** Exploit details, configurations, IP addresses,
  hostnames beyond service names and control descriptions never leave
  Stage 2. A response plan carries impact, timing and actions only. Set:
  Stage 1. Applied: Stage 2. Checked: Stages 5, 7 and 8. Source:
  `reference/comms-types-and-lanes.md`, "Response-plan data rule".
- **WR-04 Cited facts only.** Every date, window, service and action traces
  to the context sheet or the user's own words. A gap shows as
  `[NEEDS INPUT: …]`. Set: Stage 2. Applied: Stage 5. Checked: Stage 7.
  Source: `05-draft-messages/CONTEXT.md`.
- **WR-05 Groups, not people.** Segments, owners and senders are roles,
  groups or distribution lists, never named individuals. Set: Stage 3.
  Checked: Stage 7. Source: `03-audience-design/CONTEXT.md`.
- **WR-06 One key date.** The key date and its timezone are the same in the
  plan, timeline, drafts and meeting pack. Set: Stage 1, confirmed against
  the record at Stage 2. Checked: Stages 4, 6 and 7. Source:
  `04-comms-plan-and-timeline/CONTEXT.md`.
- **WR-07 Templates and look.** The run override wins, then the operator's
  template folder, then the plain defaults. Decks and timelines follow the
  design-system binding, and a fallback is named. Set: Stage 1. Applied:
  Stages 4, 5 and 6. Checked: Stage 7. Source:
  `methodology/design-system-binding-template.md` §6.
- **WR-08 Approved means fixed.** Nothing is added or changed after
  Stage 7 approval. Set: Stage 7. Checked: Stage 8. Source:
  `07-align-and-approve/CONTEXT.md`.
- **WR-09 Nothing is sent or written.** The user sends every message. The
  plan page and Jira comment leave only as a commit packet
  (`reference/commit-packet.md`) for an engine that can write. Set:
  Stage 1. Checked: Stage 8. Source: `08-publish-and-hand-off/CONTEXT.md`.

## Runtime block

One place that says what a run of this flow needs, for any engine or
shared skill that reads it.

- **Workflow requires:** WR-01 to WR-09 above.
- **Profile requires:** none. Subject, audience and key date are set per
  run.
- **Profile uses:** `role`, `jira-projects`, `confluence-spaces`,
  `checkpoint-style`, `output-prefs`. Read if present, never asked for.
- **Harvest profile:** not adopted. Stage 2 pulls only the linked records
  through `comms-context-linker`.

## Source-repo

- **Source-repo:** the operator's internal GitLab instance repo,
  `flowspaces/comms-builder/` — set at instantiation, sole source of truth
  for the instance.
- **External systems read:** ServiceNow (change, incident, and
  vulnerability records) and Jira, read-only, at Stage 2 only, by Copilot.
  Paste fallback when a source is not reachable.
- **External systems written:** Confluence (comms plan page) and Jira (a
  plan-summary comment on a named item), written **only** by a Rovo executor
  from Stage 8's commit packet, which the user carries by hand. Outlook and
  Teams drafts are created by the user. No stage sends a message.

## Run procedure

A run starts when someone asks for comms about a subject. Stage 1 captures
the subject, the audience in plain words, the key date, and any linked
records, then proposes a comms type and lane with reasons; the user confirms
or steers. Stage 2 pulls the linked records into a cited context sheet under
the response-plan data rule. Stage 3 designs segments and what each needs
to know and do. On a campaign, Stage 4 lays touchpoints against the key date
and produces the validation tracker and the timeline (rendered image plus
raw Mermaid). Stage 5 drafts every message from the run's chosen template, the
operator's template folder, or the plain defaults, matched by file name;
an operator template keeps its own layout. Stage 6 builds meeting materials when an implementation
event exists. Stage 7 is the user's review of the whole pack against Stage
1's framing. Stage 8 delivers the pack in chat and emits a commit packet for
anything bound for Rovo. Each boundary is a human check — that is the
method, not an inconvenience. Visual outputs follow the operator's
design-system binding (`methodology/design-system-binding-template.md`);
decks with a brand kit are built by the user in the deck tool from a packet
the agent emits, then read back and traced.

## Known gaps

> Per `methodology/governance-and-audit.md` §5a: each entry is a pointer —
> 1–3 sentences plus the decision-log citation.

All five Layer-3 skills are built and staged at `to-review` in
`skill-foundry/review-skills/`; none is promoted. Each stage's Process
field is the skill's contract, so a direct run still works if a skill is
not deployed. Promotion is the operator's gate. See
`decision-log/2026-11-07-scaffold-triage.md` and
`skill-foundry/decision-log/2026-12-18-comms-builder-skills-build.md`.

| Skill | Primer brief | Target stage | Status |
|---|---|---|---|
| `comms-context-linker` | `sp-comms-context-linker` | 2 | built 2026-12-18, staged `to-review` |
| `audience-mapper` | `sp-audience-mapper` | 3 | built 2026-12-18, staged `to-review` |
| `comms-plan-builder` | `sp-comms-plan-builder` | 4 | built 2026-12-18, staged `to-review` |
| `comms-drafter` | `sp-comms-drafter` | 5 | built 2026-12-18, staged `to-review`; reads operator templates by file name |
| `deck-stylizer` | `sp-deck-stylizer` | 6 | built 2026-12-13, staged `to-review`; also serves `executive-slide-digest` Stage 5 |

Second gap: the binding contract now lives in
`methodology/design-system-binding-template.md` and gained a brand-kit
slot. This repo ships only the neutral default; an instance binds its own
system. Whether the instance's deck tool exposes brand kits, and whether
its agent can create files, are confirmed on the first run. See
`decision-log/2026-12-13-brand-kit-binding.md`.

Third gap: whether the instance's Copilot can render Mermaid to an image,
and whether its Confluence has a Mermaid macro, are open; the table fallback
in `reference/timeline-and-validation-tracker.md` covers both until
confirmed.

## Reference material (Layer-3)

| Artifact | Location | Covers |
|---|---|---|
| Flow Primer Brief | `flow-foundry/backlog-flow-starters/fp-comms-builder.md` | The crystallized intent this flowspace was built from |
| Comms Types and Lanes | `reference/comms-types-and-lanes.md` | Comms types, lane rule, default touchpoint set per type, response-plan data rule |
| Audience Segment View | `reference/audience-segment-view.md` | Default segments and the per-segment view shape |
| Timeline and Validation Tracker | `reference/timeline-and-validation-tracker.md` | Gantt conventions, color roles, legend, table fallback, tracker shape |
| Default Message Templates | `reference/default-message-templates.md` | Kind ids, placeholders, and the plain defaults used when no operator template matches |
| Design-System Binding Template | `methodology/design-system-binding-template.md` | The binding keys, brand-kit kinds, and the neutral default |
| Stage skills (2–5) | `skill-foundry/review-skills/{comms-context-linker,audience-mapper,comms-plan-builder,comms-drafter}/SKILL.md` | Context sheet, audience map, plan and timeline, drafts |
| Deck Stylizer | `skill-foundry/review-skills/deck-stylizer/SKILL.md` | Stage 6 deck styling, the build ladder, and the read-back trace |
| Commit Packet | `reference/commit-packet.md` | Rovo handoff for the Confluence plan page and the Jira comment |
| Engine Handoff Contract | `methodology/engine-handoff-contract.md` | Packet Parts A–E |
| Sibling flowspace | `../executive-slide-digest/HUB.md` | Exec status decks |
| Provenance spec | `methodology/provenance-spec.md` | Frontmatter rules |
| Governance & Audit | `methodology/governance-and-audit.md` | Gate requirements |
