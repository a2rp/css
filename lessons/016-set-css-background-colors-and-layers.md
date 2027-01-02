| [Previous: Build Color Families with HSL Values](015-build-color-families-with-hsl-values.md) | [Next: Place Images Behind CSS Content](017-place-images-behind-css-content.md) |
| --- | ---: |

# 016 - Set CSS Background Colors and Layers

**Course section:** Color and backgrounds  
**Prerequisites:** Chapters 012 to 015 - CSS color formats  
**Core idea:** Background properties control an element's surface and can layer colors and images behind its content.

---

## Set a background color

Use `background-color` to paint an element's background:

```css
.profile-card {
    color: #202830;
    background-color: #f3f6f4;
    padding: 1.5rem;
}
```

The background is painted behind the content and padding. By default, the background color extends beneath the border area, but the border itself is drawn on top.

## Transparent backgrounds

`transparent` means that the element adds no opaque background color of its own:

```css
.quiet-panel {
    background-color: transparent;
}
```

The color or image behind the panel can show through. A semi-transparent color also lets some of the background through:

```css
.overlay {
    background-color: rgb(12 20 28 / 70%);
}
```

## Background images

The `background-image` property can display an image behind an element's content:

```css
.hero {
    background-image: url("../images/mountain-trail.jpg");
}
```

The image URL in a stylesheet is resolved relative to the CSS file. Background images are decorative by default and do not provide alternative text. If an image carries important information, use an HTML `<img>` with useful `alt` text.

## Multiple background layers

CSS allows a comma-separated list of background images. The first listed image is painted closest to the viewer, followed by later layers and the background color.

```css
.hero {
    background-color: #183b35;
    background-image:
        linear-gradient(rgb(0 0 0 / 35%), rgb(0 0 0 / 35%)),
        url("../images/forest-path.jpg");
}
```

Here the translucent gradient sits over the photo and helps text stand out. The background color remains a fallback if the image is unavailable. Multiple layers can each receive their own size and position in later background properties.

## Background and foreground readability

Always check that content remains readable over a background image or color. A dark gradient over a busy photo can improve contrast, but it does not replace readable text sizing or adequate foreground contrast. If the image is essential content, use an image element instead of a background.

## Practice exercises

1. Give a card a light background color and dark text.
2. Set an element background to `transparent` and describe what becomes visible.
3. Add a semi-transparent dark background to a caption panel.
4. Explain how the background color differs from the `color` property.
5. Create a photo background with a solid fallback color.
6. Add a translucent gradient layer above a background image.
7. Explain which background image layer appears closest to the viewer.
8. Correct a stylesheet image URL based on its location relative to the CSS file.
9. Decide whether a meaningful diagram should use CSS background or an HTML image.
10. Add a light panel background to improve text contrast over a page.
11. Create two color layers with alpha and observe how they blend.
12. Explain why an image background does not provide `alt` text.
13. Set a background fallback color for a hero image.
14. Use a gradient and image together in one `background-image` declaration.
15. Make text readable over a dark photograph.
16. Add a unique background to one component using a class.
17. Explain what happens when a background image cannot be loaded.
18. Compare an opaque background color with a partially transparent one.
19. Create a colored section with padding and a visible border.
20. Inspect a layered background and label each layer from front to back.

## Coding challenges

### Challenge 1 - Photo hero

Build a hero section with a background photo, fallback color, dark overlay, and readable heading. Keep all text as HTML content.

### Challenge 2 - Surface system

Create three card types with different background colors from one small palette. Keep text and border contrast clear.

### Challenge 3 - Layered landscape

Combine a gradient and a photo background. Add an additional visual layer such as a subtle pattern and document which layer appears on top.

### Challenge 4 - Decorative versus meaningful image

Create one decorative background texture and one meaningful image. Use CSS for the decoration and an HTML image with alternative text for the meaningful image.

### Challenge 5 - Transparency study

Place opaque and translucent panels over light, dark, and photographic surfaces. Adjust text colors and opacity so every version remains readable.

## Quick review

- `background-color` sets an element's surface color.
- Transparent backgrounds reveal what is behind them.
- Background images are decorative; meaningful images need HTML and alternative text.
- Multiple background images form layers, with the first layer closest to the viewer.
- A fallback color and readable foreground content improve resilience.

| [Previous: Build Color Families with HSL Values](015-build-color-families-with-hsl-values.md) | [Next: Place Images Behind CSS Content](017-place-images-behind-css-content.md) |
| --- | ---: |
## References

- [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color)
