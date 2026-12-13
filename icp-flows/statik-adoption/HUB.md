---
id: statik-adoption
title: "STATIK Adoption — Evidence-Grounded Kanban System Design"
type: flowspace
artifact-version: "1.5"
status: living
truth-level: verified
created: 2026-08-01
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.5"
data-class: public
related:
  - "[[fp-statik-adoption]]"
  - "[[statik-method-reference]]"
  - "[[board-evidence-requirements]]"
  - "[[classes-of-service-model]]"
  - "[[kanban-system-design-canvas]]"
  - "[[rollout-and-socialization-guide]]"
---

# STATIK Adoption — Evidence-Grounded Kanban System Design

This flowspace designs a Kanban system *for one named service* by working
through STATIK — the Systems Thinking Approach To Introducing Kanban — with the
service's own Jira board supplying the evidence wherever evidence exists, and
structured conversation supplying it wherever it does not. One run = one
service's Kanban system design, socialized and agreed, ready for a human to
configure.

It replaces the template rollout (copying another team's columns and WIP limits,
producing a system nobody designed for a demand nobody measured) and the unaided
STATIK workshop (answering demand and capability from memory in a room, when the
board already holds the real arrival rates and the real lead-time distribution).

The governing principle, which every stage restates in its own terms: **board
evidence proposes, humans ratify.** A Jira board is an artifact of how a team was
once told to track work — strong evidence about the system, and a poor
description of it. Every board-derived finding arrives as a proposal with its
derivation shown, and a human accepts, amends, or rejects it before it becomes a
design input. Each stage names its own version of the trap this guards against:
issue types are not work item types (Stage 03), statuses are not
knowledge-discovery activities (Stage 05), the priority field is not a class of
service (Stage 06).

**Conversation-only is a supported path, not a failure mode.** STATIK predates
and does not require a ticketing system. A service with no board, a board too
young to carry history, or a team whose board does not reflect how they actually
work all run the full method — Stage 01 declares per STATIK step which are
evidence-grounded and which are conversation-only, and that declaration travels
with the run so no later stage claims empirical support it does not have.

## Stage Flow Diagram

```mermaid
flowchart LR
    S1["1. Service Framing &amp;<br/>Source Binding<br/>review: heavy"]:::heavy
    S2["2. Sources of<br/>Dissatisfaction<br/>review: heavy"]:::heavy
    S3["3. Demand Analysis<br/>review: light"]:::light
    S4["4. Capability Analysis<br/>review: light"]:::light
    S5["5. Workflow Modeling<br/>review: heavy"]:::heavy
    S6["6. Classes of Service<br/>review: light"]:::light
    S7["7. Kanban System Design<br/>review: light"]:::light
    S8["8. Socialization &amp;<br/>Rollout<br/>review: heavy"]:::heavy

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8

    classDef heavy fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef light fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef gap   fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

> Stages 2–7 now carry their true review-intensity colors: all six skills
> were built 2026-08-01 and, following a full simulated end-to-end run (one
> synthetic service walked through all six skills in STATIK order,
> including the Stage 5→4 and Stage 6 stale-basis loop-back paths), promoted
> to `truth-level: verified` in `produced-skills/` on 2026-08-01. Evidence:
> `skill-foundry/decision-log/2026-08-01-statik-adoption-skill-batch-promotion.md`.
> **Not yet closed:** no on-engine invocation. The operator promoted this
> flowspace design to `verified` on 2026-12-12 — see Known gaps for the remaining
> operator-owned items (unreached source articles, uncalibrated
> sufficiency floors). ServiceNow ingest and the ingest history delta were
> both resolved 2026-08-01 — see below.

## Stage table

- **Stage 1: Service Framing & Source Binding.** Review intensity: heavy. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `jira-portfolio-ingest` (verified, `produced-skills/`) or `servicenow-ticket-ingest` (verified — 1.2, `produced-skills/`) for board/ticket binding + inline service framing and fitness-criteria elicitation.
- **Stage 2: Sources of Dissatisfaction.** Review intensity: heavy¹. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `fitness-and-dissatisfaction-profiler` (verified, `produced-skills/`).
- **Stage 3: Demand Analysis.** Review intensity: light. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `demand-profiler` (verified, `produced-skills/`).
- **Stage 4: Capability Analysis.** Review intensity: light. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `flow-capability-analyzer` (verified, `produced-skills/`).
- **Stage 5: Workflow Modeling.** Review intensity: heavy². Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `workflow-modeler` (verified, `produced-skills/`).
- **Stage 6: Classes of Service.** Review intensity: light. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `class-of-service-designer` (verified, `produced-skills/`).
- **Stage 7: Kanban System Design.** Review intensity: light. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: `kanban-system-designer` (verified, `produced-skills/`).
- **Stage 8: Socialization & Rollout.** Review intensity: heavy. Handling role: ceiling. Sanctioned engines: Rovo, Copilot. Layer-3: inline (one-off) — structure in `reference/rollout-and-socialization-guide.md`.

¹ **Breaks the U-curve default with cause.** Every fitness criterion the rest of
the flow measures against originates here. A missed source of dissatisfaction is
not recoverable downstream: Stage 04 will faithfully measure the wrong thing and
report a healthy system.

² **Breaks the U-curve default with cause.** The commitment point is a judgment
call that silently redefines every lead-time number Stage 04 produced, and no
downstream stage can detect that it was set wrong. The board's configured
statuses are one team's historical guess at the workflow, not the workflow.

## Workflow-wide requirements

These rules apply across stages. Whatever runs this flow carries every
entry for the whole run, from where it is set to where it is checked. A
skipped entry is a defect, even when the stage file that applies it was not
retrieved.

- **WR-01 One service per run.** Each run designs the system for one named
  service. A bound board that serves more than one service halts the run,
  because two services are two runs. Set and checked: Stage 01.
- **WR-02 Board evidence proposes, humans ratify.** Every board-derived
  finding arrives as a proposal with its derivation shown. A human accepts,
  amends or rejects it before it becomes a design input. Issue types are not
  work item types, statuses are not activities, and priority is not a class
  of service. Applies: Stages 03 to 07.
- **WR-03 Mode declaration travels.** Stage 01 declares, per STATIK step,
  whether that step is evidence-grounded or conversation-only. No later
  stage claims empirical support the declaration does not give it. Set:
  Stage 01. Checked: every stage's Verify.
- **WR-04 Data class and attribution.** At the engine's ceiling at most (per the operator's classification binding), screened at Stage
  01. Dissatisfaction is attributed to a source, never to a person, and
  internal and external sources are kept separate. Set: Stage 01. Applies:
  Stage 02 onward.
- **WR-05 Evidence floors.** Report a lead-time distribution only with at
  least 30 completed items of that type, and demand only across at least
  one full arrival cycle. Below a floor, report observations, labelled as
  such. Source: `reference/board-evidence-requirements.md`. Applies: Stages
  03 and 04.
- **WR-06 Evidence trace.** Every design element names the finding that
  motivated it, or is flagged `convention — no evidence trace`. Set: Stage
  07. Source: `reference/kanban-system-design-canvas.md`.
- **WR-07 Loop back, don't patch.** A loop-back re-runs the target stage
  and every stage after it. Superseded output stays in the run record with
  the reason it was superseded. Source: Iteration, below.
- **WR-08 Read-only.** The flow writes to no external system. A human
  configures the board and publishes the design. Applies: every stage.
- **WR-09 Done means agreed.** A run ends when the stakeholders agree to the
  design at Stage 08, not when the design is drawn.

## Runtime block

- **Workflow requires:** WR-01 to WR-09 above.
- **Profile requires:** none. The service and its board are named per run.
- **Profile uses:** `jira-projects`, `team-code`, `cadence`,
  `checkpoint-style`, `output-prefs`. These are read if present and never
  asked for. A profile value never binds a board without the user's
  confirmation.
- **Harvest profile:** not adopted. Stage 01 binds sources through
  `jira-portfolio-ingest` or `servicenow-ticket-ingest`.

## Iteration

STATIK is explicitly iterative — later steps routinely invalidate earlier ones,
and that is the method working, not the flow failing. Three loop-backs are
expected often enough to be named rather than discovered:

- **4.** Back to: 3. Trigger: Capability analysis shows a "type" has two clearly different lead-time distributions — it was really two types.
- **5.** Back to: 4. Trigger: The ratified commitment point differs from the one Stage 04 assumed, so every lead-time figure needs recomputing from the new start.
- **6.** Back to: 2. Trigger: A dissatisfaction source has no class of service that would address it — the elicitation missed something, or the source is not about flow at all.

A loop-back re-runs the target stage and every stage after it. It does **not**
silently patch the earlier stage's output in place: the superseded version stays
in the run record with the reason it was superseded, because the Stage 08
conversation routinely turns on "why did this change." Stage 01's mode
declaration and each stage's Verify field are what make a loop-back safe to take.

The diagram shows the forward path only. Loop-backs are conditional and
evidence-driven rather than structural, so per the diagram guide's discipline
they are documented here instead of drawn as edges.

## Source-repo

- **Source-repo:** `<internal GitLab repo>` → `flowspaces/statik-adoption/` —
  set at instantiation, the sole source of truth for the instance.
- **External systems read:** Jira — one board, project, or filter per run,
  read-only, via the engine's native Jira capability (Stage 01 binds it; Stages
  03–05 read the bound set). ServiceNow — one table (incident, request, or a
  named custom table) per run, read-only, via `servicenow-ticket-ingest`
  (verified, built 2026-08-01 — see Known gaps); it binds identically to
  `jira-portfolio-ingest` so Stages 03–05 read the same shape regardless of
  source system. A service tracked in both binds both explicitly rather than
  merging silently. Confluence read-only where the service already
  has documented SLAs or service definitions that bear on fitness criteria
  (Stage 01–02, optional).
- **External systems written:** none. This flow produces a *design*; a human
  configures the board. Publishing the finished design to Confluence at Stage 08
  is a human act, deliberately outside the flow's write boundary.

This public copy is the sanitized *design*; instantiation happens in employer
tenancy per `methodology/source-repo-protocol.md`. At instantiation, add the
per-stage `work/` folders (Layer-4, transient) and the `handoffs/` folder — they
are deliberately absent from this design copy because they only ever hold
per-run content.

## Run procedure

1. A service owner, delivery manager, or coach opens a Kanban design cycle for
   **one named service** and speaks a trigger phrase ("run STATIK," "let's
   design a Kanban system for this service," "I want to introduce Kanban here").
2. **Stage 01** names the service, its customers, and its boundaries; binds the
   run to live Jira, an export, or conversation-only; screens data class; and
   inventories which fields and which history are actually available. It then
   elicits fitness criteria (STATIK step 1) and emits the **mode declaration** —
   per STATIK step, evidence-grounded or conversation-only — which travels with
   the run. Stage 01 halts if the bound board serves more than one service:
   two services are two runs.
3. **Stage 02** elicits dissatisfaction, internal and external kept separate,
   each attributed to a source rather than a person and each connected to the
   fitness criterion it threatens.
4. **Stages 03–04** measure the system: what arrives (demand) and how well it is
   delivered (capability), per work item type, against Stage 02's criteria.
   Board-derived where the mode declaration says so, elicited where it does not.
5. **Stage 05** models the workflow as knowledge-discovery activities, separates
   activities from queues, and sets the commitment and delivery points — the
   flow's highest-judgment boundary.
6. **Stages 06–07** design the system: classes of service with capacity
   allocation and per-class policy, then the board, WIP limits, ticket design,
   explicit policies, cadences, and metrics — every element traced to the
   evidence that motivated it.
7. **Stage 08** socializes the design with each stakeholder group from their own
   point of view, captures objections as design inputs, reworks, and returns for
   agreement. A run ends when the stakeholders agree — not when the design is
   drawn.

Human inspects at every stage boundary — that's the method, not an
inconvenience. Where a stage surfaces something that invalidates an earlier one,
take the loop-back rather than patching forward; see Iteration above.

## Known gaps

> Per `methodology/governance-and-audit.md` §5a: each entry below is a
> pointer, not an archive — 1–3 sentences plus the decision-log citation
> that carries the full rationale.

**Gap closure (2026-08-01):** all six Layer-3 skills were authored in the
same pass as this flowspace and promoted `verified` following a simulated
end-to-end live-test pass. Still open: no on-engine invocation for any of
the six. The flowspace design itself was promoted `verified` on 2026-12-12. Evidence:
`skill-foundry/decision-log/2026-08-01-statik-adoption-skill-batch-promotion.md`.

- **`fitness-and-dissatisfaction-profiler`.** Primer brief: `sp-fitness-and-dissatisfaction-profiler`. Target stage: 1–2. Status: verified — 1.0; gated 2026-08-01 on a simulated run; on-engine test pending.
- **`demand-profiler`.** Primer brief: `sp-demand-profiler`. Target stage: 3. Status: verified — 1.0; gated 2026-08-01 on a simulated run; on-engine test pending.
- **`flow-capability-analyzer`.** Primer brief: `sp-flow-capability-analyzer`. Target stage: 4. Status: verified — 1.0; gated 2026-08-01 on a simulated run; on-engine test pending.
- **`workflow-modeler`.** Primer brief: `sp-workflow-modeler`. Target stage: 5. Status: verified — 1.0; gated 2026-08-01 on a simulated run; on-engine test pending.
- **`class-of-service-designer`.** Primer brief: `sp-class-of-service-designer`. Target stage: 6. Status: verified — 1.0; gated 2026-08-01 on a simulated run; on-engine test pending.
- **`kanban-system-designer`.** Primer brief: `sp-kanban-system-designer`. Target stage: 7. Status: verified — 1.0; gated 2026-08-01 on a simulated run; on-engine test pending.
- **`servicenow-ticket-ingest`.** Primer brief: `sp-servicenow-ticket-ingest`. Target stage: 1 (ServiceNow-tracked services). Status: verified — 1.1; built and gated 2026-08-01 on a simulated run, re-promoted 2026-10-28 on operator instruction (`flow-foundry/decision-log/2026-10-28-operator-re-promotion.md`); on-engine test pending.

**ServiceNow ingest — built and promoted 2026-08-01.** Stage 01 now accepts
a live-ServiceNow or export source mode (`reference/board-evidence-requirements.md`
§7 maps its fields onto the flow's canonical set), via the new
`servicenow-ticket-ingest` skill, mirroring `jira-portfolio-ingest`'s trust
boundary. Still open: no on-engine invocation — falls back to
conversation-only or the operator-paste degrade path until the connector is
confirmed. Evidence:
`skill-foundry/decision-log/2026-08-01-servicenow-ticket-ingest-skill-build.md`
and `2026-08-01-servicenow-ticket-ingest-skill-promotion.md`.

**The ingest history delta — resolved 2026-08-01 (operator call).**
`jira-portfolio-ingest` emits point-in-time data, not the status-transition
history Stage 04's capability analysis wants; of three options (extend the
ingest skill, split ingest across skills, or accept the degrade path
permanently), the operator chose to **accept the degrade path
permanently** — `flow-capability-analyzer` already derives lead
time/throughput/due-date performance from `Created`/`Resolved` alone, and
Stage 07's WIP limits stay tuned starting points rather than derived
figures. Original framing:
`flow-foundry/decision-log/2026-08-01-statik-adoption-triage-and-scaffold.md`
§7; resolution:
`flow-foundry/decision-log/2026-08-01-statik-adoption-gap-ratifications.md`.

**The two operator-supplied source articles were unreachable.** Both
`aktiasolutions.com` and `hjavixcs.medium.com` returned HTTP 403 at the
egress proxy — an organization policy denial. The method was reconstructed
from reachable sources (named in `reference/statik-method-reference.md`);
residual risk is that the blocked Aktia piece's rollout framing may bear on
Stage 08. If the operator supplies the text, it enters as foreign material
through `skill-foundry/templates/intake-vetting-checklist.md`.

**Evidence-sufficiency floors are reasoned, not calibrated.** The design
requires ≥30 completed items per work item type before reporting a
lead-time distribution, and at least one full arrival cycle for demand
analysis — defensible defaults, not calibrated against this operator's
actual boards. Operator ratification required before the first live run.

**Capacity allocation is deliberately conservative.** Stage 06 proposes
starting allocations only where Stage 03's measured demand mix supports
them, citing that mix, with conventional figures stated separately as
context rather than recommendation. Whether this is the right balance is
open question 3 in the primer brief.

**`produced-skills/CONTEXT.md` drift — closed 2026-08-01.** Verified
directly (`diff` of the folder listing against the table): both stood at 33
entries, one-for-one, no drift — the gap was stale before this session.

## Reference material (Layer-3)

| Artifact | Location | Covers |
|---|---|---|
| STATIK Method Reference | `reference/statik-method-reference.md` (verified) | The eight steps, what each answers, the iteration rule, sources used, and the explicit note that the two operator-supplied articles were unreachable |
| Board Evidence Requirements | `reference/board-evidence-requirements.md` (verified) | Which Jira fields and history each stage needs, the live-vs-export-vs-conversation parity contract, sufficiency floors, and the per-stage degrade paths |
| Classes of Service Model | `reference/classes-of-service-model.md` (verified) | The four classes, their cost-of-delay shapes, capacity-allocation guidance, per-class policy shape, and the work-item-type-vs-class distinction |
| Kanban System Design Canvas | `reference/kanban-system-design-canvas.md` (verified) | The seven elements of a designed Kanban system and the evidence trace each must carry |
| Rollout and Socialization Guide | `reference/rollout-and-socialization-guide.md` (verified) | Stage 08's inline structure: stakeholder-group framing, the objection-to-design-change map, and the agreement test |
| Provenance spec | `methodology/provenance-spec.md` | Frontmatter rules for all artifacts |
| Governance & Audit | `methodology/governance-and-audit.md` | Gate requirements |
