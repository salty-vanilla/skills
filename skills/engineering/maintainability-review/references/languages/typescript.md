# TypeScript

- Trace external data from declarations through conversion to consumers. Where must callers recheck assumptions hidden by any, assertions, non-null assertions or excessive optionality? Declarations alone cannot validate external values.
- Imagine adding a state or category. Do discriminated unions, mappings and exhaustiveness checks reveal missing cases? Inspect the actual tsconfig. Avoid claiming results from unrun checks.
- Compare separate and shared types when public DTOs and internal models change independently. Trace generated types to source schemas.
- When changing complex generics or conditional types, count internal conditions callers must remember. Preserve inference that saves caller effort.
