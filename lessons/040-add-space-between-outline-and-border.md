| [Previous: Combine Outline Settings with Shorthand](039-combine-outline-settings-with-shorthand.md) | [Next: Style Text with CSS](041-style-text-with-css.md) |
| --- | ---: |

# 040 - Add Space Between an Outline and Its Border

**Course section:** CSS outlines  
**Prerequisites:** Chapters 036 to 039 - Outline behavior, dimensions, and shorthand  
**Core idea:** `outline-offset` moves an outline away from or toward the element's border edge.

---

## Move an outline outward

Positive offset values create a gap between the border edge and outline:

```css
button:focus-visible {
    outline: 3px solid #1b65a8;
    outline-offset: 3px;
}
```

The gap can make a focus ring easier to distinguish from the component's border. The offset does not take up layout space, so neighboring content does not move.

## Move an outline inward

Negative values move the outline toward the element's border and can make it overlap the element:

```css
.compact-focus:focus-visible {
    outline: 2px solid #1b65a8;
    outline-offset: -2px;
}
```

This may suit a tightly constrained control, but check that the outline does not obscure the control or its content.

## Offset and surrounding space

A positive offset increases the visible footprint around a focused element. It still does not reserve space, and it may overlap other content or be clipped by an ancestor. Keep enough room around interactive controls and test focus at different zoom levels.

## Offset does not change the border

`outline-offset` affects only the outline. It does not add margin, padding, or border width. Use margin or layout gap when neighboring elements need actual reserved separation.

## Practice exercises

1. Add a 3px positive outline offset to a focused button.
2. Explain how positive offset affects the visible gap.
3. Add a negative offset and inspect which area it overlaps.
4. Compare a 0px and 4px offset.
5. Explain why offset does not push neighboring elements away.
6. Use margin to reserve space where outline offset would not be sufficient.
7. Check whether a parent clips an offset outline.
8. Add an offset to a keyboard focus ring.
9. Explain how offset differs from border width.
10. Test a focus ring near the edge of a scrollable container.
11. Use an offset that separates the ring from a button border.
12. Inspect the layout before and after changing offset.
13. Create a negative offset that does not obscure text.
14. Choose an offset for a compact form field.
15. Compare outline offset with padding inside a control.
16. Test the focus ring at 200% zoom.
17. Explain how positive offset changes the visual footprint without changing box size.
18. Fix a clipped focus outline by changing container spacing or overflow.
19. Apply different offsets to two control sizes.
20. Write a short note explaining why your focus ring uses its chosen offset.

## Coding challenges

### Challenge 1 - Separate focus ring

Create a bordered button and add a focus outline with a positive offset. Make the gap and ring clearly visible without changing its layout position.

### Challenge 2 - Compact control

Build a small icon control with a negative outline offset. Check that the focus indicator remains visible and does not cover its icon.

### Challenge 3 - Clipping investigation

Place a focused link near the edge of an overflow-hidden panel. Observe the clipped outline, then adjust the layout so keyboard focus remains visible.

### Challenge 4 - Ring spacing system

Create focus styles for buttons, inputs, and links with intentional offsets. Keep ring distance consistent or explain why one component differs.

### Challenge 5 - Box versus visible footprint

Create an element with a border and outline. Measure its layout box, then vary outline width and offset to show that the visible footprint changes without reserving layout space.

## Quick review

- Positive `outline-offset` moves the outline outward and creates a gap.
- Negative values move the outline inward and can overlap the element.
- Offset changes the visible footprint, not the layout box.
- Use margin or layout spacing when actual room between elements is needed.

| [Previous: Combine Outline Settings with Shorthand](039-combine-outline-settings-with-shorthand.md) | [Next: Style Text with CSS](041-style-text-with-css.md) |
| --- | ---: |
## References

- [outline-offset](https://developer.mozilla.org/en-US/docs/Web/CSS/outline-offset)
