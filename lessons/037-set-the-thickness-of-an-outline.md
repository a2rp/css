| [Previous: Draw Outlines Without Changing Box Size](036-draw-outlines-without-changing-box-size.md) | [Next: Choose a Color for an Outline](038-choose-a-color-for-an-outline.md) |
| --- | ---: |

# 037 - Set the Thickness of an Outline

**Course section:** CSS outlines  
**Prerequisites:** Chapter 036 - Draw Outlines Without Changing Box Size  
**Core idea:** `outline-width` controls how thick an outline is drawn outside an element.

---

## Set an outline width

Outline width accepts CSS lengths and the keywords `thin`, `medium`, or `thick`:

```css
.control:focus-visible {
    outline-style: solid;
    outline-width: 3px;
}
```

As with border width, the outline needs a visible style. Lengths such as `2px` or `0.15rem` give predictable sizes, while keyword sizes can vary by browser.

## Width does not reserve space

An outline grows outward from the border edge but does not change the element's box size. A wide outline can cover nearby content or be clipped by an ancestor with overflow constraints.

```css
.focused-card:focus-visible {
    outline: 5px solid #1b65a8;
}
```

Keep enough space around focusable controls and test the outline at different zoom levels.

## Use a visible keyboard indicator

```css
button:focus-visible {
    outline-style: solid;
    outline-width: 0.2rem;
}
```

This only sets the style and width. Add a contrasting color in the next lesson. Do not remove the browser's focus indication until a replacement is ready and tested.

## Practice exercises

1. Set an outline width of 2px.
2. Compare `thin`, `medium`, and `thick` in a browser.
3. Add a 4px focus outline to a button.
4. Explain why outline width does not alter the layout box.
5. Check whether a wide outline overlaps a neighboring control.
6. Replace a width keyword with a predictable rem length.
7. Add `outline-style` so the width becomes visible.
8. Inspect the box model before and after adding a wide outline.
9. Test a focus outline at browser zoom levels.
10. Check whether an overflow-hidden parent clips the outline.
11. Set different outline widths on focused buttons and links.
12. Choose a useful outline width for a compact input.
13. Explain why a very thin indicator may be hard to see.
14. Create a focus state with a 3px outline.
15. Compare outline width with border width on the same element.
16. Give a card a wide outline and observe its effect on nearby content.
17. Correct a rule that defines width but sets the style to none.
18. Replace a default focus style safely with a visible outline width.
19. Test keyboard focus on a narrow layout with adjacent buttons.
20. Record the chosen outline width and why it works at normal zoom.

## Coding challenges

### Challenge 1 - Focus width gallery

Create three buttons with different focus outline widths. Navigate with the keyboard and compare visibility without shifting the layout.

### Challenge 2 - Crowded toolbar

Build a compact toolbar and add focus outlines that remain visible without obscuring neighboring controls. Adjust spacing if needed.

### Challenge 3 - Zoom test

Create a small form and test its focus outlines at multiple zoom settings. Choose a width that remains clear and comfortable.

### Challenge 4 - Clipped outline repair

Place a focusable control inside an overflow-clipped container. Find a solution that keeps the focus indicator visible without hiding required content.

### Challenge 5 - Width comparison

Use the same color and style with three widths. Measure the layout box before and after focus and confirm that the outline does not reserve space.

## Quick review

- `outline-width` controls outline thickness.
- A visible outline needs a style other than `none`.
- Lengths are more predictable than width keywords.
- Outlines do not reserve space and can overlap or be clipped.

| [Previous: Draw Outlines Without Changing Box Size](036-draw-outlines-without-changing-box-size.md) | [Next: Choose a Color for an Outline](038-choose-a-color-for-an-outline.md) |
| --- | ---: |
## References

- [outline-width](https://developer.mozilla.org/en-US/docs/Web/CSS/outline-width)
