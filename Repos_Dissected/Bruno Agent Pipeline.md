---
tags:
  - ai-development
  - harness
  - repo-dissection
  - remote-agents
  - sandboxing
category: Repos_Dissected
related: Repos Dissected Overview, HarnessEngineering101, ProdHarnessConfig, Harnessing, Docker Basics, Error Handling
---

# Bruno Agent Pipeline (Dissection)

[bruno-agent-pipeline](https://github.com/resende-bruno/bruno-agent-pipeline) documents a system its author uses daily: send a coding task from a phone, a small always-on **gateway agent** refines it and asks for confirmation, a **locked-down SSH channel** hands it to the dev machine, and a **sandboxed coding agent in Docker** works on a real checkout. The result (logs plus an uncommitted diff) comes back to the phone, and the human reviews and commits every line by hand.

It is the **execution and infrastructure layer** of the three example harnesses. [[HarnessEngineering101]] and [[ProdHarnessConfig]] decide *how the agent works*; this repo decides *where it runs, what it can touch, and how the result reliably gets back to you*. The README of ProdHarnessConfig describes it as "a mobile approach to Harness Engineering".

It is architecture documentation plus sanitized templates plus a guided setup path, **not a product or framework**, and it is explicit that it is not fail-proof: the design assumes a human reads every diff.

> Note: the repository name is `bruno-agent-pipeline` (the URL given with `agentic` in it does not exist).

## The Problem It Solves

The goal was to start, steer, and review real coding work on a personal machine from anywhere through a chat message, while satisfying four constraints:

| Constraint | Meaning |
|------------|---------|
| Do not expose the machine | No public sshd; no open inbound ports |
| Do not give any agent free rein | Every irreversible action stays with the human |
| Do not let a result silently vanish | A finished task whose output never arrives is the worst failure mode of a remote pipeline |
| Do not let an agent improvise plumbing | Every failure the author had came from an agent constructing something novel at dispatch time |

## Components

| Component | Runs on | Job |
|-----------|---------|-----|
| **Gateway agent** | Small always-on VPS | Talks to you in chat; understands the request, refines the prompt, confirms, dispatches, relays results. **Never writes code itself** |
| **Dispatch script** | Dev machine | The only thing the gateway can execute remotely: resolves the project, prepares a git worktree, launches/monitors/finalizes the container |
| **Work container** | Dev machine (Docker) | A headless coding-agent CLI on the mounted worktree. Ephemeral, one per ticket |
| **Memory repo** | Dev machine (git) | Durable notes, decisions, glossary, conventions mounted into every container. The only repo the agent may commit to |

Plus the human, who owns every commit, push, merge, and database change to the project repos.

## The Flow

```text
┌───────────┐  "Work: on proj, task"   ┌────────────────┐
│ You       │ ───────────────────────► │ Gateway (VPS)  │
│ (phone)   │ ◄─────────────────────── │ echo-back,     │
└───────────┘   questions, then the    │ improve prompt,│
      ▲         improved prompt        │ pick model tier│
      │                                └───────┬────────┘
      │                                        │ "go" -> SSH forced command
      │                                        │ START::PROJECT::BRANCH::MODEL::TASK
      │                                        ▼
      │                                ┌────────────────┐
      │                                │ dispatch script│
      │                                │ (dev machine)  │
      │                                └───────┬────────┘
      │                                        │ git worktree + task file
      │                                        ▼
      │                                ┌────────────────┐
      │   raw log + git status         │ Docker: coding │
      └──────── (unedited) ◄───────────│ agent, no      │
                                       │ commit / push  │
                                       └────────────────┘
```

1. From the phone: `Work: on <project>, <task>`. (Telegram is used only because the author uses it for nothing else, keeping the agent in its own app with its own notifications. Any channel works.)
2. For a **new idea** the gateway first echoes back its understanding with numbered questions; then it writes an improved, scoped prompt, picks a **model tier**, and shows everything for confirmation. Nothing fires on a guess.
3. On "go", one SSH call hits a **forced command** that can run exactly one script.
4. The script makes a worktree, writes the task to a **file** (never through argv), and launches the container.
5. A per-ticket **finalize watcher** plus a standing **watchdog** deliver the output unedited.
6. The human reviews the diff, tests, and commits. The container physically cannot commit.

## The Two Trust Boundaries

**Boundary 1: the gateway cannot do arbitrary things to the dev machine.** Two independent locks, either one sufficient:

- **On the VPS**, the gateway's exec permission is an *allowlist* matching exactly one SSH invocation shape (specific binary, key, host, and a payload beginning with one of four verbs).
- **On the dev machine**, the SSH key is bound in `authorized_keys` to a **forced command** (`command="..."` plus `no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-pty`). Whatever the client asks for, sshd runs only the dispatch script, passing the request in `SSH_ORIGINAL_COMMAND`.

Even a fully compromised gateway can at worst start a sandboxed coding task. The key has **no passphrase** (it must work unattended), which is exactly why its power is capped by the forced command.

**Boundary 2: the container cannot make its changes permanent.** It sees one worktree, its task, and memory mounts; its settings deny `git commit`, `git push`, PR creation/merge, `rm -rf`, and `sudo`. Changes land as uncommitted diffs; the human is the gate between "the agent wrote this" and "this is in the codebase".

## The Protocol

Four verbs carried in the SSH command string, separated by `::`:

| Verb | Shape | Behavior |
|------|-------|----------|
| `START` | `START::PROJECT::BRANCH::MODEL::TASK` | Validates, prepares the worktree, launches the container, prints a `TICKET:` id, returns immediately |
| `WAIT` | `WAIT::<ticket>` | Blocks until the container exits, then finalizes |
| `STATUS` | `STATUS::<ticket>` | Non-blocking peek (state plus recent log), no side effects |
| `SWEEP` | `SWEEP::` | Finalizes finished-but-unreported tickets, flags long runs, **silent when there is nothing to say** |

Design notes: `START` returns immediately because tasks run minutes to hours; `TASK` is the last field and parsed with a split limit of 4 so the task may contain `::`; anything else gets an error, so **the protocol is also the input validation**.

## Repository Map

| Path | Role |
|------|------|
| `README.md`, `REPLICATE.md` | Overview; a guided setup prompt for *any* agent |
| `docs/01-07` | One doc per layer, each ending with "Decisions you must make" |
| `templates/` | Sanitized working files with placeholders |
| `skills/pipeline-builder/` | A Claude Code skill that guides setup |
| `assets/architecture.svg` | The system diagram |

### The Seven Docs

| Doc | Covers |
|-----|--------|
| **01 Architecture** | Components, trust boundaries, protocol, the swappable reference stack |
| **02 Gateway agent** | Platform requirements, the instruction file as "the product", lockdown, secrets, session hygiene |
| **03 Dispatch channel** | Private overlay network, dedicated key, forced command, wire protocol |
| **04 Container runner** | What `START` does, model tiers, session continuity, the sandbox, finalize |
| **05 Reliability** | Finalize watcher, watchdog, bounded operations, usage limits |
| **06 Memory** | Session continuity versus the memory repo |
| **07 Workflow layer** | The collaboration method on top of the plumbing |

## Part by Part

### The Gateway Agent and Its Manual

The gateway needs four capabilities from whatever platform hosts it: a **messaging bridge**, **controlled shell execution** (an allowlist or approval system), a **scheduler** that can run a literal command after an event and delete itself, and a **persistent instruction file** reloaded per session. The reference implementation uses OpenClaw, but the docs describe roles, not brands.

"**The manual is the product**": the gateway behaves well because its instruction file says so explicitly. The template `AGENTS.md` carries these load-bearing rules:

| Rule | Why it exists |
|------|---------------|
| A dispatch-prefixed message is **always a new dispatch** | The agent once misread a new request as "recover the previous ticket" and produced a string of denied exploratory commands. Agents fill ambiguity with initiative; the rule removes the ambiguity |
| **Confirm before firing** | Shows project, branch, improved prompt, and tier; nothing dispatches from a guessed parse |
| **Improve the prompt, do not just forward it** | Imperative, scoped (in/out with the *why*), ordered, with expected output, tuned to the tier |
| **Echo-back for new ideas** | The costliest failure is a well-executed dispatch of the wrong idea; continuations skip it so the fast path stays fast |
| **Scheduler payloads are literal templates** | Every payload the agent had to *construct* eventually came out malformed; a fixed string with one `<ticket>` substitution has never failed |
| **Relay results raw** | You are reviewing real work and need the complete picture |
| Never include "commit this" | The deny-list blocks it anyway; changes stay as diffs |

Session hygiene facts: a live session keeps the instruction file and model from when it started, so reset the session after editing the manual; long chats degrade, so the manual includes a rule to flush facts to memory and compact.

### The Dispatch Script (`templates/dispatch.ps1`)

Windows PowerShell 5.1, but the **contract** is what matters when porting. Configuration at the top: allowed project roots, memory paths, token file, image name, a staleness threshold (15 minutes), and a **tier-to-model map**.

| Mode | Behavior |
|------|----------|
| START | Splits the payload with limit 4; maps the tier to a model id (a raw id passes through); resolves the project under the allowed roots (direct match first, then a bounded recursive search accepting only directories with `.git`; **ambiguity is an error, never a guess**); creates or reuses one worktree per branch; writes the task to a file; launches the container detached; writes ticket metadata; prints `TICKET:` |
| WAIT | `docker wait` on the container, then finalize |
| STATUS | Container state plus last log lines |
| SWEEP | For each open ticket: no container means remove the orphaned ticket file; still running past the threshold means warn **once** (a `.warned` marker keeps it quiet); exited and unreported means finalize |
| Finalize | Print the full `docker logs`, print `git status --short` of the worktree ("here is what to review"), commit the memory repo if the agent wrote notes, try a push with a **20-second hard cap**, remove the container and ticket files |

Hard-won invariants (keep these in any port):

1. **The task text never crosses an argv boundary.** PowerShell 5.1 silently mangles arguments with embedded double quotes, once delivering a truncated task while every log looked correct. The task goes to a read-only mounted file read inside the container with `$(cat /run/task.txt)`.
2. **START returns immediately** and the work runs detached.
3. **Any network operation in finalize has a hard timeout**, because git's spawned ssh can deadlock under a forced-command session. The local memory commit is the durable part; a daily task pushes whatever the bounded attempt missed.
4. **If the branch is already checked out in the main folder**, git cannot add a second worktree, so the script works in the main folder and says so loudly.

### The Container and Sandbox

| File | What it does |
|------|--------------|
| `templates/Dockerfile` | Minimal image: slim Node base plus `git`, `ca-certificates`, `curl`, and the coding-agent CLI. Rebuild with `--no-cache` for a newer CLI |
| `templates/claude-settings.json` | Mounted read-only. Allows `Bash, Edit, Write, Read, Glob, Grep, MultiEdit`; **denies** `git commit`, `git push`, `gh pr create`, `gh pr merge`, `rm -rf`, `sudo` |
| `templates/launch-work.sh` | Runs `claude -p "$(cat /run/task.txt)"` with the model, effort, `--continue`, `--permission-mode dontAsk`, the settings file, and `--add-dir` for the three memory mounts |

The agent works with broad permissions *inside* the sandbox (headless mode cannot answer prompts anyway) while the few actions that would make changes permanent or destructive are denied outright. The `docker run` mounts: the worktree at `/workspace`, settings, three memory slices, a per-project-per-branch **session directory**, the task file, and the launcher. The API token is read from a permission-restricted file and injected as an environment variable, so it never appears in the script, tickets, logs, or the gateway's side.

**Model tiers** are tokens, not ids, so upgrading models never touches the gateway's manual:

| Tier | Meant for |
|------|-----------|
| `planning` | Plans, specs, architecture, scenario lists; no code changes |
| `impl` | Code changes of any substance |
| `quick` | Small edits and lookups; the default |

**Session continuity:** each project and branch has a persistent session directory, so consecutive dispatches on the same branch **resume the same conversation** (phase 2 remembers phase 1's plan). It deliberately does not cross branches or projects.

### Reliability: Three Layers

The design assumes every delivery mechanism will eventually fail.

```text
Layer 1  Per-ticket finalize watcher   fires seconds after the container exits
Layer 2  Standing watchdog (SWEEP)     runs every 3 min; worst case results arrive <= 3 min late
Layer 3  Bounded operations + daily    a non-critical sub-step may fail but never takes finalize down
         catch-up task
```

- **Layer 1:** a one-shot scheduler job whose trigger runs `docker wait` *on the dev machine* (running it on the VPS, which has no Docker, fails instantly and fires the job early). Its **timeout must exceed the longest plausible task**: a healthy 13-minute task once lost its finalize because the scheduler's 10-minute default killed the trigger. The template sets an explicit multi-hour timeout.
- **Layer 2:** the watchdog is independent of anything the gateway did per dispatch, so it covers a lost, malformed, or never-registered watcher. The gateway's manual forbids ever editing or disabling it.
- **Usage limits:** if the agent's subscription hits a limit mid-task, that is a first-class case: tell the user immediately, schedule a one-shot retry after the reset (plus a buffer), and let session continuity resume with "continue where you left off".

### Memory

Two mechanisms with a sharp division of labor:

| Mechanism | Scope | Nature |
|-----------|-------|--------|
| **Session continuity** | Same project + same branch | Cheap, automatic, narrow; a transcript is not a knowledge base |
| **Memory repo** | Everything | Durable, versioned, structured |

The memory repo is mounted in three slices and is the **only repo the agent may commit to** (the script commits it deterministically at finalize):

```text
memory/
├── _shared/          -> /mem-shared    conventions + skills for every task
│   ├── CLAUDE.md
│   └── .claude/skills/
├── _<root>/          -> /mem-root      context shared by projects under one root folder
└── <project>/        -> /mem-project   NOTES.md, CONTEXT.md, project skills
```

The conventions in `_shared/CLAUDE.md` that earn their place:

- **Always write a findings summary** to `NOTES.md`, asked or not: what was asked, found, decided, and changed. A later dispatch on another branch has no transcript, so NOTES.md is the only cross-branch continuity.
- **Cite `file:line` for every factual claim about code.** This is the difference between notes a future task can trust and "plausible-sounding residue".
- **`CONTEXT.md` is a glossary and nothing else**, updated the moment a term resolves (a name in the task that means something different in the real codebase).
- **Verify before reporting success**: re-read the file or check `git status`; "saved" is not proof.
- **When reviewing, separate two questions**: Standards (project conventions and code smells) versus Spec (does it do what was asked).
- **Mandatory finish-up** for implementation dispatches (below).

The asymmetry is the point: memory is agent-written and agent-committed; project repos are the reverse. "The moment an agent can commit 'just this once' to a project repo, the review gate is gone."

### The Workflow Layer (Method on Top of Plumbing)

A suggested **lifecycle**, each stage its own dispatch with a natural tier:

| Stage | Tier | Produces |
|-------|------|----------|
| 1. Brainstorm | planning | Options and trade-offs, no code |
| 2. Scope review | planning | The idea checked against the real code |
| 3. Phased plan | planning | Independently dispatchable phases and numbered open questions |
| 4. Pressure-test | planning | Optional multi-model review |
| 5. Phase 1..N | impl | One dispatch per phase, each ending with the finish-up |
| 6. Review passes | impl/quick | Named reviews |
| 7. Test list | planning | An exhaustive manual-test scenario list |
| 8. Closeout | quick | Notes consolidated, branch handed to the human |

Crucially, **the human decides which stages a piece of work deserves**; a bug fix is a single `quick` dispatch. "Lifecycles that enforce themselves become bureaucracy; lifecycles that exist as shared vocabulary become speed." Progress is tracked by a `next dispatch:` pointer in NOTES.md.

**Three named review dispatches** (all findings-only, no code changes): a *quality review* (is it optimized, secure, over-coded, and does it match what was asked?), a *pattern alignment* review (every deviation must cite the existing `file:line` it should follow), and a *blast-radius audit* (what could the diff break outside the feature?).

**Test lists** are generated by the agent and **executed by the human**: every usage including wrong usage, checked against the diff, with open product questions extracted. The agent never runs the tests.

**Mandatory finish-up** over its own diff: comment hygiene, code cleaning, optimization, security, and over-coding, ending with one line per check (changed, or "nothing"). No commit message is generated because the agent does not commit.

### Guided Setup

Two routes with the same rules: `skills/pipeline-builder/SKILL.md` (Claude Code) and `REPLICATE.md` (a prompt for any agent). They act as a **setup assistant, not a decision maker**: they work phase by phase (Phase 0 inventory, then dispatch channel, container runner, gateway, reliability, memory, workflow), present each doc's "Decisions you must make" as numbered questions and **wait**, recommend good practice but implement the user's deviation after naming in one line what property is given up, keep **secrets out of the conversation**, and **do not proceed past a failing acceptance test**.

## Lessons Turned Into Rules

| Failure that happened | Rule now in the design |
|-----------------------|------------------------|
| Agent treated a new request as "recover the previous ticket" | A dispatch message is always a new dispatch |
| Malformed scheduler payloads | Literal command templates with one substitution |
| Task text truncated by PowerShell quote handling | Task travels as a file, never argv |
| Healthy long task lost its finalize | Explicit multi-hour job timeout; watchdog backstop |
| `docker wait` run on the VPS fired immediately | Trigger runs where Docker is |
| Finalize hung on a git-spawned ssh | Hard 20 s cap; local commit first; daily catch-up |
| Branch already checked out in the main folder | Work there, warn loudly |
| Usage limit read as a stalled run | First-class handling with a scheduled retry |

## Comparing the Three Repos

| Question | HarnessEngineering101 | ProdHarnessConfig | Bruno Agent Pipeline |
|----------|-----------------------|-------------------|----------------------|
| Main concern | What to write down | Cost and enforcement | Where it runs and what it can touch |
| Human gate | Seven approvals | Two gates (G1, G2) | Confirm before dispatch; review the diff and commit by hand |
| Safety mechanism | Instructions | Hooks, exit codes, server-side ruleset | SSH forced command, allowlist, container deny-list |
| Memory | Docs and issues | Plan, handoff, issue comments | Memory repo plus branch session continuity |
| Review | Independent red-team | Red-team on a pinned SHA | Named findings-only review dispatches |
| Setup help | Onboarding skill | Installer plus Get Started | `pipeline-builder` skill / `REPLICATE.md` |
| Measured? | No | Yes, 49 priced runs | No (operational lessons) |

## Limits and Trade-offs

- **Real infrastructure to run and secure:** a VPS, an overlay network, SSH keys, Docker, a scheduler, and an always-on dev machine (a sleeping runner delivers nothing).
- **Unattended permissive agent:** safe only because of the deny-list, the single-worktree mount, and the human review. The unpassphrased SSH key is acceptable only because of the forced command.
- **Platform-specific reference stack:** the template is PowerShell 5.1 and Claude Code; every row of the stack is swappable, but a port must preserve the invariants and pass the acceptance tests.
- **No review automation beyond prompts:** quality depends on the human reading the diff.
- The author is explicit that this is for developers who understand what they are setting up.

## Takeaways to Reuse

- Cap what a key can do (forced command) instead of trusting whoever holds it.
- Pass untrusted text as a file, not as an argument.
- Make remote operations return a ticket immediately and layer the delivery of results.
- Put a deny-list around the actions that make changes permanent; leave everything else permissive inside a sandbox.
- Use literal templates for anything an agent would otherwise improvise.
- Keep a memory repo the agent may commit to, and keep project repos human-only.
- Write the lifecycle down as vocabulary, not law.

## Related Concepts

- [[Repos Dissected Overview]] - How the five dissected repos fit together
- [[HarnessEngineering101]] - The method this pipeline's workflow layer echoes
- [[ProdHarnessConfig]] - Local, code-enforced, measured harness
- [[Harnessing]] - Permissions, tools, and loop control around a model
- [[Docker Basics]] - The container sandbox
- [[Error Handling]] - Bounded operations, fallbacks, and layered delivery
- [[Git Fundamentals]] - Worktrees and the memory repository
- [[Agentic Architecture]] - Agents with tools and stopping conditions
- [[Popular Tools and Solutions]] - Related agent tooling
