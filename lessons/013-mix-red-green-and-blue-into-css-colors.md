| [Previous: Choose Clear CSS Colors](012-choose-clear-css-colors.md) | [Next: Read and Build Hexadecimal Colors](014-read-and-build-hexadecimal-colors.md) |
| --- | ---: |

# 013 - Mix Red, Green, and Blue into CSS Colors

**Course section:** Color and backgrounds  
**Prerequisites:** Chapter 012 - Choose Clear CSS Colors  
**Core idea:** The `rgb()` function describes a color by setting red, green, and blue channel values.

---

## The three color channels

In the common numeric form, each red, green, or blue channel can range from `0` to `255`. Zero means none of that channel, while 255 means the strongest channel value.

```css
.sample-red { color: rgb(255, 0, 0); }
.sample-green { color: rgb(0, 128, 0); }
.sample-blue { color: rgb(0, 0, 255); }
```

Combining channels produces other colors:

```css
.yellow { background-color: rgb(255, 255, 0); }
.cyan { background-color: rgb(0, 255, 255); }
.magenta { background-color: rgb(255, 0, 255); }
.charcoal { background-color: rgb(42, 48, 54); }
```

White has all three channels at their maximum. Black has all three at zero:

```css
.white { color: rgb(255, 255, 255); }
.black { color: rgb(0, 0, 0); }
```

## Tune colors by changing one channel

Start with a base color and change one value at a time. For example, `rgb(40, 110, 80)` is a muted green. Increasing its red value warms it, while increasing blue makes it cooler.

```css
.leaf { background-color: rgb(40, 110, 80); }
.warm-leaf { background-color: rgb(90, 110, 80); }
.cool-leaf { background-color: rgb(40, 110, 130); }
```

RGB is useful when you want to reason about channel values, compare shades, or create a programmatic color. Numeric RGB colors can also be written with modern space-separated syntax, such as `rgb(40 110 80)`.

## Add alpha transparency

An alpha value controls opacity. In modern syntax, add a slash and a value from 0% to 100%:

```css
.glass-panel {
    background-color: rgb(20 35 50 / 72%);
}
```

Zero percent is fully transparent; 100% is fully opaque. The comma form is also supported: `rgba(20, 35, 50, 0.72)`, where alpha is a number from `0` to `1`.

```css
.soft-shadow { background-color: rgba(0, 0, 0, 0.18); }
.solid-ink { background-color: rgba(0, 0, 0, 1); }
```

Transparency blends the color with what is behind it. Check text contrast after applying alpha, especially when the background can vary.

## RGB compared with named colors

`rgb(255, 0, 0)` and `red` represent the same basic color. RGB can describe many more exact mixtures and allows alpha in the function. Pick the notation that makes the value understandable and consistent with the rest of the project.

## Practice exercises

1. Write RGB for pure red, pure green, and pure blue.
2. Write RGB for white and black.
3. Describe what `rgb(255, 255, 0)` represents.
4. Change one channel in `rgb(40, 110, 80)` to make a warmer variation.
5. Create a light gray by giving all channels similar high values.
6. Create a dark gray with three similar low values.
7. Write modern space-separated RGB syntax for a muted blue.
8. Add 50% alpha using `rgb()` slash syntax.
9. Rewrite `rgba(10, 20, 30, 0.25)` using percentage alpha.
10. Explain the difference between alpha values `0`, `0.5`, and `1`.
11. Make a transparent black overlay and test it over two backgrounds.
12. Identify which channel is strongest in `rgb(30, 160, 90)`.
13. Create three related greens by changing one RGB channel at a time.
14. Explain why a color with alpha can look different over different surfaces.
15. Use RGB for a card background and a contrasting text color.
16. Find a named color and write an RGB alternative for it.
17. Correct an RGB value with a channel above 255.
18. Create a semi-transparent border color for a decorative divider.
19. Predict the result of `rgb(0, 0, 0 / 40%)` and check the syntax.
20. Build a six-swatch palette with an RGB value and a short role label for each.

## Coding challenges

### Challenge 1 - RGB swatch wall

Build a grid of at least nine labeled swatches. Include primary colors, secondary colors, gray shades, and a custom color. Show each RGB value as text inside its swatch.

### Challenge 2 - Transparent overlay

Create a card over an image or colored surface with a translucent dark overlay. Add readable text and compare how the overlay looks over two different backgrounds.

### Challenge 3 - Channel variations

Choose a base RGB color and create five variations by adjusting one channel at a time. Label which channel changed and describe the visual shift.

### Challenge 4 - Build a button palette

Use RGB colors for a button's base, hover, focus outline, and disabled state. Keep the text readable for each state.

### Challenge 5 - Alpha comparison

Place the same RGB color at 20%, 50%, and 80% alpha over both light and dark surfaces. Write down how the apparent colors differ.

## Quick review

- `rgb(red, green, blue)` uses channel values from 0 to 255 in the common integer form.
- Zero means none of a channel; 255 means its strongest value.
- `rgb()` and `rgba()` can express alpha transparency.
- A transparent color blends with the content behind it.

| [Previous: Choose Clear CSS Colors](012-choose-clear-css-colors.md) | [Next: Read and Build Hexadecimal Colors](014-read-and-build-hexadecimal-colors.md) |
| --- | ---: |
## References

- [RGB colors](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/rgb)
