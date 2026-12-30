| [Previous: Build a Color Study Page](021-build-a-color-study-page.md) | [Next: Set Border Widths with CSS](023-set-border-widths-with-css.md) |
| --- | ---: |

# 022 - Draw Clear Borders Around Elements

**Course section:** CSS borders  
**Prerequisites:** Chapters 002 and 012 - CSS rules and colors  
**Core idea:** A border surrounds an element and needs a style, width, and color to create a visible outline.

---

## The three parts of a border

A border has three main properties: `border-style`, `border-width`, and `border-color`. If `border-style` is `none`, the border is not visible even if a width and color are present.

```css
.notice {
    border-style: solid;
    border-width: 2px;
    border-color: #597568;
}
```

Common styles include `solid`, `dashed`, `dotted`, `double`, `groove`, `ridge`, `inset`, and `outset`. `none` removes the border, and `hidden` also suppresses it in table border conflict handling.

## Try different border styles

```css
.solid-line { border: 2px solid #365b4e; }
.dashed-line { border: 2px dashed #365b4e; }
.dotted-line { border: 2px dotted #365b4e; }
.double-line { border: 4px double #365b4e; }
```

The visual result depends on the element's size and the selected width. Use ornamental styles sparingly because they can distract from content.

## Border width and color

Widths can use CSS lengths such as `1px`, `0.15rem`, or a keyword like `thin`, `medium`, and `thick`:

```css
.card {
    border-style: solid;
    border-width: 1px;
    border-color: #d1d9d4;
}
```

The border color can use a named color, hex, RGB, or HSL notation. Choose enough contrast for the border to communicate separation without overwhelming the content.

## A border uses box space

Borders add to the size of a content-box element. With `box-sizing: border-box`, the declared width includes the border and padding, which can make component sizing easier to reason about.

```css
* {
    box-sizing: border-box;
}

.panel {
    width: 20rem;
    padding: 1rem;
    border: 2px solid #87968e;
}
```

## Practice exercises

1. Add a visible solid border to a card.
2. Explain why width and color alone may not show a border.
3. Create dashed and dotted border examples.
4. Set a double border with a suitable width.
5. Use a muted hex color for a card border.
6. Change a border from solid to dashed without changing its color.
7. Give a warning panel a distinctive but readable outline.
8. Remove a border by setting its style to `none`.
9. Compare a 1px border with a 4px border.
10. Use HSL for a border color.
11. Explain how borders affect a content-box element's total size.
12. Apply `box-sizing: border-box` and describe its effect on declared width.
13. Choose a border style for a selected input state.
14. Make a subtle border visible on a pale card surface.
15. Identify border style, width, and color in a shorthand declaration.
16. Create four swatches showing solid, dashed, dotted, and double borders.
17. Set a border color using `rgb()`.
18. Decide when a border communicates grouping more clearly than a background change.
19. Test a decorative border at narrow and wide component sizes.
20. Explain why a very thick border can distract from the page content.

## Coding challenges

### Challenge 1 - Card outline gallery

Create four labeled cards with solid, dashed, dotted, and double borders. Keep card dimensions and colors consistent so the style differences are easy to compare.

### Challenge 2 - Form state outline

Create text fields with default, focus, and invalid states. Use clear border styles and colors, and include visible labels and written status text.

### Challenge 3 - Border sizing

Create two boxes with the same declared width, one using content-box sizing and one using border-box sizing. Add padding and borders, then compare their rendered widths.

### Challenge 4 - Subtle separation

Build a list of cards that uses a quiet border to show grouping without adding heavy shadows. Check the border on both light and dark surfaces.

### Challenge 5 - Border style board

Create a labeled style board for at least six border styles. Explain which style you would choose for everyday interface components and why.

## Quick review

- A visible border needs a border style, width, and color.
- Solid, dashed, dotted, and double are common border styles.
- Border width and color can use ordinary CSS length and color values.
- Borders contribute to the element box size unless sizing rules account for them.

| [Previous: Build a Color Study Page](021-build-a-color-study-page.md) | [Next: Set Border Widths with CSS](023-set-border-widths-with-css.md) |
| --- | ---: |
## References

- [CSS borders](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_borders_and_box_decorations)
