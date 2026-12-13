---
id: documentarian-stage-07
title: "documentarian · Stage 07 — Custody & Close"
type: stage-context
stage: 7
review-intensity: heavy
artifact-version: "1.3"
status: living
truth-level: verified
created: 2026-07-15
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.4"
data-class: public
related:
  - "[[documentarian]]"
  - "[[custody-model]]"
  - "[[sp-doc-custodian]]"
  - "[[documentarian-commit-packet]]"
---

# documentarian · Stage 07 — Custody & Close

## Inputs

- Committed page URLs + labels/properties for every work-order line committed this job. Source: Stage 06. Required: Yes.
- Confirmed doc work order (including archive-proposal lines and struck lines). Source: Stage 03. Required: Yes.
- Audit report preamble (tree-audit jobs). Source: Stage 03. Required: If applicable.
- Recorded open-section waivers. Source: Stage 06. Required: If applicable.
- Doc-registry index (current state). Source: `../reference/custody-model.md` → registry location set at instantiation. Required: Yes.
- Per-item archive confirmations. Source: User. Required: If archive lines exist.
- Commit packet (work order, archive proposals, struck lines, audit preamble, registry index location) + Stage 06 results from this executor session. Source: Producing engine via the user; Stage 06. Required: If split-engine run.

## Process

`Layer-3: TBD — skill-primer-brief filed (sp-doc-custodian). The
archive-confirmation dialogue (step 3) is inline — the judgment protocol is
this flowspace's own. provenance-stamper (verified, produced-skills/) is
referenced for stamping any run artifacts landing in the source-repo.`

Runs once per job, after the Band ③ loop drains. This stage is the seam
where standing agent-custodians eventually attach — its contract is written
so a scheduled custodial run can execute it without a preceding Bands ②–③
authoring pass (registry upkeep and review scheduling stand alone).

**In a split-engine run**, this stage runs in the same Rovo session that ran
Stage 06 from the commit packet (`../reference/commit-packet.md`). The
packet supplies the Stage 03 work order, archive proposals, struck lines,
audit preamble, and the registry index location; this session's own Stage 06
results supply the committed URLs and waivers. Steps 1–5 run unchanged, and
the step 5 job summary goes into the return slip. A job split across several
packets runs this stage once, after the last packet, with the earlier
packets' return slips supplied.

1. **Registry bookkeeping** — update the doc-registry index per
   `../reference/custody-model.md`: one row per document touched this job
   (id, doc type, surface, owner, last-verified date, review-by date,
   status). New documents get rows; updated documents get refreshed
   last-verified and review-by dates; waived open sections are noted on the
   row until resolved.
2. **Freshness stamping** — set each committed page's review-by page property
   per its doc type's cadence in the registry (the custody model defines the
   cadences). A document with waived open sections gets a shortened
   review-by, so the open sections resurface instead of fossilizing.
3. **Archive execution — per-item human confirmation, no exception** — for
   each archive line in the work order: present the page, the staleness
   evidence from the audit/dossier, and what links to it; obtain an explicit
   per-item confirmation; then archive per the tenant's confirmed mechanism
   (archive space, archive label, or native archiving — fixed at
   instantiation per the custody model). **Archive, never delete.** A
   declined confirmation converts the line to a registry note
   (`archive-declined`, with date) rather than silently vanishing.
4. **Custody scheduling** — record the next custody review date for the
   touched tree/space (the custody model's cadence), so the next tree-audit
   job has a due date rather than depending on someone remembering.
5. **Session close** — produce the job summary: work-order lines committed /
   waived / struck, archive actions taken / declined, registry rows touched,
   open sections outstanding with owners, handoff packages produced. The
   summary is the run's record for the decision log.

## Outputs

- Updated doc-registry index rows. Consumed by: Future runs, custodial audits. Format: per the custody-model row shape.
- Review-by page properties set. Consumed by: Confluence pages (custody metadata). Format: page properties.
- Archive actions record (executed / declined, per item, with confirmations). Consumed by: Run decision log, audit. Format: list.
- Next custody review date for the touched tree. Consumed by: Future tree-audit trigger. Format: date + scope.
- Job summary. Consumed by: User / audit. Format: structured summary.

## Verify

Cross-stage trace: every page URL Stage 06 committed this job has a
corresponding registry row with a review-by date, and every archive action
executed has a matching per-item user confirmation recorded — count them:
committed pages = touched registry rows (for this job's lines); archives
executed = archive confirmations. The failures these catch are committed
documents falling outside custody (unstamped, untracked — the exact failure
this flow exists to prevent) and an archive without its confirmation.
Running these checks leaves a one-line result in the run's decision log.

- [ ] Every Stage 06 committed page has a registry row (new or refreshed)
- [ ] Every registry row touched this job carries a review-by date per its
      type's cadence (shortened where open sections were waived)
- [ ] Every executed archive has a recorded per-item confirmation; declined
      archives converted to `archive-declined` registry notes
- [ ] Nothing was deleted
- [ ] Next custody review date recorded for the touched scope
- [ ] Job summary produced and matches the work order line-for-line
      (committed / waived / struck accounted for)
- [ ] In a split-engine run, the job summary and archive record were written
      into the return slip and shown to the user as the final output

## Review

- **Reviewer:** operator (or delegate)
- **Intensity:** heavy — last stage per the U-curve default, and
  independently: archive and lifecycle calls are judgment about what the
  organization keeps relying on, not mechanics; this is also the boundary a
  future agent-custodian operates at, so its review discipline is the
  precedent that mode inherits.
- **Evidence:** the job summary, the archive-confirmation records, and the
  registry rows cited in the run's decision log entry.

## Data boundary

- **Handling role this stage works at:** `ceiling`
- **Sanctioned engines for this stage:** Rovo — registry rows, page
  properties, and archive actions are all Atlassian-side writes.
- Archive actions move content within the tenant; nothing leaves the
  platform, and nothing is destroyed.
- A handoff into this stage from an engine outside this boundary is invalid —
  stop and re-route.
