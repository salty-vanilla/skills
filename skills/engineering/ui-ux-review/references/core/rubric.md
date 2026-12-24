# Five areas of UI/UX review

Consider each area, then use the questions relevant to the task. The IDs are local review aids. Do not total them or infer a pass from a lack of findings.

## A. Purpose, value and trust

| ID | Question | Evidence to seek |
|---|---|---|
| A1 | Can this person achieve the intended result in context? | Required information, tools and constraints. Check whether a mobile user can obtain the reference needed to change a booking. |
| A2 | Does the experience hold together from entry to follow-up? | Compare the promise on entry, the actual outcome and what a person sees on returning. |
| A3 | Can people make an informed choice and retain control? | Show costs, scope, renewal terms or data use before commitment. Look for ways to decline or revise a choice where appropriate. |
| A4 | Do tone, emphasis and feedback support the intended experience? | Check promises against visible outcomes. Use actual user evidence for claims about confidence, anxiety, preference or delight. |

## B. Information, navigation and language

| ID | Question | Evidence to seek |
|---|---|---|
| B1 | Can people predict where to find something? | Labels, grouping, search terms and destinations aligned with the user's vocabulary. Internal department names may work for trained staff. |
| B2 | Can they tell where they are and resume after moving away? | Current location, next step, back behavior, filters, pagination and scroll position when returning to compare items. |
| B3 | Does the wording describe the object and consequence? | Compare headings, units and button verbs with actual effects. Distinguish reviewing a payment from committing it. |
| B4 | Can they judge alternatives without carrying information in memory? | Show old and new values, differences and decision criteria at the point of choice. Extra steps may help when they separate consequential decisions. |

## C. Action, state and recovery

| ID | Question | Evidence to seek |
|---|---|---|
| C1 | Is the action discoverable and its effect predictable? | Visible cues, mapping of controls to objects, scope of bulk actions and constraints. Can someone tell which records “Select all” includes? |
| C2 | Do familiar actions transfer across contexts? | Compare names, activation, defaults, timing and shortcuts. A batch filter can reasonably require Apply if pending changes are evident. |
| C3 | Can people distinguish acknowledgment, progress and completion? | Inspect initial, pending, empty, failed and successful states as relevant. Check whether the result persists on return. |
| C4 | Can they avoid, cancel or recover from mistakes? | Prevention proportionate to risk, undo, actionable errors, preserved input, retry and protection against duplicate effects. |

## D. Visual design and perception

| ID | Question | Evidence to seek |
|---|---|---|
| D1 | Does visual priority match the decision? | Relative size, placement, contrast, whitespace and motion. Check whether a promotion obscures the final price. |
| D2 | Do proximity, boundaries and alignment communicate relationships? | Label-to-field distance, grouped controls, edges, baselines, columns and numeric alignment. Explicit grouping can resolve ambiguous spacing. |
| D3 | Are equivalent roles recognizable and distinct states distinguishable? | Compare recurring icons, typography, colors, control treatments and selected, disabled or error states across screens. |
| D4 | Can people distinguish characters, scan lines and understand values? | Try long translated labels, mixed scripts, similar identifiers, wrapping, truncation, units and precision. |

## E. Accessibility across the other four areas

| ID | Question | Evidence to seek |
|---|---|---|
| E1 | Can people perceive the information in different conditions? | Text alternatives, captions, color-independent cues, contrast, text resizing and reflow. |
| E2 | Can people reach, activate and leave controls? | Keyboard paths, focus order and visibility, focus return, pointer targets, alternatives to dragging and timing constraints. |
| E3 | Is the interface predictable and understandable? | Instructions, input expectations, language, repeated navigation, consistent identification, errors and correction suggestions. |
| E4 | Can assistive technology determine the meaning and current state? | Programmatic names, roles, values, relationships, expanded states and announcements of status changes. |

## Use the right kind of rule

- **Product intent** — Establish the intended outcome from requirements, a documented design system, a tested contract or a comparable use. Explain a conflict between sources. Recurrence alone cannot establish a rule.
- **Design principles** — Use interaction and presentation principles from ISO 9241-110 and 9241-112, Nielsen's heuristics and similar guidance to explain an observed obstacle. A principle's name alone is insufficient. Look for the specific extra decision, misleading cue or lost context. Avoid universal spacing scales, menu limits or click counts.
- **Testable criteria** — Use the requested accessibility target. Otherwise WCAG 2.2 A and AA can guide spot checks. Cite a criterion only for a supported claim after checking applicability and exceptions. An implementation pattern or preferred shortcut alone cannot establish a failure.
- **User outcomes** — Distinguish completion, effort and satisfaction in context, following ISO 9241-11. A test path can reveal repeated entry. Measuring how many people abandon it requires user evidence.

## Area judgments

Use the narrowest supported wording. Anchor each judgment to checked IDs, conditions and evidence. The strongest supported issue can determine the area's judgment. Keep remaining gaps visible.

- **Needs improvement** — A supported obstacle or a specific presentation or convention difference warrants action. Identify which kind.
- **No issue observed** — A relevant example was checked and the expected result held. Say what works.
- **Insufficient evidence** — A relevant claim could not be checked. Name the missing state, artifact or observation.
- **Out of scope** — The question falls outside the requested scope or does not apply. Give the reason.

If the same event affects two areas, cross-reference one finding. Do not count it twice.
