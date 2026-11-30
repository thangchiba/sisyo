# [Project Name]

## Stack
<!-- Replace with your actual tech stack -->
- Frontend: [e.g. React, Vue, Next.js]
- Backend: [e.g. Node.js, Python, Go]
- Database: [e.g. PostgreSQL, MongoDB]

## Structure
<!-- Replace with your actual project folders -->
- `src/` -- Source code
- `docs/` -- Project docs (auto-managed by vibe-docs skill)

## Commands
<!-- Replace with your actual commands -->
- `npm run dev` -- Start dev server
- `npm test` -- Run tests

## Code Rules
<!-- Add your team's coding conventions -->
- [e.g. Use TypeScript strict mode]
- Agents, tests and deploys: `.claude/rules/agents-and-tests.md` (sisyo-managed, auto-loaded): read the related code and write the tests first; parallel agents get one combined test pass; the whole test gate before production, not before a dev deploy
- Code reads like prose: names that say what things are and do, small functions, no comments except a needed note (`.claude/rules/docs.md`)

## Docs System
Two sets of docs (`.claude/rules/docs.md`, sisyo-managed):
- `docs/` -- for agents: English, as short as possible, paths to code; 3-level routing `MAP.md` → `_summary.md` → detail files.
- Human docs -- for people, in the project's hub (Kicho, skill `kicho-devflow`) when it has one: architecture, main techniques, key numbers, sprint summaries.

Session start -- read in order:
1. `docs/MAP.md` -- full project scope (~500 tokens)
2. `docs/99_progress/handoff.md` -- last session context
3. `docs/99_progress/todo.md` -- active tasks
4. Read `_summary.md` of relevant folder -- scope at a glance
5. Load ONLY the detail docs needed for current task

During work -- vibe-docs skill keeps `docs/` in sync, bottom-up: detail → `_summary.md` → MAP.md.

Before `/clear` -- always write `docs/99_progress/handoff.md` first.
