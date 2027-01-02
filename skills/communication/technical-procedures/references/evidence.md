# Principles, sources and limits

Use the following IDs as local review aids. Explain the actual risk first. Keep design citations outside operator instructions. The principles combine sources with local judgment. They imply no certification.

| ID | Preference | Reconsider when | Basis |
|---|---|---|---|
| P1 | Define observable completion | Acceptance itself is the goal | A, C |
| P2 | Establish starting conditions and access | Trained readers already know routine setup | A, E, F |
| P3 | Identify targets before commitment | The interface uniquely fixes the target | E, local judgment |
| P4 | Use real controls and terms | Version or syntax is uncertain | D |
| P5 | Split at meaningful decisions | Short navigation needs no separate checks | D, E |
| P6 | Make branches explicit | Unknown data cannot support either branch | B, local judgment |
| P7 | Verify the promised outcome | The system only acknowledges the request | A, H |
| P8 | Expose risk before action | Read-only work seldom needs approval ceremony | E |
| P9 | Plan resumption and recovery | An irreversible effect requires a different response | G, H |
| P10 | Preserve validation context | One-off answers seldom need lifecycle metadata | A, E |

- A · [AWS OPS07-BP03](https://docs.aws.amazon.com/wellarchitected/2022-03-31/framework/ops_ready_to_support_use_runbooks.html) — Known procedures, permissions, independent validation and updates.
- B · [AWS OPS07-BP04](https://docs.aws.amazon.com/wellarchitected/2025-02-25/framework/ops_ready_to_support_use_playbooks.html) — Investigation and connection to remediation. Respect local naming.
- C · [Diátaxis](https://www.diataxis.fr/how-to-guides/) — Practical tasks for competent users.
- D · [Google developer style guide](https://developers.google.com/style/procedures) — Order, context and results. Adapt English conventions to the target language.
- E · [UK HSE](https://www.hse.gov.uk/humanfactors/topics/procedures.htm) — Job aids and limits of procedural controls. Apply industrial guidance by analogy.
- F · [IEC/IEEE 82079-1:2019](https://www.iso.org/standard/71620.html) — Public abstract only. Background on instructions for use.
- G · [Altmann, Trafton and Hambrick (2014)](https://doi.org/10.1037/a0030986) — Laboratory evidence on interrupted sequences. Resume checks are a design inference. No operational effect size follows.
- H · [Amazon Builders’ Library](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) — Replay semantics depend on the actual service contract.

For the lookup example see [git-branch](https://git-scm.com/docs/git-branch). Confirm product behavior against the operator's version.
