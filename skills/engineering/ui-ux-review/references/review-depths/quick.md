# Quick — one focused check

Choose the most relevant task, component or change. Use the most direct available evidence for the question. For spacing, prefer the rendered example. For a behavior, prefer a safe observation. For a code path, trace its caller and state. Check a plausible counterexample before reporting.

Preserve mode and evidence standards. Include the baseline for Diff, the peer or convention for a comparison, or the success condition for Flow. A narrow check cannot justify conclusions about the entire product.

## Short response

Override the longer report format. Omit tables and empty sections by default.

1. Lead with the result, scope and method in a line.
2. For each supported finding, give the question ID, location, evidence, impact and confidence, then the smallest improvement and how to verify it. Distinguish presentation differences from task obstacles.
3. With none, say no issues were found in the checked scope. Mention any material gap or question that could change the result.
