---
tags:
  - ai-development
  - workflows
  - orchestration
category: AI Development Strategies
related: Harnessing, Deterministic Processes, Agentic Architecture, Single and Multi Thread Workflows, Skills
---

# Workflows

An AI **workflow** is a predefined sequence of steps in which models and tools are combined along paths written in code. The developer decides the structure; the model fills in the individual steps. Anthropic's widely used framing contrasts this with an **agent**, where the model itself decides the steps dynamically (see [[Agentic Architecture]]).

| | Workflow | Agent |
|---|----------|-------|
| Who controls the path | Code (predefined) | The model (dynamic) |
| Predictability | High | Lower |
| Flexibility | Limited to designed paths | Handles open-ended tasks |
| Cost and latency | Easier to bound | Harder to bound |
| Best for | Well-understood, repeatable tasks | Unclear steps, exploratory work |

Start with the simplest option that works. Many tasks need only one well-prompted model call, and a workflow should be added only when it measurably improves results.

## Common Workflow Patterns

### 1. Prompt Chaining

Each step feeds the next, with optional **gates** between them.

```text
Input -> Step 1 -> [Gate] -> Step 2 -> [Gate] -> Step 3 -> Output
```

Example: draft an outline, check it meets criteria, then write the document from it.

### 2. Routing

A classifier sends the input down the most suitable path.

```text
                 ┌─> Bug handler
Input -> Router ─┼─> Feature handler
                 └─> Question handler
```

Useful when different inputs need different prompts, tools, or model sizes (cheap model for simple cases, stronger one for hard cases).

### 3. Parallelization

Independent work runs at the same time. Two forms:

- **Sectioning** - split a task into separate subtasks (review security, style, and tests at once).
- **Voting** - run the same task several times and compare results for confidence.

See [[Single and Multi Thread Workflows]] for when parallel work pays off.

### 4. Orchestrator-Workers

A central model breaks a task into subtasks, delegates them to workers, and combines the results. The subtasks are not known in advance. See [[Agents, Sub-Agents, and Multi-Agents Orchestration]].

### 5. Evaluator-Optimizer

One step produces an answer and another critiques it, looping until the criteria are met or a limit is reached.

```text
Generate -> Evaluate -> pass? -> Done
    ^____ feedback ____|  no
```

Works best when there are clear acceptance criteria, such as passing tests.

## Example: A Chained Workflow in C#

```csharp
public async Task<string> ReleaseNotesAsync(string diff)
{
    // Step 1 (model): summarize changes
    string summary = await _model.CompleteAsync($"Summarize these changes:\n{diff}");

    // Gate (code): reject empty or oversized summaries
    if (string.IsNullOrWhiteSpace(summary) || summary.Length > 4000)
        throw new InvalidOperationException("Summary failed validation.");

    // Step 2 (model): turn the summary into release notes
    string notes = await _model.CompleteAsync($"Write release notes from:\n{summary}");

    // Step 3 (code): enforce format deterministically
    return Formatter.ApplyTemplate(notes);
}
```

The order, gates, and formatting are fixed in code. The model only handles the two language steps. This mix is the point of [[Deterministic Processes]].

## Designing a Workflow

1. **Write the manual process first.** List the steps a person would take.
2. **Mark each step** as deterministic (code) or judgment (model).
3. **Define the input and output** of every step as a typed contract.
4. **Add gates** where a bad result would waste later steps.
5. **Set limits**: retries, step counts, token and time budgets.
6. **Decide where a human approves** irreversible or high-risk actions.
7. **Log each step** so failures can be traced and replayed.
8. **Measure** against a set of test cases before adding complexity.

## Durable State and Resumption

Long workflows can fail midway. Store each step's output so a run can resume instead of restarting, and keep the state outside the model's context. Files, databases, and repository issues all work for this (see [[GitHub Repo and Issues as a Memory source]]). Steps with side effects should be **idempotent**, meaning running them twice is safe.

## Workflows with Skills and Tooling

A [[Skills]] file can describe a workflow as repeatable instructions that the model follows, while a pipeline written in code enforces it strictly. The first is more flexible; the second is more reliable. Combine them by letting a skill guide judgment steps and code enforce the sequence. Tools are exposed through [[MCP's]], and the whole run sits inside a [[Harnessing|harness]].

## Pitfalls

- **Premature complexity** - Building a multi-stage system when a single call would do.
- **Error compounding** - A small mistake early is amplified by later steps; gate early.
- **Unbounded loops** - Evaluator-optimizer cycles without a retry cap.
- **Hidden coupling** - Steps depend on unstated formatting of earlier output.
- **No human checkpoint** - Irreversible actions run unattended.

## Related Concepts

- [[Harnessing]] - The environment in which a workflow runs
- [[Deterministic Processes]] - Code-controlled steps and gates
- [[Agentic Architecture]] - The dynamic alternative to fixed workflows
- [[Single and Multi Thread Workflows]] - Sequential versus parallel execution
- [[Agents, Sub-Agents, and Multi-Agents Orchestration]] - Orchestrator-worker delegation
- [[Skills]] - Reusable instructions that describe a workflow
- [[CI-CD Pipeline]] - A conventional deterministic workflow
- [[Error Handling]] - Retries, fallbacks, and escalation
- [[ProdHarnessConfig]] - A gated four-block workflow enforced by hooks and scripts
