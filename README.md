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

### [ui-ux-review](skills/engineering/ui-ux-review/SKILL.md)

Follow a user from choosing an action to confirming the result. The review separates obstacles to the task from visual differences whose impact is unclear. It recommends the smallest useful change and a way to verify it, or explains why to keep the current design.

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
