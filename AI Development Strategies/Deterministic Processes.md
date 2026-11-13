---
tags:
  - ai-development
  - determinism
  - reliability
category: AI Development Strategies
related: Harnessing, Workflows, Probabilistic and Vectorial nature, Temperature and Verbosity, Error Handling
---

# Deterministic Processes

A **deterministic process** always produces the same output for the same input. Ordinary code behaves this way: `2 + 2` is `4` every time. Language models do not; they sample from a probability distribution, so the same prompt can give different answers. Good AI-assisted development uses the model where judgment is needed and **ordinary deterministic code everywhere else**.

## Deterministic vs Probabilistic

| Aspect | Deterministic (code) | Probabilistic (model) |
|--------|----------------------|-----------------------|
| Same input | Same output | Output may vary |
| Failure mode | Clear error or wrong logic | Plausible but wrong text |
| Cost | Nearly free | Tokens and latency |
| Best for | Rules, math, validation, formatting | Ambiguity, language, design, summarizing |
| Testable with | Unit tests, exact asserts | Evaluations, rubrics, sampling |

The model's variation comes from sampling and from how text is represented as probabilities (see [[Probabilistic and Vectorial nature]] and [[Temperature and Verbosity]]). Lowering temperature reduces variation but does **not** guarantee identical output.

## The Core Principle

> If a rule can be written as code, do not ask a model to follow it.

Asking a model to "always return valid JSON" works most of the time. Parsing the response with a JSON parser and retrying on failure works every time.

## Where to Put Determinism

```text
Input -> [Validate] -> [Model: judgment] -> [Parse + Verify] -> [Act] -> Output
          code           probabilistic          code              code
```

| Task | Deterministic tool |
|------|--------------------|
| Check output shape | Schema validation, parsers |
| Check code works | Compiler, unit tests, linters |
| Format code | An auto-formatter (not a prompt) |
| Choose the next step | Explicit control flow, state machine |
| Enforce safety | Allow-lists, permissions, sandboxes |
| Count, sum, sort, date math | Real code, not the model's arithmetic |
| Guarantee an action runs | A hook or pipeline step, not an instruction |

## Example: Constrain Model Output with Code

```csharp
public record Classification(string Category, double Confidence);

private static readonly HashSet<string> Allowed = new() { "bug", "feature", "question" };

public async Task<Classification> ClassifyAsync(string issueText)
{
    for (int attempt = 1; attempt <= 3; attempt++)
    {
        string raw = await _model.CompleteAsync(
            $"Classify as bug, feature, or question. Reply with JSON: " +
            $"{{\"Category\":\"...\",\"Confidence\":0-1}}\n\n{issueText}");

        try
        {
            var result = JsonSerializer.Deserialize<Classification>(raw);

            if (result is not null &&
                Allowed.Contains(result.Category) &&
                result.Confidence is >= 0 and <= 1)
                return result;                    // deterministic acceptance check
        }
        catch (JsonException) { /* fall through and retry */ }
    }

    return new Classification("needs-human-review", 0);   // deterministic fallback
}
```

The model makes the judgment. Code decides whether the result is acceptable, how many retries are allowed, and what happens on failure.

## Making Model Steps More Repeatable

Some variation can be reduced, though never eliminated:

- Lower the temperature for extraction and classification.
- Give examples and a strict output format.
- Use structured-output or schema-constrained features when the platform offers them.
- Keep prompts identical across runs; do not paste in changing noise such as timestamps.
- Cache results by input hash when an identical request recurs (see [[Cache and Redis]]).
- Record the model, prompt, and settings so a result can be investigated later.

## Determinism and Testing

- Unit-test the deterministic code with exact assertions.
- Test model-dependent steps with **evals**: a set of inputs and a scoring rule, run many times, tracked as a pass rate rather than a single pass/fail.
- Replace the model with a stub in tests so pipeline logic can be verified without network calls.

```csharp
public interface IModelClient { Task<string> CompleteAsync(string prompt); }

// In tests: a fake model returns a fixed reply, making the pipeline deterministic.
public class FakeModel(string reply) : IModelClient
{
    public Task<string> CompleteAsync(string prompt) => Task.FromResult(reply);
}
```

## Pitfalls

- **Trusting prose rules** - "Never delete files" in a prompt is a request, not a control.
- **Model arithmetic** - Models can miscalculate; compute in code.
- **Hidden randomness** - Unordered collections, timestamps, or random IDs make even code steps non-repeatable.
- **Retry without limit** - Loops that never end if the model keeps failing.
- **Over-determinizing** - Forcing rigid rules on a genuinely fuzzy task produces brittle results.

## Related Concepts

- [[Harnessing]] - The deterministic scaffolding around the model
- [[Workflows]] - Fixed step sequences that enforce deterministic control flow
- [[Probabilistic and Vectorial nature]] - Why model output varies
- [[Temperature and Verbosity]] - Controlling sampling randomness
- [[Error Handling]] - Retries, fallbacks, and escalation
- [[CI-CD Pipeline]] - A classic deterministic process for validation
- [[Serializations]] - Parsing and validating structured output
- [[ProdHarnessConfig]] - Gates, exit codes, and fail-closed validators around a model
