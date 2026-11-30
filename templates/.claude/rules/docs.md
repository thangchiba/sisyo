# Docs and Code Rule

The owner's rules (2026-11-30) for every project. There are two sets of docs, for two kinds of readers, and code
that explains itself. A project's `SISYO.md` may be stricter, never looser.

## Agent docs: `docs/` in the repo
Readers: agents. **Test:** an agent that knows nothing about the project, working in a new session or in another
worktree, can take the project over from `docs/` plus git without missing anything and without asking. Be concise,
but never drop a fact that the next agent needs.
- English. Prefer facts, tables, lists and paths; write prose only for a reason or a flow that needs it. Skip
  greetings, padding and retellings of the code.
- 3-level routing: `docs/MAP.md` → `<folder>/_summary.md` → detail file. One topic per file. Split a file when it
  grows past about 200 lines.
- Refer to code by path (`src/auth/service.ts`) instead of copying it. Write what the code cannot say: why,
  contracts, constraints, gotchas, commands, env vars, where things run, what is unfinished.
- Describe the current state. Replace outdated lines instead of appending notes; git keeps the history.
- When you move or shorten a doc, carry every still-true fact into its new place. Never delete a fact just to make a
  file shorter.
- After a change, update the detail file, then `_summary.md`, then the MAP.md line (skill `vibe-docs`).
- When a feature is done, add one line to `99_progress/features.md`.

## Sessions, worktrees, handoff
- `99_progress/handoff.md` holds the state of the main line:
  - what is live and where;
  - what is in progress, including active worktrees and sessions (branch, path, goal, link to their note);
  - what waits for the owner;
  - what comes next.
  It is as long as it needs to be.
- **Parallel work** (a worktree, a parallel session or an agent batch on its own branch): keep a note in
  `99_progress/sessions/<branch>.md`. It records:
  - goal, branch, worktree path, base commit;
  - status: done, left to do, how to test;
  - decisions taken and open questions;
  - the areas and files touched.
  Update it at each milestone and before you stop, so another agent can continue the branch.
- On a parallel branch, edit only the detail docs and your session note. Leave MAP.md, `_summary.md` and
  `handoff.md` to the merge pass, so branches do not conflict on them.
- The merge pass does four things:
  1. folds each session note into the topic docs;
  2. updates `_summary.md` and MAP.md;
  3. updates the handoff;
  4. deletes the notes of merged branches.
- Session start:
  1. read MAP.md and the handoff;
  2. run `git status`, `git log --oneline -5` and `git worktree list`;
  3. read `99_progress/sessions/<your branch>.md` if it exists;
  4. read `todo.md` and the relevant `_summary.md`.
- Before a session ends, or before `/clear`, update the handoff (or your session note on a parallel branch).

## Human docs: the project's hub
Readers: the owner and other people. Goal: understand the system in a few minutes.
- Location: the project's Kicho hub when it has one (`.kicho-devflow.json`, skill `kicho-devflow`), written in the
  owner's language.
- Short and plain. Cover the architecture, the main techniques and why they were chosen, and the key numbers
  (performance, tests, data sizes, costs), plus one summary per sprint.
- Leave out code-level detail, long path lists and agent task progress.
- Write for a person. Never paste agent docs there, and never put human prose into `docs/`. When the sources of these
  pages are kept in the repo, keep them outside `docs/` (for example `kicho-pages/`).

## Code reads like prose
- Names say what a thing is or does:
  - functions are verb phrases (`sendReminderEmail`);
  - booleans are questions (`isExpired`, `hasPaidPlan`);
  - values are nouns, with units where needed (`timeoutMs`, `priceYen`).
  Use only abbreviations everyone knows.
- Keep functions small, with one job each. If a block of code needs a heading, extract it into a function named
  after that heading.
- No comments. Rename or extract code instead. Write a comment only for what the code cannot say:
  - why a choice that looks wrong is right (a workaround and its bug link, a spec or law, a security reason);
  - where a magic value comes from;
  - doc comments that tooling publishes (the API of a public package).
- In code you change, delete the comments that the names now say. Never sweep comments out of the whole repo.
