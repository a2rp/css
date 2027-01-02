| [Previous: Name Colors with CSS Keywords](131-name-colors-with-css-keywords.md) | [Next: Create Radial CSS Gradients](133-create-radial-css-gradients.md) |
| --- | ---: |

# 132 - Blend Colors with Linear Gradients

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 131 - Name Colors with CSS Keywords  
**Core idea:** A linear gradient paints a gradual transition between colors along a straight line and can be used wherever an image is accepted.

---

## A simple gradient

```css
.swatch {
    background-image: linear-gradient(#0f766e, #bae6fd);
}
```

The default direction runs from top to bottom. Add an angle or a direction keyword to change it:

```css
.sunset {
    background-image: linear-gradient(110deg, #f97316, #db2777 55%, #312e81);
}

.banner {
    background-image: linear-gradient(to right, #164e63, #67e8f9);
}
```

## Color stops

Color stops control where each color begins or ends. Stops can include positions:

```css
.spectrum {
    background-image: linear-gradient(
        90deg,
        #ef4444 0%,
        #f59e0b 25%,
        #22c55e 50%,
        #3b82f6 75%,
        #8b5cf6 100%
    );
}
```

Two positions for the same color create a hard transition:

```css
.stripes {
    background-image: linear-gradient(90deg, #0f172a 50%, #f8fafc 50%);
}
```

## Transparent overlays

```css
.photo-cover {
    background-image:
        linear-gradient(0deg, rgb(15 23 42 / 88%), transparent 70%),
        url("/images/field.jpg");
    background-size: cover, cover;
    background-position: center;
}
```

Use a gradient overlay to support text placed on a photo, then check contrast in the exact regions where the text appears.

## Repeating gradients

`repeating-linear-gradient()` repeats a color pattern across the background:

```css
.pinstripe {
    background-image: repeating-linear-gradient(
        135deg,
        #e2e8f0 0 8px,
        #f8fafc 8px 16px
    );
}
```

Patterns can become visually busy. Use them with restraint, especially behind text.

## Exercises

1. Create a two-color vertical gradient.
2. Change the direction to 45 degrees.
3. Add three color stops with positions.
4. Create a hard two-color transition.
5. Make a repeating stripe pattern.
6. Add a transparent dark overlay above a photo.
7. Create a gradient border-like stripe as a background layer.
8. Compare a gradient color with a solid color for contrast.
9. Use a CSS custom property as one color stop.
10. Build a subtle background with a low-contrast gradient.
11. Add text on a gradient and evaluate readability at each point.
12. Use two gradients as separate layers.

## Coding challenges

### Challenge 1 - Trail banner

Create a title banner with a photo and a linear overlay gradient. Keep the title in HTML and make its contrast readable at multiple widths.

### Challenge 2 - Progress track

Create a visual progress strip from color stops. Add a separate HTML label that explains what the strip represents.

### Challenge 3 - Gradient collection

Build three cards using a directional gradient, hard-stop gradient, and repeating gradient. Label each example and keep text legible.

## Quick review

- `linear-gradient()` creates a straight-line color transition.
- Direction and stop positions shape the transition.
- Gradients can be layered above images and can use transparency.
- Repeating patterns should not interfere with readable content.

| [Previous: Name Colors with CSS Keywords](131-name-colors-with-css-keywords.md) | [Next: Create Radial CSS Gradients](133-create-radial-css-gradients.md) |
| --- | ---: |
## References

- [linear-gradient()](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/linear-gradient)
