| [Previous: Style Individual Border Sides](025-style-individual-border-sides.md) | [Next: Round Element Corners with CSS](027-round-element-corners-with-css.md) |
| --- | ---: |

# 026 - Combine Border Settings with Shorthand

**Course section:** CSS borders  
**Prerequisites:** Chapters 022 to 025 - Border style, width, color, and sides  
**Core idea:** The `border` shorthand sets width, style, and color together, usually for all four sides.

---

## Set a complete border in one declaration

Instead of writing three longhand properties, combine them:

```css
.card {
    border: 1px solid #c9cec7;
}
```

The common order is width, style, then color, although these values can generally appear in different orders:

```css
.badge { border: dashed 2px #42634f; }
.divider { border: #c9cec7 1px solid; }
```

Use the most familiar order consistently. A border style is required for a visible border. If style is omitted, it defaults to `none` and the border will not show.

## Set a border on one side

Side shorthands set the three parts for one edge:

```css
.quote {
    border-left: 4px solid #42634f;
}
```

The general `border` shorthand applies to all four sides. It does not accept four independent border widths, colors, or styles. For different side values, use side-specific shorthands or longhands.

```css
.box {
    border: 1px solid #c9cec7;
    border-top: 3px solid #42634f;
}
```

The second declaration replaces the top border while leaving the other sides as first defined.

## Shorthand resets omitted values

The `border` shorthand resets the related width, style, and color for all sides. It can remove a side setting written earlier:

```css
.box {
    border-left: 4px solid #42634f;
    border: 1px solid #c9cec7;
}
```

The later general border declaration overwrites the left accent. Put the general border first and the side override after it when that is the desired result.

## Remove a border

Use `border: 0` or `border: none` to remove an outline. For interactive controls, do not remove the keyboard focus indicator without providing a clearly visible replacement.

```css
button {
    border: 0;
}

button:focus-visible {
    outline: 3px solid #285d9b;
    outline-offset: 3px;
}
```

## Practice exercises

1. Rewrite separate border style, width, and color declarations as shorthand.
2. Add a 2px dashed border to a panel.
3. Explain why `border: 2px red` may not display a visible border.
4. Write a border shorthand with width, style, and color in the common order.
5. Create a top border with the side shorthand.
6. Explain why general `border` does not set four different side widths.
7. Add a general border then override the left side.
8. Reverse the declarations and explain why the left override disappears.
9. Remove the border from a button and add a visible focus outline.
10. Compare `border: 0` with `border: none` in a rendered example.
11. Fix a declaration where a style was accidentally omitted.
12. Use a color value before the width and style, then verify the result.
13. Set three sides with a general shorthand and make the fourth side different.
14. Identify which related values a border shorthand resets.
15. Create a dotted border around a note.
16. Replace three longhand declarations with one shorthand.
17. Keep a component's CSS readable by using shorthand for common defaults.
18. Use side-specific properties when only one border color should change.
19. Inspect a control and verify removing its border did not remove keyboard focus visibility.
20. Review a stylesheet and find shorthand declarations that override side styles.

## Coding challenges

### Challenge 1 - Border component set

Create a card, quote, and divider. Use the general shorthand for the card, a side shorthand for the quote, and a single-side longhand for the divider's color.

### Challenge 2 - Order matters

Write two versions of a component rule with general and side shorthands in opposite orders. Label and explain the visual difference.

### Challenge 3 - Focus-safe reset

Remove the default border from a button but create a clear `:focus-visible` outline. Test keyboard navigation to confirm focus remains obvious.

### Challenge 4 - Border refactor

Start with a stylesheet that sets width, style, and color separately on several components. Convert suitable groups to shorthand and preserve unique side accents.

### Challenge 5 - Border shorthand inspector

Create a demo with several border declarations. Add comments identifying which sides each shorthand affects and which prior declarations it replaces.

## Quick review

- `border` sets width, style, and color for all four sides.
- A visible border needs a style other than `none`.
- Side shorthands change only one edge.
- Shorthand declarations reset related values and their order affects overrides.
- Keep keyboard focus visible when removing a control's border.

| [Previous: Style Individual Border Sides](025-style-individual-border-sides.md) | [Next: Round Element Corners with CSS](027-round-element-corners-with-css.md) |
| --- | ---: |
## References

- [border shorthand](https://developer.mozilla.org/en-US/docs/Web/CSS/border)
