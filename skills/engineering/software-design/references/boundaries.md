# Who owns the rule?

## Find the knowledge that changes together

Trace who sets the rule, when it applies, which inputs carry its meaning and where a change would require manual reconciliation. Ask whether changing one use alone could be correct.

- **One policy in two places** — Share the decision when one revision forces coordinated edits and the consumers can use it at reasonable cost. Pass values named for their meaning. Keep independent wording, storage and transport near each consumer.
- **Two independent policies** — Preserve separate names and owners even when their current values match. A contract's notice period and a sales team's quote validity can both be 30 days. Shortening notice alone should leave quote expiry untouched.
- **Too much sharing** — If each new caller adds a mode, optional field or conversion, try separating the policies. Compare the duplicated knowledge left behind with the special cases that disappear.

Test reuse with a real second caller. If using the decision requires assembling an unrelated screen model or opening a database connection, try reducing its inputs before extracting a common module.

## Keep the caller's job small

| Tension | Prefer | Reconsider when |
|---|---|---|
| Single responsibility and information hiding (SRP) | Keep one public operation responsible for required sequencing, validation and recovery | Internal rules change for different reasons. Separate those decisions behind the operation so callers need no new protocol |
| Dependency inversion and simplicity (DIP, KISS) | Give the policy an already available value or a function for the operation it needs | Connection management, retries or error mapping leak to callers. Hide those details behind a small capability expressed in the consumer's terms |
| Extensibility and speculative work (OCP, YAGNI) | Use a table for changing values or a direct branch for a few known behaviors | Each real addition rewrites stable logic, or independent extension is required. Isolate precisely the variation the contract promises |
| Consistency and correctness | Follow nearby names, placement, components and conventions so the next maintainer knows where to look | A convention violates the new rule or exposes the wrong meaning. Make the smallest local exception and state why |

Check a proposed split from the caller's side. Can it still perform one meaningful action without knowing initialization order, private representations or how to compensate a partial failure? If removing a layer only removes forwarding, favor the simpler path.

## Apply a change that would expose a bad boundary

**Export example** — With only CSV required and PDF still an idea, keep CSV formatting at the output boundary and follow the existing export path. A second format alone need not justify a discovery mechanism.

If the contract requires separately distributed formats without editing the host, identify the existing extension mechanism first. Agree on the smallest input, output, version and failure contract. Demonstrate loading an independent example without modifying the host and confirm that current CSV consumers still receive compatible output. Decide which component owns discovery failures and unknown formats.
