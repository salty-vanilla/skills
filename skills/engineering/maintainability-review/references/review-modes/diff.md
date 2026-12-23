# Diff — extra work introduced by a change

1. Establish the comparison. For a commit use its change. For a PR or branch start at the merge base with the specified base. For ongoing work include staged, unstaged and relevant untracked files. Without history use the supplied patch and context. If no branch base is specified, use the identifiable default branch. Ask if the baseline remains unclear.
2. Trace changed lines to callers, affected consumers, types and tests. Use surrounding code as evidence. Cover unrelated existing debt separately only on request.
3. Apply the same hypothetical rule change before and after. Compare investigation, edits and verification. Identify added synchronization, dependencies and test setup. Touching an already complex function alone does not establish deterioration.
4. Lead with the baseline and gaps. Anchor each finding to a changed line and distinguish New from Worsened. In a handover, separate prior paths as background.

Example — A new notification path copies a contract check. Show how revising a deadline now needs two edits instead of one. Keep notification delivery independent.
