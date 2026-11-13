---
tags:
  - ai-development
  - harness
  - repo-dissection
  - workflow
category: Repos_Dissected
related: Repos Dissected Overview, ProdHarnessConfig, Bruno Agent Pipeline, Harnessing, Workflows, Skills
---

# HarnessEngineering101 (Dissection)

[HarnessEngineering101](https://github.com/MatheusCastro99/HarnessEngineering101) is a **documentation-only repository** that records how one developer works with an AI coding agent on a real project: the context the agent reads, the rules it follows, the subagents and skills it uses, and the stages every issue passes through. There is no code to build. Each piece explains what it is for, gives a skeleton to fill in, and shows how it was filled in on two real projects, BabyBuddyHelper (.NET MAUI) and InvoiceMe (MERN).

It is the **method layer** of the three example harnesses: it answers "what should be written down, and who decides what?" It is the repo that [[ProdHarnessConfig]] later grew out of.

## The Problem It Solves

An agent starts every session with none of the previous session's habits. Without a written harness:

| Pain | What happens | How this repo answers it |
|------|--------------|--------------------------|
| **Lost context** | Each session re-discovers the project, or guesses | Context documents the agent must load before planning or editing |
| **Agent decides things it should not** | Scope, architecture, and wording drift away from what the owner wanted | Working Agreements: the owner decides, the agent recommends |
| **Self-review bias** | The agent that wrote a change is the worst judge of it | An independent read-only `red-team` subagent |
| **Stale documentation** | A change quietly makes a doc untrue | A running stale-docs list applied by a `historian` subagent before merge |
| **Method trapped inside two projects** | The approach worked but was mixed with each project's details | Pulled out into one place with skeletons and examples |
| **Starting from a blank page** | A new project has no idea which pages it needs | The `harness-onboarding` skill interviews the owner and drafts the pages |

## The Approach in Seven Lines

1. **The owner decides.** The agent recommends, with trade-offs.
2. **Context is written down** and loaded before any plan or edit.
3. **Decisions are standing rules** (ADRs) a reviewer can check a change against.
4. **Every issue goes through the same stages**, with approval gates.
5. **Review is independent**, done by a subagent with no stake in the change.
6. **Documentation is part of the change**, tracked on a running list.
7. **Simple first.** Add structure when the project needs it, not before.

The repo is explicit about what it is *not*: not a framework, not a tool to install, not a claim of "the best way", and **not a production workflow**. It favors written context and approval gates over speed and token cost. (That trade-off is exactly what [[ProdHarnessConfig]] later optimizes.)

## Repository Layout

```text
HarnessEngineering101/
├── .claude/CLAUDE.md          this repo's own agent guidance file
├── .github/workflows/         link-check CI
├── Docs/                      Vision, PRD, Roadmap, README (this repo's own docs)
├── Harness_Config/            the harness itself, explained page by page
│   ├── AI_CONTEXT.md          the index an agent loads first
│   ├── Context/               seven context documents
│   ├── Agents/                Red_Team, Historian
│   └── Skills/                Guardrails_Review, UX_Design
├── Templates/                 copy-ready agent and skill definitions
│   ├── agents/                red-team, historian, surveyor
│   ├── skills/                guardrails-review, ux-design, harness-onboarding
│   └── stale-docs.md          the running stale-docs list
├── Examples/                  how BabyBuddyHelper and InvoiceMe filled each piece in
└── LICENSE
```

`Docs/` describes the repository itself. `Harness_Config/`, `Templates/`, and `Examples/` are the harness material. The runnable `.claude/agents` and `.claude/skills` folders are **gitignored** on purpose: they are personal tooling, and `Templates/` holds the shareable versions.

## Every Page Has the Same Shape

Each file under `Harness_Config/` follows four parts:

1. **What the file is for**
2. **What goes in it, and what stays out** (the "stays out" list is what stops pages from overlapping and drifting apart)
3. **A skeleton to fill in**
4. **Links to matching examples**

This shape is itself a design decision: the "stays out" list makes each document own exactly one kind of truth, so there is one place to update when something changes.

## Part by Part

### 1. The Agent Guidance File (`.claude/CLAUDE.md`)

The file Claude Code reads automatically. It holds the rules for the **main session** (the agent the owner talks to) and all subagents:

| Section | What it says | Problem solved |
|---------|--------------|----------------|
| Repository facts | Repo root, stack, what is in each folder | The agent does not have to infer the project |
| Authoritative docs | Files that must be read before any edit | Forces context loading instead of guessing |
| Workflow | The 12 stages, with approval markers | The agent never jumps a stage |
| AI tooling | Which subagents exist and what they may do | Clear roles |
| Subagent invocation | Brief with goal, target, constraints, deliverable | Subagents start cold and need complete briefs |
| Content rules | Describe only what the source projects actually do; check claims against source; link only to files that exist | Prevents invented content in a documentation repo |
| Documentation rules | Keep a stale-docs list; historian applies it before merge | Docs stay true |
| Branching and commits | One issue, one branch, one PR; one commit per sub-phase; never commit to `main` | Reviewable history |
| Safety and privacy | Public repo: no secrets, no personal notes, no unfixed security findings | Prevents leaks |
| Contacting the user | Offer 2-3 options with one recommended; confirm outward actions | Keeps the owner in control |
| Change log | Dated entries per issue | History for a file that changes often |

### 2. The Context Index (`Harness_Config/AI_CONTEXT.md`)

The page an agent loads **first**. It gives a short project summary and links to every context document with a one-line "what it answers" description. Rules for what stays out are strict: anything that already has its own document (link, never copy, or the two copies drift), session-behavior rules (those are in the guidance file), and the state of the current issue (that lives in the issue).

### 3. The Seven Context Documents

| Document | Answers | Notes |
|----------|---------|-------|
| **Development Workflow** | Which stages does an issue go through, and which end with owner approval? | The largest page; includes a Mermaid diagram of stages, subagents, and documents |
| **Working Agreements** | Who decides, how is a recommendation made, how is a finding triaged, where is a decision recorded? | Rules of authority |
| **Data Flow** | How does data move from component to endpoint to storage and back, including error routes? | Stops the agent adding a second route beside the one that exists |
| **Architecture Design** | How is the project structured, and which files matter? | Folder tree, key files, planned direction (marked "not built") |
| **UI Guidelines** | What must the interface feel like? | Identity, principles, accessibility, anti-patterns; optional for projects with no UI |
| **Current Focus** | What is being worked on now? | Phase, next issue, what is unfinished *on purpose* |
| **Decisions and Consistency** | Which standing rules must every change follow? | ADR-style rules with `Reason:` and a `Status:` |

**ADR statuses** are a small controlled vocabulary: `Accepted, current` (in force now, may change), `Accepted, permanent`, and `Accepted, pending (<what it waits for>)` (decided but not yet true in code). The "pending" status matters because a reviewer must not report the gap as a bug unless the change claims to close it.

### 4. The Twelve-Stage Workflow

```text
1  Gather information
2  Settle open decisions            [owner approves]
3  Plan sub-phases                  [owner approves]
4  Plan each sub-phase              [owner approves = go-ahead]   (repeats per sub-phase)
5  Implement one sub-phase                                         (repeats per sub-phase)
6  Test, refine, commit                                            (repeats per sub-phase)
7  Open PR, monitor CI/comments     [owner approves push + PR]
8  Last pass + red-team scan
9  Triage and fix findings          [owner decides each]           (loops to 4, max twice)
10 Historian doc pass               [owner approves doc diff]
11 Ready to merge                   (owner merges)
12 Memory flush                     [owner approves list]          (epic close-out only)
```

Rules that apply to every stage: never jump a stage; always say which stage you are in; a scope change goes into the issue *before* the work; one issue, one branch, one PR.

Why it is designed this way:

- **Four approval gates before any code** (stages 2-4) make sure the owner has shaped the plan.
- **The loop from 9 back to 4 is capped at two rounds**, after which the owner declines each remaining item or moves it to a follow-up issue. This prevents endless fix-review cycles.
- **Stage 12 (memory flush)** keeps the agent's persistent notes short by condensing finished work to outcome, follow-ups, and lasting lessons.

### 5. The Agents

| Agent | Tools | Model / effort | Job |
|-------|-------|----------------|-----|
| **red-team** | Read, Grep, Glob, Bash (no Edit/Write) | opus / high | Independent adversarial review of a finished change |
| **historian** | Read, Grep, Glob, Edit, Bash | sonnet / medium | Applies the stale-docs list to the docs, reports anything beyond it, never commits |
| **surveyor** | Read, Grep, Glob only | sonnet / medium | Read-only survey of a repository; reports facts with `file:line` and gaps separately from recommendations |

**Why red-team is a subagent and not a skill.** Its value is *independence*: a fresh context with no stake in the work. The cost is that a subagent rebuilds context from nothing on every run. For a review that clean context is the point. For other lenses (the project checklist, the UX review) rebuilding context costs more than it returns, so they run inline as skills.

**The red-team review process:**

1. Goal validation (PASS / PARTIAL / FAIL against the issue's acceptance criteria)
2. Architecture validation against the standing rules
3. Try to break it (probes specific to the stack, plus secrets and build/tests)
4. Self-validation: every finding must survive five questions (evidence, impact, necessity, scope, reality) before it is reported

**Scoring:** each finding is rated 1-5 on Severity, Confidence, Impact, and Fix cost:

$$\text{Priority} = \text{Severity} + \text{Confidence} + \text{Impact} - \text{Fix cost}$$

| Score | Priority | Meaning |
|-------|----------|---------|
| 12-14 | Critical | Should block the merge |
| 10-11 | High | Fix before merge unless justified |
| 7-9 | Medium | Strong recommendation |
| 4-6 | Low | Note it, do not block |
| 3 or less | Discard | Not reported |

Subtracting fix cost means a real but expensive fix ranks below a cheap one of the same weight. Data loss and exposed secrets are escalated regardless of score, and "no findings above 3" is a valid result. It re-reviews the same change at most twice.

**The historian** is a "careful editor, not an author". It must receive the stale-docs list (if missing it stops rather than inventing one), verifies every fact against the code before editing ("the code wins"), edits only the listed locations, and reports extras under "Found beyond the list". It may fix a factual detail inside a standing rule but may never change a rule's status or meaning.

**The surveyor** never assumes. Every fact needs evidence (`file:line`, `glob`, `log`, or `branches`); inferences are labelled "inferred, needs the owner"; owner-only topics (vision, intent, current focus) are gaps unless the repo states them. It reads nothing under `.git/` and never quotes secrets. It accepts three kinds of brief: **Survey**, **Follow-up**, and **Check** (verify drafted pages against the repo).

### 6. The Skills

| Skill | Runs | Purpose |
|-------|------|---------|
| **guardrails-review** | Inline, or preloaded by red-team | The project's review checklist |
| **ux-design** | Inline | UX/UI and copy lens applied alongside the session's own context |
| **harness-onboarding** | Only when typed (`disable-model-invocation: true`) | Tailors this harness to a new project |

**guardrails-review** holds *procedure, not project truth*. Its six sections are: load the rules first, project checks (each tied to ADR IDs), known regression traps, verification you can do, severity scale, and output format. If a check and a document disagree, the document wins and the skill gets fixed. When it runs preloaded inside red-team, sections 1-4 apply and red-team uses its own scoring.

**harness-onboarding** is the hands-on way to study the whole repo. Flow: explain the flow, prepare (find the clone, branch), present the survey, recommend the smallest page set, then four steps (Documentation, Skills, Agents, Review) with **one approval per step** at a checkpoint, and a close. Its safeguards:

- Anything the developer has not confirmed goes into a **follow-up document** (kept out of git), never into a page.
- A fresh surveyor (kind Check) verifies each step's pages before the checkpoint.
- It never edits the clone, never edits project code, never writes to agent memory, and confirms outward actions.

It differs from Claude Code's `/init`, which writes a `CLAUDE.md` from the repository alone; onboarding drafts pages through an interview because "what only you know comes from you".

### 7. Templates and the Stale-Docs List

`Templates/` holds the copy-ready versions with placeholders listed in an opening `<!-- -->` comment (`<project>`, `<build-command>`, `<decisions-doc>`, and so on). Rule: a template must run in Claude Code once its placeholders are filled.

The **stale-docs list** has a fixed entry format:

```text
ID · file and location · what's stale -> what it should say · evidence
D1 · docs/README.md, "Getting started" · says "Node 18+" -> Node 20+ · package.json engines
```

Entries are added *at the moment* a change makes a doc untrue, not at the end. Afterwards the historian's report works as a cross-check: anything it finds beyond the list was missed; anything it cannot apply was wrong.

### 8. Examples, Docs, and CI

- **Examples/** has one file per project, each linking source files **at a named commit** so the example cannot silently change.
- **Docs/** has `Project_Vision.md`, `PRD.md`, `Project_Roadmap.md`, and a README with a status table.
- **Link-check CI** (`lychee`) runs on pull requests and pushes to `main`, failing on any broken Markdown link, with workflow-badge URLs excluded because a badge does not resolve until its workflow has run on `main`.

## Where It Sits Among the Three Repos

| Strength | Limit |
|----------|-------|
| Clear authority model and reusable skeletons | Approval-heavy: seven gates and long sessions cost time and tokens |
| Independent review and doc tracking | Enforced by *instructions*, which a model can ignore |
| Onboarding skill makes it adoptable | Claude Code specific for templates (concepts are portable) |
| Honest about being study material | No measurements; the efficiency question is left open |

The enforcement-by-code and cost measurement that this repo lacks are the focus of [[ProdHarnessConfig]]. The question of *where* the agent runs, and how to reach it from a phone, is the focus of [[Bruno Agent Pipeline]].

## Takeaways to Reuse

- Give every document one job and list what stays out of it.
- Keep a short index page the agent loads first and let it link outward.
- Write standing rules with a reason and a status.
- Use an independent, read-only reviewer for finished work, and cap re-reviews.
- Track stale documentation as you change code, not afterwards.
- Cite evidence (`file:line`) for every claim an agent makes about code.

## Related Concepts

- [[Repos Dissected Overview]] - How the five dissected repos fit together
- [[ProdHarnessConfig]] - The cost-optimized, code-enforced evolution of this workflow
- [[Bruno Agent Pipeline]] - Running agents remotely behind trust boundaries
- [[Harnessing]] - The general idea of the scaffolding around a model
- [[Skills]] - How reusable instructions like guardrails-review work
- [[Agents, Sub-Agents, and Multi-Agents Orchestration]] - Subagent roles and briefs
- [[GitHub Repo and Issues as a Memory source]] - Issues as the durable record of decisions
- [[Making use of GitHub]] - Issues, PRs, and CI as the collaboration surface
