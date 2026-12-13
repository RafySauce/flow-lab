# Flowspace Scaffold — the output shape

What the flow-foundry produces for one flowspace. This folder tree, as markdown with YAML frontmatter, *is* the instance form — an instantiated flowspace lives in the source-repo, the internal GitLab repository that is the sole source of truth (`methodology/source-repo-protocol.md`).

```
<flowspace-slug>/
├── HUB.md                  # the flowspace card — the hub the stage folders hang off
├── 01-<stage-slug>/
│   ├── CONTEXT.md          # six-field stage contract (see stage-context-template.md)
│   └── work/               # Layer-4 working artifacts for runs (transient; may be gitignored)
├── 02-<stage-slug>/
│   └── CONTEXT.md
├── …
├── reference/              # Layer-3 material: stable rules, style guides, skill pointers
├── decision-log/           # this instance's logged calls, YYYY-MM-DD-<slug>.md
└── handoffs/               # Rovo⇄Copilot handoff records (source-repo-protocol §4)
```

## HUB.md skeleton

```markdown
---
id: <flowspace-slug>
title: "<Flowspace Name>"
type: flowspace
artifact-version: "1.0"
status: living
truth-level: to-review          # verified only via the three gates, human-promoted
created: YYYY-MM-DD
updated: YYYY-MM-DD
owner: <accountable human>
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.0"
data-class: <class name from your scheme for the most sensitive content the instance will hold; public for a design copy in this repo>
related: []
---

# <Flowspace Name>

<Purpose paragraph — from the primer brief.>

## Stage Flow Diagram

Mermaid `flowchart LR`, one node per stage, colored by review intensity — see
`references/flow-diagram-guide.md` for syntax, palette, and the rendering
check (GitLab renders Mermaid natively).

```mermaid
flowchart LR
    S1["1. <Stage Name><br/>review: <intensity>"]:::heavy --> S2["2. <Stage Name><br/>review: <intensity>"]:::light

    classDef heavy fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef light fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef gap fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

## Stage table

| # | Stage | Review intensity | Handling role | Sanctioned engines | Layer-3 |
|---|---|---|---|---|---|
| 1 | <name> | heavy | ceiling | Rovo | <skill-id> |
| 2 | <name> | light | ceiling | Copilot | inline |
| … | | | | | |

## Workflow-wide requirements

These rules apply across stages. Whatever runs this flow carries every
entry for the whole run, from where it is set to where it is checked. A
skipped entry is a defect, even when the stage file that applies it was not
retrieved.

- **WR-01 <Rule name>.** <One-sentence rule.> Set: Stage <n>. Checked:
  Stage <n>. Source: <the stage file or reference file holding the full
  rule text>.
- **WR-0n …** (one entry per rule that spans stages; if the flow commits to
  Jira or Confluence, one entry states that a run with no write path emits
  the commit packet, `reference/commit-packet.md`, instead of writing)

## Runtime block

One place that says what a run of this flow needs, for any engine or
shared skill that reads it.

- **Workflow requires:** WR-01 to WR-0n above.
- **Profile requires:** <setup-profile keys the flow cannot start without,
  or "none">.
- **Profile uses:** <keys read if present, never asked for, or "none">.
- **Harvest profile:** <anchor, target fields, sources in scope, or "not
  used">.

## Source-repo

- **Source-repo:** <internal GitLab repo / path> — the sole source of truth for this flowspace
- **External systems touched:** <the Confluence/Jira/ServiceNow (or other) targets this flow reads from or writes to, if any — with the stage(s) that touch them>

## Run procedure

One paragraph: how a run starts, how it moves stage to stage (human inspects at each
boundary — that's the method, not an inconvenience), and where a finished run's
outputs land.

## Known gaps

Skill-primer-briefs filed from this flowspace's Layer-3 triage, with ids and
status. One to three sentences per gap — what changed, current status —
ending in a decision-log citation. Full rationale lives in the cited
decision-log entry, never here (`methodology/governance-and-audit.md` §5a).
```

Rules: the stage table matches the stage folders one-for-one (checked at validation gate 1); every WR entry names where it is set, where it is checked and its source, and the Runtime block names every WR entry and profile key the run needs (same gate); the Stage Flow Diagram matches the stage table one-for-one (same gate); `work/` contents are per-run and never block promotion; nothing in the scaffold self-declares `verified`; the Known gaps section follows the pointer-section discipline in `methodology/governance-and-audit.md` §5a — narrative re-litigation of a cited decision is not permitted at scaffold time or at any later edit.
