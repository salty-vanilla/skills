# Engineering judgment

I want a skill to explain why I would make a decision and what evidence would change my mind.

## A rule I use in reviews

Suppose a quote expires after 30 days and a renewal notice goes out 30 days in advance. I would keep those numbers separate if sales policy governs one and a contract governs the other. A shared constant would make the next policy change harder.

Now suppose checkout and the quote screen both decide whether shipping is free. If a single policy change forces someone to reconcile both implementations, I would share the eligibility decision and leave wording and persistence local.

Even then, timing matters. A rule that changes every month may justify a small extraction today. A frozen compatibility layer may be worth keeping despite a costly edit. I would revisit that choice when a migration is scheduled. A defect affecting customers gets its own decision.

## How I design skills

1. **Single responsibility.** Give each skill one outcome. A maintainability review ends with a recommendation. Implementing it is a separate task.
2. **Composable.** Produce evidence, locations and decisions that a later task can use without rerunning the review.
3. **Self-contained.** Keep required instructions and resources inside the installable directory. A skill works on its own.
4. **Agent-agnostic.** Describe tasks in terms of inputs, actions and observable results. Keep product-specific metadata optional.
5. **Progressive disclosure.** Put routing in the entry point. Load specialized guidance only when the task calls for it.
6. **Opinionated.** State a preference, the cost it addresses and a case where I would choose differently.
7. **Evidence-based.** Look for evidence against the first explanation. Separate confirmed work from assumptions and name the check that could change the decision.
