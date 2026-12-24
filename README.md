# salty-vanilla/skills

[日本語](README.ja.md) · [Engineering philosophy](PHILOSOPHY.md) · [MIT](LICENSE)

My engineering judgment, encoded as agent skills.

I use these skills to make design decisions explicit. When two pieces of code look alike, I want to know whether the same policy forces them to change together. When a change is expensive, I want to know how often we actually make it.

## Engineering

### [software-design](skills/engineering/software-design/SKILL.md)

Decide where a rule belongs, what callers can rely on and how to verify a change. When principles conflict, compare the work and risks for the same callers. Keep the current structure when it fits.

```sh
npx skills add salty-vanilla/skills --skill software-design
```

| Goal | Example prompt |
|---|---|
| Design only | Use software-design to decide what quote and checkout can share. We guarantee quoted shipping fees for 30 days. Leave the code unchanged. |
| Implement and verify | Change renewal notices from 30 to 14 days in advance. Keep quote validity unchanged and test both rules. |
| Compare options | Use software-design and show-me to compare a coordinated API upgrade with a phased migration. Show which clients work at each stage. |

For consequential changes, the agent shows the design before editing and revisits it if new evidence changes the decision. The optional `show-me` skill helps explain alternatives and trace behavior. You can use `software-design` on its own.

### [maintainability-review](skills/engineering/maintainability-review/SKILL.md)

Follow a new maintainer from reading a requirement to verifying a change. The review identifies extra work, weighs whether to invest in removing it and reports current business impact separately. It can recommend keeping the design.

Install with the [skills CLI](https://github.com/vercel-labs/skills) from your project directory.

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
