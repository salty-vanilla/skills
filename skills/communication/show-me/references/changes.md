# Decisions and changes

## What still needs a decision?

When explaining a proposal, give the proposed option, who bears its cost and what would make another option preferable. Compare credible alternatives on the same criteria. Include keeping the current behavior when it meets the need. If no recommendation has been made, keep the choice open.

If several decisions could be confused, lead with the one the reader asked about. Separate requirements, proposals, unresolved questions and work outside this change. Omit empty categories. Link to the detail once under a meaningful name.

For example, a quote guarantees shipping for 30 days. Sharing the current eligibility check for new quotes and orders without a quote is a proposal. Both callers must supply the same discounted amount and destination. The guarantee's exact cutoff time is still open. Future loyalty tiers are outside the change.

## What changed and what is still guaranteed?

Choose a focused diff when the reader knows the old shape. Show the complete relevant block when most of it is new, missing context would hide ownership or order, or the reader needs a copyable result.

For a removed guard, test or branch, identify the promise it protected. Check the replacement path, intent and tests where available.

| Evidence | Explain |
|---|---|
| Enforced elsewhere | Where the same inputs and failure cases are handled now |
| Deliberately retired | Which confirmed requirement changed and who is affected |
| No confirmed replacement or intent | What disappeared locally, what remains unknown and the check that would resolve it |

For example, a patch removes the form's limit check. A plan says the API will enforce it. If the API is unavailable, report the local deletion and the unverified plan. The relevant evidence is the API's rejection path or a test for an over-limit request.

## Where should I look first?

Group by intent. Choose an order that answers the question.

- **Behavior** — trace a representative input from its entry point through the decisive branch to an observable result.
- **Design change** — show the rule with its tests, then the callers and the checks at the boundary.
- **Failure** — start with the impact and reproduction conditions. Point to the observation, then to the confirmed cause or the gap.

Attach each location to what it proves. For example, “Start at `applyDiscount` to see which amount is used. Then check the checkout test for a cart that crosses the threshold after a coupon.” Use actual identifiers when explaining a real system.

When presenting an existing review, preserve its priority, evidence, confidence and coverage. Keep the distinction between a new regression and pre-existing behavior.
