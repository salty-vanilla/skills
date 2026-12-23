---
name: maintainability-review
description: >-
  Review maintainability, design debt, refactoring opportunities and testability
  in a diff, codebase or handover. Assess five ISO/IEC 25010 maintainability
  subcharacteristics at Quick, Standard or Comprehensive depth. Report extra
  work, confidence and when to invest. Includes React, Go APIs, Python AI
  workflows, Astro SSG, Laravel and Filament CMS, and AWS CDK in TypeScript
  or Go. Skip ordinary debugging or implementation requests alone.
license: MIT
---

# Maintainability review

Follow a developer new to the code as they understand a requirement, locate the implementation, change it and verify the result. Identify extra work caused by design even when behavior is correct. No bug proof is required.

Use ISO/IEC 25010 as a framework. Ratings and investment advice are practical judgments with no official score or certification status.

Inspect code, configuration and tests read-only. Reply in the requester's language in the conversation. Do not edit files, add dependencies, post externally or call live services. Default to static inspection. Even when asked to run tests, limit execution to side-effect-free checks. Never quote secrets or real data.

## 1. Establish purpose and scope

Honor the requested mode, target and baseline. Otherwise choose in the order below and read the applicable guide. Separate purpose from scope. For “take over this PR,” use Handover as the purpose and Diff to establish the comparison.

- [Handover](references/review-modes/handover.md) — Transfer of ownership, a new maintainer or onboarding to an existing system.
- [Diff](references/review-modes/diff.md) — PR, commit, change or branch comparison. Default here for an unspecified target with work in progress.
- [Codebase](references/review-modes/codebase.md) — Current design, directory, file, feature or whole system. Default to the current project without a target or pending changes.

## 2. Choose depth independently

Honor explicit choices such as “Mode: Codebase” and “Depth: Comprehensive” or their natural-language equivalents. Every mode supports every depth. Read one depth guide.

- [Quick](references/review-depths/quick.md) — A light check focused on directly relevant changes.
- [Standard](references/review-depths/standard.md) — Default. Compare representative paths.
- [Comprehensive](references/review-depths/comprehensive.md) — For a comprehensive or cross-module review, inventory scope first, investigate priorities, cross-check boundaries and return a coverage table.

“Whole project” sets scope. “Brief answer” sets output length. Neither alone changes depth. Retain requested targets, evidence thresholds and all five subcharacteristics at every depth.

## 3. Select references

Resolve links relative to this file. Read the shared [rubric](references/core/rubric.md), [design principles](references/core/design-principles.md), [testability](references/core/testing.md), [confidence](references/core/confidence.md), [investment](references/core/investment.md) and [business impact](references/core/business-impact.md) guides. Check the project's AGENTS.md, architecture decisions, glossary, design documents and tests for local intent and constraints.

Add only applicable language, framework and application guides for each path. Confirm actual use through nearby configuration, lockfiles, imports, entry points and implementation. Dependencies or extensions alone can mislead. Select per feature or package in mixed systems. Use shared criteria for other stacks. Avoid definitive API claims when versions are unknown.

| Category | Guides and clues |
|---|---|
| Language | [TypeScript](references/languages/typescript.md) ts/tsx or typed scripts, [Go](references/languages/go.md) go.mod and Go files, [Python](references/languages/python.md) pyproject and Python files, [PHP](references/languages/php.md) Composer and PHP files |
| Framework | [React](references/frameworks/react.md) rendering and hooks, [Astro](references/frameworks/astro.md) astro.config or .astro, [Laravel](references/frameworks/laravel.md) routing and Eloquent, [Filament](references/frameworks/filament.md) panels, resources and actions, [AWS CDK](references/frameworks/aws-cdk.md) apps, stacks and constructs |
| Application | [Frontend](references/applications/frontend.md) interactive UI, [HTTP API](references/applications/http-api.md) public HTTP contracts, [AI workflow](references/applications/ai-workflow.md) models and tools, [SSG](references/applications/ssg.md) static generation, [CMS](references/applications/cms.md) editing, publishing and delivery |

- Apply Astro and React to their respective parts of an interactive static page. Skip SSG assumptions on SSR-only paths.
- Combine AI workflow and HTTP API for Python inference exposed over HTTP. Skip server conventions for Go CLIs or plain API clients.
- Combine PHP, Laravel, Filament and CMS for article management. An admin panel alone does not establish a CMS.
- Pair CDK with its implementation language. Separate infrastructure from deployed application paths. Go CDK need not imply HTTP API, nor TypeScript CDK frontend.

## 4. Trace maintenance work at the chosen depth

1. Follow the entry through business decisions, transformations and effects to observable outcomes. Identify who owns knowledge and which consumers know internal details. Search callers and tests alongside definitions.
2. Ground change scenarios in implementation, requirements or history. Label assumptions. If only speculative extensions come to mind, trace an existing rule or verification of a boundary value.
3. For each scenario trace **what to read → what to edit → decisions to synchronize → how omissions surface → tests to check**. Exclude generated outputs and mere references from manual edits. Separate observations from inference. For identity, aggregation or conversion, test both distinct data with identical displays and unchanged data with different displays using the design guide.
4. Compare keeping the design, deleting or simplifying it and moving responsibility. Preserve specified behavior and public contracts. Choose the smallest option reducing total work including consumers and tests. Drop unclear benefits.
5. Group by cause, seek counterevidence and assign confidence. Only High and Medium qualify as formal findings. Separate Low as questions. Assess burden, frequency and improvement cost independently before recommending investment.
6. Independently substantiate any current business impact encountered. Do not reuse maintainability confidence or investment decisions. Exclude behavior violating the specification from preservation goals.

## 5. Report

**Every depth** — Put supported current defects under **Business impact** near the conclusion, even without maintainability findings. Give conditions, expected and actual outcomes, evidence, priority correction and verification example. Distinguish unexecuted checks from unknown production impact. Move unresolved concerns to questions.

**Quick** — Use the short Quick format and stop. Evaluate all five dimensions and investment internally. Omit tables by default. This overrides detailed mode output.

**Standard and Comprehensive** — Use the sections below.

1. **Scope and conclusion** — Briefly give mode, depth, technologies and applications, baseline, inspected scope, main change scenarios and conclusion. Always include a coverage table for Comprehensive.
2. **Findings and investment** — With formal findings, return this summary and matching details by ID. No minimum count. With none, say “No maintainability findings in the reviewed scope” and omit the empty investment table.

   | ID and primary subcharacteristic | Burden | Frequency | Improvement cost | Confidence | Recommendation |
   |---|---|---|---|---|---|
   | M-01 · Name | High/Medium/Low | High/Medium/Low/Unknown | High/Medium/Low/Unknown | High/Medium | Fix Now/Plan/Opportunistic/Accept/Investigate |

   - **M-01 [New, Worsened or Current]** — Title describing task and extra work. Justify every rating briefly in the table or details.
   - **Evidence and confidence** — Give file, line and symbol, supported by callers or requirements. Use symbols if lines are unavailable. Separate facts and assumptions.
   - **Scenario and burden** — What to read, align by hand and verify. Cite known history or plans.
   - **Improvement and investment** — Smallest behavior-preserving option, work saved, costs including migration and verification, trade-offs and reasons for action and timing. Keeping the current design is valid.

3. **Five ratings** — Give five rows with columns Subcharacteristic | Rating | Evidence or finding ID. Use Good, Room for improvement, Needs improvement or Insufficient evidence. Identify concrete strengths. Leave unchecked areas unrated using Insufficient evidence. Reflect established burdens even when the recommendation is Accept.
4. **Open questions** — Separate Low items using Low | Observation | Unverified assumption | Where to check and how the answer changes the decision. Avoid duplicating handover questions.
5. **First action and limits** — Recommend a first action using priorities, dependencies, benefit and cost. Sequence defect fixes separately from structural improvements. Say when evidence favors waiting. Note unexamined areas and verification limits. Never claim unrun tests passed.

Include mode and depth additions. Cross-reference IDs to avoid repetition. Keep maintainability distinct from functional suitability, reliability and performance.
