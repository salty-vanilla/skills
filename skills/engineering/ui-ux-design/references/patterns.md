# Choosing what to reuse

## Find a comparable use before creating one

Start with applicable product requirements and the project's design system. Search by visible label, role or event as well as by component name. Trace the data field, status value or message key to other consumers. Follow imports, examples and tests to the implementation. A recurring workaround may be common even when the documented pattern would meet the need.

When the same data serves different tasks, match one record in a meaningful state. Compare wording, icon, color role and available actions. Check the state most likely to change the interpretation. For example, a public timetable and a dispatch console can share how they mark a cancellation without sharing the power to cancel. Reuse a status formatter if it fits. Avoid importing editing behavior into a read-only view.

Pick a peer with the same purpose, permissions, state, locale, device and density where practical. Identify relevant differences. Compare these separately.

- **Behavior** — Object, action, default, activation, timing, confirmation, recovery and focus. Can someone transfer what they learned?
- **Appearance** — Hierarchy, icon meaning, type, spacing and treatment of active, selected, invalid and unavailable states. Are different consequences distinguishable?
- **Implementation** — Component, variant, slots, wrapping layout, tokens, theme and local overrides. Who determines each property?

A shared button can drift inside one wrapper. Separate implementations can be consistent. Neither the number of imports nor recurrence establishes quality. If only a screenshot is available, propose visible relationships and leave source ownership open.

## Choose the smallest fit

| Evidence | Action | What to protect |
|---|---|---|
| Existing pattern covers the task and required access | Use its defaults or a supported variant | Avoid private copies, parallel tokens and local overrides without a concrete need |
| The structure fits but a decision differs | Compose existing parts. Keep the distinct policy and wording near the feature | A display name may save immediately while an email change requires confirmation |
| Several consumers require the same missing ability | Compare composition with a small compatible extension | Preserve defaults, labels, focus order and behavior in both a representative caller and an exception |
| An existing choice cannot meet a requirement | Identify the gap. Try a local composition or a minimal new component | Check an alternative before introducing another public API or feature-specific flags |
| A difference is intentional and usable | Keep it | A compact table can have different control heights from a full form when both remain operable |

Preserve familiar visuals where possible when a familiar implementation has an accessibility barrier. Prefer a native control or an accessible variant that supplies the needed behavior. If the shared component is responsible, weigh the reach of a shared fix against a scoped alternative. Check the cause and affected uses before changing shared styles. Do not migrate unrelated screens as part of a local fix.

Name the actual peer and the part reused when the choice matters. Explain an exception by the capability it protects and what would make sharing sensible later.

## When there is no precedent

Start with a real task, representative content and the hardest plausible value. Establish a small set of roles for headings, body text, actions, feedback and spacing using available brand assets and platform conventions. Define the narrow and wide reading order. Sketch a typical case and one stress case, such as a translated label with an error.

Use the same decisions across the first flow. Treat new conventions as provisional. Reconsider the boundary when a second use shows what is actually shared. Avoid building a general design system for a hypothetical consumer.
