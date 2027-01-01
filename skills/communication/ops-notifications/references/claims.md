# What the data lets you say

Start from how the source produced the value. The same word can mean different things in two products.

## Counts and change

| You have | You can say | You cannot say |
|---|---|---|
| One complete snapshot | The current count for that scope | Anything about change |
| Two snapshots with the same population, filters, units and deduplication | The net change | How many are new or resolved |
| Two snapshots with stable item identifiers | Which items appeared and which are gone | Why an item is gone, or what opened and closed between them |
| Transition events for the whole period | New and resolved, by the source's definition | That the underlying problem was fixed, unless the definition requires it |
| A snapshot with a smaller population | The count for what responded, and who is missing | The total, or a change against the full population |

Three yesterday and three today can be the same three, or three resolved and three new. Write ±0 or “same total”. Write “no new findings” only with identifiers or history.

With partial coverage, a comparison is still sound if yesterday's count can be restricted to the units that responded today. Say that the comparison is restricted.

When a filter, threshold or rule set changed between periods, report both values and the change in method. Omit the difference unless it can be recomputed on one basis.

## Missing, failed, stale and zero

| State | Meaning | Write |
|---|---|---|
| Zero | The check completed and found none | Zero, with its scope |
| Not collected | No attempt was made, or none is recorded | Not collected, with the reason if known. The state is unknown. Say “out of scope” only for a deliberate exclusion. |
| Failed to collect | An attempt timed out, was denied or broke | The failure and the affected units. The state is unknown. |
| Not evaluated | Data arrived but no verdict was reached | The verdict is pending or unavailable, and why |
| Stale | The value comes from an earlier success | The value with the time of its last success |

An empty result is ambiguous until you know the query completed. A collector that stopped and a system with no errors can both produce no rows. Check a completion marker, an expected-unit list or the last successful time. If none exists, lead with the unconfirmed collection and the last success, and tell the requester what would allow a zero.

Totals should reconcile: expected = succeeded + failed + skipped + pending + unreported. Report a mismatch to the requester and avoid an all-clear headline until it is explained.

## Alert and recovery

A configured condition and the samples that met it are separate facts. With only the configuration, write “the condition is 3 of 5 points above 80%”. “Three consecutive minutes” needs the sequence, and “latest” needs to know which end is newest. If the newest sample is already back inside the threshold, include it. A notification that fires on missing data is a report about the data first.

Before writing recovery, match the original alert by rule and target, then check why the state changed. A rule can return to normal because the value recovered, the data disappeared, the target was deleted or someone changed or disabled the rule. Only the first supports “the metric recovered”. For the others, let the headline name what closed the alert, such as lost data or a changed threshold. None establishes that users were affected or that service was restored.

The time between two state changes is how long the alert was active. Evaluation delay can sit at both ends, so it is neither downtime nor the length of the breach.

## Severity and urgency

Report severity with the source's own label. Do not promote it to a deadline or soften it to keep the tone calm. A Critical finding on an isolated test host and a Low warning on a certificate that expires tonight show why the label cannot set the order of work.

If severity and policy disagree, follow the policy in the message and raise the disagreement with the requester.

## Product semantics

Use an entry only when the notification comes from that product. For any other source, look up what each state means, what missing data does and what closes a record.

- **Amazon CloudWatch** — breaching points need not be consecutive. Missing points can be treated as breaching, not breaching, ignored or missing, so a transition may reflect the setting. See [alarm evaluation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-evaluation.html) and [missing data](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html).
- **AWS Security Hub CSPM** — `RecordState` and `Workflow.Status` are separate. Control findings can become `ARCHIVED` because the resource was deleted or the control was disabled, so archived does not mean fixed. `Workflow.Status` can return to `NEW`, so `NEW` does not mean first detected in this period. See [RecordState](https://docs.aws.amazon.com/securityhub/latest/userguide/asff-top-level-attributes.html) and [workflow status](https://docs.aws.amazon.com/securityhub/latest/userguide/findings-workflow-status.html).
- **Grafana-managed alerts** — `No Data` means the query succeeded with no points. `Error` means evaluation failed. If one series disappears while others report, its alert is sent as resolved with the reason `MissingSeries`. See [No Data and Error](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/nodata-and-error-states/) and [stale instances](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/stale-alert-instances/).
