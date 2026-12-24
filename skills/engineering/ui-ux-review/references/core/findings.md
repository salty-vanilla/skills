# From evidence to a recommendation

## Decide what to report

1. **Task obstacle** — Identify a concrete condition and what people cannot see, decide, do or verify, or what they must repeat. A demonstrated barrier for one input method matters even if another method works.
2. **Presentation or convention difference** — Identify an applicable rule or a reproducible mismatch among genuinely comparable elements. Report it separately when the task impact is unknown. Include small alignment or spacing deviations when grounded in evidence.
3. **Open question** — A missing fact could eliminate the issue. Give the observation, assumption and the specific check that changes the decision. Skip speculation that cannot guide a check.
4. **Keep the design** — The evidence resolves the concern, a context-specific variant works, or only a personal preference remains. Mention important counterevidence briefly. Intent alone cannot excuse a remaining barrier.

Group by cause and remedy. When the cause is unknown, group only observations known to describe the same problem. A common control can fail in one container. Two similar failures may have independent causes.

## Rate confidence in the claim

| Confidence | Threshold | Disposition |
|---|---|---|
| High | Direct observation with a clear basis, or a fully traced implementation supported by requirements, tests or callers. | Report the precise claim. |
| Medium | Part of the context is uncertain but a concrete minimum problem survives the alternative explanations. | Report that minimum and identify assumptions. |
| Low | Missing context could remove the entire concern. | Ask a focused question only. Exclude it from ratings and priorities. |

A screenshot can support a visible overlap with high confidence while its CSS cause remains unknown. Code can establish that two states use identical wording without proving the observed behavior of a running deployment.

## Judge impact separately

- **High** — A primary task is blocked in the stated context or a consequential, hard-to-reverse choice lacks essential information.
- **Medium** — Completion requires a workaround, significant repeated work or avoidable recovery.
- **Low** — The person faces a limited, concrete burden and can continue readily.
- **Unknown** — A verified difference has no established task consequence. Explain the difference without inventing harm.

Rate the demonstrated burden in the stated context. If the only observation is that a cue is absent from one view, check other ways to reach the outcome before declaring the whole task blocked. Order work by the consequence for the task, verified reach and the smallest useful remedy. Keep confidence separate. Avoid estimating prevalence from a small sample. Tell the reader which decision to make first, including when to retain a behavior and gather evidence.

## Reusable finding

- **UX-01 · Primary question ID · Title** — New, Worsened or Current as appropriate. State impact and confidence with a short reason.
- **Where and when** — Give route, state, component, image region or recording time. Include file, line or symbol for traced implementation and a changed location for Diff.
- **Evidence** — Describe the basis, expected and actual result, method and reproducible conditions. Distinguish observation, inferred cause and predicted consequences.
- **Action and verification** — Give the smallest justified change, a counterexample to preserve and the check that establishes success.

Use the requester's language. Combine fields in concise prose when possible.

### Example — a flow with delayed confirmation

**UX-01 · C3 · Returning to the list shows the previous booking date** — Current. Medium impact because a reload is needed. High confidence in the displayed dates from a recorded walkthrough.

On the change form, the message confirms 12 April. The same booking in the list still says 10 April. Reloading shows 12 April. The list cannot verify the change on first return. The recording does not establish why.

Show the confirmed date on return. If acceptance only queues a request, show that pending state instead. Verify both immediate and delayed responses and compare before and after reload.

**Contrast** — If code shows no local refresh but a parent may update the list, check that parent or observe the return. Until then the stale date is an open question.
