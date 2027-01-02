| [Previous: Clip CSS Background Paint](129-clip-css-background-paint.md) | [Next: Name Colors with CSS Keywords](131-name-colors-with-css-keywords.md) |
| --- | ---: |

# 130 - Choose Colors for CSS Interfaces

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 129 - Clip CSS Background Paint  
**Core idea:** CSS colors can be written in several color spaces and formats, then reused consistently through custom properties.

---

## Common color notations

CSS accepts named colors, hexadecimal notation, RGB, and HSL. Modern syntax supports alpha transparency in each of these color families.

```css
.swatches {
    color: navy;
    background-color: #f1f5f9;
    border-color: rgb(30 64 175);
    outline-color: hsl(221 83% 53% / 70%);
}
```

Choose a notation that keeps the value clear and maintainable. A named color can communicate a simple choice. Hexadecimal is compact. RGB is useful when reasoning about red, green, and blue channels. HSL separates hue, saturation, and lightness for palette adjustments.

## Alpha transparency

An alpha value controls opacity. In modern space-separated syntax, `/` introduces alpha:

```css
.overlay {
    background-color: rgb(15 23 42 / 72%);
}

.soft-edge {
    border-color: hsl(150 25% 35% / 35%);
}
```

Transparent colors blend with what is behind them. Check the final composite color, especially for text and focus indicators.

## Build a palette with custom properties

```css
:root {
    --color-ink: #1b2521;
    --color-paper: #f6f7f2;
    --color-brand: hsl(153 38% 29%);
    --color-brand-soft: hsl(153 38% 92%);
    --color-danger: #a12424;
}

body {
    color: var(--color-ink);
    background: var(--color-paper);
}

.button-primary {
    color: #fff;
    background: var(--color-brand);
}
```

Named tokens make themes and design changes easier to manage. Keep token names based on purpose or role instead of the exact shade when the role is stable.

## Check contrast and meaning

Text and controls need sufficient contrast with their backgrounds. Test each state, including hover, focus, disabled, error, and dark theme. Do not communicate meaning through color alone. Add labels, icons with accessible names where appropriate, or explanatory text.

## Exercises

1. Write one color in a keyword, hex, RGB, and HSL notation.
2. Add alpha to an RGB overlay.
3. Compare semi-transparent text color with opaque text color.
4. Build a five-token palette using custom properties.
5. Replace shade-named tokens with role-based names.
6. Create hover and focus colors for a button.
7. Check text contrast over a photo and gradient.
8. Add a non-color cue to a warning state.
9. Create a dark palette by overriding custom properties.
10. Compare HSL adjustments to changing a hex code manually.
11. Check that disabled controls remain understandable.
12. Inspect the composite color of a translucent border.

## Coding challenges

### Challenge 1 - Interface palette

Create a small palette for a reading interface with text, surface, accent, border, and error roles. Apply it to buttons and cards.

### Challenge 2 - Theme switch styles

Write light and dark token sets. Check every text and focus state in both themes and keep status meaning clear without color alone.

### Challenge 3 - Contrast review

Choose a component with text over a color or image. Evaluate each state, adjust tokens, and verify its labels and interaction cues.

## Quick review

- CSS supports color keywords, hexadecimal, RGB, and HSL notation.
- Alpha transparency blends a color with the background.
- Custom properties make palettes easier to reuse.
- Check contrast and never rely on color alone for meaning.

| [Previous: Clip CSS Background Paint](129-clip-css-background-paint.md) | [Next: Name Colors with CSS Keywords](131-name-colors-with-css-keywords.md) |
| --- | ---: |
## References

- [CSS color values](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value)
