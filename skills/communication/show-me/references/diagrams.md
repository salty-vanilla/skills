# Diagrams a reader can trace

## Match the relationship

Use the reader's requested notation when possible. For an editable diagram in Markdown, consider Mermaid. For a simple path or an unsupported renderer, use text.

| Question | Useful view | What must remain visible |
|---|---|---|
| Where does this belong? | Shallow file or component tree | Responsibility, module boundaries and the owner of relevant state |
| What does this depend on? | Directed relationship diagram | Shared targets, cycles and the meaning of each arrow |
| What runs next? | Call tree for a single call path, sequence diagram for multiple participants | Trigger, returns, failure paths and ordering constraints |
| Which branch applies? | Flowchart or pseudocode | Guards and early exits. Use a table to look up outcomes across many cases |
| Which transitions are legal? | State diagram | Trigger, guard and destination |
| How are records related? | Entity relationship diagram | Known cardinalities and optional relationships |

For dense connections, use a matrix to check membership or isolate one route to trace it. A tree can conceal shared ownership.

## Make each connection accountable

Give each view one question and one level of detail. Say whether the subject is observed, proposed or illustrative. Use stable names. When expanding a node, identify it by its name in the parent view.

Choose one meaning for arrow direction. Use verbs that identify what moves or what the caller requests. Keep enough unchanged context to locate an added, removed or rerouted connection. Label changes in words as well as color.

In a timeline, distinguish alternatives, optional actions, parallel work and early termination. Unknown order does not establish concurrency. If the source only says two actions follow a save, show their shared prerequisite and state that their relative order is unspecified.

## Example of a proposed dependency view

New quotes and unquoted orders use the current rule. A guaranteed order reads the recorded fee and checks the issue history if that fee is missing.

```mermaid
flowchart LR
    accTitle: How each path obtains a shipping decision
    accDescr: New quotes and unquoted orders use a common rule. Guaranteed orders rely on the recorded fee or issue history.
    Q["New quote"] -->|Pass amount and region| P["Eligibility rule"]
    O["Order without quote"] -->|Pass amount and region| P
    G["Guaranteed order"] -->|Read agreed fee| R["Quote record"]
    G -->|Check if fee is missing| H["Issue history"]
```

The arrows show dependencies. The guarantee prevents recalculation at today's rates. If the fee cannot be recovered, hold the decision for confirmation.

## Check the delivered view

Trace the main path and an exception against the source. Verify labels, direction and scope. With a local renderer, inspect the result at the intended size for overlaps, tiny text, crossings and clipped labels. Keep key information accessible in text.

Distinguish source inspection, successful rendering, visual inspection and factual checks. Say which material checks remain open. When a diagram wraps badly, describe the main path vertically with exceptions at each fork. Keep private inputs local unless external sharing is authorized.
