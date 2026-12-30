| [Previous: Set the Background Painting Origin](128-set-the-background-painting-origin.md) | [Next: Choose Colors for CSS Interfaces](130-choose-colors-for-css-interfaces.md) |
| --- | ---: |

# 129 - Clip CSS Background Paint

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 128 - Set the Background Painting Origin  
**Core idea:** `background-clip` limits where a background color or image is painted inside an element's box.

---

## Background clip values

- `border-box` paints behind the border area. This is the default.
- `padding-box` paints through the padding but not behind the border.
- `content-box` paints only behind the content area.
- `text` clips a background to the foreground text glyphs in supporting browsers.

```css
.card {
    border: 12px solid #334155;
    padding: 2rem;
    background: linear-gradient(135deg, #dbeafe, #bbf7d0);
    background-clip: padding-box;
}
```

## Clip differs from origin

`background-origin` determines the positioning reference. `background-clip` determines the painting area. They are often adjusted together, but they solve different problems.

```css
.swatch {
    border: 10px solid rgb(15 23 42 / 20%);
    padding: 1.5rem;
    background-image: linear-gradient(120deg, #fda4af, #93c5fd);
    background-origin: border-box;
    background-clip: content-box;
}
```

## Text clipping effect

```css
.gradient-title {
    color: transparent;
    background: linear-gradient(90deg, #075985, #7c3aed);
    background-clip: text;
}
```

Text clipping is a decorative enhancement. Supply a readable fallback text color first, test contrast, and avoid making essential text invisible if the effect is unsupported:

```css
.gradient-title {
    color: #075985;
    background-image: linear-gradient(90deg, #075985, #7c3aed);
    background-clip: text;
}

@supports (background-clip: text) {
    .gradient-title {
        color: transparent;
    }
}
```

Check the actual browser behavior and color contrast before using this technique for prominent text.

## Clip each background layer

Comma-separated `background-clip` values correspond to background layers:

```css
.layer-card {
    background-image: url("/images/stamp.svg"), linear-gradient(#fff, #e2e8f0);
    background-origin: content-box, border-box;
    background-clip: content-box, padding-box;
}
```

## Exercises

1. Compare the default `border-box` with `padding-box`.
2. Add padding and clip a gradient to `content-box`.
3. Set `background-origin` and `background-clip` to different boxes.
4. Use a border with partial transparency to see the painted background beneath it.
5. Add a text clipping effect with a fallback color.
6. Check gradient text contrast against its actual background.
7. Give two layers separate clip values.
8. Verify a background image does not become unreadable decoration behind content.
9. Inspect `background-clip` with developer tools.
10. Compare clipping with a rounded border radius.
11. Test the page in a browser without the text clipping effect.
12. Choose one safe, decorative use of text clipping.

## Coding challenges

### Challenge 1 - Surface swatches

Create three panels that paint backgrounds to the border, padding, and content boxes. Label each panel with regular HTML text.

### Challenge 2 - Gradient headline

Style a decorative headline with a gradient text fill and a solid fallback. Keep it legible and check contrast.

### Challenge 3 - Layer clipping study

Build a two-layer card and assign different origin and clip values to each image. Explain how positioning and painting differ.

## Quick review

- `background-clip` controls the area where backgrounds paint.
- `background-origin` controls the positioning reference.
- `text` can clip a background to glyphs as a visual effect.
- Provide readable fallbacks for decorative text effects.

| [Previous: Set the Background Painting Origin](128-set-the-background-painting-origin.md) | [Next: Choose Colors for CSS Interfaces](130-choose-colors-for-css-interfaces.md) |
| --- | ---: |
## References

- [background-clip](https://developer.mozilla.org/en-US/docs/Web/CSS/background-clip)
