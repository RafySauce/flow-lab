---
id: executive-slide-digest
title: "Executive Slide Digest — Jira & Confluence Status to Executive .pptx"
type: flowspace
artifact-version: "1.3"
status: living
truth-level: to-review
created: 2026-08-06
updated: 2026-12-30
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.5"
data-class: public
related:
  - "[[fp-executive-slide-digest]]"
  - "[[sp-executive-slide-drafter]]"
  - "[[deck-stylizer]]"
  - "[[design-system-binding-template]]"
  - "[[executive-slide-shape]]"
---

# Executive Slide Digest — Jira & Confluence Status to Executive .pptx

This flowspace turns a manager's request for exec-ready status on one or more
in-flight initiatives into a finished `.pptx` — status, outcome-framed
accomplishments, risks, and next milestones, shaped for an executive reader
from the first draft rather than hand-rewritten from a ticket dump after the
fact. Unlike `accomplishments-digest` (its closest analog: Jira/Confluence
gather, draft, human review), this is a **single pipeline** end to end to the
finished deck, not a digest-plus-styling-companion pair — an explicit
operator call made to keep one thing to maintain rather than two flows that
always run together in practice. One run = one finished deck for one
manager's ask, single-initiative or portfolio-rollup scope.

## Stage Flow Diagram

```mermaid
flowchart LR
    S1["1. Frame<br/>review: heavy"]:::heavy --> S2["2. Gather<br/>review: light"]:::light
    S2 --> S3["3. Draft<br/>review: light"]:::gap
    S3 --> S4["4. Align &amp; Publish<br/>review: heavy"]:::heavy
    S4 --> S5["5. Stylize to .pptx<br/>review: light"]:::gap
    S5 --> S6["6. Final Review &amp; Share<br/>review: heavy"]:::heavy

    classDef heavy fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef light fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef gap fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

> Stages 3 and 5 carry the `gap` color because their Layer-3 skills are built
> but **not promoted** — both are staged at `truth-level: to-review` in
> `skill-foundry/review-skills/`, awaiting the five-point gate
> (`skill-foundry/foundry-spec.md` §4). Per the diagram guide, `gap`
> overrides the review-intensity color while the Stage table below carries
> the real intensity. When the operator promotes both skills, these nodes
> take their true `light` color. See Known gaps.

## Stage table

| # | Stage | Review intensity | Handling role | Sanctioned engines | Layer-3 |
|---|---|---|---|---|---|
| 1 | Frame | heavy | ceiling | Rovo, Copilot | inline — human judgment, no skill |
| 2 | Gather | light | ceiling | Rovo | inline — engine-native Jira/Confluence search (deliberately not a dedicated skill; see Known gaps) |
| 3 | Draft | light | ceiling | Rovo, Copilot | `executive-slide-drafter` (to-review, `skill-foundry/review-skills/`) |
| 4 | Align & Publish | heavy | ceiling | Rovo, Copilot | inline — human judgment, no skill |
| 5 | Stylize to .pptx | light | ceiling | Copilot; deck tool's assistant on the brand-kit rung | `deck-stylizer` (to-review, `skill-foundry/review-skills/`) |
| 6 | Final Review & Share | heavy | ceiling | Rovo, Copilot | inline — human judgment, no skill |

## Workflow-wide requirements

These rules apply across stages. Whatever runs this flow carries every
entry for the whole run, from where it is set to where it is checked. A
skipped entry is a defect, even when the stage file that applies it was not
retrieved.

- **WR-01 Scope mode.** Single-initiative or portfolio-rollup, confirmed by
  the manager. It decides one slide or a deck outline. Set: Stage 1.
  Applied: Stage 3. Checked: Stages 4 and 6. Source: `01-frame/CONTEXT.md`.
- **WR-02 Every initiative appears.** Each initiative named in the framing
  brief is in the gather, the draft and the deck, in the same order, even
  when nothing was found for it. Never dropped or merged. Set: Stage 1.
  Checked: Stages 2, 4, 5 and 6. Source: `02-gather/CONTEXT.md`,
  `05-stylize-to-pptx/CONTEXT.md`.
- **WR-03 Status calls cite a signal.** Every red, amber or green call names
  the gathered signal behind it, and thin coverage is flagged. Set:
  Stage 3. Checked: Stage 4. Source: `03-draft/CONTEXT.md`,
  `reference/executive-slide-shape.md`.
- **WR-04 No names by accident.** Assignee names that turn up in search
  results stay out of the slides unless the framing brief calls for them.
  Set: Stage 2. Checked: Stage 4. Source: `02-gather/CONTEXT.md`.
- **WR-05 Approved means fixed.** Content is final at Stage 4. Styling adds,
  drops and rewords nothing. Set: Stage 4. Checked: Stages 5 and 6. Source:
  `04-align-and-publish/CONTEXT.md`.
- **WR-06 The look comes from the binding.** Decks follow the operator's
  design-system binding. The neutral default carries a visible note. Set:
  Stage 5. Checked: Stage 6. Source:
  `methodology/design-system-binding-template.md`.
- **WR-07 Read-only.** No stage writes to Jira or Confluence, so this flow
  has no commit packet. The manager shares the deck. Set: Stage 1. Checked:
  Stage 6. Source: "Source-repo", below.

## Runtime block

One place that says what a run of this flow needs, for any engine or
shared skill that reads it.

- **Workflow requires:** WR-01 to WR-07 above.
- **Profile requires:** none. Initiatives, audience and period are set per
  run.
- **Profile uses:** `jira-projects`, `confluence-spaces`, `cadence`,
  `output-prefs`. Read if present, never asked for.
- **Harvest profile:** not adopted. Stage 2 runs the engine's own search on
  the initiatives named at Stage 1.

## Source-repo

- **Source-repo:** the operator's internal GitLab instance repo,
  `flowspaces/executive-slide-digest/` — set at instantiation, sole source of
  truth for the instance.
- **External systems read:** Jira (primary), Confluence (secondary, where
  relevant) — read-only, via the engine's native search capability, at
  Stage 2 only. No stage writes to Jira or Confluence at any point in the
  flow.

## Run procedure

A run starts when a manager asks for exec-ready status on a named initiative
(single-initiative scope) or a set of initiatives (portfolio-rollup scope),
ahead of a review, steering meeting, or ad hoc executive ask. Stage 1 is the
heaviest-judgment stage: the manager states scope, which initiative(s) or
epics, audience, time period, and any explicit ask or decision needed from
the exec — this framing, not the tool data, is what keeps Stage 3's draft
from reading as an automated ticket export. Stage 2 runs the engine's native
Jira/Confluence search keyed off Stage 1's keywords or epic names — status,
recent activity, open blockers, upcoming due dates. Stage 3 synthesizes
Stage 2's gathered material against Stage 1's framing into the house
`reference/executive-slide-shape.md` content — one slide's content for
single-initiative scope, a deck outline for portfolio scope. Stage 4 is the
manager's own edit/approval pass against Stage 1's framing — the
content-correctness gate, checking the RAG calls, the framing, and any
stated asks, before any file is generated. Stage 5 styles the approved content
through `deck-stylizer` from the operator's design-system binding: with a
brand kit or template, the agent hands the manager a deck build packet to
paste into the deck tool's assistant and then reads the deck back; with no
kit, it generates the `.pptx` from the binding's tokens or the neutral
default, with a visible note. Stage 6 is the
manager's own check that the generated deck reads correctly before sharing
it — the flow's terminal artifact.

This flow carries **two heavy gates** rather than the strict U-curve's single
first/last pair: Stage 4 checks content correctness, Stage 6 checks that
stylizing didn't distort or drop anything from the approved content.
`accomplishments-digest` gets the same two checks by splitting them across
two flowspaces (its own Stage 5, and its companion finisher's Stage 3); this
flow keeps both checks but folds them into one pipeline instead, per the
primer brief's explicit design call.

## Known gaps

> Per `methodology/governance-and-audit.md` §5a: each entry below is a
> pointer, not an archive — 1–3 sentences plus the decision-log citation
> that carries the full rationale.

Both Layer-3 skills demanded by Stages 3 and 5 are built — engine-neutral
spec, staged `truth-level: to-review` in
`skill-foundry/review-skills/`. Evidence: `skill-foundry/decision-log/2026-
08-06-executive-slide-digest-skill-batch.md` (build) and its companion
`2026-08-06-executive-slide-digest-skill-gate-prerun.md` (five-point gate
pre-run — item 2, the on-engine live test, is open; no engine access this
session). Nothing is promoted, moved to `../../produced-skills/`, or
deployed; that is the operator's call per `skill-foundry/foundry-spec.md` §4.

| Skill | Primer brief | Target stage | Status |
|---|---|---|---|
| `executive-slide-drafter` | `sp-executive-slide-drafter` | 3 | built — staged `to-review` in `skill-foundry/review-skills/`; promotion pending |
| `deck-stylizer` | `sp-deck-stylizer` | 5 | built 2026-12-13 — staged `to-review` in `skill-foundry/review-skills/`; replaces `executive-slide-pptx-stylizer`; promotion pending |

Second gap: **the look comes from the operator's design-system binding**
(`methodology/design-system-binding-template.md`), never from this repo.
With no binding, Stage 5 uses the neutral default and the layout rules in
`reference/pptx-minimal-default-style.md`, with a visible note. Whether the
instance's deck tool exposes brand kits, and whether its agent can create
files, are tenant facts to confirm on the first run. See
`decision-log/2026-12-13-brand-kit-binding.md`.

Third gap: the primer brief's remaining open questions (whether Stage 2's
native search needs structure at all; a portfolio-rollup slide-count
ceiling; whether Confluence gather stays first-class) are unresolved by this
build — none of the three has a concrete instance case yet to resolve
against, per the brief's own framing. Deferred, not dropped.

## Reference material (Layer-3)

| Artifact | Location | Covers |
|---|---|---|
| Flow Primer Brief | `flow-foundry/backlog-flow-starters/fp-executive-slide-digest.md` | Original crystallized intent this flowspace was built from |
| Executive Slide Shape | `reference/executive-slide-shape.md` | The house content-shape template Stage 3 drafts into and Stage 4 edits against |
| Pptx Minimal Default Style | `reference/pptx-minimal-default-style.md` | Stage 5's slide layout rules for the neutral default |
| Design-System Binding Template | `methodology/design-system-binding-template.md` | The binding keys, brand-kit kinds, and the neutral default values |
| Closest analog flowspace | `../../../icp-flows/accomplishments-digest/HUB.md` | The Jira/Confluence-to-document pattern this flow's stage shape and two-heavy-gate design borrow from |
| Provenance spec | `methodology/provenance-spec.md` | Frontmatter rules for all artifacts |
| Governance & Audit | `methodology/governance-and-audit.md` | Gate requirements |
| Source-Repo Protocol | `methodology/source-repo-protocol.md` | Source-repo and handoff conventions |
