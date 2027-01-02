# Write at the point of use

Lead with the outcome. Use numbered steps when order matters and a decision table for alternatives. A heading should help someone resume at the correct place. Put a warning where the operator can still change course.

- Identify where to act before naming the action. Preserve searchable labels, identifiers and error literals. In Japanese, use familiar engineering terms and short verbs such as 「照合する」「保存する」. Replace 「適宜」 only when it hides a consequential decision.
- Keep a short navigation path together. Separate choosing a target, submitting a change and verifying it when each can fail independently. Give long branches stable names to return to.
- For CLI instructions, establish the shell, working directory, context and required version only where relevant. Explain placeholder sources and quoting. Separate commands from example output. Keep writes out of blocks meant for checking state. If syntax is uncertain, describe the missing verification instead of supplying a plausible command.
- For GUI paths use visible labels and identifying values. Avoid relying on color, position or a screenshot alone. If multiple interfaces work, recommend one for the audience and state when to switch. Avoid making the reader perform both.
- For a checklist use one observable condition per item. State what blocks progress and where unresolved items go. Preserve order where it matters. If readers need to learn the operation, link or provide the underlying procedure.

Avoid fixed step counts. A one-line lookup may need just the result and an exception. An irreversible operation may warrant a separate decision immediately before submission.
