# Design the event and its consequences

## Separate the displayed value from the requested change

For each consequential action, identify the object, trigger, immediate response, evidence of completion, next action and result on return. Map states to facts the system can actually supply. Include only states that matter. If the contract does not distinguish them, show the strongest supported statement and name any missing capability.

Consider a proposed email change. The new address takes effect only after verification.

| Evidence | What the person can rely on | Next step |
|---|---|---|
| Editing | Current address remains active. The new address is a draft | Label the action “Send confirmation email” and explain when the change takes effect |
| Request in progress | The form is waiting | Provide feedback, preserve the draft and guard against repeated activation |
| Accepted for delivery | The request was received | Claim that mail was sent only if the service confirms sending |
| Verification pending | The previous address is still active | Identify the pending destination where appropriate and explain how to confirm |
| Change confirmed | The new address is active | Refresh the current value and remove obsolete pending instructions |
| Definitive rejection | This request did not take effect | Keep safe input, identify the cause and offer correction or an allowed retry |
| Response lost | The outcome is unknown | Reconcile against an authoritative result before suggesting another submission. Provide a way to check later if reconciliation is unavailable |

On reopening, read the authoritative current and pending values. A transient success banner cannot establish persistence. Check what happens if a previous request is still pending, another tab changes the value, or a response belongs to an earlier selection. Keep feedback attached to the right object. A disabled button alone cannot guarantee exactly one effect across reloads or devices.

## Match the next action to the state

For actions that need a selection, check the initial state, selection, completion or clearing, and loss of the target after a refresh. Which object would the action affect now? Omit an irrelevant action, explain a useful prerequisite or keep it active if it has a meaningful effect without a selection. Preserve a logical focus destination when controls disappear or become disabled.

Make the trigger and target recognizable before activation. If an action is unavailable, show the reason and how to proceed where possible. Avoid an unexpected change of context on focus or input. When filters require an explicit Apply action, distinguish pending edits from the active criteria. Instant filtering may suit a different context. Make the timing apparent in both.

For a list, an initial prompt, loading, successful empty result and retrieval failure can all have zero visible rows. Offer search, progress, a filter adjustment or retry respectively. Offer creation when the collection is known to be empty and the person has permission. A filtered count cannot establish that the collection is empty.

Keep filters on retry. Identify retained results as stale when appropriate. Try two searches in quick succession with responses arriving in reverse order. Check that the current query and results still agree.

## Make the route operable

When changing navigation, trace how each relevant role reaches the next destination. Try the normal route and, where supported, a direct link in a fresh tab with no app history. Distinguish closing a panel, leaving fullscreen and leaving the page. For auto-hidden controls check recovery after idle with the supported inputs. A dedicated display may intentionally lack an exit for viewers. Check the operator's route without widening access.

- Favor native controls. Supply visible labels and associated instructions, errors and states. Check the accessible name, role, value and changes to expanded or selected state. A role alone supplies no keyboard behavior.
- Plan forward and backward focus, activation, dismissal and return. Keep focus visible and reachable, including under fixed UI. If an opener disappears, choose the next logical target. Try moving immediately after dismissal. A delayed focus update can undo the person's next keystroke.
- Use feedback that assistive technology can discover. Announce relevant status changes that need no focus move. Avoid repeated announcements on unrelated renders. For invalid input, connect the error and correction to the field and help the person reach it.
- Check touch and pointer use as well as keys. Provide an alternative to a precise drag, hover or timed interaction when necessary. Make interruption, cancellation and the fate of unsaved work explicit.
