---
name: vibe-docs
description: "Keep the agent docs in docs/ in sync with the code, so any agent (in a new session, another worktree or a parallel batch) can take the project over without missing anything: English, concise, split into folders and files with paths, 3-level routing. Triggers on feature changes, DB schema, API endpoints, frontend pages, infra, testing, security, integrations, decisions, or any task completion. Also triggers on: project status, what is next, update docs, create a plan, log this, handoff, worktree, parallel session, merge pass. Core principle: read docs/MAP.md first and never load all docs at once. Human-facing docs (architecture overview, key numbers, sprint summaries) do not go here: they go to the project's hub (skill kicho-devflow)."
---

# Vibe Docs

`docs/` is written **for agents** (`.claude/rules/docs.md`). The test it must pass: an agent that knows nothing about
the project, working in a new session or in another worktree, can take the project over from `docs/` plus git without
missing anything. Docs for people are a separate set in the project's hub (skill `kicho-devflow`). Never copy one
set into the other.

## Writing rules
- English, concise, but complete: never drop a fact the next agent needs. Prefer facts, tables, lists and paths;
  write prose only for a reason or a flow.
- Refer to code by path (`src/billing/invoice.ts`) instead of copying it. Write what the code cannot say: why,
  contracts, constraints, gotchas, commands, env vars, where things run, what is unfinished.
- Describe the current state. Replace outdated lines instead of appending notes; git keeps the history.
- When you move, merge or shorten a doc, carry every still-true fact into its new place.
- One topic per file. Split a file when it grows past about 200 lines, and route the parts through `_summary.md`.
- Never write secrets, tokens or personal data.

## 3-level routing
```
Level 1  docs/MAP.md              one line per folder or file, read ALWAYS (~500 tokens)
Level 2  <folder>/_summary.md     one table row per item (~200 tokens)
Level 3  <folder>/<item>.md       detail, load ONLY to change or deeply understand that item
```
Most tasks need only Level 1 and Level 2. Do not load detail files just to check something; the summary table is
enough for most decisions. After a change, update bottom-up: detail, then `_summary.md`, then MAP.md.

## Folders (created when there is content, never empty)
```
docs/
  MAP.md
  00_schedule/      roadmap, milestones
  01_requirements/  feature specs
  02_architecture/  components, flows, decisions.md, gotchas
  03_database/      tables
  04_api/           endpoints grouped by module
  05_frontend/      routes, pages, state
  06_infra/         deploy, dev environment, Docker, CI/CD, env vars
  07_testing/       test groups, commands, edge cases
  08_security/      auth flows, roles, secrets handling
  09_integrations/  third-party services
  99_progress/      todo.md, handoff.md, features.md, sessions/<branch>.md
```

## When to update, and what the doc holds
| Done | Update | It holds |
|---|---|---|
| Timeline or milestone set | `00_schedule/roadmap.md` | phases, milestones, deadlines |
| Feature planned | `01_requirements/_summary.md` + `<feature>.md` | scope, user stories, acceptance criteria, what is out |
| Tech or architecture choice | `02_architecture/decisions.md` | one row: id, date, decision, why, options rejected |
| Trap found or limitation accepted | `02_architecture/gotchas.md` | symptom, cause, what to do instead |
| Tables or columns changed | `03_database/_summary.md` + `<table>.md` | columns, types, indexes, relations, migration notes |
| Endpoints changed | `04_api/_summary.md` + `<module>.md` | request, response, errors, auth, examples |
| Pages or routes changed | `05_frontend/_summary.md` + `<group>.md` | route, components, state, behaviour |
| Deploy, infra or env changed | `06_infra/<topic>.md` | hosts, paths, commands, env vars, how to roll back |
| Tests added or changed | `07_testing/<group>.md` | what each group covers, commands, edge cases |
| Auth, roles or keys changed | `08_security/<topic>.md` | flow, roles, permissions, where secrets live (never the values) |
| Third-party service added | `09_integrations/<service>.md` | config, SDK usage, webhooks, limits, costs |
| Feature done | `99_progress/features.md` | date, feature, status, link to its spec |
| Task done | `99_progress/todo.md` | doing, next, done with dates |
| Session ends or `/clear` | `99_progress/handoff.md` | main-line state (below) |
| Milestone or stop on a parallel branch | `99_progress/sessions/<branch>.md` | branch state (below) |

Each change on the main line also updates the folder's `_summary.md` (when it has one) and the MAP.md line. On a
parallel branch, leave those to the merge pass.

## _summary.md
One table with one row per item, under 50 lines, and a link to the detail files. Put related items in the same row.
Use columns that fit the folder:
- database: Table | Purpose | Relations;
- API: Method | Path | Description | Auth;
- frontend: Route | Page | Components | Description;
- requirements: Feature | Status | Scope.

Example:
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
One line per folder (pointing to its `_summary.md`) or per single file. Keep each line to about 15 words, with the key
nouns and counts, and end it with the date:
```
# Project Map
> Updated: 2026-03-03 | Docs: 9

## 03_database
- `03_database/_summary.md` -- 3 tables: users, posts, comments (2026-03-03)
```

## Doc header
```
# <Title>
> Updated: YYYY-MM-DD | Status: draft/active/done
```

## Session start
1. `docs/MAP.md`, then `docs/99_progress/handoff.md`.
2. `git status`, `git log --oneline -5`, `git worktree list`.
3. `docs/99_progress/sessions/<your branch>.md` if it exists.
4. `docs/99_progress/todo.md`, the relevant `_summary.md`.
5. Only the detail files the task needs.

## handoff.md (main line, updated at the end of each session and by each merge pass)
```
# Handoff
> Updated: YYYY-MM-DD HH:MM

## Live
- What runs where (commit, host), link to 06_infra

## In progress
- Main line: unfinished work, broken things
- Worktrees / sessions: branch, path, goal, `sessions/<branch>.md`

## Waiting for the owner
1. Decision or action, with where to answer

## Next
1. Highest priority

## Recent decisions
- Chose X over Y: reason (D-n)
```

## sessions/<branch>.md (one per parallel branch, deleted after its merge)
```
# <branch>
> Updated: YYYY-MM-DD HH:MM | Worktree: <path> | Base: <commit>

## Goal
## Done
- Change (paths)
## Left
- Step, how to test it
## Decisions / open questions
## Touched
- Areas, files, migrations, docs to fold in at merge
```

## Merge pass
1. Fold each merged branch's session note into the topic docs.
2. Update `_summary.md`, MAP.md and the handoff.
3. Delete the merged notes.
4. If two branches generated migrations or doc rows with the same number, regenerate them once on the merged code.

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

## New project
If there is no `docs/` yet, create `MAP.md` (headers only), `99_progress/todo.md` and `99_progress/handoff.md`.
Create everything else when there is content for it.
