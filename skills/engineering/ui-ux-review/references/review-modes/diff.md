# Diff — what changed for the user?

1. Identify the baseline and the candidate. Honor an explicit comparison. For a commit use its change. For a PR or branch use the merge base with its target. For ongoing work compare with HEAD and include staged, unstaged and relevant untracked changes. A supplied patch or before/after pair can be enough. If plausible baselines reverse the conclusion, ask which one to use.
2. Connect the changed element to the affected task. Follow shared components, style definitions, content and state owners to relevant callers. A changed token may affect a screen outside the patch.
3. Compare the same task and conditions before and after. Account for viewport, roles, locale, content, loading and focus state. For a new view of existing data, also compare a matching record in an established view if available. The diff establishes what changed. The peer helps establish what should stay recognizable. Keep unrelated issues in the peer out of the findings.
4. Label a supported regression **New** when the obstacle first appears, **Worsened** when the change increases its burden or reach. Anchor it to a changed line, region or step and identify affected uses. Exclude unchanged issues unless the user requests current issues too.

If the prior state is unavailable, report the missing comparison. You can still describe a verified current issue separately without attributing it to the change. Explain when a change fixes an existing problem or preserves a useful behavior.

Example — Both versions indent an address hint. A patch that only changes its text does not introduce the indent. If the longer text now covers the submit control at the same width, investigate that overlap.
