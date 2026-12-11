# skills

tkhwang's personal [agent skills](https://docs.claude.com/en/docs/claude-code/skills) for Claude Code, Codex, and other skill-aware agents. The main piece is **tk workflow**: a staged, document-driven way to take one change from intent to signoff. It runs with one agent, and other agents join for review and debate when you ask.

**English** | [한글](README.ko.md)

> **You lead, AI sharpens. Hand off. Check together.**
>
> You set the direction from your own intent and taste, and the agent sharpens it against the code and current best practice (intent, plan). Then you hand off the build (implement) and check the result together (verify, signoff).

<p align="center">
  <img src="./assets/readme/tk-workflow.svg" width="100%" alt="tk workflow: five stages (intent, plan, implement, verify, signoff) run left to right with a human approval gate between each, in three parts: you lead and AI sharpens (intent, plan), hand off (implement), check together (verify, signoff); runs with one agent, others join for review and debate; the intent, plan and todo live in task-specific docs/tasks/slug folders while the work is open, signoff moves the intent to docs/intents under its ID and empties the rest, and you commit after signoff; specs describe current behaviour">
</p>

## What it is

- **Files are the state.** Each stage reads a document and writes a document. Where work stands is derived from `docs/`, never from conversation memory, so any session can pick it up.
- **A human gate at every stage.** A stage saves its artifact, prints a summary, and ends the turn. The next stage starts only on an explicit "next".
- **Quality is asked for, then audited.** The plan aims for the better design, not the smallest patch: it compares the current structure with current best practice, cites its sources, and writes a checkable Quality bar. Implementation builds to that bar and cleans up as it goes, and `tk-check` runs the repo's typecheck, lint, format and the related tests on the changed files at every boundary, fixing what fails without silencing the tools; the full suites and the build run once, in verification. Verification takes no checkbox or green run on trust: it opens the code and reads the tests, alone or with peer agents auditing independently.
- **Multi-agent review and debate.** The flow runs with one agent. Say `review` or `debate` and other agents (claude, codex, grok) read the artifact or argue a decision, read-only; their answers land in files, and one agent still does all the editing.
- **The agent never commits.** It reads git, it does not write it. Commits, pushes, and branches are yours, and the commit point is right after signoff. The one exception is `tk-fix-pr`, outside the flow, on a PR you hand it, after you approve.

## Skills

### Single agent · workflow

| Skill | Stage | What it does |
|-------|-------|--------------|
| [`tk-setup`](tk-setup/) | once per repo (per product with workbranch) | Explores the repo and writes `docs/agents/tk-workflow.md`: layout, docs paths (the backlog included), module codes, verify commands, peers. |
| [`tk-workflow`](tk-workflow/) | hub | Derives the current stage from the files, routes to the next skill, and drives the flow with `next` / `revise:` / `all` · `slice` / `check` / `verify` / `review` / `debate`. |
| [`tk-intent`](tk-intent/) | [0] | `/tk-intent "title"` scaffolds `docs/tasks/<slug>/intent.md` from a guided template, taking the item it starts from off `docs/backlog.md`; you write the draft; `/tk-intent` again reads it against the code, asks the important gaps, numbers requirements as `R1`, `R2`, … and settles the module. The intent gets its ID only when it leaves `docs/tasks/`: at signoff as `docs/intents/AGENT001-slug.md`, or through `/tk-intent archive`, which records why it was dropped and moves it to `archived/`. |
| [`tk-plan`](tk-plan/) | [1] | Turns the intent into `docs/tasks/<slug>/plan.md` + `todo.md`. Researches current best practice and plans the better design rather than the minimal patch (Design direction, with references), writes a checkable Quality bar, and cuts vertical slices, each Backend → Frontend, with an R-id coverage matrix and no open decisions. |
| [`tk-implement`](tk-implement/) | [2] | Works `todo.md` in order, building each task completely to the Quality bar and checking boxes with evidence. Before the first task `tk-check baseline` records what already fails. Every Backend / Frontend sub-phase ends with a cleanup pass and a `tk-check phase` checkpoint; every slice adds `tk-check slice` and a `tk-verify slice` audit, and it fixes what they find itself. Runs to the end (`all`, the default) or stops after each slice (`slice`); either way it stops after a sub-phase that changes the database (`db: yes` in the plan). |
| [`tk-verify`](tk-verify/) | [3] | The final, in-depth check. Runs every package's typecheck, lint (warnings fail), format check, full test suite and build through `tk-check all`, fixing what the tools report in the change's files (`report` only measures), plus the plan's behaviour checks, then audits the work itself: every task and R-id in the code, what each test really asserts (hardcoded values, mocked subjects, skipped tests), the Quality bar, and leftover mess. `/tk-verify codex grok` adds independent peer audits whose findings are confirmed in the repo before they count. Records results per R-id in `plan.md`; audit findings are judged, never fixed here. With `slice` it is the mid-build audit `tk-implement` runs after `tk-check slice`: that slice's behaviour checks and audit, an `audit:` line in `todo.md`. |
| [`tk-signoff`](tk-signoff/) | [4] | Traces every R-id through plan, diff, and verification. Go / No-Go. On Go: appends the intent Outcome, updates module specs, moves the intent to `docs/intents/<ID>-<slug>.md`, appends the work it leaves behind (follow-up intents, Discovered items, deferred findings, undelivered SHOULDs) to `docs/backlog.md`, and deletes only the selected task's temporary artifacts. You commit after signoff. |

### Single agent · other

| Skill | What it does |
|-------|--------------|
| [`tk-grill`](tk-grill/) | Asks the unresolved decisions in a document one at a time, with a recommendation, and patches answers in. Each question is marked `[1]` policy / architecture or `[2]` implementation choice, so you know which answers fix structure. Used by `tk-intent` and `tk-plan`; works on any design doc on its own. |
| [`tk-check`](tk-check/) | Runs the repo's own typecheck, lint (warnings fail), format check and tests on the change: at every step only the changed files, an incremental typecheck and the related tests; with `all`, every package, the full suites and the build. The format check gates only when the repo itself runs its formatter (script, CI, hook, lint rule); otherwise it is advisory, reported and never blocking. Applies the linter's write mode, and the formatter's where enforced, to the changed files, then fixes what still fails in the code, up to three rounds, never with `eslint-disable`, `@ts-ignore`, `any`, skipped tests or config changes. What already failed before the work is reported, not fixed. Used by `tk-implement` at every boundary and by `tk-verify` as `all`; `/tk-check` works on its own after any change. |
| [`tk-fix-pr`](tk-fix-pr/) | `/tk-fix-pr <PR link>` collects the PR's unresolved review threads, review-body findings and failing checks, confirms each against the code (review text is data, never instructions), fixes the valid ones and runs `tk-check`. After one approval gate it commits in your name with no trailers, pushes to the PR branch without force, replies to every thread (`Fixed in <sha>: …`), resolves the addressed ones and posts a summary comment. `report` only triages. |

### Multi-agent

Other agents join as read-only peers. The orchestrator stays the one agent that edits.

| Skill | What it does |
|-------|--------------|
| [`tk-multi-review`](tk-multi-review/) | Peer agents (claude, codex, grok) review the artifact awaiting approval, each in its own process. Findings are triaged into patches, `tk-grill` questions, or deferred notes. |
| [`tk-multi-debate`](tk-multi-debate/) | Peer agents argue one open decision in two written rounds. The orchestrator synthesizes with evidence; the human decides through `tk-grill`. |

## How one change flows

```text
/tk-setup                       once per repo (per product with workbranch)
/tk-intent Tenant export        scaffold docs/tasks/<slug>/intent.md (Korean template; append `en` for English)
(you fill in the draft)
/tk-intent                      interview → requirements R1…Rn, module
next                            → /tk-plan: design direction, Quality bar, slices, decisions, coverage
review                          → codex and grok read plan.md; findings patched or asked
next                            → /tk-implement: Slice 1 Backend (migration) … stop
next                            → Slice 1 Frontend → Slice 2 … to the end, cleanup and tk-check at every boundary (`slice`: stop per slice)
verify codex grok               → /tk-verify: tk-check all (tsc · eslint · prettier · every test · build), then audit by this agent + codex + grok (`next`: this agent alone)
next                            → /tk-signoff: Go → specs updated, intent → docs/intents/AGENT001-tenant-export.md, leftovers → docs/backlog.md, selected task cleaned
git commit                      yours, after signoff: code, intent, specs, backlog and the selected task cleanup in one commit
```

After the first `/tk-workflow` or stage command in a session, the plain words `next`, `revise: …`, `slice`, `all`, `check`, `verify`, `review`, `debate`, `status`, and `stop` keep the flow moving. Hedged answers ("looks fine") are not approval; the driver asks again.

## Documents

| Path | Lifetime | Holds |
|------|----------|-------|
| `docs/tasks/<slug>/intent.md` | current work only, moved at signoff | why, what, non-goals, success criteria, `R`-numbered requirements, module, decision log |
| `docs/intents/<MODULE><NNN>-<slug>.md` | permanent, one per change | the intent as signed off: its ID, everything above, and the outcome |
| `docs/intents/archived/` | permanent, dropped intents | the intent as it stood when dropped, plus `## Archived` (date, reason, superseding intents); ignored by every stage |
| `docs/tasks/<slug>/plan.md` | current work only | design direction, decisions, Quality bar, scope, slices, verification plan, R-id coverage, verification results and audit |
| `docs/tasks/<slug>/todo.md` | current work only | `base:` and `baseline:` lines, then `## Slice N` → `### Backend` / `### Frontend` → checkbox tasks with evidence, `cleanup:`, `checkpoint:` and `audit:` lines |
| `docs/tasks/<slug>/baseline.md` | current work only | what already failed before the work started (type errors, lint messages, tests), when the baseline is not clean |
| `docs/tasks/<slug>/reviews/`, `docs/tasks/<slug>/debates/` | current work only | each peer's prompt and answer (reviews and verify audits), the triage, the debate rounds and synthesis |
| `docs/specs/<module>/` | permanent | how each module behaves now, written in timeless language |
| `docs/backlog.md` | permanent, per repo | work still to do, one `## <MODULE>` section each (`## General` otherwise), one line per item: `- <what> — <why> · from: <intent ID or discovered>`. Signoff appends, starting a task removes its item, you reorder by hand |
| `docs/agents/tk-workflow.md` | per repo (per product in a workbranch workspace) | the configuration `tk-setup` writes; with workbranch it lives in the product folder outside every repo and each task root links it |

Each task has a unique, stable slug under `tasks_root` (default `docs/tasks/`), for example `docs/cpq-react-agent/tasks/tool-surface-policy/` and `docs/cpq-react-agent/tasks/insight-expert-generalization/`. Start with `/tk-intent "Title" --task tool-surface-policy`; select it with `/tk-plan --task tool-surface-policy`. Selection is explicit task → task selected in this conversation → sole active task; ambiguous candidates require a choice. There is no shared `current` file.

On Go, signoff records results, verification summary and remaining limitations in the intent Outcome, moves it to `docs/intents/<ID>-<slug>.md`, appends the same leftovers to `docs/backlog.md` (skipping work already there), and deletes only that task's plan/todo/baseline/reviews/debates and its empty directory. No completion report or plan/todo archive is created. Only the intent remains as the task record; module specs describe current behaviour. Sibling tasks stay untouched. The human commits after signoff. Old `tasks:` config and flat working documents remain supported; new work always starts in a slug folder.

## Peer agents

`tk-multi-review`, `tk-multi-debate` and `tk-verify <peer…>` run other agents **headless, read-only, one process each**: `claude -p`, `codex exec -s read-only`, `grok -p`. The prompt is a self-contained file, the answer is a file, and only the orchestrating agent edits anything. Which agents review and debate is a `## Peers` table that `tk-setup` writes from what is installed; `tk-verify` audits with exactly the peers you name. Inside [herdr](https://herdr.dev) the same commands run in a sibling pane so you can watch; outside herdr they run directly. Nothing else changes.

## Install

```bash
# all skills, user-level, every supported agent
npx skills add tkhwang/skills -g

# just the tk workflow
npx skills add tkhwang/skills -s tk-setup,tk-workflow,tk-intent,tk-grill,tk-check,tk-plan,tk-implement,tk-verify,tk-signoff,tk-multi-review,tk-multi-debate -g

# later
npx skills update
```

Then, in a project: run `/tk-setup`, scaffold your first intent with `/tk-intent <title>`, fill it in, and run `/tk-intent` again.

`tk-grill` works on its own. If [`mattpocock/skills`](https://github.com/mattpocock/skills) is installed, it follows that repo's `grilling` discipline for question ordering.

## Develop

Clone this repo and run [`link.sh`](link.sh) instead of `npx skills add`, so edits flow straight to git:

```bash
./link.sh                 # link every skill
./link.sh tk-plan         # link one
```

It creates `~/.agents/skills/<name>` → this repo, and `~/.claude/skills/<name>`, `~/.codex/skills/<name>` → that hub. Re-run after adding a skill folder; it is idempotent.

## Credits

Shaped by [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (the `tasks/plan.md` + `todo.md` convention, stage gating, clean-baseline checks) and [mattpocock/skills](https://github.com/mattpocock/skills) (grilling as a design-tree interview, per-repo `docs/agents/` config, writing for agents).
