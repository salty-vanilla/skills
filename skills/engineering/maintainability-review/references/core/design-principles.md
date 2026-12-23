# Reasoning about maintainability

Treat design patterns as clues. Form a hypothesis and try to disprove it against real uses and changes. Avoid scoring by checklist.

## 1. Modularity and dependencies

- **Cohesion and SRP** — Search across the system for decisions that change with one rule. Within a function mixing business conditions, presentation and persistence, ask what unrelated knowledge a change requires. A short coordinator may legitimately use several collaborators.
- **Coupling and information hiding** — List the sequences, flags, representations and error combinations callers must remember. Could a small interface absorb those decisions? A single argument still imposes work if callers assemble all internal settings.
- **LSP, ISP and DIP** — When substituting an implementation, do callers branch on concrete types? Must they implement dummy methods? Does storage format affect business decisions? The presence or absence of abstract classes or DI containers proves little.

## 2. Reuse and ownership of knowledge

- **DRY** — Compare purpose, vocabulary, who decides changes and when each rule applies. Share only the rule once you know the same revision requires both edits. Keep similar code independent when it changes for different reasons.
- **Cost of reuse** — Does another existing use of a decision require UI state, a database connection or framework types? Compare passing independent values or functions. Avoid generic APIs without a use case.
- **Reverse check** — If each change to a shared function adds caller-specific arguments or conditions, separate common knowledge from individual policies. Computing test expectations with production logic sacrifices independent verification.

## 3. Analysability and the cost of abstraction

- **Readability and KISS** — Trace vocabulary, branches, hidden state changes and error paths. Show the trips between files needed to interpret one value. For naming issues, identify the concepts being confused.
- **Imagine removing a layer** — Leave files intact. Would conversion or decisions leak back into callers, a public contract lose isolation, or tests need external I/O? Those are reasons to keep it. Consider merging if only forwarding and navigation would disappear.
- **Branch growth and YAGNI** — When conditions proliferate, consider a shared decision, normalized inputs or removing an unused mode. Reconsider extraction that simply relocates complexity. Avoid terse expressions that make execution harder to trace.

## 4. Modifiability and types

- **OCP** — Add one category mentally. Identify manual work in definitions, branches, configuration and callers. If branches serve independent concerns and exhaustive enum checks cover every site, their count alone warrants no redesign.
- **Type safety** — Look for incompatible flags, ambiguous missing values, excessive casts and mixed units. Explain which checks a tagged union or value object would remove. In dynamic languages also consider boundary validation and explicit construction.
- **Preserve contracts** — Compare accepted external inputs, rounding, defaults, errors, ordering, side effects and public compatibility before and after. If narrower types would change accepted inputs, use existing adapters or make the proposal conditional.

## 5. Meaning, identity and representation

1. **Identity** — Establish what counts as one record from specifications, tests and producers. Distinguish the entity from a participation, version or period. Check whether a single ID, composite key or equality rule captures that unit. An ID alone may be insufficient.
2. **Meaning and presentation** — Trace source data through formatting, translation, rounding, storage, transport, reparsing, matching, grouping and action eligibility. Do colors, names, display order, formatted times or messages drive identity or business decisions? Locate any loss of type or precision.
3. **Collisions** — Give two distinct records the same display. Check counts, membership, action targets and retained information. Could one entity acquire two identities when its display changes? Check actual input constraints and subsequent corrections.
4. **Presentation-only changes** — Hold source data constant and vary only a name, color, language, time precision or sort order. Compare identities, aggregates and action targets that should remain stable. Label static traces and executed checks separately.
5. **Judgment** — Compare minimal ways to retain source values until the decision and move formatting. The display unit may be the required grouping unit, or a stable code may double as a label. In either case, presentation reuse alone is insufficient evidence. Ask about unclear requirements. Follow the [business impact guide](business-impact.md) if current outcomes are affected.

## Illustrative decisions

**Report** — A quote screen and order confirmation independently check free shipping under one policy. Revising eligibility for remote islands requires reconciling both conditions and boundary cases. Share just the decision to leave wording and persistence independent. Check whether the new interface would require every address field.

**Pass** — Quotes and renewals both use 30 days. Sales policy governs one and a separate contract clause governs the other. A shared constant would prevent independent changes.

**Insufficient evidence** — Only SDK declarations are available. You can assess type readability, but without implementation, use cases or contract tests, leave verification without external services open.
