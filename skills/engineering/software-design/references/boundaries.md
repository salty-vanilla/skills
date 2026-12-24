# Who owns the rule?

## Find the decision before building it again

Start with a concrete result the requester needs. Search by the words or action a user knows. If names differ, follow a data field, status value, event or API to other consumers. Trace back from a displayed value, response or test assertion to the code that decides it.

Follow a real caller through input preparation, the candidate's public interface and the remaining steps. Check who filters records, enforces permissions, handles failures and triggers effects. An exported query may supply the records while a button or job decides which count to show. If two candidates seem equivalent, try an input where their rules would disagree.

Stop when the important decisions, prerequisites and effects are accounted for or the available evidence runs out. If no suitable precedent turns up, keep the first use local. State any material limits on the search.

## Find the knowledge that changes together

Trace who sets the rule, when it applies, which inputs carry its meaning and where a change would require manual reconciliation. Ask whether changing one use alone could be correct.

- **One policy in two places** — Share the decision when one revision forces coordinated edits and the consumers can use it at reasonable cost. Pass values named for their meaning. Keep independent wording, storage and transport near each consumer.
- **Two independent policies** — Preserve separate names and owners even when their current values match. A contract's notice period and a sales team's quote validity can both be 30 days. Shortening notice alone should leave quote expiry untouched.
- **Too much sharing** — If each new caller adds a mode, optional field or conversion, try separating the policies. Compare the duplicated knowledge left behind with the special cases that disappear.

## Choose how much to share

Rule out options that violate access rules, trigger unwanted effects, break compatibility promises or introduce forbidden dependencies. Compare the viable choices with the smallest change. Use the rows that fit.

| Choice | When it fits | Reason to reconsider |
|---|---|---|
| Reuse directly | An existing public operation already covers the inputs, timing, result and effects | The caller needs unrelated state or gains an unwanted capability |
| Compose | Existing operations cover the decisions. Only input preparation or the next action differs | Every caller must reconstruct the same rule or sequence |
| Extract | A decision needed by another real caller is embedded in a component or workflow | The proposed boundary still needs the entire screen model or a database connection for a calculation |
| Extend | A current requirement fits a small addition that preserves existing defaults and callers | Options encode caller identities or permit invalid combinations |
| Keep separate | The rules change independently, no precedent fits or coordination would cost more than sharing saves | A single revision now requires manual reconciliation |

Place a shared decision with its owner in the narrowest module both callers may depend on. Respect public interfaces and avoid cycles or imports into another feature's private files. When releases or languages differ, consider sharing contract examples. Test the boundary in both directions. Can one policy revision reach both callers? Can a change specific to one leave the other alone?

**Example** — A box office calls `unassignedSeats`, excludes seats under repair, then books the selected seat. A public availability display needs the same exclusions. Reuse the query and extract the eligibility check from the booking flow. Keep the final availability check and booking at the box office. The maintenance view needs to see damaged seats, so leave its use of the original query intact.

Suppose a sales report independently applies the same eligibility policy. The last policy change required updating both the report and the box office. Leave the report unchanged for the display request and offer a brief follow-up alongside the result.

> The sales report could also use the box office's eligibility check. We could then update the rule in one place and keep the report's own grouping.

Skip that suggestion for a historical report that must preserve eligibility as of the sale. If the request covers all sales channels or a shared interface change would break a caller, account for the required migration in the design.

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
