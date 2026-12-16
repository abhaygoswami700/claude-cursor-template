# Claude Code + Cursor shared workspace template

One set of instructions. Two agents. Kept in sync by construction — with one
deliberate, bounded exception (see [Why one file?](#why-one-file)).

This template sets up a project so that **Claude Code** and **Cursor** follow the
same rules — written once in `AGENTS.md` and *pointed to* from each tool's own
config file. Add a rule in one place and both tools are told about it.

---

## Why one file?

The usual failure mode is maintaining two rule files. One gets updated, the other
goes stale, and the two agents start behaving differently on the same repo. That
divergence is silent and expensive to debug.

```
AGENTS.md                        <- canonical rules, written once
├── CLAUDE.md                    <- Claude Code entry point (@imports AGENTS.md)
└── .cursor/rules/project.mdc    <- Cursor rule, points at AGENTS.md
```

**The honest caveat, and the one thing to understand about this template:**
Claude Code *imports* `AGENTS.md` automatically. Cursor does **not** — a Cursor
rule can only tell the agent to go read the file, and the agent may skip that and
answer from the short invariant list in `project.mdc` instead. That is why
`project.mdc` deliberately repeats the seven hard constraints: it is a bounded
duplicate that keeps the most important rules present even when the file isn't
opened. Everything else lives in `AGENTS.md` only.

Practical consequence: **in Cursor, mention the file for anything non-trivial** —
type `@AGENTS.md` in chat. In Claude Code you don't have to; the import handles it.

## What's inside

| File | Role |
| --- | --- |
| `AGENTS.md` | **The instructions.** Ground rules, commands, definition of done. Edit this. |
| `CLAUDE.md` | Imports `AGENTS.md` for Claude Code, plus a few Claude-specific notes. |
| `.cursor/rules/project.mdc` | Always-on Cursor rule: points at `AGENTS.md` and repeats the hard invariants. |
| `.gitignore` | Sensible defaults. Explicitly does **not** ignore the agent config files. |
| `README.md` | This file. |

## Prerequisites

- **Claude Code** installed and on your `PATH` (verify: `claude --version`).
- **Cursor** installed.
- A project folder, ideally under Git (if not: `git init`).

## Step 1 — Put the files in the folder you will open

> ### ⚠️ Read this first
>
> **Both tools resolve these files from the folder you open — not from the repo
> root, and not from parent folders.** If you create `claude-cursor-template/` as
> a subfolder and then open the parent folder in Cursor, **nothing will load**.
> There is no error message; the rules simply won't be there.
>
> These three files must sit side by side in the folder you open as your
> workspace:
>
> ```
> CLAUDE.md
> AGENTS.md
> .cursor/rules/project.mdc
> ```
>
> Quick check — run this **from the folder you opened**; all three must be listed:
>
> ```bash
> ls CLAUDE.md AGENTS.md .cursor/rules/project.mdc
> ```

### ⚠️ Copying can overwrite existing files

`cp` overwrites silently by default. If your project already has a `README.md`,
`.gitignore`, `CLAUDE.md`, or `.cursor/rules/`, a plain copy **will destroy them** —
including any carefully tuned `.env` rules in your existing `.gitignore`.

**Safest path:** copy into an empty or brand-new folder, then merge by hand.

If you're copying into an existing project, use no-clobber mode so existing files
are skipped rather than replaced:

```bash
# macOS / Linux (BSD and GNU both accept -n; GNU also has --no-clobber)
cp -Rn claude-cursor-template/. /path/to/your-project/
```

```powershell
# Windows PowerShell — note: -Force OVERWRITES; omit it to be prompted
Copy-Item -Path .\claude-cursor-template\* -Destination C:\path\to\project\ -Recurse -Force
```

On Windows, File Explorer is often safer for a first copy: open
`claude-cursor-template`, select all, and paste into your project — Explorer asks
before replacing conflicts instead of doing it silently.

After copying, **verify the hidden files arrived**. `CLAUDE.md` and `AGENTS.md`
are visible, but `.cursor/` and `.gitignore` are not; some GUI copies drop them.

## Step 2 — Fill in the blanks (5 minutes, highest-value step)

Open `AGENTS.md` and complete:

- **§ 2 Project overview** — what the project is, language, package manager.
- **§ 3 Commands** — the *real* install / test / lint / build commands.
- **§ 7 Project conventions** — anything project-specific.

Sections still containing `<placeholders>` are worse than absent: an agent may
treat them as literal instructions. Fill them in or delete them.

## Step 3 — Verify Claude Code actually loaded the rules

Run from the project folder:

```bash
claude
```

Then check that the import resolved — do **not** judge this from a chat answer
alone, because `CLAUDE.md`'s own text can produce a plausible-sounding answer
even when `AGENTS.md` never loaded.

- Run `/memory` to view the loaded memory files, or `/context` to inspect what's
  in context (exact availability varies by version).
- If your build doesn't surface imports there, use a **content test**:

```
Quote the "Commands" table from AGENTS.md § 3 verbatim.
```

`CLAUDE.md` contains no commands, so a correct verbatim answer proves the import
worked. If it can't, change `@AGENTS.md` to `@./AGENTS.md` and retry.

## Step 4 — Verify Cursor loaded the rule

Open the project folder in Cursor and ask:

```
Quote the seven "Hard invariants" bullets from .cursor/rules/project.mdc, then
read AGENTS.md and quote its § 3 Commands table.
```

The first half proves the always-on rule is being injected; the second proves the
agent will actually open `AGENTS.md`. If the first works and the second fails,
that's the known limitation — mention `@AGENTS.md` explicitly in prompts.

## Step 5 — Commit the template

These files are shared configuration, so they belong in version control:

```bash
git add AGENTS.md CLAUDE.md .cursor/rules/project.mdc .gitignore README.md
git commit -m "chore: add shared agent instructions"
```

Without this, every teammate and every fresh clone starts without the rules.

## Already have `AGENTS.md` or `CLAUDE.md`?

Don't paste one over the other. Merge:

1. Open both files side by side.
2. Keep **one** canonical rule set. Usually that means folding your existing rules
   into `AGENTS.md` § 4 / § 7, not keeping two files.
3. Re-point `CLAUDE.md` at the surviving canonical file.
4. Re-run Steps 3 and 4 to confirm the merged file still loads.

## Usage examples

### Claude Code (terminal)

```bash
cd your-project
claude
```

```
Read AGENTS.md, then add a /health endpoint that returns {"status":"ok"}.
Show me a plan first. Run the tests when done and paste the output.
```

### Cursor (editor)

```
@AGENTS.md Following AGENTS.md and .cursor/rules/project.mdc: fix the failing
test in <path/to/failing-test>. Explain the root cause before changing anything.
```

(`<path/to/failing-test>` is a placeholder — substitute a real file.)

### Shared prompts that work in both

```
Summarize this repo's conventions from AGENTS.md, then review my last change
against them.
```

```
Add a feature per AGENTS.md. Do not touch unrelated files. If a command fails,
report it instead of working around it.
```

## Understanding Cursor rule activation

Cursor decides which rules to load using the front matter. There are three modes:

| Front matter | Behaviour | Use when |
| --- | --- | --- |
| `alwaysApply: true` | Injected into **every** request, regardless of files. | Short, universal rules — like this template's. |
| `globs: src/**/*.ts` | Injected only when files matching the pattern are in play. | Language or directory-specific rules. |
| `description: ...` (no `alwaysApply`, no `globs`) | Agent pulls the rule in when it judges the description relevant. | Optional, situational guidance. |

`project.mdc` uses `alwaysApply: true` deliberately — and that is also its cost:
it consumes context on every single request. Keep always-on rules short, and move
anything scoped to particular files into a second `.mdc` with `globs:`.

## How to add a rule

1. Add it to `AGENTS.md` — § 7 for conventions, or the relevant section above.
2. Don't copy it into `CLAUDE.md`.
3. Only the seven **hard invariants** are mirrored in `project.mdc`. If you change
   one of those in `AGENTS.md` § 4, update the list in `project.mdc` in the same
   commit — that is the one place drift can start.
4. Genuinely tool-specific rules (Claude Code only, or Cursor only) are the one
   legitimate reason to edit a tool file.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Nothing loads in either tool | You opened a **parent folder** — the files must be in the folder you opened (Step 1). |
| Claude Code ignores the rules | `CLAUDE.md` missing from the opened folder, or `@AGENTS.md` didn't resolve — try `@./AGENTS.md`. |
| Cursor ignores the rules | `.cursor/rules/` missing after copy (GUI copies often drop dotfolders), or `alwaysApply` not `true`. |
| Cursor reads the summary but not `AGENTS.md` | Expected limitation — mention `@AGENTS.md` in the prompt. |
| Agents behave inconsistently | Rules were duplicated rather than referenced — consolidate into `AGENTS.md`. |
| Agent invents commands | § 3 still has `<placeholders>`; fill in real commands. |
| Rules ignored late in a long session | Restate the key constraint in your prompt; context gets diluted as sessions grow. |

## A note on `AGENTS.md`

`AGENTS.md` is a cross-tool convention, not a Claude- or Cursor-specific format —
which is why it makes a good canonical file. Native support varies by tool and
version, so this template doesn't rely on it: both tool files point at `AGENTS.md`
explicitly, which works either way.

## One more thing: secrets

`AGENTS.md` and these rule files are **committed and shared with your team**.
Don't put tokens, internal URLs, customer names, or credentials in them.

## Next steps

- Add CI that runs the same commands listed in `AGENTS.md` § 3, so the rules and
  reality stay aligned.
- Split Cursor rules by concern once `project.mdc` grows past ~100 lines.
- Keep `AGENTS.md` under a few pages — long rule files get skimmed, not followed.
