# React

- Locate state owners, descendants, update events, URLs and caches. For separately stored values derivable from props or state, count synchronization points when conditions change. Distinguish drafts and committed snapshots.
- Identify the external target of each Effect. For input → Effect → state update → another Effect, consider render-time calculation or event handling to reduce intermediate state. Preserve necessary external synchronization.
- Compare responsibilities hidden by components, custom hooks, contexts and providers with assumptions callers retain. Identify forbidden combinations of boolean props callers must remember.
- Check referential identity contracts before removing useMemo or useCallback. Rendering speed alone is insufficient. Trace providers and mocks required for UI tests to their dependencies.
