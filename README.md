# salty-vanilla/skills

[日本語](README.ja.md) · [Engineering philosophy](PHILOSOPHY.md) · [MIT](LICENSE)

My engineering judgment, encoded as agent skills.

I use these skills to make design decisions explicit. When two pieces of code look alike, I want to know whether the same policy forces them to change together. When a change is expensive, I want to know how often we actually make it.

## Engineering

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
