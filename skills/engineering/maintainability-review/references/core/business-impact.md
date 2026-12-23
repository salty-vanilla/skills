# Business impact encountered during review

Stay within the maintainability review. At every depth, handle reachable omissions, incorrect grouping or decisions, blocked operations and similar current outcomes independently of structural investment. In Diff, label each as new, worsened or related and pre-existing.

## Establish evidence

1. Match a source for the expected behavior to a reachable entry point, valid example input, relevant branch and observable result. Check upstream constraints, intentional aggregation and downstream corrections. Distinguish hidden data from loss of stored data.
2. Use **Verified by execution** only with an authorized check or supplied reproduction record. Cite it. Use **Static evidence** when the specification and reachable input establish the outcome. Avoid inferring execution, production occurrence or affected user counts.
3. If requirements, reachability or current data constraints could change the conclusion, list only the necessary checks under **Business impact questions**. Distinguish inputs accepted today from cases requiring future code or fixed configuration changes. Keep the latter as maintenance scenarios. Drop disproved candidates.

## Report and respond

- Put **Business impact** near the conclusion, even with zero maintainability findings. Include operation, conditions, expected and actual outcomes, evidence and method, extent, recommended response and rationale. Cross-reference the relevant M-ID if available.
- Prioritize the smallest corrective fix and regression check when an omission or decision changes current outcomes. Explain urgency using known disruption, reach, recovery and workarounds. Never downgrade it based on maintenance burden, frequency or refactoring priority.
- Separate restoring the correct result from optional structural improvements. Describe a shared fix once. Avoid inventing extra work. Accept and Opportunistic cannot justify leaving the defect. Business severity alone cannot determine a maintainability rating or confidence.
- Give test cases for the correct outcome and unchanged contracts. Omit this section if there is no impact. In Quick, summarize in one or two sentences.
