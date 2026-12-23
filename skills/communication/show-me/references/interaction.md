# Layout and interaction

Use a sentence for a single prediction, a table for a few cases or an annotated screenshot for a fixed layout. Use HTML when requested, when the reader needs to try different inputs repeatedly or when resizing reveals how the layout behaves.

## Compare the same conditions

Match viewport, zoom, content and UI state. Align screenshots on a common reference and mark the relevant edges or gaps. Distinguish measured geometry from estimates. Check the source to establish component reuse and inspect the rendered layout to confirm alignment. Label mockups and suspected causes explicitly.

For example, two forms can share the same left-aligned Save button. Line up the forms' left edges and change only the second form's left padding from 8px to 24px. Its button moves 16px right. Confirm the actual offset and applied padding before attributing a real difference to this cause.

## Let the reader test a claim

- Prefer a self-contained local HTML file. Give the answer and any decisive exception in the accompanying message.
- Start on the case the reader asked about. Show its result and reason before any interaction. Keep a meaningful static example available with JavaScript disabled.
- Label the variable, its units and current value. Keep the baseline visible. Show the changed result beside it, explain why it changed and identify what stayed fixed. Provide a way back.
- Use labeled native controls with visible keyboard focus. Preserve focus during updates and announce changed results to assistive technology. Convey differences in words as well as color.

## Check the result

When possible, try the initial case, a boundary, an exception and reset using the keyboard. Inspect wide and narrow views for clipped cells, overlapping labels and controls that obscure results. Check individual elements even when the page fits. Report material gaps in verification. A working demo alone cannot establish reader comprehension.
