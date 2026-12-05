---
name: tk-setup
description: "Configure a repo for the tk-* workflow skills: layout, docs paths (backlog included), module codes, verify commands. Run once per repo."
argument-hint: "[optional notes about the repo]"
disable-model-invocation: true
metadata:
  version: "0.6.0"
---

# tk-setup

Write the per-repo configuration that every `tk-*` skill reads first: `docs/agents/tk-workflow.md`, plus a pointer block in `CLAUDE.md` / `AGENTS.md`. Explore, draft, confirm the few items that genuinely branch, then write.

## 1. Explore

Read before asking. Collect:

- **Repo shape**: `git remote -v`, `git rev-parse --show-toplevel`. Is the working folder itself a repo, or a folder holding several repos (`backend/`, `frontend/` each with `.git`)?
- **Packages**: every `package.json` (or `pyproject.toml`, `go.mod`, `Cargo.toml`) within two levels; lockfile → package manager; `pnpm-workspace.yaml` / `workspaces` field.
- **Commands**: each package's scripts for typecheck, lint, format, test and build; their write modes (`lint:fix`, `format` / `format:write`, or the tools' own `--fix` / `--write`) and the test runner's related-tests mode (`vitest related --run`, `jest --findRelatedTests`), which `tk-check` uses; each formatter's gate: `enforce` when the repo runs it (a format or format-check script, a CI step, a pre-commit hook such as husky, lint-staged or lefthook, or a lint rule like `prettier/prettier`), with the file scope that runner applies (the hook's glob, the script's paths), `advisory` when the repo only carries its config or dependency (`eslint-config-prettier` alone runs nothing), whose command is then the installed formatter's own check mode, or `none` when the formatter is not installed; checked-in wrappers; CI workflows under `.github/workflows/` and what they actually run. CI is the source of truth for what gates merges.
- **Existing docs**: `docs/` tree; any `intents/`, `specs/`, `tasks/`, `plans/` folders, possibly nested as `docs/<module>/…`; an existing backlog file (`docs/backlog.md`); existing intent filenames and their module codes (`AGENT001-…` → `AGENT`).
- **Existing agent config**: `CLAUDE.md`, `AGENTS.md`, an `## Agent skills` block, `docs/agents/*.md` from other skill sets.
- **Peer agents**: which of `claude`, `codex`, `grok` are on `PATH` (`command -v`), and whether this session runs inside herdr (`HERDR_ENV=1`). These feed `## Peers` for `tk-multi-review` / `tk-multi-debate`, and the names and command overrides `tk-verify <peer…>` uses.

Done when you can fill every section of the config template below with either a discovered value or a clearly marked question.

## 2. Draft and ask

Show the filled draft. Then ask only the items exploration could not settle, one at a time, recommended answer first so "yes" accepts it:

- **Layout** when the folder holds several packages or repos: which are in scope, and where is the **docs home** (recommended: the working folder's own `docs/`; if that folder is not a git repo, recommend `git init` there so the final intents and specs are versioned).
- **Docs paths** when the repo already nests docs by module (`docs/<module>/intents/`): keep that pattern (`{module}` placeholder) or use flat `docs/intents/`.
- **Module codes** when none exist yet: ask for the initial list (uppercase code, short name, code locations). An empty table is acceptable; `tk-intent` adds codes on first use.
- **Language** for conversation and documents: default `ko` / follow existing docs.
- **Format gate** when a package has a formatter its repo does not run: `advisory` (recommended: follows the repo's own rule; `tk-check` reports the change's unformatted files and never writes them) or `enforce` (this workspace holds itself to the formatter; files unformatted before the change are still left alone). Exploration only suggests `advisory` here, so ask this even though it looks settled, unless the human already chose a gate.
- **Peers** when more than one agent kind is installed: which kinds review, which debate (recommended: every installed kind other than the one running this session reviews; all installed kinds debate). One kind or none → write the table from what is installed without asking.

Skip any question whose answer exploration already gave.

Use a concrete `tasks_root` such as `docs/tasks/` or `docs/cpq-react-agent/tasks/`. Do not configure a shared active task or `current` pointer. On re-runs, replace the old `tasks:` key with `tasks_root:` using the same root path; leave existing task files in place (the workflow supports legacy flat work).

Write `backlog: docs/backlog.md` under `## Docs` without asking; on re-runs add the line when it is missing and keep a path the human already set. Do not create the backlog file: `tk-signoff` creates it with its first item, and a missing file is an empty backlog ([tk-workflow Backlog](../tk-workflow/SKILL.md#backlog)).

## 3. Write

Write `docs/agents/tk-workflow.md` from the template. Then add the pointer:

- Edit `CLAUDE.md` if it exists, else `AGENTS.md`; if neither exists, ask which to create.
- If an `## Agent skills` block exists, add a `### tk-workflow` subsection inside it; otherwise create the block. Update in place on re-runs; leave surrounding content untouched.

```markdown
## Agent skills

### tk-workflow

Staged delivery workflow (intent → plan → implement → verify → signoff). Config: `docs/agents/tk-workflow.md`.
```

Done when both files exist and the config has no unresolved question marks. Tell the user the config is plain markdown they may edit by hand, and that re-running `/tk-setup` is only needed when the layout changes.

## Config template

```markdown
# tk-workflow config

## Layout
- kind: single-package            # single-package | multi-package
- docs home: .                    # folder that holds docs/
- packages:
  - app → .                       # name → path (one row per package)

## Docs
- intents: docs/intents/          # signed-off intents, moved here at signoff; may contain {module} (lowercase module code)
- specs:   docs/specs/{module}/   # one file per topic inside a module
- tasks_root: docs/tasks/         # each task uses <tasks_root>/<slug>/; only its intent survives signoff
- backlog: docs/backlog.md        # work still to do: tk-signoff appends leftovers, tk-intent removes the item a task starts from

## Modules
| code  | name | code locations |
|-------|------|----------------|
| AGENT | …    | src/agent      |

## Verify
| package | typecheck | lint | format | test | build | fix | related tests |
|---------|-----------|------|--------|------|-------|-----|---------------|
| app     | pnpm tsc --noEmit | pnpm eslint . --max-warnings 0 | pnpm prettier --check . · enforce | pnpm test | pnpm build | pnpm eslint --fix · pnpm prettier --write | pnpm vitest related --run |
- format: command · `enforce` (the repo runs it; add the runner's file scope when it is narrower, `· *.{ts,tsx}`) or `advisory` (config only: reported, never blocking, never written) · fix: write modes, run in order on the changed files (the formatter's only when `enforce`) · related tests: takes a file list · `—`: the repo has none

## Language
- conversation: ko
- documents: ko                  # or "follow existing docs"

## Peers
| name     | kind  | role   | command |
|----------|-------|--------|---------|
| reviewer | codex | review |         |   # role: review | debate | any · command: optional override
| debater  | grok  | debate |         |
```

## Verification

- [ ] Every `Verify` command was found in scripts or CI, or is the write or related-tests mode of a tool found there, or, for an `advisory` gate, the check mode of an installed formatter; none guessed.
- [ ] Every format command carries its gate, `enforce` only where the repo runs the formatter or the human chose it, with the runner's file scope when it is narrower.
- [ ] `Modules` codes match existing intent filenames, if any.
- [ ] `## Docs` has a `backlog:` line; no backlog file was created.
- [ ] The pointer block is in exactly one of `CLAUDE.md` / `AGENTS.md`.
- [ ] Every `Peers` kind is installed on this machine, or the row is marked `not installed`.
