---
name: ui-ux-review
description: >-
  Review web UI and user experience in a diff, across screens or through a
  user flow. Use for usability, navigation, layout, spacing, visual consistency,
  interaction and accessibility reviews of code, screenshots or running
  interfaces. Prioritize improvements and explain how to verify them.
  Skip implementation, debugging or code maintainability requests alone.
license: MIT
---

# UI/UX review

Follow a person from finding an action through making a decision to verifying the outcome. Identify what the interface helps them do, where it gets in the way and the smallest improvement worth making. Keeping the design is a valid recommendation.

Review read-only and reply in the requester's language. Use available materials and authorized environments. Do not edit project files, install dependencies, publish findings or change real data. Never expose secrets or personal data. Respect restrictions on browsers, execution and network access. Stop before a potentially consequential action unless it is safely simulated in an authorized, isolated environment. Continue with other evidence.

## 1. Frame the task and choose a mode

State the intended user, context, task, success condition and comparison basis briefly. Separate supplied facts from working assumptions. Check applicable project instructions, product requirements, design conventions and existing UI. A screenshot or a recording can stand on its own. Ask for an entry point only if none can be identified.

Honor an explicit mode. Otherwise choose by the question being asked and read one guide.

- [Diff](references/review-modes/diff.md) — What did a PR, commit, patch or other change introduce or worsen? Use for a regression question about a flow. Default here for pending changes with no specified target.
- [Flow](references/review-modes/flow.md) — Can someone complete a particular task and tell what happened?
- [Codebase](references/review-modes/codebase.md) — How well does the current screen, component, feature or system work? Use for cross-screen comparisons and other current-state reviews.

Keep the target separate from the mode. A review of a checkout PR can use Diff with checkout as the task.

## 2. Choose depth independently

Read one depth guide. All depths use the same evidence thresholds and consider all five areas for applicability. A request for a short answer controls response length.

- [Quick](references/review-depths/quick.md) — Focus on one task or component and respond briefly.
- [Standard](references/review-depths/standard.md) — Default. Compare representative tasks, screens or states.
- [Comprehensive](references/review-depths/comprehensive.md) — Inventory the requested scope, cross-check boundaries and report coverage.

## 3. Select evidence

Read the [rubric](references/core/rubric.md) and [finding criteria](references/core/findings.md). Choose methods that answer the question within the available scope. Read each applicable guide, resolving paths relative to this file.

| Method | When to use it |
|---|---|
| [Static](references/methods/static.md) | Trace requirements, UI code, component reuse, styles, tests and state transitions. |
| [Visual](references/methods/visual.md) | Inspect screenshots or rendered views. Measure geometry and applied styles when available. |
| [Interaction](references/methods/interaction.md) | Check actions, outcomes and recovery in a safe environment or follow a supplied recording or trace. |

Use the most direct evidence even in Quick. In Standard prefer Static and Visual together where available. Include Interaction for flows and behavioral claims when feasible. In Comprehensive combine all available methods. Keep the requested depth if a method is unavailable. Mark the resulting gaps and continue. Distinguish supplied evidence from your own observations and unexecuted checks.

## 4. Look beyond a successful walkthrough

Apply the relevant checks to the changed or requested area. Keep Quick focused on one example.

- **Same meaning elsewhere** — Even on a new screen, look for the same object, status or action in scope. Compare a matching case, including how users recognize it and what they can do. Account for role differences.
- **Navigation and selection** — When navigation matters, check whether the intended destination is reachable from each relevant entry, including direct links without app history where supported. For selection, check the available actions before selection, while selected and after clearing or completion.
- **Whole and detail** — With rendered evidence, inspect the whole view for priority and density, then a representative component for grouping, spacing and emphasis. A successful task or a page that fits can still hide a local mismatch.
- **What could be removed?** — For competing cues or controls, ask what this person would lose without each one in this state. Check for repetition or a new meaning the data cannot support. Preserve orientation, accessible names, recovery and required content.

## 5. Challenge each finding

1. Follow the task to its success condition. Compare the relevant normal and alternative states.
2. Record the expected outcome and its basis, actual evidence and location. Explain what the user must do, infer or repeat. Keep suspected causes and predicted user responses separate. Choose verbs that match the evidence, such as “the rule disables the outline”, “the screenshot shows” or “I reproduced”.
3. Look for evidence that changes the conclusion, including valid differences, alternative paths and exceptions. Apply the finding criteria. Group symptoms sharing a cause and remedy under one primary rubric ID.
4. Compare keeping the current behavior with the smallest useful correction. Give a way to verify the result and preserve working behavior. Avoid a redesign or a shared abstraction without supporting evidence.

## 6. Report

Lead with the conclusion, scope, methods used and any material limits. Distinguish a change from current behavior. Report only supported findings, with no minimum count. If none qualify, say so within the reviewed scope and identify material unknowns.

**Quick** — Use the short format in its guide. Omit tables by default.

**Standard and Comprehensive**

1. **Task and scope** — Include mode, depth, success condition, baseline, examples selected and evidence available.
2. **Findings in priority order** — Use the [finding format](references/core/findings.md). Separate task obstacles from presentation or convention differences without demonstrated task impact.
3. **Five areas** — Give five compact rows with area, question IDs examined, a judgment from the rubric and evidence or finding IDs. Separate gaps from judgments about checked questions. Add the coverage table for Comprehensive.
4. **Open questions and first action** — State only questions that could change a decision. Give the first useful action or a reason to wait. Include essential checks still outstanding.

This is a scoped review. A successful walkthrough cannot establish user satisfaction, population success rates or site-wide accessibility conformance.
