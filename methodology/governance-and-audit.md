---
id: governance-and-audit
title: "Governance and Audit — The Gates"
type: specification
artifact-version: "1.4"
status: living
truth-level: to-review
created: 2026-07-02
updated: 2026-12-13
source: human+ai
data-class: public
related: ["[[provenance-spec]]", "[[source-repo-protocol]]"]
---

# Governance and Audit

The controls that make an AI-heavy pipeline defensible: what gets checked, by whom, when, and what evidence it leaves. These are house practice, designed to be legible to workplace compliance frameworks (human-oversight expectations of the kind analyzed for EU AI Act Article 14; the "govern / map / measure / manage" framing of NIST AI RMF) without claiming conformance to any of them. **Your employer's policies override this document everywhere they touch.**

---

## 1. The standing rule

> **Every AI-generated work product is the responsibility of its human owner.** AI output is unverified by default. It becomes reliable only after a qualified human has quality-gated it (is it correct, complete, fit for purpose?) and source-reviewed it (are its claims, code, and citations actually grounded?). The structures below exist to make that review cheap, visible, and provable — not optional.

---

## 2. Gate 1 — Data classification at intake

Before any content enters an AI tool or an ICP structure:

1. Classify it, using **your employer's scheme**. This repo does not know your classes and does not guess them.
2. Check the class against your **sanctioned-tool matrix**: which classes may enter which tools (Rovo, Copilot, each external system). Together, the scheme and the matrix are your **classification binding** (`classification-binding-template.md` lists what it must answer). Keep it in your tenancy, and point the agent at it from the agent's own configuration (its instructions or knowledge), so every run finds it.
3. Stamp `data-class` in the artifact's frontmatter/page properties with a class name from your scheme. Highest-classified content in the document sets the class.

A stage's **Data boundary** field (stage-contract extension) re-applies this check per stage, using the data-handling roles in `provenance-spec.md`: the stage declares `ceiling` (or `publishable`), and the binding says what that means for the stage's engine. Content `above-ceiling` halts that source. A handoff into a stage whose boundary excludes the receiving engine is invalid. With no binding found, the run takes the degrade path in `provenance-spec.md`.

## 3. Gate 2 — Foreign-material vetting

External starters (vendor prompts, public repos, colleagues' templates, READMEs) pass the [intake vetting checklist](../skill-foundry/templates/intake-vetting-checklist.md) before normalization: provenance, maintenance, **license/IP**, and a security read (including prompt-injection review of any instructions the material would have an agent execute). Failing material is dropped with a logged reason. Vetting is required, not optional; dropping is a normal outcome.

## 4. Gate 3 — Human verification

`truth-level: verified` is promoted only by a human, only with evidence:

- **Who** reviewed, **when**, and **what they checked** — recorded as a decision-log entry. A merge-request approval naming the reviewer is acceptable *supplementary* evidence alongside it (see `source-repo-protocol.md` §3), but does not by itself satisfy the rule — it still needs who/when/what-checked.
- For flowspaces: the three validation gates in `flow-foundry/foundry-spec.md` (structural completeness, Layer-3 status declared, human dry-run).
- For skills: the review checklist in `skill-foundry/foundry-spec.md`, including a live test on the target engine.
- The `Verify` field of a stage contract defines the check; **running it leaves a record** — a one-line result in the run's decision log, not a silent nod.

Agents and foundries never perform this promotion, never move artifacts to `completed-*` folders, and never mark reviews passed. If you automate everything else, do not automate this.

## 5. The decision log

Each foundry (and each instantiated flowspace) carries a `decision-log/` folder — `YYYY-MM-DD-<slug>.md`, stamped `type: decision-log`. An entry is earned by any non-obvious call:

- a triage drop and its reason,
- a security or license flag,
- a structural choice (stage added/merged, boundary redrawn),
- a verified promotion (the review evidence itself),
- a deviation from a contract mid-run and why.

Entry shape — keep it to ~10 lines: **what was decided / by whom / the alternatives considered / the reason / what it affects.** The log is the audit trail *and* the improvement corpus: a periodic read-through of accumulated entries is how the foundries themselves get revised.

## 5a. Pointer-section discipline

Any in-file section whose job is to summarize and cite decisions — a
`SKILL.md`'s or spec's `## Changelog`, a flowspace `HUB.md`'s `## Known
gaps` — is a **pointer, not an archive**. Keep each entry to 1–3 sentences:
what changed and its current status. Full rationale, options considered,
and grounding belong exclusively in the decision-log entry the pointer
cites. Reproducing that material in the pointer section is the same
violation, in the other direction, that this section's ~10-line
decision-log discipline exists to prevent — the two rules are one contract:
detail lives once, in the decision log; everything that cites it stays
terse.

## 6. AI-contribution disclosure

The `source` field (`human` / `human+ai` / `ai`) is the disclosure mechanism, stamped at authoring time and preserved through revisions. Where a deliverable leaves the ICP structure (a report shipped to stakeholders, code merged to a product repo), carry the disclosure with it in whatever form the destination supports — a footer, a PR description line, a page property. Do not strip provenance at the boundary; that is where it matters most.

## 7. Retention and supersession

- Nothing is silently deleted: retired artifacts go `status: dead`; replaced ones go `status: replaced` + `superseded-by`.
- Specs and foundries carry changelogs; version bumps are dated and reasoned.
- Decision logs are append-only.
- An editorial-only pass on a `verified` artifact — one that changes no
  guardrail, schema, or behavior, e.g. trimming a pointer section back to
  §5a's discipline — still needs the operator's go-ahead, a version bump,
  and a decision-log entry, but may re-promote on a lightweight structural
  confirmation rather than a full gate re-run, at operator discretion,
  recorded the same as any promotion.

## 8. Periodic audit pass

Quarterly (or before any formal review), run and record:

1. **Structural re-validation** — re-run validation gate 1 against promoted flowspaces (`flow-foundry/foundry-spec.md` §6); report findings, never re-promote.
2. **Gate sampling** — pick N recent `verified` artifacts; confirm each has review evidence (provenance rule 5).
3. **Classification sampling** — pick N artifacts; confirm `data-class` matches content under your binding and no boundary was crossed. A grep for missing or invalid `data-class` frontmatter across the source-repo is a cheap starting list.
4. **Backlog hygiene** — starters stuck in backlogs older than a set age are re-triaged or dropped.
5. **Decision-log synthesis** — read the quarter's entries; propose foundry/spec revisions from what they teach.

The audit pass produces one decision-log entry summarizing findings and actions.

---

## Changelog

- **1.4** (2026-12-13) — Gate 1 made scheme-neutral: classes and the sanctioned-tool matrix come from the operator's classification binding, located through the agent's own configuration; stage boundaries use the data-handling roles. Rationale: `flow-foundry/decision-log/2026-12-13-data-class-neutrality.md`.
- **1.3** (2026-08-05) — Added §5a "Pointer-section discipline": Changelog and
  Known-gaps sections are pointers, not archives — 1–3 sentences per entry,
  full rationale stays in the cited decision-log entry only. Added a §7
  bullet covering editorial-only passes on `verified` artifacts (version
  bump + decision-log entry required; re-promotion may be a lightweight
  check, not a full re-gate). Raised directly by the operator, applying the
  Interpretable Context Methodology (ICM) sibling project's routing-file
  discipline. Rationale: `flow-foundry/decision-log/2026-08-05-pointer-section-discipline.md`.
- **1.2** (2026-07-16) — Aligned with the architecture correction (GitLab as sole source of truth, `source-repo-protocol.md` 2.0): sanctioned-tool matrix wording now names external systems rather than mirror surfaces; supplementary review evidence is MR approval rather than Confluence change-comments; the audit pass's mirror drift check (moot with one surface) is replaced by structural re-validation of promoted flowspaces; CQL-driven sampling replaced by frontmatter greps.
- **1.1** (2026-07-03) — Noted CQL-driven drift/classification sampling and Confluence version change-comments as supplementary (not sufficient) review evidence, per `source-repo-protocol.md` §7. *(Superseded by 1.2.)*
- **1.0** (2026-07-02) — Initial gates.
