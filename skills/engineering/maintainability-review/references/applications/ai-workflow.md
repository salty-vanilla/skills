# AI workflows

- Trace one input through preprocessing, prompt construction, model calls, tools, branches, downstream processing and storage. Identify reads, writes and effects per step. Does adding shared state require understanding every stage?
- Change one output field hypothetically. Look for manual synchronization across prompts, structured output schemas, parsers, downstream steps and evaluation cases. Compare tool names, arguments, returns and actual operations.
- Separate business rules from generation instructions. Look for independently maintained thresholds or classifications in prompts and code. Trace model, SDK and framework types into business logic. Avoid imposing generality without plans to switch models.
- Can existing anonymized examples or stubs replay a step without external calls or writes? Locate inputs, configuration, prompt version and tool responses needed to reproduce a branch. Never recommend recording secrets or raw user data.
- Separate unit tests for deterministic transformations from comparisons across model versions using consistent evaluation cases and criteria. Allow variation in generated results. Assess evaluation setup effort. Leave model quality and usage cost outside scope.
