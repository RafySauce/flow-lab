---
id: classification-binding-template
title: "Classification Binding — Template"
type: template
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-13
updated: 2026-12-13
owner: operator
source: human+ai
data-class: public
related: ["[[provenance-spec]]", "[[governance-and-audit]]"]
---

# Classification Binding — Template

This repo is neutral to data classification. It never names your classes or
guesses which tools may hold them. Your **classification binding** supplies
both. Fill a copy of this template **in your tenancy**, never in this repo,
or point to the corporate guidance that already answers these questions.
Then name its location in the agent's own configuration (instructions or
knowledge), so every run finds it.

A run reads the binding once, at the start, and uses it to turn each stage's
data-handling role (`provenance-spec.md`, "Data-handling roles") into real
class names.

## 1. Scheme source

- **Authoritative source:** `<the policy, standard, or page that defines your scheme>`
- **Owner of the scheme:** `<role or team, not a person's name>`
- **Reviewed:** `<YYYY-MM>`. The binding follows the source; when they disagree, the source wins.

## 2. Classes, least to most sensitive

| Class name (your scheme's words) | One-line meaning | Publishable? |
|---|---|---|
| `<class>` | `<meaning>` | yes / no |
| `<class>` | `<meaning>` | yes / no |

`publishable` maps to every class marked yes.

## 3. Ceiling per engine

The highest class each engine may hold, from your sanctioned-tool matrix.
`ceiling` in a stage contract means this value for the stage's engine.

| Engine or store | Ceiling (highest class allowed) | Notes |
|---|---|---|
| Copilot agent | `<class>` | |
| Copilot memory | `<class>` | No audit or retention: often lower than the agent. |
| Rovo | `<class>` | |
| `<other system the flows write to>` | `<class>` | |

## 4. Always-halt content

Content that halts a source whatever its class (for example: credentials,
customer records, regulated personal data). List your policy's categories:

- `<category>`

## 5. Where to send a question

`<the role or channel that answers "may this go into tool X?">`

---

## What this template is not

- Not a scheme. Nothing here suggests class names or ceilings; the
  placeholders stay empty in this repo.
- Not a place for employer content. A filled copy lives in your tenancy.
