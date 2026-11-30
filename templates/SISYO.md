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
- `docs/` -- for agents: English, concise but complete enough that any agent (new session, other worktree) takes over without missing anything; 3-level routing `MAP.md` → `_summary.md` → detail files.
- Human docs -- for people, in the project's hub (Kicho, skill `kicho-devflow`) when it has one: architecture, main techniques, key numbers, sprint summaries.

Session start -- in order:
1. `docs/MAP.md`, then `docs/99_progress/handoff.md` -- scope, live state, work in progress
2. `git status`, `git log --oneline -5`, `git worktree list` -- where you are, parallel branches
3. `docs/99_progress/sessions/<your branch>.md` -- if you continue a parallel branch
4. `docs/99_progress/todo.md` and the relevant `_summary.md`
5. ONLY the detail docs needed for the task

During work -- vibe-docs keeps `docs/` in sync, bottom-up: detail → `_summary.md` → MAP.md (on a parallel branch: detail docs + your session note; the merge pass does the rest).

Before `/clear` or the end of a session -- update `docs/99_progress/handoff.md` (or your session note).
