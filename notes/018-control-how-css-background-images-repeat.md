| [Previous: Place Images Behind CSS Content](017-place-images-behind-css-content.md) | [Next: Control Background Scrolling](019-control-background-scrolling.md) |
| --- | ---: |

# 018 - Control How CSS Background Images Repeat

**Course section:** Color and backgrounds  
**Prerequisites:** Chapter 017 - Place Images Behind CSS Content  
**Core idea:** `background-repeat` controls whether a background image tiles across an element or appears only once.

---

## The default tile pattern

By default, a background image repeats horizontally and vertically until it covers the background area. This is useful for small patterns, but often surprising for photographs and logos.

```css
.pattern-panel {
    background-image: url("../images/tiny-grid.png");
    background-repeat: repeat;
}
```

The value `repeat` makes the default behavior explicit. A small texture can tile seamlessly across a large surface.

## Show the image once

Use `no-repeat` to prevent tiling:

```css
.brand-panel {
    background-image: url("../images/mark.svg");
    background-repeat: no-repeat;
    background-position: left center;
}
```

This is common for an icon or decorative illustration. If it needs to fit a region, pair it with `background-size`.

## Repeat along one axis

Use `repeat-x` to tile horizontally or `repeat-y` to tile vertically:

```css
.top-divider {
    background-image: url("../images/dash.png");
    background-repeat: repeat-x;
}

.side-texture {
    background-image: url("../images/grain.png");
    background-repeat: repeat-y;
}
```

Modern CSS also lets you state the axes separately with two values:

```css
.horizontal-pattern {
    background-repeat: repeat no-repeat;
}
```

The first value controls the horizontal axis and the second controls the vertical axis.

## Other repeat behavior

`space` distributes repeated images with space between them. `round` adjusts their size so a whole number fits in the area. These values can be useful for patterns, though they may resize or distribute tiles in ways that need testing.

```css
.spaced-icons {
    background-repeat: space no-repeat;
}
```

Avoid using a tiny image tile as a substitute for a simple CSS border or gradient when a CSS-native solution is clearer.

## Combine repeat with size and position

The image's repeat mode, size, and position work together:

```css
.feature {
    min-height: 18rem;
    background-image: url("../images/compass.svg");
    background-repeat: no-repeat;
    background-size: 5rem;
    background-position: right 1rem bottom 1rem;
}
```

This places one small image in the lower-right corner. The content remains HTML, so the decoration does not replace meaningful text or an important image.

## Practice exercises

1. Make a texture image repeat in both directions.
2. Prevent a logo background from repeating.
3. Repeat a thin stripe horizontally only.
4. Repeat a vertical texture along the y-axis.
5. Explain the difference between `repeat`, `repeat-x`, and `no-repeat`.
6. Write the two-axis syntax for horizontal repeat and no vertical repeat.
7. Add a background position to a non-repeating icon.
8. Set a background size and position for a corner decoration.
9. Diagnose why a large photograph appears tiled.
10. Choose a repeat mode for a seamless pixel pattern.
11. Choose a repeat mode for a single decorative badge.
12. Explain what `space` does to repeated image tiles.
13. Explain what `round` may adjust to fit tiles into an area.
14. Test how a non-repeating image looks in a much larger container.
15. Set two repeat values and identify which one is horizontal.
16. Replace an unnecessary tiled border image with a CSS border.
17. Create a dot pattern and inspect its edges for visible seams.
18. Use `no-repeat` with a fallback background color.
19. Predict how a repeating image changes when the element width grows.
20. Write a short note explaining the repeat choice for a component.

## Coding challenges

### Challenge 1 - Pattern surface

Create a card with a small repeating texture and a solid fallback color. Keep the text legible and check the texture on both small and wide cards.

### Challenge 2 - Corner emblem

Place one decorative emblem in the lower-right corner of a feature panel. Prevent repetition and control its size and position.

### Challenge 3 - Horizontal divider motif

Create a narrow image that repeats horizontally under a heading but does not repeat vertically. Compare it with a CSS border alternative.

### Challenge 4 - Repeat mode experiment

Show the same background asset with `repeat`, `no-repeat`, `repeat-x`, and `repeat-y` in four labeled panels.

### Challenge 5 - Pattern inspection

Use a small image tile with `space` or `round`. Resize the component and document how the tile spacing or scale changes.

## Quick review

- Background images repeat on both axes by default.
- Use `no-repeat` for one image, `repeat-x` for horizontal tiling, and `repeat-y` for vertical tiling.
- Two-value syntax controls horizontal and vertical repeat independently.
- Position and size help place a non-repeating decoration precisely.

| [Previous: Place Images Behind CSS Content](017-place-images-behind-css-content.md) | [Next: Control Background Scrolling](019-control-background-scrolling.md) |
| --- | ---: |
## References

- [background-repeat](https://developer.mozilla.org/en-US/docs/Web/CSS/background-repeat)
