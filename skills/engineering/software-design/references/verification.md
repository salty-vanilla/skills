# Verification that can disprove the design

Use the requirement, a consumer's contract or a worked example as an independent source of expected results. An existing test is evidence about the old behavior. Check that its expectation still holds before preserving or updating it. Avoid reproducing the production calculation in the assertion.

## Choose a case that can distinguish plausible mistakes

Start with what the caller observes. Change one condition at a time. Check a new outcome, an unchanged outcome and a plausible wrong interpretation. For a bug fix, reproduce the problem before the change when feasible. For a structural refactor, pin down the behavior that must survive.

Suppose shipping is free from ¥5,000 after discounts, except for remote islands. Try the following in both quote and checkout.

| Merchandise | Discount | Region | Expected | Mistake exposed |
|---|---|---|---|---|
| ¥4,999 | ¥0 | Mainland | Fee | Threshold too low |
| ¥5,000 | ¥0 | Mainland | Free | Excluding equality |
| ¥5,000 | ¥0 | Remote island | Fee | Skipping the exclusion |
| ¥5,200 | ¥300 | Mainland | Fee | Passing the amount before discount |

An isolated rule test can pass while checkout supplies the wrong amount. Check the wiring at the caller and the promised output, including a stored value when applicable. For a guaranteed quote, use an agreed fee that differs from today's result.

## Check a shared decision at its callers

Give the existing and new callers equivalent inputs, including a case that separates plausible implementations. Derive the expected result for each from its requirements. Two callers can agree on the same wrong answer. Check intentional differences and forbidden effects separately.

For example, start each path with one available seat, one unassigned seat under repair and one booked seat. Use an isolated fixture that records bookings and messages.

| Path | Expected result | Effects to observe |
|---|---|---|
| Public availability display | One seat available | No booking or confirmation, even after refreshing |
| Box office | The same seat is eligible | Confirming it once creates one booking and one confirmation |
| Maintenance view using the original query | Both unassigned seats remain visible | Opening the view creates no booking |

Exercise the action that would normally cause the effect. Use the successful booking to confirm the fixture can detect it. If the seat is taken after the preview, verify that the final check still prevents a second booking.

## Make failures observable without exposing internals

- **Time or external state** — If the decisive branch is hard to reach, separate retrieval from the decision. Pass a fixed instant and the needed data, or a narrow function when timing matters. Test before, at and after the cutoff. Keep a check for retrieval, time conversion and missing data in the actual integration.
- **Partial failure** — Observe what was saved, returned or sent. Try a retry after interruption when relevant. Assert private call order only if the order itself is a guarantee.
- **Substitution or migration** — Reuse contract cases across implementations. Try supported old and new consumer combinations, absent fields and a failed transition. A test double can establish local handling while leaving the real integration unverified.

## When speed would change the design

Identify the target, measurement point and representative workload. If they are missing, establish a baseline and label any proposed bottleneck as a hypothesis. Compare alternatives under equivalent inputs, environment, concurrency and cache conditions. Use the agreed measure, including tail latency if relevant.

Keep the simpler design when it meets the goal. For a measured miss, isolate the cause, change the smallest relevant part and recheck correctness and performance under the same conditions. Report the remaining gap if the goal is still missed.

## Report evidence at the right strength

For a design proposal, give inputs and expected outcomes. During implementation run the relevant available checks, distinguish pre-existing failures and report any material omissions. If blocked, specify which guarantee remains unverified and what observation would settle it. Passing examples alone cannot prove agreement for every input.
