# Docs and Code Rule

The owner's rules (2026-11-30) for every project: two sets of docs for two kinds of readers, and code that explains
itself. A project's `SISYO.md` may be stricter, never looser.

## Agent docs: `docs/` in the repo
Readers: agents. Goal: find, load and fix one fact quickly, with few tokens.
- English, as short as possible: facts, tables, lists, paths. No prose, no history, no repeating what the code says.
- 3-level routing: `docs/MAP.md` → `<folder>/_summary.md` → detail file. One topic per file, under about 100 lines.
- Refer to code by path (`src/auth/service.ts`) and do not copy it. Write what the code cannot say: why, contracts,
  constraints, gotchas, commands.
- Describe what is true now. Replace outdated lines; do not append. Git keeps the history.
- After a change: update the detail file, then `_summary.md`, then the MAP.md line (skill `vibe-docs`).
- Session start: read MAP.md, then `99_progress/handoff.md`. Before the session ends, write the handoff (≤ 30 lines).
- When a feature is done, add one line to `99_progress/features.md`.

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
