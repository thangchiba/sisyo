---
name: vibe-docs
description: "Keep the agent docs in docs/ in sync with the code: English, as short as possible, split into folders and files with paths so an agent finds and fixes one fact quickly. Triggers on feature changes, DB schema, API endpoints, frontend pages, infra, testing, security, integrations, decisions, or any task completion. Also triggers on: project status, what is next, update docs, create a plan, log this, handoff. Core principle: read docs/MAP.md first and never load all docs at once. Human-facing docs (architecture overview, key numbers, sprint summaries) do not go here: they go to the project's hub (skill kicho-devflow)."
---

# Vibe Docs

`docs/` is written **for agents**: English, as short as possible, and easy to find, load and fix
(`.claude/rules/docs.md`). Docs for people are a separate set in the project's hub (skill `kicho-devflow`); never
copy one set into the other.

## Writing rules
- Facts, tables, lists, paths. No prose, no greetings, no story of how something was built.
- Refer to code by path (`src/billing/invoice.ts`) and do not copy it. Write only what the code cannot say: why,
  contracts, constraints, gotchas, commands, env vars.
- Describe what is true now. Replace outdated lines; do not append "update:" notes. Git keeps the history.
- One topic per file, under about 100 lines. When a file grows longer, split it and route the parts through
  `_summary.md`.
- Never write secrets, tokens, personal data or private hosts.

## 3-level routing
```
Level 1  docs/MAP.md              one line per folder or file, read ALWAYS (~500 tokens)
Level 2  <folder>/_summary.md     one table row per item (~200 tokens)
Level 3  <folder>/<item>.md       detail, load ONLY to change or deeply understand that item
```
Most tasks need Level 1 + 2. After a change, update bottom-up: detail → `_summary.md` → MAP.md.

## Folders (created when there is content, never empty)
```
docs/
  MAP.md
  00_schedule/      roadmap, milestones
  01_requirements/  feature specs: scope, acceptance criteria
  02_architecture/  components, flows, decisions.md (one row per decision)
  03_database/      tables: columns, indexes, relations
  04_api/           endpoints grouped by module
  05_frontend/      routes, pages, state
  06_infra/         deploy, Docker, CI/CD, env vars
  07_testing/       test groups, commands, edge cases
  08_security/      auth flows, roles, secrets handling
  09_integrations/  third-party services: config, limits, webhooks
  99_progress/      todo.md, handoff.md, features.md
```

## _summary.md
One table, one row per item, under 50 lines, with a link to the detail files:
```
# Database Tables
> Updated: 2026-03-03 | Tables: 3

| Table | Purpose | Relations |
|---|---|---|
| users | accounts, profile | -- |
| posts | posts, draft/publish | -> users |
| comments | nested comments | -> users, posts |

Detail: `03_database/<table>.md`
```

## MAP.md
One line per folder (its `_summary.md`) or single file, at most ~15 words with key nouns and counts, ending with
the date:
```
# Project Map
> Updated: 2026-03-03 | Docs: 9

## 03_database
- `03_database/_summary.md` -- 3 tables: users, posts, comments (2026-03-03)
```

## When to update
| Done | Update |
|---|---|
| Timeline or milestone set | `00_schedule/roadmap.md` |
| Feature planned | `01_requirements/_summary.md` + `<feature>.md` |
| Tech or architecture choice | `02_architecture/decisions.md`: id, date, decision, why, rejected |
| Tables or columns changed | `03_database/_summary.md` + `<table>.md` |
| Endpoints changed | `04_api/_summary.md` + `<module>.md` |
| Pages or routes changed | `05_frontend/_summary.md` + `<group>.md` |
| Deploy, infra or env changed | `06_infra/<topic>.md` |
| Tests added or changed | `07_testing/<group>.md` |
| Auth, roles or keys changed | `08_security/<topic>.md` |
| Third-party service added | `09_integrations/<service>.md` |
| Feature done | one line in `99_progress/features.md` |
| Task done | `99_progress/todo.md` |
| Session ends or `/clear` | `99_progress/handoff.md` |

Each change also updates the folder's `_summary.md` (when it has one) and the MAP.md line.

## Doc header
```
# <Title>
> Updated: YYYY-MM-DD | Status: draft/active/done
```

## Session start (~2-3K tokens)
1. `docs/MAP.md`
2. `docs/99_progress/handoff.md`
3. `docs/99_progress/todo.md`
4. `_summary.md` of the relevant folder
5. Only the detail files the task needs

## todo.md
```
# TODO
> Updated: YYYY-MM-DD

## Doing
- [ ] Task -- `01_requirements/<feature>.md`

## Next
- [ ] Task

## Done
- [x] [YYYY-MM-DD] Task
```

## handoff.md (≤ 30 lines, rewritten each session)
```
# Handoff
> Updated: YYYY-MM-DD HH:MM

## Done
- What changed (paths)

## State
- Works / broken / in progress

## Next
1. Highest priority

## Decisions
- Chose X over Y: reason
```

## New project
No `docs/` yet: create `MAP.md` (headers only), `99_progress/todo.md` and `99_progress/handoff.md`. Create
everything else when there is content for it.
