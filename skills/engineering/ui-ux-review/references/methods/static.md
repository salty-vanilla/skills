# Static — trace the implemented decision

1. Start at a real entry point, consumer, requirement or test. Identify the relevant role, state and branch. Trace the visible label, semantic control, focus behavior, event and resulting state as far as the evidence allows.
2. For stateful screens, distinguish initial, pending, empty, rejected and successful results. Follow what happens to prior values and user input. Check parent updates, shared stores and alternative handlers before calling a transition missing.
3. When checking consistency, look for existing components and styles. Trace a domain field, status value, message key or event to other consumers, even with unrelated component names. Match the same state and compare labels, symbols, color roles and actions. Check variants, defaults, parent layout, theme and local overrides. Confirm which values apply. Separate implementations alone do not establish a UX problem.
4. Check project instructions, acceptance criteria, design examples and relevant test assertions. Describe exactly what a test specifies or what an available result demonstrates. Never report a test as passed just because it exists.

## What can stand on code alone?

- If the traced failure and successful empty branches both select “No results” with no other distinction in this path, report the shared message and the missing failure cue. Name any outer notification still to check. Avoid claiming that a live outage was reproduced.
- If navigation appears to drop filters, check URL state, history restoration and any other owners. An uninspected restoration path can remove the concern.
- For accessibility, follow label associations, native semantics, accessible names and status updates across component boundaries. Missing one attribute alone can be inconclusive.
- A literal spacing value is evidence of a style choice. Establish the applicable convention and actual role before reporting a departure. Verify rendered alignment separately.

When reporting a reuse opportunity, identify the alternative by symbol, what it covers, and constraints that might justify a separate implementation. Keep migration costs and maintainability ratings outside this review.
