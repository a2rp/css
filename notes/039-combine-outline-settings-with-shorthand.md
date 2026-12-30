| [Previous: Choose a Color for an Outline](038-choose-a-color-for-an-outline.md) | [Next: Add Space Between an Outline and Its Border](040-add-space-between-outline-and-border.md) |
| --- | ---: |

# 039 - Combine Outline Settings with Shorthand

**Course section:** CSS outlines  
**Prerequisites:** Chapters 036 to 038 - Outline behavior, width, and color  
**Core idea:** The `outline` shorthand sets outline width, style, and color together.

---

## Write a complete outline

The shorthand accepts width, style, and color values in a single declaration:

```css
.control:focus-visible {
    outline: 3px solid #1b65a8;
}
```

The commonly used order is width, style, then color. A visible style such as `solid`, `dashed`, or `dotted` is important. If style is omitted, the initial style is `none`, so the outline is not drawn.

## Use different value orders

The width, style, and color values can generally be written in another order:

```css
.one { outline: 2px dashed darkslateblue; }
.two { outline: #28624d solid 3px; }
```

For beginner code, keep a consistent order so declarations are easy to scan.

## Shorthand can reset component settings

The shorthand resets related outline longhands that are omitted. A later shorthand may remove a width or color set earlier:

```css
.sample {
    outline-width: 4px;
    outline: solid;
}
```

The second declaration resets omitted shorthand parts to their initial values. Prefer one complete shorthand or keep longhands together so the final values are obvious.

## Preserve keyboard focus

Do not use `outline: none` for interactive controls unless another visible focus style replaces it. A safer pattern is to define a clear focus-visible outline:

```css
a:focus-visible,
button:focus-visible {
    outline: 3px solid #1b65a8;
}
```

Test with keyboard navigation and make sure the outline is not clipped by a parent.

## Practice exercises

1. Combine outline width, style, and color in one declaration.
2. Create a dotted outline using shorthand.
3. Explain why `outline: 3px blue` may not be visible.
4. Rewrite three outline longhands as a shorthand.
5. Change a shorthand's value order and verify that it still parses.
6. Explain why a consistent value order helps code review.
7. Identify which properties the outline shorthand can set.
8. Describe what happens to omitted longhand values when shorthand is applied.
9. Diagnose a declaration where `outline-width` is followed by `outline: solid`.
10. Replace `outline: none` with a visible focus style.
11. Add one outline shorthand to links and buttons on focus.
12. Use a custom property for the outline color.
13. Compare an outline shorthand with a border shorthand.
14. Explain why outlines do not affect layout size.
15. Create a double outline and observe its appearance.
16. Correct a rule where the outline style is omitted.
17. Inspect whether an ancestor clips the shorthand outline.
18. Keep the focus outline visible on both light and dark surfaces.
19. Refactor duplicate outline longhands to one complete declaration.
20. Write a keyboard test plan for the focus styles on a page.

## Coding challenges

### Challenge 1 - Focus system

Create a shared `:focus-visible` rule for links, buttons, and form controls. Use one complete outline shorthand with a visible width, style, and color.

### Challenge 2 - State board

Build a board with solid, dashed, dotted, and double outline examples. Label each shorthand and keep the surrounding layout unchanged.

### Challenge 3 - Shorthand reset bug

Write a deliberate conflict between an outline longhand and a later shorthand. Diagnose the reset and rewrite the rule so the final style is complete.

### Challenge 4 - Focus repair

Find or create controls that remove their outline. Add a keyboard-visible replacement and verify every control by tabbing through the page.

### Challenge 5 - Compact component styling

Create a card with a border and a focusable action. Use the border for the card boundary and an outline shorthand for keyboard focus.

## Quick review

- `outline` combines width, style, and color.
- Include a visible style to draw the outline.
- Shorthand resets omitted related values.
- Do not remove focus outlines without providing a clear replacement.

| [Previous: Choose a Color for an Outline](038-choose-a-color-for-an-outline.md) | [Next: Add Space Between an Outline and Its Border](040-add-space-between-outline-and-border.md) |
| --- | ---: |
## References

- [outline shorthand](https://developer.mozilla.org/en-US/docs/Web/CSS/outline)
