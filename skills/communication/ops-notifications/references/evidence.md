# Principles and evidence

Operational facts come from observations and policies. The sources here support how to present them. The nine preferences are this skill's own judgment. No source tested them on operational notifications, so do not claim conformance to a standard or a measured gain in speed or accuracy.

| ID | Preference | Basis | Choose differently when |
|---|---|---|---|
| P1 | Put the decision first | GOV, ISO-A | A coverage gap could reverse it. Lead with the gap. |
| P2 | Separate observation, inference, severity, urgency and action | CAP, SOC, SRE | Independent evidence confirms the inference, or a policy defines the response. |
| P3 | Do the reader's conversions | STAT | The zone, denominator or baseline is unknown. Give the raw value and say what is missing. |
| P4 | Use the recipient's established vocabulary | MS, TERM | The audience is mixed. Add a short gloss beside the term. |
| P5 | Structure for scanning, without relying on appearance | WCAG 1.3.1, 1.4.1 | One sentence carries the result better than a table. |
| P6 | Separate state, change and coverage | STAT | Event history supports a stronger claim than snapshots. |
| P7 | Keep terms and placement consistent | MS, WCAG 3.2.4 | The existing label misleads, or two sources use it differently. |
| P8 | Make the source record findable | AWS | The link is unverified or exposes something. Give a lookup key. |
| P9 | Protect attention | SRE, AM, MED | A heartbeat is required, ownership differs or the condition escalates. |

## Standards

- **ISO-A** [ISO 24495-1:2023, Plain language, Part 1](https://www.iso.org/standard/78907.html). Only the public abstract was checked. Its scope is mainly text for the general public and includes technical writing. It supports plain language as a goal and says nothing here about alerts.
- **ISO-B** [ISO 9241-112:2025, Principles for the presentation of information](https://www.iso.org/standard/87518.html). Only the public abstract was checked. It covers perception and understanding of information in interactive systems. It is background and supports no single preference above.
- **CAP** [OASIS Common Alerting Protocol 1.2](https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html). Full text available. This public-warning standard keeps urgency, severity, certainty and recommended response in separate fields and allows “Unknown” for the first three. The separation carries over. Its levels and time thresholds describe threats to life and property and do not.
- **WCAG** [Web Content Accessibility Guidelines 2.2](https://www.w3.org/TR/WCAG22/). Written for web content and applied to email and chat by analogy. Criterion 3.2.4 concerns components with the same function. Check the real client before claiming that anything renders.

## Empirical studies

- **SOC** Yang et al. (2024), USENIX Security. [True Attacks, Attack Attempts, or Benign Triggers?](https://www.usenix.org/conference/usenixsecurity24/presentation/yang-limin) Abstract checked. In four years of network alerts from one SOC, 49% were correct matches with a legitimate explanation and 0.01% were associated with true attacks. A correct match is therefore weak evidence of an attack. The rates do not transfer to other products or organizations.
- **MED** Ancker et al. (2017), BMC Medical Informatics and Decision Making 17:36. [Effects of workload, work complexity, and repeated alerts on alert fatigue in a clinical decision support system](https://doi.org/10.1186/s12911-017-0430-8). Abstract checked. The [2019 correction](https://doi.org/10.1186/s12911-019-0971-0) concerns an author affiliation. In this retrospective cohort of 112 clinicians, acceptance fell as reminders and repeats increased. It found no effect of workload itself and no decline over time for newly deployed reminders. It is an association in another field. It gives no interval or limit for operational alerts.

## Practice guides and implementations

- **STAT** [UK Government Analysis Function, Communicating quality, uncertainty and change](https://analysisfunction.civilservice.gov.uk/policy-store/communicating-quality-uncertainty-and-change/). Written for official statistics. It asks for limitations that profoundly affect interpretation to appear up front, and for change to be given in direction, absolute size and relative size.
- **GOV** [GOV.UK Service Manual, Planning and writing text messages and emails](https://www.gov.uk/service-manual/design/sending-emails-and-text-messages). Written for messages to the public. It puts the most important information in the first sentence, which may appear in the preview, and asks for specific subjects. Its preference for one important thing per message does not suit a daily digest.
- **MS** [Microsoft Style Guide, Use technical terms carefully](https://learn.microsoft.com/style-guide/word-choice/use-technical-terms-carefully). Supports professional vocabulary for professional audiences and one term per concept.
- **TERM** [Google developer documentation style guide, Jargon](https://developers.google.com/style/jargon). Its default is to avoid jargon. It accepts terms that the audience knows or searches for, which is the usual case for metric and error names.
- **SRE** [Google SRE Book, Chapter 6](https://sre.google/sre-book/monitoring-distributed-systems/). Separates symptoms from causes and asks that every page be urgent and actionable. It also calls email alerts “of very limited value” and prefers a dashboard for subcritical problems. Raise that alternative when a recurring email supports no decision. Paging criteria do not apply to a scheduled report.
- **AWS** [AWS Well-Architected, OPS10-BP02 Have a process per alert](https://docs.aws.amazon.com/wellarchitected/latest/operational-excellence-pillar/ops_event_response_process_per_alert.html). Asks for a defined response, owner and escalation path for each alert, linked to current knowledge. The page is marked as historical and may move. It supports linking an alert to its response. Extending that to lookup keys is this skill's judgment.
- **AM** [Prometheus Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/). Shows grouping by shared labels while keeping affected instances visible. It is one implementation, and reviewing a message does not authorize changing it.

Product behavior is documented in [claims](claims.md) beside the wording it affects.
