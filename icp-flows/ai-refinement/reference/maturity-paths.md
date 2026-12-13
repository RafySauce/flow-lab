---
id: ai-refinement-maturity-paths
title: "Maturity Paths — Explore, Scaffold, Refine, Commit"
type: specification
artifact-version: "1.1"
status: living
truth-level: to-review
created: 2026-12-12
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.5"
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[work-item-schemas]]"
  - "[[ai-refinement-commit-packet]]"
  - "[[db-copilot-engine-runtime-design]]"
  - "[[documentarian]]"
---

# Maturity Paths

This file is the canonical definition of how far one `ai-refinement` run
takes a need. Every stage contract points here instead of restating it.

Maturity is one of three independent axes:

- **Maturity:** Explore, Scaffold, Refine, or Commit. How far the run goes.
- **Depth:** Smart Context or Deep Discovery. How wide the context harvest
  looks (defined by the context-harvest skill).
- **Bulk:** one item or a set (defined by `bulk-child-creation`).

Maturity supersedes fast-track mode. Fast-track's useful behavior, drafting
from sources with a citation and reviewing the draft together, is now the
default on every path. One-field-at-a-time elicitation remains available as a
user preference called **step-through**. It is not a mode.

## Starting from what is on screen

Before asking anything, intake reads the context the user is already in:

- In Outlook, the mail thread the user is viewing.
- In Teams, the meeting summary (recap, notes, or transcript) for the chat or
  meeting the user is in.
- In any host, what the user pasted or attached.

That item is the anchor for the context harvest and the first source for
drafting fields. It is cited like any other source. If it looks above the ceiling
(customer data, internal financials, HR matters), the governance interrupt
fires before anything is drafted from it.

## Choosing a path

Stage 01 proposes a path with a one-line rationale, and the user confirms or
changes it in the intake confirm. Signals:

- **Explore:** "where does this go", "is there already something for this",
  "should this be a ticket", or a need with no clear owner or type.
- **Scaffold:** "set up a shell", "rough this out", "break this down", or a
  real need with large unknowns.
- **Refine:** "refine", "make this ready", "get this sprint-ready", or a need
  with enough evidence to fill every required field.
- **Commit:** an item already refined, or a scaffold or refined draft from
  earlier in the session.

When the evidence is too thin for the chosen path, the agent recommends a
lower one through the scope-growth interrupt. It never pads fields to reach a
higher path.

## The four paths

### Explore

Explore answers "should this become a Jira item, and where?" Nothing is
written to Jira and no commit packet is produced.

- Runs Stage 01 (light) and the Stage 02 context harvest, then stops.
- Produces a placement note: the need in two or three sentences; a
  recommendation; the suggested type and parent; related and possible
  duplicate work from the harvest; facts, assumptions, and unknowns kept
  separate; and the recommended next path.
- The recommendation is one of: create a new item, attach to an existing
  item, merge into an existing item, make it a different artifact, make it
  both, or don't create anything.
- **Different artifact** means the need is not a Jira item. The common case is
  documentation (an SOP, MOP, runbook, SAD, KB article, or meeting page),
  which goes to `documentarian` with the context snapshot as its starting
  evidence. A decision that only needs recording, or a message that only
  needs sending, goes to its own flow the same way. Explore names the flow
  and the user confirms it.
- **Both** means a Jira item for the work and a `documentarian` artifact for
  what the work produces or changes.
- Handoff to another flow runs in the same session when the context budget
  allows. Otherwise it is written as a saved handoff file using
  `session-continuation-handoff.md`.
- Checkpoint: **placement review.**

Explore stays pre-Jira on purpose. An idea that doesn't survive Explore never
becomes a ticket someone has to close later.

### Scaffold

Scaffold answers "what is the rough shape, and where does it hold a place?"
It stays inside the Jira-building purpose of this flow.

- Runs Stages 01 to 03 in a light form, Stage 04 for the Scaffold field rules
  below, and Stage 05 against those rules.
- Produces every required field for the type, with open questions where the
  answer is not known yet; the placement; a candidate parent and child
  breakdown where useful; known dependencies only; and the recommended next
  refinement action.
- Leaves out by default: final acceptance criteria (candidates and questions
  are fine), an implementation plan, exhaustive dependency analysis, detailed
  task decomposition, and success measures that have no evidence yet.
- Checkpoint: **scaffold review.** For Solution and Portfolio Epics this review
  is also the framing review, because at Scaffold the framing is the
  deliverable.
- Exit: keep the scaffold as a document, advance to Refine, or go to Commit to
  place it in Jira as a labeled shell.

### Refine

Refine answers "is this ready for a team to pull?"

- Runs Stages 01 to 05 in full. Fields are drafted from the context snapshot
  with citations. Gaps are asked about in one batch, not one at a time,
  unless the user prefers step-through.
- Checkpoints: one **draft review** after the full draft is visible. Solution
  and Portfolio Epics also get a **framing review** after Stage 02 (problem,
  outcomes, stakeholders) and before drafting.
- Starts fresh, from an Explore note, from an in-session scaffold, or from a
  committed scaffold found in Jira by its maturity label.

### Commit

- Runs Stage 05 validation for the path the item came from, then Stage 06.
- Checkpoint: the **commit gate**, unchanged in strength. Parent mapping is
  confirmed here, the mandatory labels are applied here, and in split-engine
  runs the commit packet goes to the executor from here.

## Checkpoints

A run has at most four stops:

1. **Intake confirm** (every path): type, path, depth, bulk or single, and
   the responsibility acknowledgment, proposed together so one reply covers
   them. The acknowledgment stays an explicit act. A setup profile pre-fills
   most of the rest.
2. **Path checkpoint** (exactly one): placement review, scaffold review, or
   draft review.
3. **Framing review:** Refine path, Solution and Portfolio Epics only.
4. **Commit gate:** only when committing.

Every checkpoint shows three groups separately: facts (each with a source),
assumptions (each with why it was made), and unknowns (each marked as
blocking this path or not).

A blanket "looks good" accepts the facts and assumptions. It does not accept
the **named confirms**, which each need their own answer:

- The due date, for every type. Never silently assigned. It may be
  provisional at Scaffold.
- Parent mapping, for every type, at the commit gate.
- The stakeholder sweep and the coalition and conflict-axis annotation, for
  Feature, Solution Epic, and Portfolio Epic. For Story, Task, Spike, and Bug
  the agent infers them and shows them as ordinary lines covered by the
  blanket accept.

The agent infers as much as it can for each named confirm first, so a
confirm is usually a quick yes or a correction.

## Exception interrupts

Between checkpoints the run continues unless one of these occurs. Each is one
short question, and the run resumes after the answer.

- **Missing evidence:** a field the current path requires can't be drafted
  from the snapshot, the on-screen item, or the setup profile.
- **Conflicting evidence:** two sources disagree on something material.
- **Material assumption:** the draft would rest on a guess that changes
  scope, owner, or date.
- **Scope growth:** the item looks like a different type, or needs a
  different path.
- **Governance:** anything above the ceiling in the operator's
  classification binding, or content that looks sensitive.
- **Context budget past 80 percent:** the existing stop-and-handoff rule.

## Field completeness

An item is complete for its path when every required field for its type
holds what that path needs. Word count is not the measure. Required fields per
type are defined in `work-item-schemas.md`.

Length follows from the fields. Be concise, but never drop a key detail such
as a dependency, a constraint, an owner, or a date. These soft ceilings keep
small items small, and a key detail always wins over them:

- Story, Task, Spike, Bug: about 150 to 250 words at Refine.
- Feature: about 250 to 450 words.
- Solution Epic and Portfolio Epic: about 500 to 900 words.

A Spike's scaffold is nearly its whole definition, so the agent usually
recommends Refine for spikes.

### Field states

Each required field is in one of three states:

- **Drafted:** written from context, with a source.
- **Provisional:** a best guess the user confirmed as provisional, such as a
  due date, a timebox, or an outcome whose measure is still to be defined.
- **Open question:** the field holds the specific questions refinement has to
  answer, written as questions.

At Scaffold:

- Must be drafted: summary, problem statement, customer or business value,
  type of work, work category, parent, app code (Bug), question to answer
  (Spike).
- May be provisional: due date, timebox, business outcomes.
- May hold open questions: scope, dependencies, acceptance criteria
  (candidate criteria plus questions), description and root cause (Bug).

### What each path accepts

- **Explore:** nothing is validated against the schema.
- **Scaffold:** every required field is present. Open questions appear only
  in the fields allowed above. Nothing is left silently blank.
- **Refine:** every required field is drafted. A provisional due date is
  allowed only if the user confirmed it as provisional.
- **Commit:** the rules of the path the item came from, plus the
  mandatory-label check and the parent-mapping confirm.

## A committed scaffold

- Carries the `refine-scaffolded-item` label beside the provenance label.
- Gets a comment on the new item, taken from the commit packet, that lists
  the open questions, the assumptions, and the recommended next refinement
  action.
- When the item is later refined and committed, the label is removed and the
  comment's questions are answered in the fields.
- No aging rule applies.

## Non-goals

- No change to the commit gate's strength or to what Stage 06 checks.
- No change to required fields for a Refine-path item.
- No new write path. The executor still commits.
- Not a general ideation tool. Explore ends in a placement call.

## Open items

- A tenant test that the agent can see the open Outlook thread and the Teams
  meeting summary.
- A check that the executor can add the open-questions comment from the
  commit packet.
- Which snapshot fields `documentarian`'s intake needs from an Explore
  handoff.

## Revisit when

- A material error gets through the single checkpoint on a real run.
- The first two runs show the soft length ceilings are off.
- Explore often recommends a non-Jira artifact, which would argue for a
  shared front door across flows.
