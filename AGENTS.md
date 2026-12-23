# Maintaining this repository

Read [the design principles](PHILOSOPHY.md) when authoring skills.

- Place each independent skill in skills/<category>/<name>/ with a unique lowercase kebab-case name matching its SKILL.md frontmatter. Follow the [Agent Skills specification](https://agentskills.io/specification).
- Write instructions in English. Specify one outcome, when to use the skill and when to skip it. Keep optional agent metadata separate from the portable workflow.
- Keep runtime references local to the skill. Link specialized guidance from the entry point and say when to load it. Avoid mandatory dependencies on sibling skills or repository documents.
- Preserve decision thresholds, counterexamples, uncertainty and the user's control over actions. Check examples where the best answer is to leave things alone.
- Update both README files together. Check local links, metadata and CLI discovery with `npx skills add . --list`. Use Git history to track changes.
