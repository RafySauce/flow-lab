---
id: portfolio-rationalization
title: "Jira Portfolio Rationalization — Hygiene & Objective Alignment Review"
type: flowspace
artifact-version: "1.7"
status: living
truth-level: verified
created: 2026-07-28
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.5"
data-class: public
related:
  - "[[fp-portfolio-rationalization]]"
  - "[[objective-dictionary-template]]"
  - "[[close-score-model]]"
  - "[[export-and-field-requirements]]"
  - "[[portfolio-rationalization-stage-03p]]"
  - "[[work-item-schemas]]"
---

# Jira Portfolio Rationalization — Hygiene & Objective Alignment Review

This flowspace turns a whole Jira project or space into a prioritized,
evidence-carrying portfolio review pack. It profiles the portfolio's shape,
maps every work item to the organization's strategic objective areas through a
transparent keyword dictionary, scores each item for closure risk across five
observable dimensions, and hands the operator a per-item disposition packet
routed to the people who own the work.

It runs against either a **live Jira project/space** or an **export of the same
data** — Stage 01 normalizes both into one canonical item set, and every stage
downstream reads that set rather than the raw source. Because a backlog's
strategic parents often sit on a different board — an ART (Agile Release
Train) board holding the portfolio and solution epics that drive several
feature-delivery team projects is the common shape — Stage 01 also looks for
those connected spaces and, on the operator's say-so, resolves just enough of
them to complete the chain. Stage 02 turns that chain into a Portfolio →
Solution → Feature hierarchy diagram and calls out how many items have no
resolvable parent.

The flow's governing principle: **do not close work simply because it is old.**
Closure pressure comes only when multiple weak signals line up — old age, stale
updates, weak objective alignment, low field completion, non-delivery status,
overdue dates. The close-score model enforces this structurally through its
corroboration rule (`reference/close-score-model.md`), not as advice.

One run = one portfolio review cycle.

**What this flow does not do:** it does not decide what to close. Its terminal
output is a triage recommendation with the evidence behind it, for human
governance review. It writes nothing to Jira at any stage.

## Stage Flow Diagram

```mermaid
flowchart LR
    S1["1. Intake &amp; Source Binding<br/>review: heavy"]:::heavy --> S2["2. Portfolio Profiling<br/>review: light"]:::light
    S2 --> S3["3. Objective Mapping<br/>review: heavy"]:::heavy
    S3 --> Dict{"Dictionary confirmed —<br/>authored or inferred?"}
    Dict -->|"Yes"| S4["4. Rationalization Scoring<br/>review: light"]:::light
    Dict -.->|"No — pivot"| SP["3P. Current State Analysis<br/>review: heavy"]:::heavy
    S4 --> S5["5. Recommendation &amp; Packet<br/>review: light"]:::light
    S5 --> S6["6. Review &amp; Disposition<br/>review: heavy"]:::heavy

    classDef heavy fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef light fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef gap fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

> Stages 1–5 now carry their true review-intensity colors: all five skills
> were built 2026-07-28/08-01 and promoted to `truth-level: verified` in
> `produced-skills/` on 2026-08-01 following a full simulated end-to-end run
> (a synthetic portfolio walked through all five skills in sequence),
> evidence in
> `skill-foundry/decision-log/2026-08-01-portfolio-rationalization-skill-batch-promotion.md`.
> **Not yet closed:** no on-engine invocation. The operator promoted this
> `HUB.md` to `verified` on 2026-12-12; the three ratification items below
> (score calibration, label rename, objective dictionary) stay open. Stage 6 remains an inline one-off with
> no skill dependency.
>
> The diamond after Stage 3 is this flowspace's one genuine topology split,
> per `flow-foundry/references/flow-diagram-guide.md`'s branch allowance —
> reached only when no dictionary (authored or inferred) is confirmed. The
> dashed edge to `3P` marks that branch; the flat chain resumes at Stage 4
> on the normal path. `3P` shows `:::heavy` rather than `:::gap` because its
> Layer-3 is `inline`, not `TBD`.

The chain is flat except for the one documented branch after Stage 3 — no
other bands, no loop-back. A cycle runs Stage 01 through Stage 06 once, over
the whole portfolio, and ends — or, on the pivot branch, ends at Stage 3P
instead. There is no per-item loop: every stage operates on the full item
set, not one item at a time.

## Stage table

- **Stage 1: Intake & Source Binding.** Review intensity: heavy. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `jira-portfolio-ingest` (verified, `produced-skills/`).
- **Stage 2: Portfolio Profiling.** Review intensity: light. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `portfolio-profiler` (verified, `produced-skills/`).
- **Stage 3: Objective Mapping.** Review intensity: heavy¹. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `objective-keyword-mapper` (verified, `produced-skills/`).
- **Stage 3P: Current State Analysis (pivot)².** Review intensity: heavy. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: inline (one-off).
- **Stage 4: Rationalization Scoring.** Review intensity: light. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `closure-scorer` (verified, `produced-skills/`).
- **Stage 5: Recommendation & Disposition Packet.** Review intensity: light. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `disposition-packet-builder` (verified, `produced-skills/`).
- **Stage 6: Review & Disposition Capture.** Review intensity: heavy. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: inline (one-off — the disposition taxonomy and capture protocol are specific to this flowspace).

¹ Stage 3 breaks the U-curve default (heavy at the ends, light in the middle)
with stated cause: objective mapping is the highest-judgment content in the
flow and feeds 40 of the model's ~100 points. A mis-mapped item arrives at
Stage 4 as a weak-alignment signal worth up to 40 closure points, and no
downstream stage can distinguish "genuinely unaligned" from "badly matched."
The dictionary is also the one input that encodes organizational strategy
rather than observable Jira facts, so it earns human attention every cycle.

² Reached only when Stage 3's tiered resolution
(`03-objective-mapping/CONTEXT.md`, steps 3–5) ends without a confirmed
dictionary — no operator-authored one, and no inferred one the operator
confirmed. A cycle either continues 3 → 4 → 5 → 6, or ends at 3P — never
both. See `03p-current-state-analysis/CONTEXT.md`.

## Workflow-wide requirements

These rules apply across stages. Whatever runs this flow carries every
entry for the whole run, from where it is set to where it is checked. A
skipped entry is a defect, even when the stage file that applies it was not
retrieved.

- **WR-01 Read-only, decides nothing.** No stage writes to Jira or to any
  other system. The terminal output is a triage recommendation for human
  governance review, never a closure. Applies: every stage.
- **WR-02 One project per cycle.** One Jira project or space is bound at
  Stage 01. The only exception is connected-space discovery, which reads
  only the exact parent keys that the bound set already references, after
  the operator elects to resolve them, and never runs a second whole-project
  or JQL query. Set: Stage 01.
- **WR-03 Data class.** At the engine's ceiling at most (per the operator's classification binding), and anything above it halts the
  run instead of being redacted and carried forward. Set: Stage 01. Applies:
  every item, including resolved parents.
- **WR-04 Assignee data.** Assignee names are the flow's only sustained
  personal data. The outreach list is the most sensitive artifact this flow
  produces, so it is distributed per assignee, not as a whole pack. Set:
  Stage 01. Applies: Stages 05 and 06.
- **WR-05 Not closed because old.** Closure pressure comes only when
  several weak signals line up. Under the corroboration rule, an item
  scoring in the top two bands with fewer than three firing dimensions is
  demoted to `Review for closure`, and the demotion is stated in plain
  language. Computed: Stage 04. Enforced: Stage 05. Source:
  `reference/close-score-model.md`.
- **WR-06 Score with breakdown.** Every score carries its per-dimension
  breakdown. A score without one is an invalid output. Set: Stage 04.
- **WR-07 Needs objective review is not a verdict.** Weak or no alignment
  flags an item for stronger wording or stakeholder confirmation, not for
  closure. Set: Stage 03.
- **WR-08 No dictionary, no scoring.** Without an authored dictionary, or an
  inferred one the operator confirmed, the cycle ends at Stage 3P. It
  never continues to Stage 04. Set: Stage 03.
- **WR-09 Missing fields degrade, not block.** A missing canonical field is
  recorded as a degraded-signal warning, and every later stage says which
  signals it ran without. Set: Stage 01. Source:
  `reference/export-and-field-requirements.md`.
- **WR-10 Humans dispose.** Each reviewed item gets a disposition (close,
  merge, rewrite, re-scope or keep) captured from its owner, with a
  rationale. Set: Stage 06.

## Runtime block

- **Workflow requires:** WR-01 to WR-10 above.
- **Profile requires:** none. The target project is named per cycle.
- **Profile uses:** `jira-projects` (suggests the target, which the user
  confirms), `team-code`, `cadence`, `checkpoint-style`, `output-prefs`.
  These are read if present and never asked for.
- **Harvest profile:** not adopted. Stage 01 binds the portfolio through
  `jira-portfolio-ingest`.

## Source-repo

- **Source-repo:** `<internal GitLab repo>` → `flowspaces/portfolio-rationalization/`
  — set at instantiation; the sole source of truth for the instance
  (`methodology/source-repo-protocol.md`).
- **External systems touched:** **Jira** — one project or space per cycle,
  **read-only**, at Stage 01 only (live-binding path). No Confluence
  dependency. No stage writes to any external system.

This public copy is the sanitized *design*; instantiation happens in employer
tenancy. At instantiation, add the per-stage `work/` folders (Layer-4,
transient — they hold each cycle's actual portfolio data) and the `handoffs/`
folder. Both are deliberately absent here because they only ever hold per-run
content.

**Also set at instantiation:** the objective dictionary. This design copy ships
only the domain-neutral mold
(`reference/objective-dictionary-template.md`) — the real objective areas,
their keyword sets, and their weights are organizational strategy content and
live in the instance, never here.

## Run procedure

1. The operator opens a cycle with a trigger phrase ("Run Portfolio
   Rationalization", "Start a portfolio review", "Rationalize the backlog") and
   names the target Jira project or space.
2. **Stage 01** establishes the source binding — live Jira or an export — runs
   the data-class screen, checks the required-field set against what the source
   actually carries, and emits the normalized item set with a field-availability
   report. Missing fields are recorded as degraded-signal warnings, not
   blockers: the flow runs with fewer signals and says which. It then checks
   whether this backlog's own `Parent key` values point outside the bound
   project — the ART-board pattern, where one board holds the portfolio and
   solution epics driving several feature-delivery team projects — and, if so,
   offers to resolve just those specific parent keys (never a second
   whole-project query) so Stage 02 can draw the full hierarchy.
3. **Stage 02** profiles the portfolio and stops before judgment. It presents
   the distributions, builds a Portfolio Epic → Solution Epic → Feature →
   child hierarchy diagram from `Issue Type`/`Parent key` (folding in
   anything Stage 01 resolved from a connected space) with orphan and
   dangling-reference counts called out by type, and then offers the
   exploration lenses — status, assignee workload, due dates and risk,
   priority, labels, custom fields — so the operator inspects the shape
   before anything is scored. This ordering is deliberate and is the stage's
   whole point.
4. **Stage 03** loads the instance's objective dictionary and maps every item,
   emitting mapped area, confidence, score, matched keywords, and any secondary
   possible match. Items with no clear alignment land in `Needs objective
   review` — a flag that an item needs stronger wording or stakeholder
   confirmation, explicitly **not** a closure verdict. If neither an authored
   nor a confirmed inferred dictionary is available, the cycle does not
   halt: it pivots to a Current State Analysis
   (`03p-current-state-analysis/CONTEXT.md`) and ends there instead of
   continuing to Stage 04.
5. **Stage 04** applies the close-score model and produces a ranked list where
   every score carries its per-dimension breakdown. A score without its
   breakdown is an invalid output.
6. **Stage 05** bands the scores into the recommendation taxonomy, builds a
   per-item disposition packet, and routes packets by assignee into an outreach
   list.
7. **Stage 06** is the human loop: owners validate their items, each reviewed
   item gets a captured disposition (close, merge, rewrite, re-scope, or keep)
   with rationale, and dictionary-revision feedback is recorded for the next
   cycle. The cycle closes with a summary and the decisions recorded in the
   instance's `decision-log/`.

Human inspects at every stage boundary — that's the method, not an
inconvenience. Stage 02's lens offer and Stage 06's owner validation are the
two places where that inspection is the stage's actual work rather than a gate
on it.

## Known gaps

> Per `methodology/governance-and-audit.md` §5a: each entry below is a
> pointer, not an archive — 1–3 sentences plus the decision-log citation
> that carries the full rationale.

**Gap closure (2026-08-01):** all five Layer-3 skills were authored
2026-07-28 and promoted `verified` 2026-08-01 following a simulated
end-to-end run. Still open: no on-engine invocation for any of the five,
and the flowspace design itself was promoted `verified` on 2026-12-12. Evidence:
`skill-foundry/decision-log/2026-07-28-portfolio-rationalization-skill-batch.md`
and
`skill-foundry/decision-log/2026-08-01-portfolio-rationalization-skill-batch-promotion.md`.

- **`jira-portfolio-ingest`.** Primer brief: `sp-jira-portfolio-ingest`. Target stage: 1. Status: verified — gated 2026-08-01 on a simulated end-to-end run; on-engine test pending.
- **`portfolio-profiler`.** Primer brief: `sp-portfolio-profiler`. Target stage: 2. Status: verified — gated 2026-08-01 on a simulated end-to-end run; on-engine test pending.
- **`objective-keyword-mapper`.** Primer brief: `sp-objective-keyword-mapper`. Target stage: 3. Status: verified — gated 2026-08-01 on a simulated end-to-end run; on-engine test pending.
- **`closure-scorer`.** Primer brief: `sp-closure-scorer`. Target stage: 4. Status: verified — gated 2026-08-01 on a simulated end-to-end run; on-engine test pending.
- **`disposition-packet-builder`.** Primer brief: `sp-disposition-packet-builder`. Target stage: 5. Status: verified — gated 2026-08-01 on a simulated end-to-end run; on-engine test pending.

**Score calibration is unratified (operator gate).** The close-score
model's ramps were inferred from five data points the operator described,
not derived from formulas — they reproduce the described top-ranked item
closely (101 vs. an observed 102) but are unvalidated against a full real
cycle. Calibrating against one real cycle, and confirming band thresholds
produce an absorbable review volume, is an operator act before the first
live run.

**Recommendation label rename — ratified 2026-08-01.** The source
taxonomy's top band, `Closed`, was renamed `Close (recommended)` —
`Closed` reads as a Jira status and implies a write the flow cannot make.
Proposed per `AGENTS.md` rule 7; the operator ratified the rename over
reverting. Original proposal:
`flow-foundry/decision-log/2026-07-28-portfolio-rationalization-triage-and-scaffold.md`;
ratification:
`flow-foundry/decision-log/2026-08-01-portfolio-rationalization-gap-ratifications.md`.

**Objective dictionary does not exist yet — no longer run-blocking, still
unresolved.** Stage 03 now infers a candidate dictionary from the
portfolio's own vocabulary when none is supplied and presents it for
operator confirmation (`reference/objective-dictionary-template.md` §9);
absent confirmation, the cycle pivots to `03p-current-state-analysis/`
rather than halting. Authoring a dictionary, or confirming an inference,
remains an operator act.

**Field-completion denominator — resolved 2026-08-01.** Raw column counts
vary by Jira configuration, so the operator pegged the denominator to
`export-and-field-requirements.md` §2's canonical field set (≤19 fields)
instead of the source's raw column count; `jira-portfolio-ingest` and
`portfolio-profiler` updated accordingly (both bumped to `1.2`). Rationale:
`flow-foundry/decision-log/2026-08-01-portfolio-rationalization-gap-ratifications.md`.

## Reference material (Layer-3)

| Artifact | Location | Covers |
|---|---|---|
| Objective Dictionary — Template | `reference/objective-dictionary-template.md` (template) | Domain-neutral mold for authoring objective areas, keyword sets and weights, confidence thresholds, tie-break and secondary-match rules, the `Needs objective review` floor, and (§9) the method for inferring a candidate dictionary from the portfolio itself when none is supplied |
| Close-Score Model & Recommendation Taxonomy | `reference/close-score-model.md` (verified) | The five scoring dimensions with ceilings and ramps, the corroboration rule, the four recommendation bands, worked synthetic examples |
| Export & Field Requirements | `reference/export-and-field-requirements.md` (verified) | Required field set, live-Jira ⇄ export parity contract, normalization rules, field-completion denominator rule, degraded-signal handling |
| Provenance spec | `methodology/provenance-spec.md` | Frontmatter rules for all artifacts |
| Governance & Audit | `methodology/governance-and-audit.md` | Gate requirements |
| Work Item Schemas | `icp-flows/ai-refinement/reference/work-item-schemas.md` | Jira field names, type hierarchy, and label conventions this flow reads (never writes) |
