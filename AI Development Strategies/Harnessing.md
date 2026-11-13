---
tags:
  - ai-development
  - harness
  - agentic-ai
category: AI Development Strategies
related: Agentic Architecture, Deterministic Processes, Workflows, Skills, MCP's
---

# Harnessing

A **harness** is everything around the model that turns a raw language model into a dependable worker: the loop that calls it, the tools it may use, the context it is given, the permissions that limit it, and the checks that verify its output. The model supplies reasoning; the harness supplies structure, memory, safety, and feedback. The common shorthand is **Agent = Model + Harness**.

## Why a Harness Is Needed

A model on its own only maps text to text. It cannot read a file, run a test, remember yesterday's decision, or know when to stop. Reliability in AI-assisted development usually comes from improving the harness, not from switching models. See [[Probabilistic and Vectorial nature]] for why model output alone cannot be trusted to be repeatable.

## Components of a Harness

```text
┌────────────────────────────────────────────────────────┐
│                        HARNESS                         │
│                                                        │
│  Instructions   ->  system prompt, project rules       │
│  Context        ->  files, history, retrieved memory   │
│  Tools          ->  shell, editor, search, MCP servers │
│  Permissions    ->  what may run, what needs approval  │
│  Loop           ->  think, act, observe, repeat        │
│  Verification   ->  tests, linters, schema checks      │
│  Hooks          ->  code that runs on given events     │
│                                                        │
│               ┌────────────────────┐                   │
│               │       MODEL        │                   │
│               └────────────────────┘                   │
└────────────────────────────────────────────────────────┘
```

| Component | Role | Example |
|-----------|------|---------|
| **Instructions** | Stable guidance given at the start | A project rules file, coding standards |
| **Context management** | Decides what the model sees each turn | Loading relevant files, summarizing old turns (see [[Context Window and Attention]]) |
| **Tools** | Actions the model can request | Read file, run command, call an API through [[MCP's]] |
| **Permissions** | Boundaries on those actions | Read-only mode, approval before deleting |
| **Loop control** | Starts, continues, and stops the run | Step limits, stopping conditions |
| **Verification** | Checks results against reality | Compile, run tests, validate JSON |
| **Hooks** | Deterministic code triggered by events | Run a formatter after every edit |
| **Memory** | State that survives a session | Notes files, issues ([[GitHub Repo and Issues as a Memory source]]) |

## Guides and Sensors

A useful way to design a harness is to split controls into two kinds:

- **Guides (feed-forward)** steer the model *before* it acts: instructions, examples, templates, [[Skills]].
- **Sensors (feedback)** observe results *after* it acts: tests, type checks, linters, reviewers.

Guides raise the odds of a good first attempt. Sensors catch what slipped through and give the model something concrete to correct. A harness with only guides hopes for the best; one with only sensors wastes attempts.

## Computational vs Inferential Controls

| Type | How it works | Strengths | Weaknesses |
|------|--------------|-----------|------------|
| **Computational** | Ordinary code (tests, linters, compilers) | Fast, cheap, repeatable | Only checks what was coded |
| **Inferential** | Another model judges the work | Handles fuzzy criteria | Slower, costs tokens, can be wrong |

Prefer computational controls wherever a rule can be expressed in code. Reserve inferential review for judgments code cannot make. This is the idea behind [[Deterministic Processes]].

## Example: A Small Harness in C#

```csharp
public async Task<string> RunAsync(string goal, int maxSteps = 10)
{
    var history = new List<Message> { Message.System(Rules), Message.User(goal) };

    for (int step = 0; step < maxSteps; step++)          // loop control
    {
        var reply = await _model.CompleteAsync(history);
        history.Add(reply);

        if (reply.ToolCall is null)
            return reply.Text;                           // stopping condition

        if (!_permissions.IsAllowed(reply.ToolCall))     // permissions
        {
            history.Add(Message.Tool("Denied by policy."));
            continue;
        }

        var result = await _tools.ExecuteAsync(reply.ToolCall);
        history.Add(Message.Tool(result));               // observation (sensor)
    }

    throw new InvalidOperationException("Step limit reached.");
}
```

The model decides *what* to try. The surrounding code decides what is *allowed*, what is *observed*, and when to *stop*.

## Harness Engineering in Practice

- When the agent repeats a mistake, **change the harness** (add a rule, a hook, or a test) instead of re-explaining in chat.
- Keep instruction files short and current; stale rules mislead the model.
- Make the environment **legible**: clear folder structure, runnable test commands, descriptive errors.
- Add the cheapest sensor first (compile, lint, unit tests) and expensive ones (end-to-end, model review) later.
- Log every tool call so a failed run can be understood and reproduced.

## Common Pitfalls

- **Overloaded context** - Dumping everything in degrades attention and raises cost.
- **No stopping condition** - The loop runs until the budget is gone.
- **Unverified success** - The agent reports "done" and nothing checks it.
- **Over-broad permissions** - A mistaken command has a large blast radius.
- **Harness drift** - Instructions describe a project that no longer exists.

## Related Concepts

- [[Agentic Architecture]] - The loop and decision structure a harness implements
- [[Deterministic Processes]] - The code-driven parts of a harness
- [[Workflows]] - Fixed sequences of steps built on top of a harness
- [[Skills]] - Reusable guides loaded into the harness
- [[MCP's]] - Standard way to plug tools into a harness
- [[Context Window and Attention]] - What the harness must budget
- [[Error Handling]] - Recovery when tools or steps fail
- [[Repos Dissected Overview]] - Three real harness repositories dissected part by part
