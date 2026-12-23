# Handover — the next maintainer's first change

Distinguish evidence from code, configuration, tests and design documents. Avoid guessing intent or production settings. Give a reading order.

1. Cross-check README, dependencies, startup settings, CI and test setup. Identify required local services and sample data. Give environment variable names only. Mark untried steps as candidates.
2. Trace a representative UI, API, CLI or batch operation through rules, persistence, events, asynchronous processing and delivery. Check automatic registration, aliases, configuration branches and regeneration. Registration alone cannot prove workers or production jobs run.
3. Compare other writers to the same data, sources of requirements, exception handling, test availability and documentation drift. Search results alone cannot establish that dynamically invoked code is unused.
4. Choose a small change. Identify editable definitions, generated outputs to leave alone, affected sites and checks. Limit operational concerns to those affecting maintenance.

## Add to the five ratings at Standard and Comprehensive depth

For Quick use these as investigation cues and follow the Quick response format.

- **Where to start** — Key responsibilities, entry files and symbols, startup and verification clues.
- **Main paths table** — Operation | Entry | Business rule location | Updates and side effects | Verification. Mark unconfirmed connections.
- **Change precautions** — Investigation order for the example, manual synchronization and contracts to preserve.
- **Questions for the previous maintainer** — Ask only about evidence gaps and explain how answers affect decisions. State when there are none.
- **Improvement order** — What to check immediately, what to fix with the next change and what can wait. Avoid manufacturing improvements without practical benefit.
