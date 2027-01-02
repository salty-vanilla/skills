# Operations under uncertainty

## From symptom to procedure

Honor an established emergency policy when its trigger is verified. Otherwise choose a low-impact observation that separates plausible causes. For each branch identify the source, target, time window and result that would weaken the hypothesis. An alarm alone rarely identifies a cause.

For example, failed requests after a release warrant comparing affected versions under comparable traffic. Failures on both versions weaken a version-specific explanation. Missing version labels prevent the comparison. Neither observation authorizes a rollback.

Keep investigation and remediation on one page if the transition is obvious. Split them when several paths share the remedy or different people own the change. At the join state the evidence, prerequisites, actor and entry point. Keep the handoff possible when the cause remains unknown.

## Before a write

- Compare the approved scope with the effective identity, account, region, resource ID and version as relevant. Stop on conflicts. Confirm the source of truth, including whether a controller would reverse a direct edit.
- Identify the affected population and any external effects. Put irreversible consequences before the step. Capture only what is needed to recover, using approved storage.
- Check the actual permission and approval process. Describe a confirmed temporary access procedure only where applicable. If read access ends the operator's part, finish there.
- When a safeguard can prevent a recurring error, suggest it separately. Avoid implying that a manual check eliminates races. Use a supported conditional update when required by the contract.

## After submission or interruption

Recheck identity and authoritative state on resumption. Correlate with request ID, version or execution history. Record the last verified checkpoint, timestamp with zone and unverified effects. A checked box alone cannot establish current state.

| Evidence | Next decision |
|---|---|
| Goal already satisfied | Verify scope and any required provenance. Skip duplicate writes. |
| Accepted or still running | Observe the same operation. Use documented polling and escalation limits. If missing, identify who or what must supply the limit before prescribing a loop. |
| Definitively rejected before effects | Address the cause. Retry only under the documented contract and authority. |
| Some targets succeeded | Reconcile per target. Preserve successes. Check whether a narrower retry is supported. |
| Timeout, conflicting data or lost response | Treat outcome as unknown. Reconcile first. If uncertainty remains, stop or use a documented safe replay for this exact request. |
| Another actor changed state | Reassess the current plan. Preserve intervening work. |

For a replay check scope, original parameters, token, retention window and downstream effects. A new token can express a new intent. Verify retry limits and stop when they are exhausted. Do not equate a repeatable configuration write with repeatable notifications.

## Recovery and handoff

Give a rollback only with a trigger, authorized actor, known previous state, supported reversal and verification. Check for concurrent writes and data compatibility. Identify effects a reversal leaves behind. Use a documented compensating action where appropriate. If no recovery is established, expose that before the commitment.

For handoff give the recipient or known route, target, impact if observed, timeline, safe evidence pointers, actions attempted, confirmed effects, remaining uncertainty and next decision. Distinguish a transfer request from confirmed acceptance. Preserve ownership according to local rules.
