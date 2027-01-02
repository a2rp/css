| [Previous: Mix Red, Green, and Blue into CSS Colors](013-mix-red-green-and-blue-into-css-colors.md) | [Next: Build Color Families with HSL Values](015-build-color-families-with-hsl-values.md) |
| --- | ---: |

# 014 - Read and Build Hexadecimal Colors

**Course section:** Color and backgrounds  
**Prerequisites:** Chapters 012 and 013 - CSS colors and RGB channels  
**Core idea:** A hexadecimal color writes red, green, and blue channel amounts with six base-16 digits after a hash.

---

## Six digits describe three channels

A full hex color has the form `#RRGGBB`. The first pair represents red, the second green, and the third blue. Each pair ranges from `00` to `FF`, where `00` is none and `FF` is the maximum.

```css
.red { color: #ff0000; }
.green { color: #008000; }
.blue { color: #0000ff; }
.white { color: #ffffff; }
.black { color: #000000; }
```

Hexadecimal uses the digits `0` to `9` and letters `a` to `f`. Letter case does not change the color, so `#AABBCC` and `#aabbcc` are equivalent.

## Read each pair

Consider `#2d8064`:

- `2d` is the red channel.
- `80` is the green channel.
- `64` is the blue channel.

Each pair is a compact way to write the 0-to-255 channel values used in RGB. You do not need to convert values mentally for every design. A color picker can help explore values, while understanding the pairs helps you recognize and adjust them.

```css
.forest { background-color: #2d8064; }
.deeper-forest { background-color: #1d6049; }
.misty-forest { background-color: #b9d8cc; }
```

## Three-digit shorthand

When each channel pair repeats the same digit, a six-digit hex color can be shortened:

```css
.same-color { color: #aabbcc; }
.short-color { color: #abc; }
```

`#abc` expands to `#aabbcc`. It is not a general abbreviation for any six-digit color. For example, `#123456` cannot be shortened using the three-digit form.

## Hex alpha

An eight-digit form can add alpha at the end: `#RRGGBBAA`.

```css
.glass {
    background-color: #183044b3;
}
```

The last pair represents opacity: `00` is transparent and `FF` is fully opaque. Hex alpha is compact but can be less obvious to read. `rgb(24 48 68 / 70%)` may communicate the same idea more clearly to a beginner.

## Use hex consistently

Hex values are common in stylesheets and design tools. Keep one notation consistent within a component or project unless a different notation better expresses transparency or a calculation. Named colors and RGB are also valid CSS color choices.

## Practice exercises

1. Identify the red, green, and blue pairs in `#347ab2`.
2. Write hex for pure red, green, and blue.
3. Write hex for black and white.
4. Explain what `00` and `ff` mean in a channel pair.
5. State whether uppercase hex letters change the color.
6. Expand `#4ac` to its six-digit form.
7. Decide whether `#123456` has a valid three-digit shorthand.
8. Identify the alpha pair in `#183044b3`.
9. Compare `#00000000` with `#000000ff`.
10. Set a card background to a custom six-digit hex color.
11. Create three related blue shades by adjusting the blue pair.
12. Explain how hex relates to the three RGB channels.
13. Correct a hex color with a character outside `0` to `9` and `a` to `f`.
14. Write an eight-digit hex color with full opacity.
15. Convert `#aabbcc` to valid three-digit shorthand.
16. Describe why `#abcd` is not the same format as `#aabbcc`.
17. Choose a border hex value that is visible on a pale surface.
18. Make a palette with one dark, one light, and one accent hex color.
19. Add a hex text color and contrasting background to a button.
20. Find every hex value in a sample stylesheet and label its channel pairs.

## Coding challenges

### Challenge 1 - Hex palette cards

Create six color swatches. Show each six-digit hex value and use text contrast appropriate to the swatch background.

### Challenge 2 - Shorthand investigation

Make a page that displays `#abc` beside `#aabbcc`. Add another six-digit value that cannot be shortened and explain why.

### Challenge 3 - Transparent overlay

Build a card using an eight-digit hex background color with alpha. Compare it with an equivalent RGB alpha color and decide which is clearer to maintain.

### Challenge 4 - Brand tokens

Define five hex custom properties for a small site palette and use them across headings, borders, links, buttons, and surfaces.

### Challenge 5 - Decode a mystery color

Choose a hex value, label its red, green, and blue pairs, then create two variants by changing exactly one pair at a time.

## Quick review

- Six-digit hex colors use `#RRGGBB`.
- Each pair represents one channel from `00` through `FF`.
- Three-digit shorthand repeats each digit, so `#abc` expands to `#aabbcc`.
- Eight-digit hex adds alpha as a final pair.

| [Previous: Mix Red, Green, and Blue into CSS Colors](013-mix-red-green-and-blue-into-css-colors.md) | [Next: Build Color Families with HSL Values](015-build-color-families-with-hsl-values.md) |
| --- | ---: |
## References

- [Hexadecimal color values](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)
