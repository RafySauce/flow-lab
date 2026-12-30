---
id: db-copilot-engine-runtime-design
title: "Copilot Flow-Agent Runtime Design — Decision Brief"
type: specification
artifact-version: "1.2"
created: 2026-12-12
updated: 2026-12-30
status: living
truth-level: to-review
owner: operator
source: human+ai
generated-by: ecosystemic-thinking-partner
generated-by-version: "0.7"
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[engine-handoff-contract]]"
  - "[[ai-refinement-commit-packet]]"
  - "[[source-repo-protocol]]"
---

# Copilot Flow-Agent Runtime Design

## Context

The operator runs flow-lab flows inside a Copilot agent that reads a SharePoint
copy of this repo. The agent has an 8,000-character instruction limit, an
eight-skill limit, read access to the user's Copilot memory through Work IQ,
and broad Microsoft 365 context. Writes to Jira go through Rovo, using the
commit packet. A sanitized usage review of `ai-refinement` (Oct to Dec 2026,
four runs) found that discovery was a real strength. It also found that
execution was stop-and-go: there were too many approvals, the same context was
rediscovered at each stage, every item was fully refined by default, one
request bypassed its matching flow, and one commit packet dropped the
mandatory provenance label.

The flows were designed for a reader that has little context and has to earn
trust field by field. This engine has a lot of context and an experienced
user. Most of the friction comes from the flow's old survival logic running in
a new environment.

## The Decision

> **Decision 1: three layers, each with one job.**
> **Memory** holds who the user is. **SharePoint** holds how a flow runs.
> **Skills** hold shared capabilities that the instructions can't fit.

> **Decision 2: memory is the setup profile.** Stable user context lives in
> Copilot memory only. The agent reads it through Work IQ, which is read-only
> for agents. The user saves it through Copilot itself. It serves every
> workflow, not just `ai-refinement`.

> **Decision 3: one meaningful checkpoint per maturity path.** Routine
> stage-by-stage approvals are replaced by one review per selected path, plus
> interrupts for missing or conflicting evidence, material assumptions, scope
> growth, or governance concerns. Stage 06 (commit) keeps its own gate.
> Solution and Portfolio Epics also keep one early framing checkpoint.

> **Decision 4: SharePoint gets an engine-shaped copy.** The orchestrator
> already reads the library and works. The library is cleaned up so that
> retrieval finds the authoritative contract in one piece, and the repo stays
> the source of truth.

> **Decision 5: landing.** Method changes go to flow-lab, sanitized. The
> agent's own instructions and skill texts stay private to the operator.

> **Scope:** the Copilot engine first. Anything that changes a stage contract
> applies to every engine that runs the flow.

## Reasoning

- **Retrieval, not navigation.** SharePoint-grounded agents search chunks.
  Microsoft's guidance is to keep files to about 36,000 characters, avoid
  tables, and expect only the 20 most relevant files to be searched. The
  `ai-refinement` HUB (~46k), Stage 01 (~39k), and the hybrid reference (~44k)
  are over that size and lean on tables. 28 decision logs compete for the same
  20 slots. Fragments in lead to guesses out, and that is the likely root of
  the dropped provenance label. The label is set in Stage 01 and used in
  Stage 06, and the HUB mentions it only in passing.
- **Accountability moves; it doesn't disappear.** The per-field gates existed
  for accountability, not for the fields themselves. One checkpoint the user
  actually reads, plus a hard gate at the one step that can't be undone,
  keeps accountability with less ceremony.
- **Memory is per person; contracts are per flow.** Memory makes each user's
  run faster without changing what the flow requires.

## Options Considered and Rejected

- **Setup profile in a OneDrive file:** easier to review and audit, but the
  operator chose memory for simplicity and cross-workflow reach.
- **One checkpoint total, including commit:** rejected because commit is the
  irreversible step.
- **Rewriting repo files to fit SharePoint limits:** rejected for now in favor
  of a generated, engine-shaped copy, so the repo keeps its history and
  reasoning.

> **Close call: who picks the memory fields a workflow uses.** The operator
> leans toward letting the orchestrator decide, since different people's
> memories hold different useful things. Claude's counter: the very fact that
> memories differ is an argument for a declared contract. If the orchestrator
> picks freely, the same flow behaves differently for each person, and
> nobody can audit why. **Proposed middle:** each HUB declares the fields it
> *requires*. The orchestrator may use any other memory as a labeled
> *assumption*, never as a sourced requirement, which is consistent with how
> the orchestrator already separates requirements from guidance. Revisit if
> the declared lists turn out to be the bottleneck. *Operator decision
> pending.*

## Constraints and Tradeoffs Accepted

- Copilot memory has no Purview audit trail or retention policy, and admins
  can switch it off. The profile holds only light-internal facts (role, team
  code, recurring Jira and Confluence areas, planning cadence, output and
  approval preferences). It never holds names of people, ticket content, or
  anything above Copilot memory's ceiling.
- Agents can't write memory. Saving the profile is a user action, so setup
  produces short "remember" statements for the user to confirm.
- A generated SharePoint copy adds an export step, and it can drift out of
  date if that step is skipped.
- Fewer checkpoints put more weight on the one that remains. It has to show
  facts, assumptions, and unknowns separately.

## Open Threads

Each becomes its own working thread.

- [ ] **T1. Make the flows SharePoint-ready.** Clean up the library: split
  oversized files, convert tables to lists, move history and decision logs
  out of the runtime path, and add a "workflow-wide requirements" block to
  every HUB (fixes the label miss). Decide whether this is a one-time cleanup
  or a repeatable export, the "runtime pack".
- [ ] **T2. Design the setup-profile skill.** The field registry, the Work IQ
  read pattern, the user-confirmed save pattern, how to review, correct, or
  clear a profile, and the close call above.
- [ ] **T3. Add maturity paths to `ai-refinement`.** Explore (pre-Jira,
  placement only), Scaffold, Refine, and Commit. The checkpoint model, size
  rules by work-item type, the minimum Scaffold fields per type, stage
  contracts that accept known unknowns, and whether maturity retires
  fast-track (Claude's lean: yes, leaving three axes: maturity, depth, and
  bulk).
- [ ] **T4. Design the context-harvest skill.** One pass, a reusable context
  snapshot, Smart Context or Deep Discovery depth, and freshness shown
  without re-searching. Reusable by `ai-refinement`, `accomplishments-digest`,
  `documentarian`, and the CAB manifest.
- [x] **T5. Refresh the agent's shared skill set.** Build routing and
  requirement carry into the orchestrator, add a commit-packet check (shared
  with `documentarian`), budget the eight skill slots (proposed: orchestrator,
  manifest, setup profile, context harvest, and commit-packet check, leaving
  three free), and add a skill-foundry intake prompt. *Built 2026-12-30:
  `skill-foundry/decision-log/2026-12-30-copilot-skill-set-refresh.md`.*

Suggested order: T1 first, because everything reads through it. T2 and T4 in
parallel. T3 builds on T4's snapshot. T5 pulls it all together.

## Revisit Triggers

- Microsoft changes Work IQ so agents can write memory, or the tenant turns
  memory off.
- SharePoint grounding limits change (file size, file count, table parsing).
- A second engine (not Copilot or Rovo) starts running these flows.
- After the first end-to-end run on the new design, especially if the single
  checkpoint lets a material error through.

## Next Step

Open T1 to T5 as separate threads. Nothing moves to `verified` until the
changed flow has run once end to end, including a filled return slip and the
post-commit audit.

## Implications

- Every HUB gains a declared "workflow-wide requirements" block and a
  declared memory-field list (pending the close call).
- `ai-refinement`'s fast-track mode is likely superseded by maturity paths.
- Context harvest and the commit-packet check become shared skills, not
  per-flow logic.

---

## Connection Notes

- The provenance-label miss connects T1 (HUB requirements block) with T5
  (orchestrator requirement carry). Fix it once in each layer.
- Explore staying pre-Jira protects the backlog that `portfolio-rationalization`
  exists to clean.
- The context snapshot (T4) may double as the seed for
  `reference/session-continuation-handoff.md`.
