# Interaction — check the effect of an action

Use a permitted preview, isolated test flow or supplied recording. State which steps you performed and which you only observed. Reuse safe sample data. Check for autosave, notifications, uploads or other effects before entering data or activating a control. Avoid a live action even if you expect it to be reversible. If safety is uncertain, stop before that step and continue from code or supplied evidence.

## Follow the task

1. Record the entry state and the result that would prove success. Select the relevant viewport and input method. Start from cues the user can access.
2. For each important action, check how the target and consequence are communicated, what changes immediately and how the eventual result is confirmed. Distinguish “received” from “completed.”
3. Where safely available, inspect delay, failure, no results, invalid input, dismissal or retry. Observe what the user must repeat, whether feedback identifies a next step and whether stale information looks current.
4. For selection, compare the target, availability and actual effect of each dependent control before selection, while selected and after clearing or completion. A visible unavailable action may help explain a prerequisite.
5. For navigation, first try to reach the intended next destination. Compare in-app entry with a fresh direct link where supported. When controls hide, check how an operator recovers them after idle or fullscreen. A dedicated display may intentionally limit exits. Distinguish exiting fullscreen from leaving a screen. Then verify what survives return, reopening or a safe refresh. Avoid reloading a real submission or discarding unsaved work.

## Alternative access

- For keyboard use, follow focus forward and back. Check visible focus, logical order, activation, dismissal and the return point. If Escape fails, check for an accessible alternative before concluding the user is trapped.
- For pointer or touch, inspect the effective target and alternatives to precise movement, drag or hover.
- When available, inspect programmatic names, roles, states and updates. Distinguish an accessibility tree observation from actual screen reader output. If focus, keyboard or announcement behavior is absent from a recording, leave it unverified.

A walkthrough supports a claim about the tested path. For a population-level claim, report only supplied research or measurements with their task, participant group and conditions.
