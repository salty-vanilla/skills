# Visual — compare like conditions

Identify the view, viewport or image dimensions if known, content, locale, state and relevant breakpoint. Distinguish supplied images from live rendering. Compare after fonts and asynchronous content settle unless the transition itself is the issue.

## Inspect at two scales

1. **Whole view** — Locate the next decision. Compare its prominence with competing headings, fills, borders, bold text and warnings. Check how much can be scanned together. Mentally remove a repeated cue. Does that lose a distinction, an accessible equivalent or a way to recover? Redundancy can be useful.
2. **Inside a representative unit** — Inspect a changed or dense row, card or field group. Compare the gap from the preceding content to a divider and from the divider to the following content, then compare a similar boundary. Check within-group versus between-group spacing, columns, baselines, icons, digits and units. Account for nesting, labels, direction and optical corrections.

Compare the same state across available views and distinct states within a view. Include long text or smaller widths when relevant. Look for clipping, overlap and lost context. A personal preference for lighter styling or equal gaps alone warrants no finding.

## Measure only what the evidence supports

For rendered UI, record the conditions and measured elements. Use bounding rectangles relative to the same container and check the applied styles. A horizontal offset can come from a wrapper even when both controls use the same component. For vertical gaps compare the bottom edge of one box with the top edge of the next. Account for transforms, rounding and content differences before calling a discrepancy. Avoid a universal tolerance or grid.

A resized image can show a relationship without establishing CSS pixels, hit regions, focus order or source code. Use relative descriptions or explicitly labeled image pixels. For example, a hint nearer the next field can suggest ambiguous ownership. If a shared border and field-specific wording resolve it, keep the grouping.

## Accessibility spot checks

When the target and measurements permit, check WCAG 2.2 criteria and their exceptions.

- **1.4.3 Contrast** — Ordinarily 4.5 to 1 for normal text and 3 to 1 for large text. Check text size, weight and exceptions such as inactive controls.
- **1.4.10 Reflow** — For vertically scrolling content at 320 CSS px wide, check for lost content or functionality and the need to scroll in both dimensions. Some parts may require two-dimensional layout.
- **2.5.8 Target size** — Ordinarily 24 by 24 CSS px for pointer input. Measure the interactive area, which can extend beyond the visible icon. Consider spacing, equivalent controls, inline targets and other exceptions.

If foreground, background, scale or exceptions are uncertain, record the check needed.

For repeated navigation compare relative order (3.2.3). Check whether repeated controls with the same function are consistently identifiable (3.2.4). Context can justify differences in wording and position.
