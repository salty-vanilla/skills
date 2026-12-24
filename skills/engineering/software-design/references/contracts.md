# Contracts that survive a change

## Start with what a consumer can observe

Identify affected callers, producers, stored records and versions that can coexist. For each material difference, specify an accepted input, its meaning, a result or failure and the state left behind. Include ordering, retries and side effects when consumers rely on them. Distinguish behavior promised to callers from an incidental detail of one implementation.

- **Meaning** — Give quantities units, precision and rounding rules. For dates establish the clock, time zone and inclusive or exclusive cutoff. Keep absent, unknown and zero distinct when they imply different actions.
- **Identity** — Decide whether an action targets an entity, a version or a participation. Try two records with the same display and one record with a changed label. Keep the required identity and precision through conversion, display and storage.
- **Invariants** — Identify who enforces a rule and at which transition. Make conflicting states unrepresentable when practical, or reject them at a boundary. Before removing a guard, trace all affected entry points to equivalent enforcement or confirm the change in requirements.

## Check substitutability before reuse

For LSP, try a valid input at the edge of the old contract. Can every proposed replacement accept it and preserve the promised result, failure semantics and effects? A matching method signature alone gives no such guarantee.

If a replacement rejects valid input, keep the existing path until a lossless adapter or a compatible alternative covers it. If only some callers require a capability, give those callers a separate contract (ISP). Avoid fake success, silent truncation and unsupported operations hidden behind a common type. Run the same behavioral cases against each implementation that claims the common contract.

## Check which version of the rule applies

Suppose a new quote and an unquoted order use the same current shipping rule. Both can pass the discounted subtotal and destination to one eligibility decision. Wording and storage remain local.

Now suppose issued quotes guarantee their approved fee for 30 days. A covered order must use the agreed fee, even after the rule changes. Verify the cutoff and the policy for expired quotes. For legacy quotes missing the fee, look for authoritative issue history. If recovery is impossible, leave that order's treatment open for a policy decision. Guessing zero or recalculating at current rates could both break the guarantee.

## Plan coexistence and recovery

When all consumers and records can demonstrably change together, a single transition may suffice. Otherwise plan the smallest compatible sequence.

1. **Expand** — Identify old and new readers and writers. Introduce support for coexisting representations before producing data older readers cannot handle. Define authority when values disagree and acceptable behavior when one is absent.
2. **Migrate** — Order writer, reader and data changes around supported combinations. Define how to detect divergence, resume interrupted work and verify representative old records. Choose a recovery path that accounts for data already written. Reverting code may leave incompatible data.
3. **Retire** — Require evidence that old consumers, outstanding jobs, retained data and rollback versions no longer need the old path. State what would postpone removal.

Distinguish a proposed rollout from work actually performed. A design or code change alone grants no permission to deploy, rewrite live data or retire an interface.
