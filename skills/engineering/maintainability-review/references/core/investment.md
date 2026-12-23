# When to invest in an improvement

For High and Medium confidence findings, separate extra work per change from when to invest. Even Fix Now is advice only. Leave code untouched.

Decide the timing of a business defect fix independently. Never postpone it because maintenance burden is small or refactoring can wait. If the recommended priority fix also completes the structural improvement in one step, the incremental cost and timing are known. Use **Fix Now (with the bug fix)**, overriding the matrix. Reserve Opportunistic and Accept for optional improvements separable from that fix.

## Inputs

1. **Burden per change** — Use High, Medium or Low from the [rubric](rubric.md), independently of frequency and cost.
2. **Change frequency** — High requires evidence of repeated changes, Medium ongoing but sporadic changes, Low evidence of stability or a freeze. Otherwise use Unknown. Look for substantive changes to the rule in history or operational records covering a known period. File churn, runtime call volume and missing history are unreliable proxies. Report scheduled work separately.
3. **Improvement cost** — Include implementation, migration, consumer changes, compatibility and verification for the smallest option. Low means local work with existing checks. Medium requires coordination across sites or additional checks. High includes public contract migrations, extensive revalidation or coordination across systems. Use Unknown when scope is unclear. Avoid invented estimates of money or person-days.

Briefly justify each field. Keep Unknown distinct from Low. Missing frequency or cost data need not weaken confidence in the burden.

## Recommendations

Start here and adjust for imminent work, repeated effort, migration prerequisites and reasons to keep the current design. Explain departures. Avoid mechanical scoring.

| Burden per change / Improvement cost | Low | Medium | High |
|---|---|---|---|
| High | Fix Now | Plan | Plan |
| Medium | Opportunistic | Opportunistic | Accept |
| Low | Opportunistic | Accept | Accept |

- **Fix Now** — Heavy burden has a local remedy, or repeated or ongoing work makes the benefit immediate. Give the smallest step and check.
- **Plan** — A worthwhile reduction needs phased migration or agreement. Name the first phase and prerequisites.
- **Opportunistic** — Standalone benefit is small. Name the related change to pair it with.
- **Accept** — Real burden exists, but migration or added complexity outweighs the benefit. Explain why and when to reconsider. Leave healthy code out of the findings.
- **Investigate** — Burden is established but a missing fact could change the decision. Identify the check and how each outcome would affect the recommendation.

Ongoing work may justify a decision even with unknown frequency. Rare changes requiring a large migration may warrant Opportunistic or Accept even with High burden.

For example, consider Fix Now for a Medium burden if a monthly display rule can move into an existing pure function. Consider Accept even for High burden if changing a frozen compatibility layer requires migrating every consumer.
