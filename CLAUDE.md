# CLAUDE.md

Entry point for Claude Code. **The real instructions live in `AGENTS.md`**,
which is shared with Cursor and every other agent in this repo.

@AGENTS.md

> `@path` is Claude Code's file-import syntax — it inlines that file's contents as
> instructions. If the import ever fails to resolve, change this line to
> `@./AGENTS.md` and re-run the check under "Confirming the import loaded" below.

---

## Confirming the import loaded

Do not assume it worked. From the project folder, run `claude` and then check
that `AGENTS.md` is present as loaded memory — `/memory` opens the memory files,
and `/context` shows what is currently in context (availability varies by
version).

If neither shows the imported file, fall back to a content test:

```
Quote the "Commands" table from AGENTS.md § 3 verbatim.
```

This file contains no commands, so a correct verbatim answer proves the import
resolved.

## Claude Code specifics

The import above loads the shared rules. On top of those:

- **Plan before multi-file changes.** For anything touching more than one file,
  use plan mode and wait for approval before writing.
- **Use the commands in `AGENTS.md` § 3.** Do not invent build or test commands;
  if one is missing, ask for it and then add it to that table.
- **Cite real output.** When you report that tests or lint passed, they must have
  actually been run in this session.
- **Keep the diff scoped** to the request. No opportunistic refactors.
- **Stop and ask** if the request conflicts with `AGENTS.md`, rather than picking
  a side silently.

## Adding rules

Project rules belong in `AGENTS.md` § 7 so Cursor gets them too. Tool *behavior*
notes — like the plan-mode policy above — are fine here. Keep this file a thin
pointer; if it grows into a second rule set, the two will drift apart.
