# ICP Flows (DONE)

## Workflow catalog

| Flow & Overview Doc | Users | Inputs | Outputs |
|---|---|---|---|
| [`ai-refinement`](ai-refinement/HUB.md) *(to-review)* | Anyone raising or decomposing a work item (TPSO lens) | A rough idea, an open mail thread or meeting, or a decided item set for bulk mode | A placement call (Explore), a labeled scaffold, one committed Jira work item, or a reviewed batch of child items |
| [`documentarian`](documentarian/HUB.md) *(to-review)* | Engineering team leads and platform owners maintaining operational docs | Evidence from Jira, Confluence, transcripts, delivered work | A created, updated, or archived SOP, MOP, runbook, SAD, KB article, or meeting page |
| [`accomplishments-digest`](accomplishments-digest/HUB.md) *(to-review)* | Engineers prepping for a performance review | A review period, the engineer's own framing of what mattered, and whichever of Jira, Confluence, Microsoft 365, and ServiceNow the session can reach | A confirmed, theme-grouped accomplishments document (with Operational load when ServiceNow ran), plus an optional styled `.docx` |
| [`accomplishments-docx-finisher`](accomplishments-docx-finisher/HUB.md) *(deprecated)* | Replaced by `accomplishments-digest` Stage 9 (Word Output) | — | — |
| [`portfolio-rationalization`](portfolio-rationalization/HUB.md) *(to-review)* | Portfolio and delivery managers running a backlog hygiene review | A live Jira project/space, or an export | A prioritized disposition packet — close/merge/rewrite/keep recommendations with evidence |
| [`statik-adoption`](statik-adoption/HUB.md) *(to-review)* | Service owners, delivery managers, or coaches | One named service's Jira/ServiceNow board, or conversation where no board exists | A socialized, agreed Kanban system design |

> **Before you invoke one:** these are complete, engine-neutral designs — you can run one directly in a chat session referencing this repo. Point your agent at [`START-HERE.md`](../START-HERE.md) first: it checks what your session actually has access to (Jira, Confluence, a connected repo, or none of it) and runs the flow within those limits, producing chat/markdown output wherever a live system isn't connected. For full, persistent, audited execution — real Jira/Confluence writes, git history as the audit trail, human-gated promotion — each flow assumes an employer-side source-repo (the GitLab instance that is the sole source of truth for that flow); see [`README.md`'s "Using what's already built"](../README.md#using-whats-already-built) for that deeper path.

Each flow's `HUB.md` frontmatter and opening paragraph are the source of truth for the summaries above; if they ever disagree, the `HUB.md` wins. Every live flow is currently `to-review` at the HUB level (each HUB's status notes say which stages and skills are `verified`); promotion of a HUB to `verified` is the operator's act.

---

The repo's top-level landing zone for **completed flowspaces**: designs that
passed all three validation gates (structural completeness, Layer-3 status
declared, human dry-run) and were promoted to `truth-level: verified` **by the
operator** — the foundry never places anything here itself.

Fed from `flow-foundry/review-flowspaces/`, where the foundry stages finished
builds for the gate; the method that gets a design here is
`flow-foundry/foundry-spec.md`, and the promotion is recorded as a
decision-log entry per `methodology/governance-and-audit.md`.

In this public repo, only sanitized, generic flowspace *designs*
(`data-class: public`) live here. Instantiated flowspaces carrying real work
content live in employer tenancy per `../methodology/source-repo-protocol.md`.
