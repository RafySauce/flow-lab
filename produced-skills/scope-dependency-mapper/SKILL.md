---
name: scope-dependency-mapper
description: >
  Turns a confirmed problem statement into a structured scope field (in-scope and
  out-of-scope parts), dependency, and risk outputs for a Jira work item — every dependency
  classified blocking or informational, plus stakeholder coalition and
  conflict-axis annotations with decision-owner or escalation routing. Invoke
  at Stage 03 of the ai-refinement flowspace. Do NOT use to elicit the problem
  itself (context-elicitation) or to draft the remaining schema fields
  (field-refinement-cadence).
# --- provenance (house layer) ---
id: scope-dependency-mapper
type: skill
artifact-version: "1.6"
status: living
truth-level: verified
created: 2026-07-03
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: skill-foundry
generated-by-version: "1.1"
data-class: public
related: ["[[sp-scope-dependency-mapper]]", "[[ai-refinement]]", "[[platform-stakeholder-register]]"]
---

# Scope & Dependency Mapper

The boundary-drawing step of the `ai-refinement` pipeline: given a confirmed
problem statement and stakeholder tag list from `context-elicitation`, it
produces the scope package — in/out-of-scope, classified dependencies, risks —
and annotates the item with the register coalition it satisfies and the
conflict axis it triggers, so tradeoffs surface at refinement time instead of
detonating mid-build. Downstream, `field-refinement-cadence` consumes the
package as pre-filled field content.

## Flow Diagram

```mermaid
flowchart LR
    Start(["Trigger: confirmed problem<br/>statement + stakeholder tags"]):::start --> S1["Step 1 — Scope boundaries<br/>Derive in-scope / out-of-scope"]:::process
    S1 --> S2["Step 2 — Dependencies<br/>Classify blocking / informational;<br/>sweep adjacents &amp; constraint-setters"]:::process
    S2 --> S3["Step 3 — Coalition &amp;<br/>conflict-axis annotation"]:::process
    S3 --> G{"Triggered axis has a<br/>decision-owner?"}:::decision
    G -->|No| E["Escalation advisory<br/>IT Leadership / Portfolio &amp; Sourcing"]:::halt
    E --> S4
    G -->|Yes| S4["Step 4 — Split detection<br/>+ risk identification"]:::process
    S4 --> C["Step 5 — Confirm<br/>scope package with user"]:::process
    C --> Output(["Output: confirmed scope package<br/>+ annotations + advisories"]):::output

    classDef start fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef process fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef decision fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef output fill:#14532d,stroke:#4ade80,color:#dcfce7
    classDef halt fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

## Triggering intent

- **Fires on:** Stage 03 of `ai-refinement` (a confirmed problem statement
  exists); "map the scope and dependencies," "what's in and out for this item?"
- **Does not fire on (near-misses):** framing the problem itself
  (`context-elicitation`); drafting summary/AC/dates
  (`field-refinement-cadence`); portfolio ranking or roadmap sequencing;
  dependency mapping for items outside a refinement run.

## Method

1. **Scope boundaries.** From the confirmed problem statement, enumerate what
   the item explicitly covers (the in-scope part) and explicitly excludes and why
   (the out-of-scope part — at least one named exclusion; "everything else" fails).
   Both parts go in one `scope` field, "In scope:" then "Out of scope:".
   No scope element may lack a corresponding problem element.
2. **Dependency identification and classification.** Every dependency is
   **blocking** (cannot proceed without resolution) or **informational**
   (awareness only) — the taxonomy forces the call; neither all-blocking nor
   none-blocking is credible. Then sweep the tagged stakeholders' *Adjacent*
   and *Constraint-setter* register entries for dependencies the user hasn't
   named — integration seams and guardrails are where unstated dependencies
   live. *Worked example:* an access-management item tagged with its
   producing team must be checked against the identity and HR systems-of-record
   teams — an aligned coalition — for lifecycle-feed dependencies. When Stage 01's
   supporting-context set holds architecture material (a SAD, HLD/LLD, or
   topology diagram), additionally sweep its integration seams: every system
   boundary the diagram draws through this item's scope is a candidate
   dependency, cited to the document, classified like any other, and
   user-confirmed — the document proposes, the user decides.
3. **Coalition and conflict-axis annotation.** If a stakeholder register is
   loaded for this domain: per its usage rules, name the coalition the item
   satisfies (batch those stakeholders' input; expect fast consensus) and the
   conflict axis it triggers. A triggered axis requires a named decision-owner
   and recorded rationale; if unresolved, emit an escalation advisory —
   producer ⟷ constraint-setter conflicts to IT Leadership (16), "worth doing
   at all" conflicts to Portfolio & Sourcing (17). If Stage 01 flagged
   **ungrounded mode** (no register loaded for this domain), ask the user
   directly whether any parties or priorities are in tension over this item,
   and record what they say in the same shape — a named tension plus a
   decision-owner — without inventing a coalition or axis name the register
   doesn't provide. **This step is never skipped, register or no
   register.** For Feature and above the result is a named confirm at the
   checkpoint; for smaller types it is an inferred line. The skill routes;
   it never decides the conflict.
4. **Split detection and risks.** If in-scope covers multiple distinct
   deliverables, recommend decomposition per the work-item hierarchy. Flag
   technical, operational, and timeline risks (optional for `solution_epic`
   and `portfolio_epic`); treat register hard constraints (e.g., Growth vs.
   Physical Limits) as non-negotiable risks, not tradeoffs. When the
   supporting-context set holds a prior completed process of the same type
   in the same area (most common for operations-focused items — OS upgrades,
   hardware refreshes), mine it for risks actually encountered and
   duration/effort reference, cited to the record — after confirming with
   the user that the precedent's conditions still hold; never copy its scope
   or risk list forward unexamined.
5. **Confirm the package.** Present in-scope, out-of-scope, dependencies,
   annotations, risks, and any advisories; obtain explicit user confirmation.

## Inputs and grounding

Reads: Stage 02 outputs (confirmed problem statement, value, stakeholder tag
list), the work-item schema from Stage 01, the stakeholder-register grounding
status from Stage 01, the Stage 01 supporting-context document set with its
research record and work-focus classification (when present), and the
platform stakeholder register (or its domain instance), if loaded. Grounding rules: in grounded mode, coalition and
conflict-axis names must be quoted from the register — never invent a
coalition; in ungrounded mode, name the tension in the user's own terms rather
than forcing a register vocabulary that doesn't exist for this domain.
Dependencies must name real systems/teams the user, register, or a cited
supporting-context document surfaced, not plausible-sounding ones; say "none
identified" rather than pad the risk list. A dependency or risk seeded from
a document carries its citation and is user-confirmed — never silently
accepted from the document.

## Data boundary

- Handling role: ceiling (dependency lists may name internal systems and
  teams; never credentials or connection strings).
- Sanctioned engines: Rovo and Copilot, per the employer matrix.

## What this skill is not

- **Not a problem framer** — vague context goes back to `context-elicitation`.
- **Not a field drafter** — the scope package is content for
  `field-refinement-cadence` to place, not a finished ticket.
- **Not a decision-maker** — it surfaces conflict axes and routes escalations;
  humans own every tradeoff decision.
- **Not a portfolio tool** — one item per run; ranking the backlog belongs to
  Portfolio & Sourcing processes.

## Review criteria

A single output of this skill is acceptable when:

1. In-scope is bounded and every element traces to the problem statement.
2. Out-of-scope names at least one real exclusion with a reason.
3. Every dependency carries exactly one classification (blocking /
   informational), and at least the tagged Adjacent/Constraint-setter entries
   were swept (check the transcript).
4. Coalition and conflict-axis annotations quote register entries (grounded)
   or the user's direct answer (ungrounded); every triggered axis has a
   decision-owner or an escalation advisory naming the correct escalation
   target.
5. Split detection was evaluated with a stated result (recommended or not, and
   why).
6. Step 3 (coalition/conflict-axis annotation) ran and was never skipped: a
   named confirm for Feature and above, an inferred line shown to the user
   otherwise.
7. The user confirmed the package at the path checkpoint (or inline, with
   step-through). On the Scaffold path, either part of `scope` and the
   dependency list may hold open questions, written as questions.
8. Any dependency or risk seeded from a supporting-context document (SAD
   integration seam, prior-process record) cites that document and was
   user-confirmed, and prior-process precedents were checked for
   type-and-area match before being mined.

## Changelog

- **1.6** (2026-12-13) — Data boundary in scheme-neutral roles. Log: `2026-12-13-data-class-sweep`.
- **1.5** (2026-12-12) — Maturity paths supersede fast-track mode (ai-refinement HUB 1.28): the coalition/conflict-axis annotation becomes a named confirm for Feature and above, the package is confirmed at the path checkpoint, and Scaffold allows open questions in `scope` and dependencies. See `icp-flows/ai-refinement/decision-log/2026-12-12-maturity-paths-supersede-fast-track.md`.
- **1.4** (2026-12-12) — In scope and out of scope are now one `scope` field with two labeled parts (ai-refinement `scope_single_field`; work-item-schemas 1.9). See `icp-flows/ai-refinement/decision-log/2026-12-12-sharepoint-ready-restructure.md`.
- **1.3** (2026-07-21) — Supporting-context research consumption, tracking
  the flowspace's `supporting_context_research` house amendment: Method
  step 2 additionally sweeps the integration seams of architecture material
  (SAD, HLD/LLD, topology diagram) from Stage 01's supporting-context set
  for candidate dependencies (cited, propose-not-decide); Method step 4
  mines prior completed same-type/same-area processes for risks encountered
  and duration reference, precedent-checked and user-confirmed. New inputs
  (supporting-context set, research record, work-focus classification) and
  review criterion 8. `truth-level` moves from `verified` to `to-review`
  pending a gate re-run. Both adapters regenerated. See
  `../../icp-flows/ai-refinement/decision-log/2026-07-21-supporting-context-research.md`
  and
  `../../skill-foundry/decision-log/2026-07-21-supporting-context-skill-revision-pass.md`.
- **1.2** (2026-07-07) — Method step 4's risks-optional conditional extended
  from `solution_epic` only to `solution_epic` and `portfolio_epic`, tracking
  the work-item-schemas registry's 1.2 addition of `portfolio_epic` to the
  refinable set. `truth-level` moves from `verified` to `to-review` pending a
  gate re-run. Adapter version stamps bumped (no prose change — neither
  adapter names `solution_epic` explicitly). See
  `../../icp-flows/ai-refinement/decision-log/2026-07-07-portfolio-epic-and-bug-type-extension.md`.
- **1.1** (2026-07-03) — Method step 3 (coalition/conflict-axis annotation)
  gains an ungrounded-mode conditional: absent a loaded stakeholder register
  for this domain, ask the user directly and record the tension/decision-owner
  in the same shape rather than forcing register vocabulary. Marked a hard
  carve-out — always interactive, in every mode. New review criterion (step 3
  ran interactively regardless of mode). Both adapters regenerated. Content
  change: pre-gate evidence re-run required — see
  `../../skill-foundry/decision-log/2026-07-03-communication-style-and-fast-track-skill-revision-pass.md`.
- **1.0** (2026-07-03) — Initial build from `sp-scope-dependency-mapper`.
