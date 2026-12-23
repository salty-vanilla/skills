# Maintainability rubric

| Subcharacteristic | Question |
|---|---|
| Modularity | Does one reason for change spill into unrelated responsibilities or consumers? |
| Reusability | What unrelated dependencies or knowledge must another consumer bring along to reuse a decision or component? |
| Analysability | How far must a maintainer trace to locate a rule, diagnose a cause or establish the impact of a change? |
| Modifiability | Can changes stay local? Do types, boundaries or validation catch missed updates and invalid states? |
| Testability | Can we control the inputs, specify expected outcomes and observe them at a stable boundary? |

## Select findings

Require code evidence, a concrete maintenance task, the extra work the design creates and the work an improvement would remove. Look for callers and safeguards that disprove the claim. If an assumption determines whether the work exists, raise a question.

Missing functionality, defects, reliability, performance, security and gaps in test coverage alone do not establish maintenance burden. Trace extra investigation, editing or verification. Report current business impact separately using the [impact guide](business-impact.md). Keep any requested broader review separate too.

Group symptoms by cause and choose one primary subcharacteristic. Avoid quotas. A principle's name, line count or preference alone cannot justify a finding.

## Burden per change

Keep frequency, improvement cost, confidence and incident severity separate.

- **High** — An ordinary change requires substantial manual reconciliation across independent paths, or checking a core decision is exceptionally difficult.
- **Medium** — One feature or a few sites require repeated checks, parallel edits to the same decision or repeated test setup.
- **Low** — Extra steps to understand or edit a local detail have limited spillover.

## Ratings across the reviewed scope

- **Good** — A traced example shows no extra burden and you can explain what keeps it that way.
- **Room for improvement** — Repeated searching or local duplication of responsibility can be removed.
- **Needs improvement** — The structure substantially obstructs an important change or verification.
- **Insufficient evidence** — A relevant use, specification or implementation is missing. Say what is unknown.

Rate each subcharacteristic across the scope separately from individual burdens. Avoid counts and averages.
