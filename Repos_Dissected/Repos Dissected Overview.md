---
tags:
  - repo-dissection
  - harness
  - case-study
  - architecture
category: Repos_Dissected
related: HarnessEngineering101, ProdHarnessConfig, Bruno Agent Pipeline, BabyBuddyHelper, InvoiceMe, Harnessing
---

# Repos Dissected Overview

This folder takes real public repositories apart piece by piece: what each part is, and what problem it solves. There are five, in two groups. Three are **harness repositories**, which define how an AI coding agent works (see [[Harnessing]]). Two are **applications** built with that harness, which show the harness at work on real code in two different stacks.

| Group | Repo | One-line summary | Note |
|-------|------|------------------|------|
| Harness: **method** | [HarnessEngineering101](https://github.com/MatheusCastro99/HarnessEngineering101) | Study material: the context, rules, subagents, skills, and 12-stage workflow for working with an agent, with skeletons and worked examples | [[HarnessEngineering101]] |
| Harness: **enforcement and measurement** | [ProdHarnessConfig](https://github.com/MatheusCastro99/ProdHarnessConfig) | A production Claude Code harness: four blocks, two gates, hooks and scripts that enforce rules in code, and 49 priced runs as evidence | [[ProdHarnessConfig]] |
| Harness: **execution and infrastructure** | [bruno-agent-pipeline](https://github.com/resende-bruno/bruno-agent-pipeline) | Dispatch coding tasks from a phone to a sandboxed agent on your own machine through a locked-down SSH channel | [[Bruno Agent Pipeline]] |
| Application: **.NET** | [BabyBuddyHelper](https://github.com/MatheusCastro99/BabyBuddyHelper) | A .NET MAUI parenting companion: tasks, appointments, baby profiles, vaccines, and an AI chat companion with checked replies | [[BabyBuddyHelper]] |
| Application: **MERN** | [InvoiceMe](https://github.com/MatheusCastro99/InvoiceMe) | A customer and invoice tracker: Express API, React SPA, MongoDB, tax and totals computed in integer cents | [[InvoiceMe]] |

## How They Relate

```text
┌────────────────────────────────────────────────────────────────┐
│  HarnessEngineering101      WHAT to write down, who decides    │
│  (method, prose, skeletons)                                    │
└───────────────────────────────┬────────────────────────────────┘
                                │ optimized into
                                ▼
┌────────────────────────────────────────────────────────────────┐
│  ProdHarnessConfig          HOW it is enforced and measured    │
│  (hooks, scripts, priced runs)                                 │
└───────────────────────────────┬────────────────────────────────┘
                                │ complemented by
                                ▼
┌────────────────────────────────────────────────────────────────┐
│  Bruno Agent Pipeline       WHERE it runs and what it can      │
│  (SSH, Docker, memory repo)  touch, reachable from a phone     │
└────────────────────────────────────────────────────────────────┘
```

```text
┌────────────────────────────────────────────────────────────────┐
│  BabyBuddyHelper (.NET MAUI)        InvoiceMe (MERN)           │
│  the projects the method was extracted from, and the projects  │
│  the production harness is installed into                      │
└────────────────────────────────────────────────────────────────┘
```

- **The two applications came first.** The workflow was refined while building them, then pulled out into [[HarnessEngineering101]] with both as worked examples.
- **[[ProdHarnessConfig]] installs into both.** Each has its own `harness.json`, `install.json`, and `.claude/` folder, and their issue history supplied the cost measurements (BabyBuddyHelper the baseline, InvoiceMe most of the first measured runs).
- **Bruno's pipeline is independent.** It shares the philosophy (the human owns irreversible actions, independent review, durable notes) and solves a different problem: remote dispatch with hard trust boundaries.

## The Two Applications Side by Side

| | BabyBuddyHelper | InvoiceMe |
|---|----------------|-----------|
| **Domain** | Parenting: tasks, appointments, babies, vaccines, AI companion | Small-business customers and invoices |
| **Stack** | .NET 10 MAUI, C# 14, XAML, EF Core, SQLite | MongoDB, Express 5, React 19, Vite, Tailwind, MUI |
| **Targets** | Windows, Android, iOS, macOS | A local web app (API on 3000, Vite on 5173) |
| **Data store** | Local SQLite, offline-first | MongoDB through Mongoose |
| **Core pattern** | In-memory cache services in front of a persistence boundary; each is the single writer | Router, validation, async-handler controller, model; errors thrown and answered in one middleware |
| **Identity** | `Guid Id`, found by Id never by reference | MongoDB `_id`, a normalized phone number, a unique invoice number |
| **Integrity** | Database enforces `SET NULL` and `CASCADE`; unique `(BabyId, VaccineId)` | Unique indexes; an invoice stores a snapshot of the customer |
| **Tricky domain rule** | Seasonal vs one-time vaccines; due, overdue, due soon, current | Money in integer cents; tax rounded once per invoice; calendar dates without time zone shifts |
| **AI use** | Cub chat on Claude, with a code check, a grader call, and fail-closed rules | None in the product (AI is used to build it) |
| **Secrets** | Build-time license plus the user's own key in secure storage | Environment variables and `.env.example` |
| **Tests** | xUnit, linked `Core` sources, in-memory SQLite, a fake network | Jest, Supertest, an in-memory MongoDB per run, a database per worker |
| **CI** | Build, xUnit in Debug and Release, CodeQL, Dependabot, gitleaks | Frontend and API jobs on Node 22 and 24, CodeQL, Dependabot |
| **ADRs** | 20, mostly current or permanent | 13, with six marked pending |
| **Phase** | Phase 6 (mobile release prep) next | Epic 1 (schema correction), then auth and deployment |

### What the Pair Shows

The same rules appear in both despite different stacks:

1. **One path for every operation.** A page reaches the database only through the services below it (BabyBuddyHelper), and every request takes router, validation, controller, model (InvoiceMe).
2. **One source of truth per kind of data.** A single writer service per entity; a single tax table; a single list of API endpoints.
3. **The layer that protects data decides.** The database enforces referential integrity; the server computes totals and validates what the client sends.
4. **Failures are first-class.** One exception type for database failures; one error middleware; a failed save leaves the cache or the page state untouched and says so.
5. **Tests go through the real stack.** Real SQLite in memory; a real MongoDB in memory; no mocking of the persistence boundary.
6. **Decisions are written as ADRs with a status.** Including "pending", so a target is never confused with the present.
7. **Say what you are not doing.** BabyBuddyHelper defers MVVM and repositories; InvoiceMe defers auth and a component-library migration.

## The Harness Repos at a Glance

| Problem | Where it is addressed |
|---------|----------------------|
| The agent forgets the project every session | Written context documents and an index page (HE101); a memory repo and `NOTES.md` (Bruno) |
| The agent makes decisions that belong to the owner | Working Agreements (HE101); two owner gates (Prod); confirm-before-dispatch (Bruno) |
| The agent that wrote the code reviews it | Independent read-only red-team (HE101, Prod); findings-only review dispatches (Bruno) |
| Documentation goes stale | Stale-docs list plus historian (HE101); docs-gate hook (Prod) |
| Sessions get expensive as context grows | End sessions at gates and build on a cheaper model (Prod) |
| Rules are ignored when they are only prompts | Hooks, exit codes, `handoff-check`, server-side ruleset (Prod); forced command and deny-list (Bruno) |
| The agent could do something irreversible | Branch protection and no-merge permissions (Prod); no commit or push in the container (Bruno) |
| Results can be lost when working remotely | Finalize watcher, watchdog, bounded operations (Bruno) |
| Hard to start a harness on a new project | `harness-onboarding` skill (HE101); installer with manifest (Prod); `pipeline-builder` skill (Bruno) |

## Concepts Compared (Harness Repos)

| Concept | HarnessEngineering101 | ProdHarnessConfig | Bruno Agent Pipeline |
|---------|-----------------------|-------------------|----------------------|
| **Instruction file** | `.claude/CLAUDE.md` | Template `CLAUDE.md` (<= 3k tokens) plus skills | Gateway `AGENTS.md`; container `_shared/CLAUDE.md` |
| **Context loading** | Index page loaded first, then context docs | Plan and handoff files; fresh session per block | Memory slices mounted per container |
| **Workflow** | 12 stages, 7 gates | 4 blocks, 2 gates, Standard and Small tiers | 8-stage lifecycle as vocabulary; the human picks stages |
| **Roles** | red-team, historian, surveyor | builder, red-team, surveyor, ui-check | gateway agent, work agent |
| **Skills** | guardrails-review, ux-design, onboarding | scope, build, review, close | pipeline-builder (setup); per-project memory skills |
| **Enforcement** | Instructions | 6 hooks, 4 scripts, permissions, server ruleset | SSH forced command, exec allowlist, container deny-list |
| **Review** | Scored red-team, max 2 cycles | Red-team pinned to one SHA, one narrow re-review | Quality, pattern, blast-radius reviews |
| **State between steps** | Issue comments, stale-docs list | `.harness/work/<n>/` plus issue comments | Tickets, session dirs, memory repo |
| **Human owns** | Decisions and merge | G1, G2, merge | Every project commit, push, merge, DB change, and test run |
| **Evidence** | None (study material) | 49 priced runs, scripts, assessments | Operational lessons |

## Patterns That Repeat Across the Harness Repos

1. **The human owns irreversible actions.** Merge, commit to project repos, schema changes.
2. **Read-only reviewers.** Reviewers can see and report but not edit.
3. **Write context to files.** Plans, handoffs, notes, and glossaries survive when a session ends.
4. **Evidence over assertion.** `file:line` citations, verifying before reporting "done", pinned commit SHAs.
5. **Boring beats clever.** Literal command templates, fixed plan shapes, controlled vocabularies (ADR statuses, ticket verbs).
6. **Fail visibly.** A broken hook reports itself; a stalled task is flagged; a stale review refuses to run.
7. **Cap loops.** Two re-review cycles, three check-gate failures, three finish-guard returns.

## Suggested Reading Order

1. [[BabyBuddyHelper]] and [[InvoiceMe]] first, to see real projects with their ADRs, tests, and conventions.
2. [[HarnessEngineering101]] to learn the vocabulary: context documents, ADRs, red-team, historian, gates.
3. [[ProdHarnessConfig]] to see the same ideas hardened into code and priced.
4. [[Bruno Agent Pipeline]] to see where an agent can run safely and how results reach you.

## Using Them as Templates

| Goal | Start from |
|------|-----------|
| See how a layered, offline-first .NET app is organized and tested | [[BabyBuddyHelper]] |
| See a small MERN API with strict validation, errors, and money handling | [[InvoiceMe]] |
| Document how an agent should work on my project | HarnessEngineering101 skeletons and the onboarding skill |
| Run issues from plan to merge with predictable cost | ProdHarnessConfig: `harness.json`, installer, four skills |
| Use an agent other than Claude Code | `Platform_Neutral/` in ProdHarnessConfig for the portable ideas |
| Trigger agent work remotely and safely | Bruno's docs 01-05 and templates |

All five are one developer's documented working setup, not "the one right way".

## Related Concepts

- [[BabyBuddyHelper]] - The .NET MAUI application
- [[InvoiceMe]] - The MERN application
- [[HarnessEngineering101]] - The method layer
- [[ProdHarnessConfig]] - The enforcement and measurement layer
- [[Bruno Agent Pipeline]] - The execution and infrastructure layer
- [[Harnessing]] - What a harness is and its components
- [[Deterministic Processes]] - Why enforcement belongs in code
- [[Workflows]] - Gated, repeatable AI workflows
- [[Agentic Architecture]] - The loop these harnesses wrap
- [[Agents, Sub-Agents, and Multi-Agents Orchestration]] - Subagent roles used across the repos
- [[Skills]] - How the repos package reusable instructions
- [[Single Page App]] - The architecture of InvoiceMe's frontend
- [[WinForms and MAUI]] - The framework behind BabyBuddyHelper
