# salty-vanilla/skills

[日本語](README.ja.md) · [Engineering philosophy](PHILOSOPHY.md) · [MIT](LICENSE)

My engineering judgment, encoded as agent skills.

I use these skills to make design decisions explicit. When two pieces of code look alike, I want to know whether the same policy forces them to change together. When a change is expensive, I want to know how often we actually make it.

## Engineering
Choose a design skill to plan or implement a change, or a review skill to assess existing work.

### [ui-ux-design](skills/engineering/ui-ux-design/SKILL.md)

Design web screens and flows around what someone needs to decide, do and confirm. Look for existing components and layout patterns before creating new ones. Compare alignment, spacing and behavior across screens, including cases where different actions need different feedback.

```sh
npx skills add salty-vanilla/skills --skill ui-ux-design
```

| Goal | Example prompt |
|---|---|
| Design only | Use ui-ux-design to plan an email change form alongside display name settings. Which parts can we reuse if the new address requires confirmation? |
| Compare states | Prototype the search results page at mobile width. Show how someone can recover from no matches and from a failed request. |
| Implement and verify | Align the save buttons with the inputs on both settings pages. Check long labels, validation errors and keyboard navigation. |

For design requests, the agent proposes the experience and how to check it. For implementation requests, it makes the change and reports what it verified. Use `ui-ux-design` on its own or with `software-design` for technical decisions and `show-me` for visual explanations.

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
