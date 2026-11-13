---
tags:
  - ai-development
  - harness
  - repo-dissection
  - hooks
  - cost-optimization
category: Repos_Dissected
related: Repos Dissected Overview, HarnessEngineering101, Bruno Agent Pipeline, Harnessing, Deterministic Processes, Workflows
---

# ProdHarnessConfig (Dissection)

[ProdHarnessConfig](https://github.com/MatheusCastro99/ProdHarnessConfig) is a **production harness for Claude Code**: the workflow, skills, subagents, hooks, and scripts used to take a GitHub issue from plan to merge, with a person deciding at two gates and the agent doing the rest. It is built from **measured session data** and measured again on every issue it runs.

It is the **enforcement and measurement layer** of the three example harnesses. Where [[HarnessEngineering101]] writes the method down in prose, this repo turns the method into code that cannot be skipped, and prices every run to prove the changes help.

## The Problem It Solves

HarnessEngineering101's 12-stage workflow works, but it has seven approval gates and costs too much. Session records showed where the money goes:

| Finding | Number |
|---------|--------|
| Median cost of a typical code issue (list price, one long session) | about USD 10 (median USD 9.99 over 10 issues) |
| Context at session start | 68-83k tokens |
| Context at session end | about 290k tokens, never shrinking |
| Where the starting context came from | about 72k was global setup (tool definitions, plugin skill listings, connectors), not project docs |
| Cost driver | roughly **calls x context size**: every call re-reads the whole context |
| Split of one measured run | 46% cache reads, 37% cache writes, 18% output |

So the design question became: *how do we keep review and approval, but stop carrying a huge context through the whole issue?* The answer is to **end the session at each gate** and start the next block fresh from a file.

## The Design in One Picture

```text
┌──────────┐   G1    ┌──────────┐         ┌──────────┐   G2    ┌──────────┐
│ A: Scope │ ──────► │ B: Build │ ──────► │C: Review │ ──────► │ owner    │
│ /scope n │ owner   │ forked   │ handoff │ /review n│ owner   │ merges   │
│ Opus     │ approves│ Sonnet   │ + draft │ Opus +   │ decides │          │
│ plan mode│  plan   │ builder  │   PR    │ red-team │ all     │          │
└──────────┘         └──────────┘         └──────────┘ findings└────┬─────┘
     ▲                    ▲                    │                    │
     │   revise           └── fix findings ────┘                    ▼
     └── (G1 rejected)                                        ┌──────────┐
                                                              │ D: Close │
                                                              │ /close n │
                                                              └──────────┘
```

| Principle | Meaning |
|-----------|---------|
| **The owner decides; the agent recommends** | Every open decision comes as options with one recommended |
| **End the session at the gate** | Each block starts a new context from a file (the plan, the handoff) |
| **Right model for each block** | Opus plans and reviews; Sonnet builds and surveys |
| **Review one commit, independently** | The red-team never sees the builder's reasoning; if the PR head moves after handoff, the review refuses |
| **Enforce with code, not prompts** | Exit codes, hooks, and server-side branch rules wherever a rule can be checked |
| **Measure before claiming** | Every change is judged on priced runs; data and the script are in the repo |

This is [[Deterministic Processes]] applied to a coding agent: the model does judgment, code does gating.

## Repository Layout

```text
ProdHarnessConfig/
├── README.md                    overview, results, get-started
├── Docs/                        01-05 reference: workflow, skills/agents, hooks/scripts, harness.json, installer
├── Onboard/                     GET_STARTED.md and install.cjs (the installer)
├── Platform_Neutral/            the ideas without Claude Code, plus a setup prompt for any agent
├── harness/.claude/             WHAT GETS INSTALLED into a project
│   ├── CLAUDE.md                template guidance file (<= 3k tokens)
│   ├── settings.json            model, permissions, hook wiring
│   ├── skills/                  scope, build, review, close
│   ├── agents/                  builder, red-team, surveyor, ui-check
│   ├── hooks/                   six .cjs hooks
│   ├── scripts/                 check, stale-docs, handoff-check, close
│   └── lib/harness.cjs          shared helpers
├── projects/<Project>/          per-project harness.json, install.json, vendored skills
├── test/                        node --test suites for hooks, scripts, installer, configs
└── Evidence/                    the design record and measurements
```

The split between `harness/` (shared, installed) and `projects/` (per-project configuration) is what lets one harness serve many repositories with a single project-specific input: `harness.json`.

## The Four Blocks

| Block | Started by | Runs on | Ends with |
|-------|-----------|---------|-----------|
| **A: Scope** | `/scope <n>` (or `/scope <n> small`) | Main session, plan mode, Opus | One plan file, approved by the owner: **gate G1** |
| **B: Build** | The `build` skill (plan's step 0, or "continue n" after `/clear`) | A **forked** `builder` subagent on Sonnet | Draft PR, CI passing, `handoff.md` |
| **C: Review** | `/review <n>` in a fresh Opus session | Opus main session + `red-team` | One report with numbered decisions: **gate G2** |
| **D: Close** | `/close <n>` after the owner merges | Main session | Branch and working files removed, memory condensed |

### Block A: Scope (gate G1)

`/scope` reads the issue and comments, checks the checkout is on an up-to-date default branch, decides the **tier**, surveys narrowly (only briefing a `surveyor` for unfamiliar code), asks every open decision *together* as 2-3 options with one recommended, then writes `.harness/work/<n>/plan.md` in a fixed shape:

```text
# Plan: #<n> <title>  ·  Tier: Standard | Small
0. Invoke the `build` skill before anything else.
## Scope (decided at G1)
## Facts checked / corrected
## Acceptance criteria
## Sub-phases     (each has Files, Change, and a Check)
## Rejected approaches
## Invariants to preserve
## Docs likely to go stale
## Out of scope
```

Planning rules worth noting:

- **Every sub-phase needs a check**: a named check from `harness.json`, an automated observable, or "manual" with the reason it cannot be automated.
- **The smallest complete change**: take the first option that fully works: not needed, already in the codebase, standard library, installed dependency, new code. Validation, error handling, security, and accessibility are never cut.
- **"Rejected approaches" and "Invariants to preserve"** exist because the `/clear` after approval discards the reasoning; anything the builder must know goes in these sections.
- A script (`handoff-check.cjs --plan`) validates the plan's shape before it is shown.

### Block B: Build (autonomous)

The build skill is declared `context: fork` with `agent: builder`, so it runs in its own context on Sonnet and only its reply returns. For each sub-phase it implements, runs the check through the runner, records and updates stale docs, and makes **one commit** (`<type>: <summary> (#<n>)`). After the last sub-phase it runs the `full` check, pushes, opens a **draft** PR, waits for CI on the pushed head, writes `handoff.md`, validates it, and ends with the tier's next-step line.

Because a fork cannot ask the owner, it uses two protocol lines:

- `QUESTION: <the question>`: the plan does not cover something; commit nothing past the gap; the main session relays it.
- `MAIN SESSION: <action>`: something only the main session can do (for example turning off PR monitoring).

### Block C: Review (gate G2)

`/review` first **refuses** a handoff that is invalid, `BLOCKED`, or whose PR head moved. It then briefs the `red-team` (and `ui-check` if the plan has a UI sub-phase) in the background, collects PR comments, and triages every finding with three questions: reachable today? does it affect users? is the fix worth it? The G2 report is one message with a table of findings, acceptance criteria, docs, and a **numbered decision list** so a single reply ("1, 2 fix; 3 decline") answers everything. Small fixes it does itself; bigger ones go back to the forked builder as an appended `G2 fixes` sub-phase (`build <n> amend`). It runs **one** narrow re-review, then the owner merges.

### Block D: Close

`close.cjs` deletes the merged branch and working files only when it can **prove** that is safe, then the skill condenses memory notes. On an Epic it first runs a one-time knowledge audit of the docs and ADRs the epic touched.

## Tiers

| | Standard (default) | Small (`/scope <n> small`) |
|---|---|---|
| **Fits** | Anything | One sub-phase; no schema, data-migration, auth, or security change; no dependency added/removed/upgraded; no public-interface change |
| **Sessions** | A, then `/clear` and "continue n" for B; C in a fresh Opus session | One session: A, forked build, then review in the same session |
| **Gates** | G1 and G2 | The same G1 and G2 |

Small exists because Standard has a fixed cost floor; without it small issues would be no cheaper. The tier is recorded on the plan's first line and **the plan, not the fork's reply, decides what happens next**.

## The Agents

| Agent | Model | Tools | Returns |
|-------|-------|-------|---------|
| **builder** | Sonnet, high | All | A handoff, `BLOCKED`, or a `QUESTION:` |
| **red-team** | Opus, high | Read-only (`disallowedTools: Edit, Write`) | Verdict and scored findings |
| **surveyor** | Sonnet, high | Read-only | Facts with `file:line` and gaps, at most 60 lines |
| **ui-check** | Sonnet, high | Everything except Edit/Write | Pass/fail per UI check with screenshots |

The red-team scores findings with the same Priority formula as the study repo, drops anything at 3 or below, and marks **security, data-integrity, and correctness findings as blocking regardless of score**. It reviews **one pinned commit**: if the PR head differs from the SHA it was given, that is its only finding. A project can preload its own review skill into it via `redTeamSkills` in `install.json`.

The `builder` file is only three lines: its prompt *is* the build skill. This keeps the instructions in one place.

## Hooks: Enforcing Rules With Code

Everything is plain Node (`.cjs`, no dependencies) reading `.claude/harness.json`.

| Hook | Event | What it does | Blocks when |
|------|-------|--------------|-------------|
| **H1 file-check** | `PostToolUse` on Edit/Write | Formats then lints the one file just edited | Lint error (exit 2, so Claude sees and fixes it) |
| **H2 check-gate** | `Stop`, and `SubagentStop` for builder | Runs the `fast` check; skips if nothing changed since the last pass (a fingerprint) | `fast` fails. After **3 failures in a row** it writes `BLOCKED` and lets the session stop so the owner decides |
| **H3 quiet** | `PreToolUse` on Bash | Reroutes a hand-typed check command through the runner | Never |
| **H4 docs-gate** | `PreToolUse` on `git commit` | Works out what the commit contains (including `-a` and a preceding `git add`) and asks which docs may now be wrong | A flagged doc is neither in the commit nor acknowledged with `ack: <doc> - <why>` |
| **H5 session-state** | `SessionStart` | Adds one line per active issue (plan, handoff ready, or BLOCKED) | Never |
| **H6 finish-guard** | `SubagentStop` for builder | Lets the fork return only if a handoff exists, `BLOCKED` exists, or its last message has a `QUESTION:` line | It returns unfinished (sent back up to 3 times) |

Two rules every hook follows: **a broken hook is visible** (the check gate reports its own failure; the docs gate denies a commit it could not check), and **never edit a hook to make a check pass** (the check gate's fingerprint includes its own source).

The check gate has a deliberate **fail-closed escape hatch**: a failure the owner sent to an open issue is listed in `known-failures.md`; if every failing line names a known failure, it reports instead of blocking.

An issue is "active" when `.harness/work/<n>/plan.md` exists, so the check gate, finish guard, and session-state line stay quiet in ordinary sessions.

## Scripts

| Script | Purpose | Key behavior |
|--------|---------|--------------|
| **check.cjs** | Runs a named check (`fast`, `full`, or any id) from `harness.json` | Stops at the first failure; keeps the **real exit code** (124 on timeout) so trimming output never turns a failure into a pass |
| **stale-docs.cjs** | Maps changed code files to docs that may now be wrong | Flags a doc if `docmap` maps to it or it mentions the file's path, name, or directory; `--record` appends to the issue's list; `--fail` makes it usable as a plain git pre-commit hook |
| **handoff-check.cjs** | Validates plans and handoffs | **Fails closed**; `--verify-head` checks the PR head is still the handed-off SHA and that every required CI job ran and passed *by name*. Exit 0 valid, 1 invalid, 3 refused, 2 error |
| **close.cjs** | Safe cleanup after merge | PR must be MERGED, tree clean, local tip equal to the merged PR head; uses `-D` only when the tip is proven to be the PR head; `--dry-run` available |

## Working State

Everything about an issue in progress lives in the gitignored `.harness/work/<n>/`:

| File | Written by | Read by |
|------|-----------|---------|
| `plan.md` | `/scope` | build, session-state hook, review |
| `stale-docs.md` | `stale-docs.cjs --record` plus `ack:` lines | the docs gate |
| `handoff.md` | build | review |
| `gate.json` | check gate (failure count) | check gate |
| `BLOCKED` | check gate | every block |
| `known-failures.md` | review | check gate |
| `ui/` | ui-check | the owner at G2 |

The approved plan and the handoff are also **posted as issue comments**; those comments are the lasting record and `/close` deletes the folder.

## Permissions and Server-Side Protection

`settings.json` pre-approves the four scripts, `git push origin ...`, `gh pr create --draft`, `gh pr view/checks`, and `gh issue view/comment`. It **denies** pushes to `main`/`master`, every force push, and `gh pr merge`. Because argument-matching rules are best-effort, the real guarantee is a **GitHub ruleset** on the default branch that requires a PR and the named CI checks and blocks force pushes and deletion. The principle: a prompt can be talked around, a server-side rule cannot.

Other settings of note: `model: opusplan` (Opus in plan mode, Sonnet otherwise), `effortLevel: high`, and `CLAUDE_CODE_SUBAGENT_MODEL=sonnet` as the default for unnamed subagents.

## `harness.json` and the Installer

`harness.json` is the single project-specific input:

| Field | Purpose |
|-------|---------|
| `defaultBranch` | `main`, `master`, ... |
| `checks` | Named command lists; `fast` and `full` required |
| `requiredCiChecks` | CI job names a merge needs; verified by name at handoff |
| `fileTools` | Per-glob `format`/`lint` commands (`{file}` placeholder) for H1 |
| `docs`, `docmap` | Which files count as docs; code-to-doc links the path search cannot see |
| `reviewOnReady` | An optional CI reviewer the review waits for |

Commands are `{ "run": [argv...], "cwd": ..., "timeoutSec": ... }`: an **argument list, not a shell string**, so there is nothing to quote or inject. Choose `fast` to run in seconds (it runs at every stop) and `full` to mirror CI's required jobs.

The installer (`Onboard/install.cjs`) is dry-run by default. With `--apply` it writes only into a clean working tree and records `.claude/harness-manifest.json` (source commit plus a hash of every installed file). The manifest is what makes upgrades safe: untouched files update, locally edited files block (`local-edit`), unknown existing files block (`conflict`), and hashes normalize line endings. It **never writes `CLAUDE.md`**, which is project-owned and starts from a template with a three-thousand-token budget.

## The Evidence Folder

| Path | Contents |
|------|----------|
| `OPTIMIZATION_PLAN.md` | The design record, decisions D1-D26, whose section numbers the code comments cite |
| `ADOPTION_PLAN.md` | How the harness was adopted in the projects |
| `research/01-13` | Caching mechanics, baseline, pilots, trials, meta-analyses |
| `research/scripts/` | `runs.js`, `cost.js`, `sessions-survey.js`: re-price each run from its transcripts |
| `Independent_Assessments/` | Four other AI models' reviews of the first plan, and responses |
| `harness_optimization_blueprint.md` | The starting proposal |

Notable finding from the caching research: Claude Code has **no per-file caching**, so the blueprint's cache-isolation idea rested on something that does not exist. Editing a repo file or `CLAUDE.md` mid-session does not break the cache, but switching model does.

### Results (with their caveats)

From 49 priced issue runs (15 before the harness, 34 with it, across three projects):

| | Before (10 code issues) | D24 Standard | D25 Standard |
|---|---|---|---|
| Median cost per issue | USD 9.99 | USD 6.03 | USD 8.32 |
| Median peak context | 291k tokens | 125k | 145k |
| Median owner messages | 11 | 7 | 9 |

- The **biggest single saving** was running the build forked on a cheaper model.
- D25 cost more than D24 because the Opus review session made the G2 fixes itself at high context and planning took more owner rounds; D26 sends those fixes to the forked builder.
- Quality held: no blocking finding at merge.
- **Caveats stated by the author:** costs are list-price equivalents on a subscription; samples are small with one owner, so the numbers show direction, not effect size; the columns come from different repos and issue sizes; D26 is still under validation.

## `Platform_Neutral/`: What Carries to Any Agent

| Idea | Rebuild with |
|------|--------------|
| Gates where the owner decides | Two stopping points in prompts |
| End sessions at gates | A new session per block that starts from a file |
| Plan and handoff contracts | Two templates plus a validator that fails closed |
| Cheaper model builds, stronger plans and reviews | Per-task model choice |
| Independent fresh-context reviewer | A second session that never sees the builder's reasoning |
| Bind review to one commit | Record the SHA; compare to PR head |
| Stop gate and docs gate | A wrapper script or git pre-commit hook |
| Server-side branch protection | A GitHub ruleset |
| Price every run | Your platform's logs and price table |

It also records what **did not pay off**: a survey subagent before planning (no saving when the issue names its files), the Small tier when something heavy follows the plan, and a separate security pass (found nothing the red-team missed in four runs, so it was dropped).

## Mapping to Guides and Sensors

Using the vocabulary from [[Harnessing]]:

| Guides (steer before acting) | Sensors (observe after acting) |
|------------------------------|--------------------------------|
| `CLAUDE.md` template, working agreements | `check.cjs` fast/full checks |
| Plan contract (scope, invariants, rejected approaches) | H2 check-gate at every stop |
| `scope` / `build` / `review` skills | H4 docs-gate at every commit |
| `frontend-design` vendored skill | `handoff-check.cjs --verify-head` |
| Model choice per block | Red-team and ui-check agents |
| Permission allow/deny rules | `runs.js` pricing every run |

Most of the repo is **computational** controls (code) rather than **inferential** ones (another model), which matches the "prefer deterministic" rule.

## Tests

`npm test` (Node 22+) runs `node --test` suites for each hook, script, the installer, and the config files, including a test that fails when a local clone's `harness.json` drifts from its source. Treating the harness as software with its own tests is part of why it can be trusted to enforce rules.

## Limits and Trade-offs

- Assumes GitHub issues and PRs, CI on every PR, and one owner who approves plans and merges by hand.
- Claude Code specific for hooks, forked skills, and plan mode (see `Platform_Neutral/` for the portable parts).
- Many moving parts: four skills, four agents, six hooks, four scripts, an installer.
- The measured benefit comes from small samples by one owner on three projects.

## Takeaways to Reuse

- Cost is calls times context; end sessions at decision points and hand off through files.
- Put the expensive model where judgment matters (plan, review) and the cheap one where the plan is clear (build).
- Bind a review to a specific commit and refuse a stale one.
- Make the gate a program with an exit code, and make it fail closed.
- Keep the real exit code when summarizing check output.
- Prove a cleanup is safe before deleting anything.
- Price and record every run so the claims can be checked.

## Related Concepts

- [[Repos Dissected Overview]] - How the five dissected repos fit together
- [[HarnessEngineering101]] - The prose workflow this repo optimizes
- [[Bruno Agent Pipeline]] - Remote dispatch with a different trust model
- [[Harnessing]] - Guides, sensors, and the pieces of a harness
- [[Deterministic Processes]] - Why gates are code, not prompts
- [[Workflows]] - Fixed, gated sequences versus dynamic agents
- [[Context Window and Attention]] - Why context size drives cost and quality
- [[CI-CD Pipeline]] - The required checks the handoff verifies
- [[Single and Multi Thread Workflows]] - Sequential blocks with isolated contexts
- [[Skills]] - The four block skills
