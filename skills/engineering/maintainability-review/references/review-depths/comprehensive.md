# Comprehensive — inventory and cross-check

Stay within the requested scope. Continue beyond a sample of representative examples.

## 1. Inventory first

- Use directories, dependency declarations, public entry points, route and job registrations, configuration and design documents to map major responsibilities and dependencies. Match feature owners to other entry points handling the same data.
- For Diff include changed modules, affected consumers and contracts. Restrict findings to change-induced burdens. For Codebase cover the major modules in scope. For Handover include entry points, operational paths, regeneration and verification.
- When excluding generated code or external dependencies, name the editable source and reason. Keep missing implementations visible in the inventory.

## 2. Investigate priority areas

- Check at least the responsibility, public boundary and consumers of each module. Prioritize concentrated dependencies, manual synchronization, alternative paths, change history and verification setup. Size alone is insufficient.
- For priority areas trace a representative operation from entry through decisions, updates, effects and verification. Apply concrete changes. Add newly discovered dependencies to the inventory. If tests are absent, look for other verification clues.

## 3. Cross boundaries

- Search for different expressions of the same business knowledge using terms, fields, units, states, errors, notifications, expressions, settings and tests. Trace both from definitions to consumers and back.
- Verify common reasons for change using specifications, history and tests. Check for coincidence and excessive sharing across independent policies. Account for differing names and units. Matching numbers alone do not justify consolidation.
- Merge symptoms by cause. Briefly mention significant counterevidence even when you drop a finding.

## 4. Report coverage

Always include a table with columns **Module or path | Status | Evidence and cross-checks | Remaining scope and reason**. Avoid assigning detailed coverage to multiple areas as a group.

- **Detailed** — Traced a concrete change from entry through affected sites and verification.
- **Overview only** — Checked some responsibilities, entry points or dependencies.
- **Unexamined** — In scope but untraced. State the constraint and next place to read.
- **Out of scope** — Explicitly excluded for a stated reason.

Reconcile the inventory against actual work. Label interrupted or access-limited reviews partial when gaps remain. Avoid promising every file was examined or all debt found.
