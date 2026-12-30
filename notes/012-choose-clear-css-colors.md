| [Previous: Find and Fix Common CSS Mistakes](011-find-and-fix-common-css-mistakes.md) | [Next: Mix Red, Green, and Blue into CSS Colors](013-mix-red-green-and-blue-into-css-colors.md) |
| --- | ---: |

# 012 - Choose Clear CSS Colors

**Course section:** Color and backgrounds  
**Prerequisites:** Chapters 002 and 006 - CSS rules and linked stylesheets  
**Core idea:** CSS color values can describe text, backgrounds, borders, and other painted parts of an element.

---

## Where color appears

The `color` property sets text color. `background-color` sets an element's background. The `border-color` property changes a border that already has a visible style and width.

```css
.announcement {
    color: #202b33;
    background-color: #f1f6f3;
    border: 2px solid #7d9c8b;
}
```

The background can cover the element's content and padding area. Transparent portions let the background behind the element show through.

## Named colors

CSS includes named colors such as `tomato`, `steelblue`, `goldenrod`, and `slategray`:

```css
.status {
    color: darkslateblue;
    background-color: lemonchiffon;
}
```

Names are easy to read and useful for small demonstrations. The set of names is fixed, so a custom brand color is usually described with a numeric color notation.

## Choose contrast for readable text

Text should remain easy to read against its background. A pale yellow background with white text is difficult to read, while a dark blue background with white text is usually clearer.

```css
.notice {
    color: #ffffff;
    background-color: #243b53;
}
```

Do not rely on color alone to communicate meaning. A success message should also contain words or a recognizable icon, so readers can understand it when color perception differs or the page is printed without color.

## Use a consistent palette

Pick a small set of related colors and reuse them for predictable roles:

```css
:root {
    --color-ink: #202b33;
    --color-paper: #f8faf9;
    --color-leaf: #28624d;
    --color-line: #d4ded8;
}

body {
    color: var(--color-ink);
    background-color: var(--color-paper);
}

a {
    color: var(--color-leaf);
}
```

Custom properties begin with `--` and are read with `var()`. This example uses color variables to keep related choices together. More custom property details can be studied later.

## Color and transparency preview

Some color syntaxes can also include alpha, which controls opacity. For example, `rgb(30 70 60 / 50%)` is a half-transparent greenish color. Background transparency can reveal content underneath, so check that text remains legible.

## Practice exercises

1. Set the text color of all headings to a named color.
2. Give a callout a background color and a visible border color.
3. Explain the difference between `color` and `background-color`.
4. Replace `tomato` with a hexadecimal color of your choice.
5. Create a dark background with readable light text.
6. Identify why white text on a pale yellow background is hard to read.
7. Add four color custom properties to `:root` and use two of them.
8. Choose a border color that remains visible against a white surface.
9. Add a colored link and a separate hover color rule.
10. Create a success and warning message that each have text labels as well as color.
11. Explain how an alpha value changes a color.
12. Set one element's background to transparent and describe what shows behind it.
13. Find three named colors suitable for a nature journal palette.
14. Use a shared color variable for headings and links.
15. Check whether a sample foreground and background combination is readable.
16. Create a muted border that still separates adjacent cards.
17. Remove a color that communicates meaning only through hue and add a text label.
18. Make a button color distinct from the surrounding page while retaining readable text.
19. Change one palette variable and identify every component affected.
20. Build a small palette with a foreground, surface, accent, and border color.

## Coding challenges

### Challenge 1 - Color tokens

Create a small page palette with custom properties for text, page background, card background, accent, and border. Use those values consistently in at least four components.

### Challenge 2 - Readable status cards

Create success, warning, and information cards. Give each a distinct color treatment and include a written label so meaning does not depend on color alone.

### Challenge 3 - Named versus numeric colors

Make one demo with named colors and another with numeric CSS colors. Compare which is easier to tune into a consistent palette.

### Challenge 4 - Contrast check

Design a dark card and a light card. Check each text/background pair for readability and adjust the colors where necessary.

### Challenge 5 - Palette refresh

Build a page with all colors defined as custom properties. Change the palette in one place to create a second coherent theme without rewriting component rules.

## Quick review

- `color` changes text; `background-color` changes a surface; border color is part of border styling.
- CSS supports named and numeric colors.
- Pick foreground and background colors that keep content readable.
- Use a consistent palette and do not communicate meaning by color alone.

| [Previous: Find and Fix Common CSS Mistakes](011-find-and-fix-common-css-mistakes.md) | [Next: Mix Red, Green, and Blue into CSS Colors](013-mix-red-green-and-blue-into-css-colors.md) |
| --- | ---: |
## References

- [CSS color values](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value)
