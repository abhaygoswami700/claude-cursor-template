# AGENTS.md

Shared instructions for AI coding agents working in this repository.

**This file is the single source of truth.** Claude Code and Cursor both read it.
Do not copy these rules into tool-specific files — point at this one instead.
If a rule needs to change, change it *here*.

---

## 1. Before you start

1. Read this file completely. It is short on purpose.
2. Read the project's `README.md` **if one exists** — it describes the *project*,
   not the agent setup (this file covers that). Skip it if there is no README.
3. **Explore before editing.** Locate the files you intend to change and the
   tests that cover them. Do not edit from memory or assumption.
4. If the request is ambiguous, ask **one** focused question rather than
   guessing at intent.
5. If a task is large, propose a short plan and wait for approval before
   writing code.

## 2. Project overview

> **Fill this section in.** Agents rely on it more than anything else here.

- **What this is:** `<one or two sentences describing the product>`
- **Primary language / runtime:** `<e.g. TypeScript on Node 20>`
- **Package manager:** `<npm | pnpm | yarn | uv | cargo>`
- **Entry point:** `<e.g. src/index.ts>`
- **Test location:** `<e.g. tests/ or src/**/*.test.ts>`

## 3. Commands

> **Fill in the real commands.** Agents should use these rather than inventing
> their own. Replace every `<cmd>` below.

| Task | Command |
| --- | --- |
| Install dependencies | `<cmd>` |
| Run dev server | `<cmd>` |
| Run all tests | `<cmd>` |
| Run a single test | `<cmd>` |
| Lint | `<cmd>` |
| Type check | `<cmd>` |
| Build | `<cmd>` |

If a command fails for environment reasons, **report the failure**. Do not
silently substitute a different command or skip the check.

## 4. Ground rules

### Read before you write
Never modify a file you have not read in this session. Never assume an API,
function signature, or config key exists — verify it.

### Keep changes small and reviewable
One logical change per pass. Prefer the smallest diff that fully solves the
problem. Do not refactor adjacent code, reformat untouched files, or "clean up"
things you were not asked to touch.

### Match the codebase
Follow the existing style, naming, structure, and error-handling patterns.
If the project already does something a particular way, do it that way — even
if you would choose differently in a new project.

### Do not add dependencies casually
Adding a package is a design decision, not an implementation detail. Ask first,
and explain what it replaces or why the standard library is insufficient.

### Tests are part of the change
If you change behavior, update or add tests. If you cannot run the tests, say
so explicitly rather than implying they passed. **Never claim a command
succeeded without its actual output.**

### Secrets and safety
- Never write secrets, tokens, keys, or credentials into any file.
- Never read from or modify `.env` files unless explicitly asked.
- Never run destructive commands (`rm -rf`, `git reset --hard`, force-push,
  dropping databases) without explicit confirmation.
- Never commit, push, or open pull requests unless asked to.

### Leave a trail
When you finish, state plainly:
- what you changed and why,
- what you verified (with real output),
- what you did **not** verify,
- anything the human needs to decide.

Report problems you notice but did not fix. Honest "I could not confirm this"
beats a confident guess.

## 5. Definition of done

A task is complete when:

- [ ] The requested behavior works.
- [ ] Relevant tests pass, **or** the failure and reason are reported.
- [ ] Lint and type checks pass, **or** the failure is reported.
- [ ] No new warnings, dead code, or debug prints were left behind.
- [ ] The diff contains only changes related to the request.
- [ ] The summary above ("Leave a trail") has been written.

## 6. Where rules live

| File | Purpose |
| --- | --- |
| `AGENTS.md` | **Canonical.** All shared rules. Edit this one. |
| `CLAUDE.md` | Thin Claude Code entry point that imports this file. |
| `.cursor/rules/project.mdc` | Thin Cursor rule that points here. |

The two tool-specific files are **pointers, not copies**. Duplicating rules
across them is how they silently drift apart — one gets updated, the other goes
stale, and the two agents start behaving differently. Keep them thin.

**One deliberate exception:** `.cursor/rules/project.mdc` repeats the seven
"Hard invariants" from § 4. Cursor loads that rule automatically but does *not*
load this file, so the duplicate is what keeps the most important constraints
present in a session that never opens `AGENTS.md`. It is a bounded, intentional
duplicate — **if you change § 4, change that list in the same commit.**

## 7. Project conventions

> Add project-specific rules here as they come up. Examples of what belongs:

- Naming and file-layout conventions.
- Error-handling and logging patterns.
- How database migrations are created and applied.
- Which modules are off-limits or require review.
- Commit message format.
