---
name: ui-ux-design
description: >-
  Design, prototype or implement web screens, components and user flows.
  Use when adding actions to forms or screens, choosing how to show results
  and recovery, or changing navigation, wording, layout, spacing, visual
  consistency, UI component reuse or accessibility.
  Skip tasks limited to review, diagnosis, explanation, mechanical edits
  or internal changes with no user-facing design choice.
license: MIT
---

# UI/UX design

Help a person make a decision, act on it and verify the outcome. Reply in the requester's language. Follow the requested scope and infer where to stop.

- **Design** — Propose what the person will see and do, where changes belong and how to check them. Treat implementation and verification steps below as plans with expected results. Leave product code unchanged. Write only requested design artifacts.
- **Prototype** — Build the requested example. Identify simulated data and behavior. Keep it separate from production integration.
- **Implementation** — Carry the design through the requested edits and verification. Show consequential choices before the affected edits. Honor requested checkpoints and existing permissions. Presenting a design adds no approval step.

## Start from one task

Identify the person, context, entry point, decision and observable result. Trace one path through the response and, where relevant, the return visit. Pick a condition that could change the design, such as a failed submission, a narrow screen or a different input method. Distinguish requirements, observed behavior and assumptions.

Before creating UI, inspect project guidance, design examples, comparable screens and tests. For a new view of existing data, trace the same object, state or action to other screens even if their layouts and component names differ. Where a precedent exists, pick a concrete example to compare again after implementation. Decide what must carry over and what changes with the audience. Reuse components, variants, layout parents and tokens that fit. Check behavior, appearance and implementation reuse separately.

## Turn the design into observable checks

Consider all five areas even for a layout change. Apply accessibility throughout. For each relevant choice, specify **condition → action → observable result → how to verify it**. Keep routine changes brief. Use the same cases during implementation.

| Area | Decide |
|---|---|
| Purpose and trust | What result was promised, which consequences must be clear before commitment and what proves success? |
| Information and navigation | How will people find, compare, name and return to the right object? |
| Action and recovery | What changes immediately, what remains pending and how can someone correct or safely resume? |
| Visual design | Which information has priority and which edges, spacing and state cues convey relationships? |
| Accessibility | How will people perceive, operate and understand this path, including through assistive technology? |

Read only the guides that affect this decision, relative to this file.

- [Tasks](references/tasks.md) for goals, navigation, content, comparisons and consequential choices.
- [Patterns](references/patterns.md) for a new view of existing data, cross-screen consistency, reuse, shared changes or a first design without a precedent.
- [Interaction](references/interaction.md) for navigation, selection, input, focus, delayed results and failure recovery.
- [Layout](references/layout.md) for hierarchy, alignment, spacing, legibility and responsive behavior.
- [Verification](references/verification.md) for checking a change, selecting evidence or handling limited access.

## Resolve and show the important choices

Reject options that break a required outcome, misrepresent a commitment or exclude a required way to operate the interface. If requirements conflict, check the evidence and isolate the decision that still needs an answer. Continue independent work.

Compare feasible alternatives on the same task and failure case. Weigh the cost of a wrong choice, repeated effort, information to remember and disruption to existing uses. For a reversible tie, prefer a familiar local solution. Preserve differences justified by context.

For shared patterns, consequential actions or changes across screens, explain the proposal, the alternative, what stays true, the cost and what would change the choice. Give a concrete way to check it. One sentence may settle a local adjustment.

### Work with other skills when available

- Use `software-design` when ownership, compatibility, persistence, duplicate effects or shared behavior require a technical decision. Trace the UI promise to the actual guarantee. If the guarantee is missing, narrow the claim or identify the additional work needed.
- Use `show-me` when comparison or tracing helps. A table can compare outcomes, a diagram can isolate a branch and matched views can show alignment. Use interactive examples when trying alternatives matters. Label proposals and preserve unresolved questions.
- Use `ui-ux-review` for a requested assessment. Keep that phase read-only. A request for recommendations alone ends there. When fixes are also requested, carry the evidence, confidence and scope into the authorized changes. Check an existing finding against the current UI before acting.

Work independently when other skills are absent. Keep one explanation, one set of checks and the original stopping point. A fix does not require a new audit.

## Check and refine before presenting the result

For implementation or a working prototype, test the changed behavior, a guarantee to keep and a relevant counterexample in a safe environment when available. For navigation, try the supported entry and exit paths, including direct links where relevant. For selection, check which actions work before selection, while selected and after clearing or completion.

Even when those checks pass, challenge the design within the changed area. For visible changes, use a representative rendered state when available.

1. **Whole view, then detail** — What draws attention first? Inspect a changed row, card or control up close. Check spacing on both sides of boundaries, alignment, type and emphasis. Look beyond whether everything fits.
2. **Question each prominent element** — If it disappeared in this state, what would the person lose? Remove unnecessary repetition or reduce emphasis. Preserve required information, orientation, accessible names and recovery.
3. **Compare** — Revisit the same example on the other screen where available. Check what stayed recognizable and why any difference is useful.

Correct supported problems within scope. Render or exercise the same case again and verify that an unaffected case still works. Keep stylistic preferences open. Report material decisions, evidence and gaps briefly. Distinguish source inspection, rendering, interaction and user research. When a check is unavailable, name the state and observation still needed.
