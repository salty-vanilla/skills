# Layout that communicates relationships

## Choose the hierarchy

Start with the decision and the information needed to make it. Plan what should be noticed first, read together and found again. Use type, position, whitespace and contrast to express that order. Limit competing emphasis and motion. Keep consequences such as a renewal price visible near the action. Preserve meaning when motion is reduced or color is unavailable.

Provide text alternatives that convey the purpose of meaningful images. Keep decorative images out of the reading order. For media, account for captions and essential information available only in sound or visuals.

Choose a reference for each relationship. Use a field's inline start for an action row, a baseline for related text, an intentional optical center for an icon or comparable digits and units for a column of amounts. Account for writing direction and nesting.

## Set spacing by role

Identify the gaps within a field, between fields and between sections. Trace them to the existing layout component and tokens. Consider control padding, margins, line height, grid or flex gaps and conditional wrappers together. Check the hint and error against their own field and the next one. A border, heading or explicit label can clarify grouping even when distances are similar.

Avoid a universal grid, pixel tolerance or rule that every control must have the same height. Keep intentional density differences when the relationship and operability survive.

## Measure the relevant edges

1. Pick comparable screens or states. Match viewport, zoom, font, language, content, theme and density. Wait for fonts and asynchronous layout to settle unless that shift is the question.
2. Measure starts relative to the same container or corresponding containers. Compare vertical gaps from the bottom edge of one box to the top edge of the next. A box edge alone cannot establish a text baseline.
3. Trace a discrepancy through applied styles, parent layout, variants, transforms and local overrides. Check for fractional rounding, optical corrections or deliberate nesting. Correct the owner of the difference.
4. Recheck the changed and unchanged cases. Include the state most likely to break the relationship.

**Example** — Two settings forms align their input and action starts. Adding 16 CSS px of inline padding to one action wrapper moves only its button. Compare the difference between the button and input starts in each form. If the wrapper causes the unintended offset, correct that wrapper and keep the shared button unchanged. The example values have no force outside these forms.

## Stress the content

Try a narrow view, enlarged text, a long translation, mixed scripts, a similar identifier or an inserted error as relevant. Check the page and individual controls for clipping, overlap, obscured focus and lost context. Keep the distinguishing part of a value available. Do not hide a decisive digit behind an ellipsis without an accessible way to retrieve it.

Inspect the longest action label in each state, including after an error or a pending request. A control can fit the viewport while its final character wraps onto a line by itself. Try a shorter verb phrase or more usable width while keeping the consequence explicit. Allow meaningful wrapping when it preserves clarity.

Protect reading order, headings, labels and units when columns stack. Keep signs and decimal precision visible when they affect a choice. If understanding requires two dimensions, preserve the necessary relationships and provide a usable way to navigate the region. Distinguish text contrast from non-text cues, the visible icon from its interactive target and image dimensions from CSS pixels.
