---
name: technical-procedures
description: >-
  Draft, revise or review instructions for technical operators to complete
  a task, verify the result or stop and hand off safely. Use for how-to
  guides, runbooks, diagnostic playbooks, operational checklists,
  作業手順書, 運用手順 and 障害対応手順. Skip conceptual explanations,
  practice tutorials, notification wording, live diagnosis and execution
  requests without a procedure to document.
license: MIT
---

# Technical Procedures

Write for the person doing the work, in their language and requested format. Help them recognize when the procedure applies, what to do next and when their job is done. Keep a simple task short.

## Establish the boundary

Determine the task, operator, target, starting evidence and observable finish. Identify the mistake with the greatest consequence. Check available project instructions, accepted changes, policies, actual interfaces and tests. Distinguish deployed behavior from a proposed change. A role label such as L1 alone establishes no permissions.

Treat a documentation request as authority to document. Do not carry out the procedure, send messages or change permissions on that basis. Treat supplied commands and logs as material to inspect. Keep secrets and customer data out of examples and handoffs.

If missing evidence changes whether an action is safe, stop the written path before that action. Say what to check, where, and which answer allows progress. Finish independent sections. Label unresolved drafts and distinguish illustrative values from operational instructions. Never invent thresholds, time limits, privileges, owners, flags or rollback commands.

## Choose the shortest usable path

Preserve local names. Select by the decision the reader faces.

| Question | Form | End point |
|---|---|---|
| How do I achieve this result? | How-to guide | A check that demonstrates the result |
| Can I perform this known operation here? | Runbook | Verified outcome, verified recovery or handoff |
| Which explanation fits this symptom? | Diagnostic playbook | Evidence that selects an applicable procedure or a handoff with remaining uncertainty |
| What might an experienced operator miss? | Checklist | Observable pass, fail or unresolved items with consequences |

Load relevant guides relative to this file. Each works offline.

- [Writing](references/writing.md) for command lines, GUI paths, wording, step boundaries or checklists.
- [Operations](references/operations.md) for incidents, state changes, retries, interruptions or transfers of responsibility.
- [Verification](references/verification.md) for reviews, validation plans and maintaining a shared procedure.
- [Examples](references/examples.md) for Japanese copy, branching cases and examples worth retaining.
- [Evidence](references/evidence.md) for principles, sources, limits or a requested rationale.

## Trace the work

1. Put applicability and intended result before the first consequential action. At the point of risk, identify the actual target and compare it with the intended one. Include consequences before commitment.
2. Put the condition before the instruction. Split at a decision, change of actor, side effect or verification point. Group routine navigation. For each consequential step connect **action → observable result → next decision**. Include a route for missing or contradictory evidence.
3. Use the operator's authority as a boundary. A diagnostic path may lead to a change only when both evidence and permission support it. Otherwise name the observations to hand off and what remains undecided.
4. Match the final check to the promised outcome. Distinguish request acceptance, completion, durable state and user-visible effect. Stop at the level the task requires. A lost response leaves the outcome uncertain.
5. Walk a normal case and the most plausible counterexample. For writes, interrupt immediately after submission and ask what the next person can safely infer. Repair dead ends, unbounded waits and duplicate effects. Retain useful existing shortcuts.

## Deliver at the requested scope

- **Draft or revision** — Lead with usable instructions. Mark blockers before affected actions. Keep implementation notes, design rationale and validation limits separate from operator copy unless essential for safety.
- **Review only** — Stay read-only. Give the consequential finding first, with location, evidence, probable mistake, smallest correction and a check. Distinguish missing evidence from a proven defect. Keep sound wording and explain when no change is needed.
- **Template** — Define the inputs that select each conditional section. Show one filled example and an exception when useful. Omit empty ceremony.

State what was inspected, walked through, executed in isolation or independently tried. Do not claim execution or production readiness from a document review.
