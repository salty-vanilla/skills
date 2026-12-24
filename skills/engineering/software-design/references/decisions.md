# Choosing between designs

Use principles to find costs the first proposal may have missed. Assess those costs for this change. Avoid a fixed ranking of principles or a score based on how many each option satisfies.

## 1. Establish what can rule an option out

Turn a requirement into a scenario with a caller, operating conditions, action and observable result. Include the failure that matters most. For example, a store terminal must accept valid product codes while disconnected. A mandatory online lookup fails that scenario regardless of how much duplication it removes.

If no candidate meets all requirements, try a different boundary or a staged transition. If the requirements themselves conflict, isolate the choice the owner must make. Explain its consequences and continue independent work. Avoid silently weakening a guarantee.

## 2. Test whether there is a real conflict

Ask what would go wrong if each principle were ignored. Then narrow the decision. DRY might flag two manual edits for one policy change. YAGNI might flag a registry for future policies with no agreed precedence. Sharing today's calculation alone can resolve both concerns.

## 3. Compare feasible options on the same evidence

Include the smallest viable change to the current design. Compare a credible alternative when it would shift a meaningful cost. Sometimes removing a shared abstraction is that alternative.

| Question | Evidence that distinguishes the options |
|---|---|
| What must change now? | Callers, tests, rollout, migration and recovery work |
| What would the next supported change require? | One change grounded in a requirement, consumer or history. Trace decisions that must stay in sync and how a missed edit surfaces |
| What must a maintainer understand? | Inputs, units, flags, exceptional states, call order and locations to visit |
| Who bears the risk of a mistake? | Incorrect outcomes, affected users, reversibility and recovery cost |
| How would we know? | A contract example, representative measurement or consumer check that could falsify the expected benefit |

Separate cost per change from frequency. Execution counts and file churn cannot establish policy revision frequency. If frequency is unknown, keep it unknown. With no supported future scenario, decide on current uses alone.

## 4. Resolve the trade-off

Prefer an option that removes work without increasing material risk or cost elsewhere. Otherwise identify the explicit user priority, demonstrated serious failure or recurring burden that justifies accepting a cost. Give the competing option the same opportunity to satisfy it.

If an unknown could change the winner, perform the smallest relevant check available. Trace a consumer, inspect an old record shape, try a boundary case or measure the same workload. For a reversible tie, favor a local change consistent with nearby code. For a hard-to-reverse choice, retain a compatible path or defer just the commitment that lacks a necessary fact.

## 5. State what would change the decision

For a consequential choice, give the decision, decisive evidence, downside and a specific reason to revisit it. Use the project's decision records when required. A short explanation in the conversation usually suffices.

**Example** — The offline terminal and the web app use different languages and release independently. The validation rule is short, has changed once and both builds can consume shared examples. Generating both implementations would centralize the rule but adds a generator and two build integrations. It still leaves a gap between releases.

Keep the local checks and share versioned acceptance, rejection and boundary examples. Both implementations must still be updated. Examples can miss disagreements. Reconsider generation if missed updates recur or a maintained generator is already available. If exact agreement or simultaneous activation becomes mandatory, revisit version negotiation and rollout as well.
