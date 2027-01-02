# salty-vanilla/skills

[日本語](README.ja.md) · [Engineering philosophy](PHILOSOPHY.md) · [MIT](LICENSE)

My engineering judgment, encoded as agent skills.

I use these skills to make design decisions explicit. When two pieces of code look alike, I want to know whether the same policy forces them to change together. When a change is expensive, I want to know how often we actually make it.

Install a skill with the [skills CLI](https://github.com/vercel-labs/skills) from your project directory.

## Communication

### [show-me](skills/communication/show-me/SKILL.md)

Explain a decision, change or behavior in the reader's language. A short answer can settle a question. When the reader needs to compare cases, trace a path or verify a claim, the skill can use a table, a focused diff, a diagram or an interactive example.

```sh
npx skills add salty-vanilla/skills --skill show-me
```

| Goal | Example prompt |
|---|---|
| Understand a change | Use show-me on this diff. The form's limit check disappeared. Where can I verify that the limit still applies? |
| Trace a decision | Show me in Mermaid which orders use today's shipping rule and which use the quoted fee. |
| Try another explanation | I lost the thread in the diagram. Walk through one order and show what changes when the quote is missing. |

For a design or review you already have, use `show-me` to explain the reasoning and point to the evidence. It preserves open questions and verification gaps.

### [ops-notifications](skills/communication/ops-notifications/SKILL.md)

Write or review an operational email or chat message so the reader can tell what changed, how much was observed and whether a known response is due. The skill keeps missing data separate from zero and a smaller count separate from resolved items. If the current message already supports the decision, it recommends leaving it alone.

```sh
npx skills add salty-vanilla/skills --skill ops-notifications
```

| Goal | Example prompt |
|---|---|
| Write a report | Use ops-notifications to write the daily email. Yesterday we saw three findings across ten accounts. Two accounts timed out today and the other eight had none. |
| Check an alert | Does this alarm event support the phrase “five consecutive minutes”? Review the wording only. |
| Design a template | Show how the backup summary reads when no jobs failed, one failed or the results could not be collected. |

Use `ops-notifications` for the message a recipient will receive. Use `show-me` to explain how the monitoring rule works.

### [technical-procedures](skills/communication/technical-procedures/SKILL.md)

Write or review instructions that help operators verify the outcome or stop and hand off. Use a short how-to for a lookup, a runbook for a known operation or a playbook to choose the next investigation.

```sh
npx skills add salty-vanilla/skills --skill technical-procedures
```

| Goal | Example prompt |
|---|---|
| Write | Document how to check deployment completion after the API accepts the request. |
| Review | Review this retry procedure. Can a responder resume safely after losing the response? |
| Hand off | Write a playbook for a read-only operator. What should the deployment team receive? |

Use `ops-notifications` for the alert and `technical-procedures` for the work that follows.

## Engineering
Choose a design skill to plan or implement a change, or a review skill to assess existing work.

### [ui-ux-design](skills/engineering/ui-ux-design/SKILL.md)

Design web screens and flows around what someone needs to decide, do and confirm. Find where the same information already appears and reuse what fits. Before presenting a working change, inspect the whole view and a changed component, reconsider unnecessary elements and recheck fixes under the same conditions.

```sh
npx skills add salty-vanilla/skills --skill ui-ux-design
```

| Goal | Example prompt |
|---|---|
| Design only | Use ui-ux-design to plan an email change form alongside display name settings. Which parts can we reuse if the new address requires confirmation? |
| Compare states | Prototype the search results page at mobile width. Show how someone can recover from no matches and from a failed request. |
| Implement and verify | Align the save buttons with the inputs on both settings pages. Check long labels, validation errors and keyboard navigation. |

For design requests, the agent proposes the experience and how to check it. For implementation requests, it makes the change and reports what it verified. Use `ui-ux-design` on its own or with `software-design` for technical decisions and `show-me` for visual explanations.

### [software-design](skills/engineering/software-design/SKILL.md)

Decide where a rule belongs, what callers can rely on and how to verify a change. Trace the same data or action across features to find existing implementations, including decisions inside callers. When principles conflict, compare the work and risks for the same callers. Keep independent rules separate even when their current values match.

When reuse outside the request could prevent missed updates or save repeated work, the agent briefly suggests what to share and why. It offers the idea once and continues the requested work without expanding the change or waiting for a decision.

```sh
npx skills add salty-vanilla/skills --skill software-design
```

| Goal | Example prompt |
|---|---|
| Design only | Use software-design to decide what quote and checkout can share. We guarantee quoted shipping fees for 30 days. Leave the code unchanged. |
| Add a feature | Show the number of available seats on the public event page. Viewing the page must never book a seat or send a confirmation. |
| Implement and verify | Change renewal notices from 30 to 14 days in advance. Keep quote validity unchanged and test both rules. |
| Compare options | Use software-design and show-me to compare a coordinated API upgrade with a phased migration. Show which clients work at each stage. |

For consequential changes, the agent shows the design before editing and revisits it if new evidence changes the decision. The skill works on its own. It can build on examples found by `ui-ux-design` and use `show-me` to explain alternatives and trace behavior.

### [maintainability-review](skills/engineering/maintainability-review/SKILL.md)

Follow a new maintainer from reading a requirement to verifying a change. The review identifies extra work, weighs whether to invest in removing it and reports current business impact separately. It can recommend keeping the design.

```sh
npx skills add salty-vanilla/skills --skill maintainability-review
```

Ask your agent in your preferred language. The review is read-only and uses static inspection by default.

| Goal | Example prompt |
|---|---|
| Diff · Quick | Review the current diff for maintainability. Give me a quick check of what became harder to test. |
| Codebase · Standard | Use maintainability-review on the pricing module. Where would changing a discount rule require coordinated edits? |
| Handover · Comprehensive | I'm taking over publishing. Do a comprehensive maintainability review. Map every update path and show what remains unverified. |

Choose mode and depth independently. Standard is the default. See the [investment guide](skills/engineering/maintainability-review/references/core/investment.md) for how the review weighs a local fix against a migration.

### [ui-ux-review](skills/engineering/ui-ux-review/SKILL.md)

Follow a user from entry to the result and the next destination. Compare how screens present the same state and inspect spacing inside components. The review separates obstacles to the task from visual differences whose impact is unclear. It recommends the smallest useful change and a way to verify it, or explains why to keep the current design.

```sh
npx skills add salty-vanilla/skills --skill ui-ux-review
```

The review is read-only. You can start with code, a screenshot, a recording or a screen the agent can safely explore. The review reports what it verified and what remains untested.

| Goal | Example prompt |
|---|---|
| Diff · Quick | Do a quick UI/UX review of this diff. Can users still tell a failed search from a search with no results? |
| Codebase · Standard | Use ui-ux-review to compare these two settings screenshots. Check field alignment and the spacing between labels, inputs and hints. |
| Flow · Comprehensive | Review the booking change flow comprehensively in the test environment. Can a keyboard user recover from an error and verify the new date? |

Standard is the default. The [review rubric](skills/engineering/ui-ux-review/references/core/rubric.md) covers user goals, information architecture, interaction, visual design and accessibility.

Use `ui-ux-review` to check whether users can tell when each form saves their changes. Use `maintainability-review` to decide whether sharing the save logic would make future changes easier.
