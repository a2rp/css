| [Previous: Draw Clear Borders Around Elements](022-draw-clear-borders-around-elements.md) | [Next: Set Border Colors with CSS](024-set-border-colors-with-css.md) |
| --- | ---: |

# 023 - Set Border Widths with CSS

**Course section:** CSS borders  
**Prerequisites:** Chapter 022 - Draw Clear Borders Around Elements  
**Core idea:** Border width controls the thickness of each border side and can be set with lengths or keywords.

---

## Set one border width

Use `border-width` to set the thickness. A visible border still needs a border style:

```css
.card {
    border-style: solid;
    border-width: 2px;
}
```

Lengths such as pixels and rems are common. CSS also provides `thin`, `medium`, and `thick`, but their exact rendered sizes are browser-defined, so explicit lengths give more predictable results.

```css
.quiet { border: 1px solid #87948d; }
.strong { border: 0.2rem solid #526a5d; }
.keyword { border-style: solid; border-width: thick; }
```

## Set each side with one to four values

The `border-width` shorthand can take one, two, three, or four values:

```css
.one-value { border-width: 2px; }
.two-values { border-width: 1px 3px; }
.three-values { border-width: 1px 3px 5px; }
.four-values { border-width: 1px 2px 3px 4px; }
```

The values map around the box in this order:

- One value: all four sides.
- Two values: top and bottom, then right and left.
- Three values: top, right and left, then bottom.
- Four values: top, right, bottom, then left.

This order is often remembered as top, right, bottom, left. Longhand side properties such as `border-top-width` can be easier to understand when only one side differs.

## Width and box sizing

Border width contributes to an element's rendered dimensions under the default content-box model. A thick border can make a fixed-width card larger than expected. Use `box-sizing: border-box` when the declared width should include border and padding.

```css
* { box-sizing: border-box; }

.fixed-card {
    width: 18rem;
    padding: 1rem;
    border: 0.25rem solid #42634f;
}
```

## Practice exercises

1. Set a 1px border width on all sides.
2. Set a thick top border and thin remaining borders.
3. Explain how two values map to vertical and horizontal sides.
4. Explain the four-value top-right-bottom-left order.
5. Write three values that give the left and right sides the same width.
6. Set a border width using `0.2rem` and a visible border style.
7. Compare `thin`, `medium`, and `thick` in a rendered page.
8. Add a 4px bottom border to a heading.
9. Correct a rule that sets border width but no border style.
10. Given `border-width: 2px 5px 8px`, identify the left side width.
11. Write four different widths for the four sides of a test box.
12. Use `border-left-width` to make one side thicker.
13. Explain why explicit length values are more predictable than keywords.
14. Apply `box-sizing: border-box` and compare component width.
15. Create two cards with identical width and different border widths.
16. Identify the border widths specified by `border-width: 1px 4px`.
17. Use an outline instead of a border for a focus indicator and compare its box effect.
18. Set different widths on a component's top and bottom only.
19. Remove a thick border that makes a layout overflow and replace it with a suitable width.
20. Label each side value in a four-value declaration.

## Coding challenges

### Challenge 1 - Width comparison

Create five boxes showing 1px, 2px, 4px, `thin`, and `thick` borders. Label each value and use the same color and border style.

### Challenge 2 - Directional emphasis

Build a quote card with a wide left border, a fine border on other sides, and adequate padding. Use longhands or shorthand so the result is easy to read.

### Challenge 3 - Four-side experiment

Create a box with four visibly different border widths. Add labels around or beside it that identify top, right, bottom, and left.

### Challenge 4 - Prevent width surprises

Build a fixed-width card with padding and a border. Compare its size before and after applying `box-sizing: border-box`.

### Challenge 5 - Responsive rule review

Create a card grid with borders that remain subtle at all sizes. Check for overflow and adjust widths without changing the intended spacing.

## Quick review

- `border-width` controls thickness, but `border-style` is also needed for a visible border.
- One to four values map around the box in top, right, bottom, left order.
- Explicit lengths are predictable; width keywords vary by browser.
- Border width affects box dimensions unless sizing rules account for it.

| [Previous: Draw Clear Borders Around Elements](022-draw-clear-borders-around-elements.md) | [Next: Set Border Colors with CSS](024-set-border-colors-with-css.md) |
| --- | ---: |
## References

- [border-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-width)
