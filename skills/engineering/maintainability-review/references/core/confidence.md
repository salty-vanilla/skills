# Confidence in a finding

Assess the evidence that a structure causes specific extra work. Keep severity, frequency, preferred solution and review depth independent. Seek counterevidence before choosing a level.

| Confidence | Threshold | Report |
|---|---|---|
| High | Implementation agrees with supporting specifications, contracts, tests or actual usage. Extra work can be traced to its cause. | Formal finding with corroboration. |
| Medium | Extra work is visible in code. Some usage conditions or extent remain assumptions, but a minimum burden survives even if they prove false. | Formal finding limited to the proven burden. Separate assumptions. |
| Low | An assumption could eliminate the burden entirely, or a necessary path or rule cannot be traced. | Raise a separate question only if a specific check would help. |

Check whether separation or sharing is intentional. Could another entry point, generation step or type check remove manual synchronization? Discard disproved candidates.

Exclude Low from finding counts, ratings, investment decisions and priorities. Explain which check would change the conclusion. Omit unsupported speculation.

Use Investigate for a High or Medium finding when migration cost or another unknown affects timing. If the burden itself is in doubt, use Low.

For example, a screen and a report show the same value. Establish whether they must agree before recommending consolidation. Drop the candidate if separate policies govern them. A shared policy and two independently required edits support High. If only the impact on other delivery channels remains unclear, report the two known sites.
