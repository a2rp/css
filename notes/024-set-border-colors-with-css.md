| [Previous: Set Border Widths with CSS](023-set-border-widths-with-css.md) | [Next: Style Individual Border Sides](025-style-individual-border-sides.md) |
| --- | ---: |

# 024 - Set Border Colors with CSS

**Course section:** CSS borders  
**Prerequisites:** Chapters 012 and 022 - CSS colors and border basics  
**Core idea:** Border color sets the hue of a visible border and can be chosen independently for each side.

---

## Set one border color

Use `border-color` to choose the color. The border still needs a visible style and width:

```css
.field {
    border-style: solid;
    border-width: 1px;
    border-color: #7a8a82;
}
```

You can use named colors, hex, RGB, HSL, or the `currentColor` keyword. `currentColor` uses the element's current text color:

```css
.tag {
    color: #28624d;
    border: 1px solid currentColor;
}
```

## Different colors on each side

`border-color` accepts one to four values and follows the same top-right-bottom-left mapping as border width:

```css
.compass-card {
    border-style: solid;
    border-width: 3px;
    border-color: #537866 #bd7958 #c5d0c8 #253d35;
}
```

For clearer intent, use side-specific properties:

```css
.accent-panel {
    border-left-style: solid;
    border-left-width: 4px;
    border-left-color: #28624d;
}
```

## Use color to signal a state

Border color can help distinguish input states, but include more than color when indicating an error or success:

```css
.field[aria-invalid="true"] {
    border-color: #a52b2b;
}
```

Pair the red border with clear error text and an accessible association to the field. Color alone may not be noticed by every user.

## Contrast and surrounding surfaces

A border should remain visible against its background. A very pale gray on a white surface may disappear, while a saturated border can dominate the interface. Compare the border against its actual adjacent surfaces and maintain a consistent role-based palette.

## Practice exercises

1. Set a visible gray border color on a card.
2. Give the top side a different color from the other three sides.
3. Explain the one-to-four value mapping for `border-color`.
4. Use `currentColor` for a tag border.
5. Choose a low-contrast decorative border and a higher-contrast functional border.
6. Create an error field with a red border and written error text.
7. Replace a border color with HSL notation.
8. Set a different left border color using a side-specific property.
9. Correct a border rule that sets a color but uses `border-style: none`.
10. Use four different colors to label the four sides of a box.
11. Explain why color alone should not indicate a form error.
12. Check a border color against a white card and a dark card.
13. Add a focus border color that is distinct from the default state.
14. Compare `currentColor` with a fixed hex border value.
15. Group repeated border colors with a custom property.
16. Write a declaration that gives the left and right borders the same color.
17. Make a selected card outline visible without overwhelming its content.
18. Identify the border colors in a four-value declaration.
19. Replace an inconsistent one-off border value with a palette token.
20. Describe which border color communicates a state and what text accompanies it.

## Coding challenges

### Challenge 1 - Side color map

Build a square with four distinct border colors. Add labels for top, right, bottom, and left, then rewrite it using side-specific properties.

### Challenge 2 - Accessible form states

Create default, focused, and invalid inputs with clear border colors. Pair the invalid state with explanatory text and ensure the focus indicator remains visible.

### Challenge 3 - Color token borders

Define border palette variables for subtle, strong, success, and error states. Use them consistently on cards and form fields.

### Challenge 4 - Current text color

Create three badges with different text colors and use `currentColor` for each border. Change the text color and verify the border follows it.

### Challenge 5 - Surface contrast review

Place the same border on light and dark surfaces. Adjust its color or opacity so it still separates the component on both.

## Quick review

- `border-color` sets the color of a border that has a visible style.
- One to four values map to top, right, bottom, and left.
- `currentColor` reuses the element's current text color.
- State colors should be paired with text or another cue, not used alone.

| [Previous: Set Border Widths with CSS](023-set-border-widths-with-css.md) | [Next: Style Individual Border Sides](025-style-individual-border-sides.md) |
| --- | ---: |
## References

- [border-color](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color)
