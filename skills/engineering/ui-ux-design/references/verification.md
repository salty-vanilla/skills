# Check the promise against the result

## Choose evidence before making the change

For a design, state the conditions, action, expected observation and way to check it. In implementation, use that same case. Derive expectations from requirements, a comparable pattern or an agreed example. If a test conflicts with the new behavior, establish which guarantee it protects.

Scale checks to the change. A spacing correction may need only matched views and an unaffected peer. For a shared component identify consumers, a typical use and a variant that could break. For a consequential flow follow the normal path, a meaningful interruption and the result after returning. Include an alternative input method where relevant.

| Claim | Direct check | Limit |
|---|---|---|
| Reuse or behavior in code | Follow actual imports, variants, defaults, parent styles, state owners, events and tests | A declaration can be overridden. A test definition alone does not establish a pass |
| Appearance | Inspect the rendered state under comparable conditions. Check geometry and effective styles where available | A screenshot shows visible relationships. It cannot identify a component, CSS cause, hit area or focus order by itself |
| Action and recovery | Exercise the permitted task with representative data, or follow a supplied recording | Distinguish a simulated service, a recorded path and an actual integration. State what you personally tried |
| Accessibility | Combine relevant source, rendering, accessibility tree, keyboard, pointer and assistive technology checks | Tree inspection cannot establish actual spoken output. Automated checks or a sampled path cannot certify conformance |
| Human outcomes | Use observed research for the stated population, task and conditions | A successful agent walkthrough cannot establish understanding, satisfaction or a completion rate |

## Test without unintended effects

Use authorized, isolated previews, fixtures or mocks. Check for autosave, live messages, uploads, payment or deletion before entering data or acting. Stop before a real commitment outside the request. Continue with available evidence. Keep private content out of external tools and examples.

For time-sensitive behavior, vary delay, order, rejection and lost responses as applicable. Try a repeated activation and check effects as well as button state. Reopen within the supported persistence boundary. For a local simulation that resets on reload, describe the simulated return accurately.

## Accessibility spot checks

Follow the project's target. Otherwise use relevant WCAG 2.2 A and AA criteria for spot checks. Confirm applicability, measurement and exceptions before claiming failure.

- Compare identification of repeated functions across related pages (3.2.4). Context can justify different labels that preserve recognition.
- For vertically scrolling content, test reflow at a width equivalent to 320 CSS px (1.4.10). Consider exceptions for parts requiring a two-dimensional layout.
- Measure the effective pointer target (2.5.8), ordinarily at least 24 by 24 CSS px. Check exceptions such as sufficient spacing, an equivalent control or an inline target.
- For relevant status messages, check that assistive technology can obtain the update without receiving focus (4.1.3). Distinguish a change of context.

## Challenge a working screen

Keep the viewport, content and state stable. Identify the information needed first, then inspect one affected unit with realistic content. For a divider, compare the gaps to the nearest content on both sides and to a similar boundary. Check whether padding, line height and container gaps add up on just one side. Weigh the result against grouping and density. Equal gaps are useful for equal groups, while a heading may belong closer to what follows.

For competing text, badges, icons and controls, consider a quieter version or one without the element. What would someone miss on direct entry, after clearing a selection or with the controls hidden? Check whether a cue implies urgency, a status or an action that the data cannot support. Keep distinctions needed for orientation, safety or nonvisual use. If a requirement seems redundant, surface the tradeoff before dropping it.

## Close the loop

Revisit the assumption behind a mismatch. After a fix, render or exercise the same case again and check for a nearby regression. More space inside a row may push the last action out of reach. Compare any shared change with an unaffected variant. Report the outcome and evidence in the requester's language. For a material gap, say exactly which state or condition is unverified and what would settle it. Preserve traceable locations for a requested review. Avoid turning every task into an audit or scoring the interface.
