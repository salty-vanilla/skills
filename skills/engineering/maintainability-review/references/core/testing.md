# Testability and verification boundaries

Reconstruct a check for one business condition from real tests or a public API. Identify setup, dependencies on time, randomness, databases or networks, and how to observe the result. Look for existing helpers and substitution points.

If checking a rule alone requires an external environment, consider passing in acquired values and returning the decision. Show what setup separating decisions from I/O would remove. Keep integration tests for connectivity and persistence.

Check whether mocks pin internal call order and force rewrites after behavior-preserving refactors. Order matters when it is contractual. Counts and coverage alone cannot establish testability.

## Make verification effort concrete

- Reconstruct setup, action and observation from a test. Without one, infer steps from a public boundary and mark them unexecuted.
- Vary one relevant value. Must unrelated fixtures, global settings or mock internals change too? Identify shared state and order dependencies.
- Are inputs and expected values independently grounded in the specification? Explain which contract changes a copied production formula or oversized snapshot could hide.
- Go beyond suggesting more tests. Identify an existing boundary, controllable inputs and observable results. Avoid exposing internals for testing or wrapping every dependency.

For example, if checking a discount date requires setting the OS clock and preparing a database, consider passing the date and contract from the existing retrieval path. Retain that path in tests of date retrieval itself.
