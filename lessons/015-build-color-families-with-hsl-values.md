| [Previous: Read and Build Hexadecimal Colors](014-read-and-build-hexadecimal-colors.md) | [Next: Set CSS Background Colors and Layers](016-set-css-background-colors-and-layers.md) |
| --- | ---: |

# 015 - Build Color Families with HSL Values

**Course section:** Color and backgrounds  
**Prerequisites:** Chapters 012 to 014 - CSS color values  
**Core idea:** HSL describes a color with hue, saturation, and lightness, which can make related shades easier to plan.

---

## Read the three HSL parts

HSL stands for hue, saturation, and lightness. Hue is an angle around the color wheel, usually from `0` to `360` degrees. Saturation is a percentage from gray to vivid. Lightness is a percentage from black to white.

```css
.leaf {
    color: hsl(145, 45%, 32%);
}
```

The hue identifies a green region of the color wheel. Saturation controls how vivid or muted it appears, and lightness controls how dark or pale it is.

## Adjust a color by changing lightness

Keep hue and saturation steady while adjusting lightness to make a family of related colors:

```css
:root {
    --forest-dark: hsl(150, 42%, 22%);
    --forest: hsl(150, 42%, 38%);
    --forest-soft: hsl(150, 42%, 72%);
}
```

The hue and saturation stay constant, so the colors feel related. At `0%` lightness the result is black; at `100%` it is white.

## Adjust saturation

Lower saturation moves a color toward gray. Higher saturation makes it more vivid:

```css
.muted-teal { color: hsl(178, 24%, 38%); }
.balanced-teal { color: hsl(178, 54%, 38%); }
.vivid-teal { color: hsl(178, 84%, 38%); }
```

The hue and lightness remain the same in these examples. Use saturation thoughtfully so important controls stand out without making every part compete for attention.

## Alpha with HSL

HSL colors can include alpha. Modern syntax uses a slash and an opacity percentage:

```css
.tint {
    background-color: hsl(150 42% 22% / 70%);
}
```

Older comma-based notation is `hsla(150, 42%, 22%, 0.7)`. Alpha controls transparency in the same way as RGB alpha.

## Compare color notations

HSL, RGB, and hex can describe the same kinds of colors. HSL is often convenient when you want to adjust hue, vividness, or lightness separately. RGB gives direct channel amounts, and hex is compact and common in design tools. Use the notation that makes a value easiest to reason about.

## Practice exercises

1. Name the meaning of H, S, and L.
2. Identify which HSL value controls the color wheel position.
3. Explain what `0%` and `100%` lightness mean.
4. Create a dark, medium, and light blue with the same hue and saturation.
5. Make a vivid and a muted version while keeping hue and lightness fixed.
6. Write an HSL color with 50% alpha using slash syntax.
7. Rewrite `hsla(150, 42%, 22%, 0.7)` in modern HSL syntax.
8. Change only hue in a color and describe the effect.
9. Change only saturation and compare the results.
10. Make a low-saturation grayish green.
11. Create a palette of four related colors by changing lightness only.
12. Explain why hue is written as an angle.
13. Add an HSL color to `--color-accent` and use it on a button.
14. Choose a high-lightness background and a readable text color.
15. Explain how HSL differs from RGB in the values it exposes.
16. Use the same hue for a border and card background with different lightness.
17. Create a transparent overlay with HSL and compare it over two surfaces.
18. Correct an HSL example where saturation is written without a percentage.
19. Create a subdued neutral by reducing saturation.
20. Build a five-swatch HSL scale and label what changes between each swatch.

## Coding challenges

### Challenge 1 - HSL scale

Choose one hue and create seven swatches that move from dark to light. Keep saturation constant and show each value beside its swatch.

### Challenge 2 - Muted and vivid controls

Create a small control panel with muted, balanced, and vivid buttons using the same hue and lightness. Make the differences clear and keep labels readable.

### Challenge 3 - Theme palette

Build a page theme from HSL custom properties. Use one hue for accent, border, and surface colors, changing lightness and saturation to distinguish their roles.

### Challenge 4 - Alpha overlay test

Create the same semi-transparent HSL surface over a light and a dark background. Adjust its opacity until text remains legible in both contexts.

### Challenge 5 - Translate a color idea

Pick a color from a design mockup or your own palette. Create several nearby HSL variations and explain which channel you adjusted to reach each one.

## Quick review

- HSL means hue, saturation, and lightness.
- Hue is an angle; saturation and lightness are percentages.
- Change lightness to make a related shade or saturation to make it more muted or vivid.
- HSL can include alpha transparency.

| [Previous: Read and Build Hexadecimal Colors](014-read-and-build-hexadecimal-colors.md) | [Next: Set CSS Background Colors and Layers](016-set-css-background-colors-and-layers.md) |
| --- | ---: |
## References

- [HSL colors](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/hsl)
