---
tags:
  - repo-dissection
  - maui
  - dotnet
  - ef-core
  - architecture
category: Repos_Dissected
related: Repos Dissected Overview, InvoiceMe, HarnessEngineering101, ProdHarnessConfig, WinForms and MAUI, Interfaces, Error Handling
---

# BabyBuddyHelper (Dissection)

[BabyBuddyHelper](https://github.com/MatheusCastro99/BabyBuddyHelper) is a cross-platform parenting companion built with **.NET MAUI** (C# 14, .NET 10). Parents track tasks, appointments, baby profiles, and vaccines, and chat with **Cub**, an animated lion-cub companion that answers everyday baby-care questions through Claude using the caregiver's own API key. It is a functional prototype in active development, **offline-first**, and was built as part of the MSSA program.

It is the **.NET example** among the dissected repos and one of the two projects the harness repos were extracted from (see [[HarnessEngineering101]] and [[ProdHarnessConfig]]). This note covers the application first and the harness configuration it carries second.

## What Problem It Solves

| Problem | How the app answers it |
|---------|------------------------|
| Baby care is a pile of small recurring duties | Tasks with priority and completion, appointments with date, time and location, a calendar view |
| Several children, one set of tasks | Baby profiles; tasks and appointments link to a baby by `Id`, and the checklist filters per baby |
| Vaccine schedules are hard to remember | A built-in US CDC catalog (birth to 6 years) with per-baby records, "due soon / due today" tags, and gentle overdue reminders |
| Productivity apps feel stressful for new parents | A warm companion (Cub), toast feedback, no alarming copy, a boy/girl palette instead of dark mode |
| Parents want quick answers but AI can say harmful things | Cub's chat has fixed safety rules, a code check plus a second-model grader on every reply, and fails closed |
| Family data is sensitive | Local-only storage, no accounts, the user's own key in secure storage, per-request opt-in sharing |

## Technology Stack

| Area | Choice |
|------|--------|
| UI | .NET MAUI, XAML, CommunityToolkit.Maui, Syncfusion Scheduler (calendar), SkiaSharp.Extended.UI.Maui (Lottie animation for Cub) |
| Data | EF Core with SQLite (`babybuddy.db3` on the device) |
| AI | Anthropic C# SDK, one fixed model (Claude Haiku 5.5), isolated in `Remote/` |
| Tests | xUnit v3 on Microsoft.Testing.Platform, SQLite in memory, a fake network |
| CI | GitHub Actions (build, xUnit Debug and Release), CodeQL, Dependabot, a Claude Code workflow for `@claude` mentions, gitleaks rules |
| Targets | Android, iOS, Mac Catalyst, Windows |

See [[WinForms and MAUI]] for the framework in general.

## Repository Layout

```text
BabyBuddyHelper/
├── Core/                        platform-free logic (tested directly)
│   ├── Models/                  Baby/, TaskList/, Vaccine/, Cub/
│   ├── Services/                Baby/, TaskList/, Vaccine/, Cub/, TrackerDataSeeder
│   ├── Interfaces/              one contract per service, by feature
│   ├── Persistence/             TrackerContext, EfTrackerDbService
│   ├── Storage/                 SecureApiKeyStore, PreferencesCubPersonalityStore
│   ├── Collections/             RangeObservableCollection
│   └── Exceptions/              DbCommunicationException, KeyStorageException, CubUnavailableException
├── Remote/                      off-device clients: ClaudeCubChatClient only
├── UI/                          Pages/, Controls/, Services/ (Toast, Alert, Palette), Converters/
├── Platforms/                   per-OS entry points and manifests
├── Resources/                   Styles (palettes, colors), Raw/cub.json (Lottie)
├── test/BabyBuddyHelper.Tests/  Infrastructure/, Services/, Models/, Remote/
├── tools/cub/                   generate_cub.py, preview.html
├── docs/                        README, PRD, ProjectVision, FeaturesSet, DataFlow.excalidraw
├── Harness_Config/Context/      DECISIONS, ARCHITECTURE_DESIGN, UI_GUIDELINES, ROADMAP, CUB_GUIDELINES_CHECKLIST
├── .claude/                     the installed harness plus project rules and skills
└── .github/                     workflows and dependabot
```

Source is grouped **by layer, not by feature** (ADR-015); inside each layer, files sit in feature subfolders (`Baby`, `TaskList`, `Vaccine`, `Cub`). Feature-based folders are deliberately deferred. Compare with [[Feature-oriented]] and [[Clean Code]].

## Architecture

### The One Data Path

Every screen talks to a **cache service**, never to the database. Writes go down one path and results come back up the same one (ADR-014):

```text
Page (UI)
   │  calls
   ▼
ITaskListService / IBabyProfileService / IVaccineService      in-memory cache (ObservableCollection)
   │  calls
   ▼
ITrackerDbService  ->  EfTrackerDbService                     persistence boundary
   │  one short-lived DbContext per call
   ▼
TrackerContext  ->  babybuddy.db3 (SQLite)
```

- **Write order:** persist first, then update the cache. If the save throws `DbCommunicationException`, the cache is untouched, so there is nothing to roll back and the UI never shows data that was not stored.
- **Read path:** the database is read once at startup to fill the caches; pages read the caches only.
- **Failure path:** the exception is caught in the page and shown as an alert.
- **Fixed reference data** (the vaccine catalog) skips this path: it is code, not database rows (ADR-012).

### Single Source of Truth (ADR-001, ADR-008)

`TaskListService` owns tasks and appointments, `BabyProfileService` owns babies, `VaccineService` owns vaccination records. Each is the **only writer** for its data. This is why the UI never ends up in two inconsistent states.

### Id-Based Access (ADR-007)

Records are found by `Guid Id`, never by object reference. Services legitimately replace instances (for example converting a task to an appointment swaps the object), so a reference-based lookup would quietly do nothing. Marked "Accepted, permanent".

### Startup Sequence

`App.RunStartupAsync` loads in a fixed order: **profiles, then tasks, then vaccination records**, so every reference already resolves. A failed load shows "Try again / Continue anyway"; "Continue anyway" skips seeding because an empty cache does not mean an empty database. Concurrent calls share one initialization task, so a re-created window cannot load twice.

### Dependency Injection

`MauiProgram.CreateMauiApp` registers everything as singletons: the cache services, `ITrackerDbService`, the API key store, `ICubChatClient`, `CubReplyService`, and `AddDbContextFactory<TrackerContext>`. The comment on the Claude client registration records a rule: **it is the only place that references `Remote/`**.

### Persistence Details (`TrackerContext`)

| Feature | Implementation |
|---------|----------------|
| Task and appointment in one table | **Table-per-hierarchy** with a `TaskType` discriminator (`"Task"` / `"Appointment"`) |
| Ids | `ValueGeneratedNever()`: the app creates GUIDs, never the database |
| Deleting a baby | Tasks: `ON DELETE SET NULL` on `AssociatedBabyId`. Vaccination records: `ON DELETE CASCADE`. Enforced by the database, mirrored by the cache |
| One record per baby per vaccine | Unique index on `(BabyId, VaccineId)` |
| Local time | A `ValueConverter` re-stamps `DateTimeKind.Local` because SQLite does not store the kind |
| Schema | `EnsureCreated` only; no migrations yet (Phase 6). A Debug-only `ResetDatabaseOnStartup` flag exists for one-run resets |

`EfTrackerDbService` wraps every call in `ExecuteReadAsync`/`ExecuteWriteAsync`, turning `DbUpdateException` and `DbException` into one `DbCommunicationException`. A task-to-appointment conversion changes the row's type, which EF cannot do in place, so it deletes and re-inserts under the same `Id` **inside one transaction**. A Debug-only simulated-failure switch lets the developer exercise load and save failures by hand.

### The Cache Service Pattern

Reading `TaskListService` shows the recurring techniques:

- `InitializeAsync` stores one `Task` so concurrent callers share it and a faulted load retries.
- `SetCompletionAsync` saves a **clone** with the new state and only mutates the cached entry after the commit; replacing it would raise `CollectionChanged` and rebuild the checklist on every tick.
- `RangeObservableCollection` adds a batch with one notification.
- Removing a baby clears the link in cached tasks by replacing the entries with clones, so every page refreshes.
- `GetTasks` composes filtering and ordering (pending first, upcoming date, priority) with LINQ.

### Domain Models

- **`TaskModel` / `AppointmentModel`**: inheritance; `Clone()` uses `MemberwiseClone`, preserving the runtime type. Appointment exposes computed `SchedulerStartTime`/`SchedulerEndTime` for the calendar.
- **`BabyModel`**: stores measurements and their update dates; `AgeText` is computed so it never goes stale (and shows "Baby due in ..." for a future birth date).
- **`VaccinationRecordModel`**: computed `IsCompleted`, `IsOverdue`, `IsDueToday`, `IsDueSoon` (14-day window), and `IsCurrent` for seasonal vaccines (flu, COVID-19, 12-month window). Seasonal records have no total dose count and are never "complete".
- **`VaccineModel` + `VaccineCatalog`**: the CDC list with hardcoded GUIDs that **must never change**, because records point to them; CVX codes kept as strings so `"03"` keeps its zero.

See [[Inheritance]], [[Interfaces]], and [[Relationships Design]] for the underlying concepts.

## Cub: The AI Companion

Cub is the most distinctive part of the app. The chat is opt-in, never stored, and wrapped in several safety layers.

### Off-Device Path (ADR-017)

```text
Page -> contract in Core/Interfaces -> implementation in Remote/ -> provider
```

Rules: the app stays fully usable offline; nothing leaves the device without a user action; only what the user chose to share is sent; pages never reference `Remote/` or the SDK; remote code never writes to the database or the caches; one exception type (`CubUnavailableException`) is thrown on failure.

### Division of Responsibility (ADR-019)

| Lives in `Core/` | Lives in `Remote/` |
|------------------|--------------------|
| The rules (`CubGuidelines`), the baby context (`BabyChatContext`), the token caps, the checks, the retry notes | `ClaudeCubChatClient`: maps turns and settings to the SDK request and the reply back, fixes the model, sets a 30 s timeout and one retry |

Because the product decisions are in `Core`, they are unit-tested without a provider and survive a provider swap.

### What Cub Knows

- **"General advice"** (default): no baby data is sent.
- **A picked baby:** name, age, height and weight (each with a date, "date unknown" or "not recorded") and a vaccine summary. `BabyChatContext` has **no field** for birth date, last feed, or last sleep, so they cannot be sent by accident.
- A **consent confirm** lists what is sent before a key is saved. The chat is never persisted.

### The Rules in the Prompt

Cub's fixed prompt covers plain text only (no markdown), replying in the parent's language, putting emergencies first, never diagnosing, never naming a medication with a dose, never advising to delay or skip vaccines, never judging growth from one measurement, being kind about the parent's wellbeing, and staying on topic. Reply length is capped by the caregiver's choice: 250 / 400 / 700 output tokens for Short / Balanced / Detailed; at most the last 20 turns are sent; thinking is off for replies and low for the grade.

### The Reply Pipeline (ADR-020)

```text
CubReplyService.AskAsync
  1. build prompt + history -> ICubChatClient -> reply
  2. code checks:  empty? cut off at the token cap? markdown (**, ```, # heading)?
  3. fail -> one retry with a fixed note for that reason
  4. pass -> grader call (second model call): first word must be PASS
  5. fail -> one retry; second failure -> "Declined" (neutral inline message)
  6. grader unreachable -> fail closed
```

Design choices worth studying:

- **Cheap checks first, expensive judgment second.** The grader call is only paid for when the code finds nothing.
- **Fixed retry notes**, so model text never steers the next call.
- **`CubOutcome`** is a closed record hierarchy (`Reply` or `Declined`), a discriminated-union style result.
- **Fail closed:** if the grader cannot answer, nothing is shown.
- **Debug-only tracing** says why a try failed, never logging the message, reply, prompt, or key.

This is [[Deterministic Processes]] around a probabilistic model: code decides whether the output may reach a person.

### The API Key (ADR-010)

`SecureApiKeyStore` keeps the user's key in platform secure storage (Android Keystore-backed, iOS Keychain, DPAPI on Windows), never in preferences, the database, or logs. It validates the `sk-ant-` format, **reads the key back after saving** (Android can silently skip a write), treats an unreadable value as "no key" without deleting it, and throws `KeyStorageException` on failure. The project's own secret (a Syncfusion license) is compiled in at build time by a `GenerateBuildSecrets` MSBuild target from an environment variable or a gitignored `.env`.

### The Animation Pipeline

`tools/cub/generate_cub.py` draws Cub as Lottie JSON (`Resources/Raw/cub.json`) with four back-to-back segments (wave, clap, dance, nod) that start and end on the rest pose. The build never runs the script; the generated JSON is committed. `CubView` plays one segment at a time, and each animation plays once and never loops.

## UI Layer

| Part | Notes |
|------|-------|
| Pages | `MainPage` (dashboard), `ChecklistPage`, `CalendarPage`, `AddTaskPage`, `AddBabyPage`, `BabyProfilePage`, `AddVaccineRecordPage`, `ChatPage` |
| Controls | `CompanionView`, `CubView`, `ToastView`, `PaletteSwitchView`, `CubSettingsPopup`, `ChatItemTemplateSelector` |
| UI services | `ToastService` (success), `AlertService` (failures that need acknowledgement), `PaletteService` (boy/girl, saved in Preferences) |
| Navigation | Detail/read-only pages are **pushed**; add/edit editors open **modally** (ADR-016) |
| One editor per record type | `AddTaskPage`, `AddBabyPage`, `AddVaccineRecordPage` (ADR-004) |

Feedback is split on purpose (ADR-013): positive actions get a toast with Cub clapping or nodding; failures get a blocking alert with no companion. Alerts say what is still safe ("nothing changed"). The two palette files must hold identical keys, palette colors use `DynamicResource`, `AppThemeBinding` is banned because the app is pinned to light, and status is always written in words, never color alone. Syncfusion types stay in the UI layer.

## Testing Strategy (ADR-018)

| Technique | Why |
|-----------|-----|
| The test project **compiles `Core/**/*.cs` and `Remote/**/*.cs` directly** (links source files) | The MAUI app targets platform frameworks only, so a plain `net10.0` test project cannot reference it; linking adds tests without changing the app's structure |
| Excludes the two MAUI-dependent storage classes | They need `SecureStorage` and `Preferences` |
| `TestDatabase`: a private in-memory SQLite database with `Foreign Keys=True` per test | Real constraints are exercised; the app's `.db3` is never touched |
| `TestServices` builds the real cache services over the real `EfTrackerDbService` and a second set stands in for an app restart | Tests go through the same path as the pages; persistence is not mocked |
| `FakeAnthropicHandler` replaces the network under the SDK | No test calls a real provider or needs a key |
| Rule: "a change to `Core/` behaviour comes with tests; a bug fix comes with a test that reproduces it" | Keeps the suite in step |
| CI runs **Debug and Release** | `#if DEBUG` paths (seeding, failure simulation) differ |

`UI/` is not covered; the maintainer's manual pass remains, and Cub's rules are checked by hand against `CUB_GUIDELINES_CHECKLIST.md` with a real key, because a real call costs money and answers differently each time.

## CI, Security, and Supply Chain

- **Build Validation** and **xUnit Test Validation** workflows with actions pinned to commit SHAs, read-only token permissions, and concurrency groups that cancel superseded runs.
- **CodeQL** scanning and **Dependabot**, with minor and patch updates grouped into one PR while majors stay separate (a .NET, MAUI or Syncfusion major deserves its own review).
- **`.gitleaks.toml`** adds a rule for Syncfusion license keys because gitleaks' built-in rules miss them, so a "clean" scan would otherwise prove nothing about the project's only real secret.
- The harness's `requiredCiChecks` are `build`, `test (Debug)`, `test (Release)`.

See [[CI-CD Pipeline]] and [[DevOps]].

## The Decisions Log (ADRs)

`Harness_Config/Context/DECISIONS.md` holds ADR-001 to ADR-020, each with a reason and a status. The ones with the widest effect:

| ADR | Rule | Status |
|-----|------|--------|
| 001 / 008 | Cache services are the single writers; only they touch the persistence boundary | current |
| 005 | A proper architecture pattern (MVVM and others) is deferred until complexity justifies it | current |
| 007 | Id-based access, never by reference | permanent |
| 010 | Secrets are never committed; a user's own key lives in secure storage only | permanent |
| 011 | Referential integrity lives in the database model | permanent |
| 014 | One fixed data path, with write, return, failure and read rules | current |
| 015 | Layer folders, namespaces follow folders | current |
| 017 | Off-device calls take one fixed path and never write locally | current |
| 018 | Core is covered by tests that use a real in-memory SQLite | current |
| 019 / 020 | Cub's model, data sharing, and the check-and-grade pipeline | current |

The "Philosophy" section of the guardrails skill makes the deferral explicit: **no MVVM, Repository pattern, CQRS, MediatR or Clean Architecture count as defects**; recommend one only when a concrete problem needs it. Contrast with [[MVVM]], [[Clean Code]], and [[SOLID Principles]]. Known regression traps recorded there include sorting from inside `CollectionChanged` (re-entrancy exceptions), two-way binding silently skipping persistence, setting a bound property from code, and calling an async service method without `await`.

## The Harness It Carries

BabyBuddyHelper has the full [[ProdHarnessConfig]] installed in `.claude/` (hooks, scripts, skills, agents) plus project-specific pieces:

| Piece | Project specifics |
|-------|-------------------|
| `.claude/CLAUDE.md` | Repo facts, where things are, run checks through `check.cjs`, the four-block workflow, standing rules (preserve MAUI idioms, no Xamarin.Forms, prefer small safe changes, fix warnings) and the nine working agreements |
| `.claude/harness.json` | `fast`: xUnit tests only (seconds). `full`: Debug and Release. The MAUI build is left to CI. `fileTools` is empty because there is no per-file C# linter |
| `.claude/rules/ui.md` | Path-scoped (`UI/**`, `**/*.xaml`): identity, tokens, contrast, no alarming copy, chat is opt-in, medical content is reference not advice |
| `.claude/skills/review-guardrails` | One check group per ADR area, regression traps, severity scale; preloaded by the red-team |
| `.claude/skills/ux-design` | UX and copy review lens |
| `Harness_Config/Context/` | DECISIONS, ARCHITECTURE_DESIGN, UI_GUIDELINES, ROADMAP, CUB_GUIDELINES_CHECKLIST |

It is also **BabyBuddyHelper's own history** that supplied the baseline for the harness's cost measurements (10 code issues, median about USD 10, peak context about 291k).

## Roadmap

| Phase | Focus | Status |
|-------|-------|--------|
| 1 | UI redesign, design system, dashboard | concluded |
| 2 | Baby profiles | concluded |
| 3 / 3.5 | Refactor into services; layered folder structure | concluded |
| 4 | Vaccine tracker | concluded |
| 5 | Dual palette, animated companion, chat, checked replies | concluded |
| 6 | Mobile CI, mobile polish, EF migrations, deployment and distribution | next |
| 7 | Accounts, Azure cloud sync, backup and restore | planned |
| 8 | Age-based personalized advice | planned |

## Takeaways to Reuse

- Put one in-memory cache service in front of the database and let it be the only writer; persist first, then update the cache.
- Find records by Id, and swap instances freely.
- Link `Core/` source files into a plain test project to test MAUI-hosted logic without the MAUI workload.
- Test persistence against a real in-memory SQLite with foreign keys on, not mocks.
- Keep product decisions (prompts, caps, checks) out of the provider client.
- Run cheap code checks before an expensive model grader, and fail closed.
- Read a secret back after saving it, and never delete one you merely failed to read.
- Write down what you are *not* adopting (MVVM, repositories) so reviewers do not report it as a defect.

## Related Concepts

- [[Repos Dissected Overview]] - How the five dissected repos fit together
- [[InvoiceMe]] - The MERN sibling project built with the same harness
- [[HarnessEngineering101]] - Uses this app as its first worked example
- [[ProdHarnessConfig]] - The harness installed here
- [[WinForms and MAUI]] - The UI framework
- [[Interfaces]] - Contracts behind every service
- [[Error Handling]] - Wrapping database failures into one exception
- [[Model design considerations]] - Entities, keys and referential integrity
- [[SQL]] - The query language behind EF Core and SQLite
- [[Cache and Redis]] - Caching as a concept, here an in-memory mirror
- [[Technical Debt]] - Deferred patterns and recorded traps
- [[Release Management]] - The Phase 6 release preparation
