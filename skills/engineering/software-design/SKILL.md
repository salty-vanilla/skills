---
name: software-design
description: >-
  Make design decisions before and during software implementation. Use for
  feature design, behavior changes, bug fixes and refactoring that involve
  choices about ownership, reuse, dependencies, data, compatibility or
  verification. Skip tasks limited to review, investigation, explanation,
  mechanical edits or visual styling.
license: MIT
---

# Software design

Decide where a rule belongs, what callers can rely on and how to verify the result. Reply in the requester's language. Infer the stopping point from the request.

- **Design only** — Give an implementable proposal with affected locations and contracts. Treat implementation, rollout and verification steps in the guides as plans with expected outcomes. Leave code unchanged. Write only explicitly requested design artifacts.
- **Implementation** — Carry the decision through the requested edits and verification. Respect existing approval boundaries. Presenting a design adds no approval step. Honor an explicit request to stop for feedback.

Use existing review findings as evidence within their stated scope and confidence. A review recommendation alone authorizes no change.

## Follow the behavior

Read applicable project instructions, prior decisions and nearby examples. Trace a representative input through the callers, rule, state changes and observable result. Check tests and at least one condition that could change the conclusion. For new software, start with the first consumer and a success and failure example.

Before introducing a component or function, or using existing data or rules in a new place, identify the decisions the caller needs. Follow the same data or action to an existing consumer, even when names differ. Trace how it prepares inputs, what the existing implementation provides and what its caller still decides. Follow the result through to any writes or notifications. When `ui-ux-design` has already identified a comparable screen, state or intentional difference, start from that evidence.

Separate the requested change, guarantees to keep, and incidental conventions. When an old test conflicts with the request, determine whether it captures a compatibility promise, superseded behavior or a defect. Resolve material uncertainty from available evidence first.

## Choose a design

Start with the smallest change that uses the existing structure. Keeping it can be the right decision. For a local, reversible edit, a nearby precedent and focused checks may settle the choice.

Separate discovery from the proposed edits. Start with the requested path and the existing code that owns the rule. For each additional caller, ask **which requirement would fail if its code stayed unchanged?** If none, leave it out of the change. Similar code alone does not justify migrating another caller. Check affected callers even when their code stays unchanged.

When several callers or rules are involved, compare the minimal change with a credible alternative on the same cases. Translate principles into concrete work or harm. Eliminate options that violate a requirement. If only one option is viable, say what ruled out the others.

Prefer the option that reduces total work, including the cost to callers, without introducing a material loss. When trade-offs remain, name the decisive evidence, the cost accepted and what would reverse the decision.

Read only the guides relevant to the choice, relative to this file.

| When the question is about | Read |
|---|---|
| Conflicting principles, competing options, incomplete evidence or a costly commitment | [Decisions](references/decisions.md) |
| Finding an existing implementation, deciding what to share, placing a rule or supporting variation | [Boundaries](references/boundaries.md) |
| Data meaning, substitution, public behavior, stored records or independently released consumers | [Contracts](references/contracts.md) |
| How to expose a mistake, isolate effects, verify compatibility or evaluate performance | [Verification](references/verification.md) |

## Show the decision where it matters

For a consequential choice affecting multiple callers, persistent data or a public contract, show the proposed design **before the affected edits**. Lead with what changes and what stays guaranteed. Identify the owner, the reason, the cost to affected users and a check that could expose a mistake. Distinguish confirmed requirements, recommendations and unresolved choices. Keep routine local changes brief.

When reuse affects scope, name the existing implementation and the part worth sharing. Distinguish callers to edit from those to check only. Explain what requires an additional migration or why the other uses can stay as they are.

**Offer useful reuse beyond the request.** When you find a shared rule or behavior whose consolidation would prevent inconsistent results or save concrete maintenance work, proactively mention it once as an optional follow-up. Briefly name the affected callers, the smallest part to share and the benefit. Note any material cost. Skip speculative ideas and lookalikes. Keep the extra edits out of scope and continue the requested work without asking for a decision. If the user declines or defers, let it rest unless they reopen it.

When available, use `show-me` to present a decision the reader needs to compare, trace or revisit. Supply the actual alternatives, evidence, uncertainties and checks from this work. Keep the decision, permissions and stopping point here. Integrate the explanation into the same response. No other skill is required.

With or without that skill, honor the requested format and use the smallest useful explanation. A sentence may suffice. Compare alternatives on common criteria or trace one input. For a diagram, focus on the branch that changes the decision and label proposed behavior. Keep unrelated implementation steps out of the view.

## Carry the decision through

For design only, give the proposal and expected outcomes, then stop. For implementation, keep structural cleanup distinguishable from the behavior change. Limit both to the requested scope. If a caller, exception or failed test invalidates a premise, revisit the affected choice and explain the revision before relying on it.

Verify the new behavior, a preserved guarantee and a counterexample where relevant. Derive expected outcomes independently of the implementation. Report what changed, what actually ran, results and material gaps. Point to the rule and checks when that helps the reader verify them. For a routine change, the result and verification can be enough.
