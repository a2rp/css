| [Previous: Add Decorative Content with CSS](093-add-decorative-content-with-css.md) | [Next: Build a Hover-Reveal Feature Card](095-build-a-hover-reveal-feature-card.md) |
| --- | ---: |

# 094 - Adjust Image Transparency and Overlays

**Course section:** CSS images and navigation  
**Prerequisites:** Chapter 093 - Add Decorative Content with CSS  
**Core idea:** Use opacity for an entire element, alpha colors for a translucent background, and overlays when text must remain fully opaque.

---

## Fade an entire image

The `opacity` property controls how transparent the whole element is, including its descendants:

```css
.preview-image {
    opacity: 0.65;
}
```

The value ranges from `0` for fully transparent to `1` for fully opaque. A partially transparent image shows the content behind it.

## Change opacity on hover

An image can become clearer when hovered, with a transition for a gradual change:

```css
.preview-image {
    opacity: 0.7;
    transition: opacity 180ms ease;
}

.preview-image:hover {
    opacity: 1;
}
```

Hover is not available to every input method. Do not use hover as the only way to reveal information or operate a control.

## Make only the background translucent

Use an alpha color when text and other children should remain opaque:

```css
.caption {
    color: #fff;
    background-color: rgb(10 25 38 / 78%);
}
```

Applying `opacity` to `.caption` would fade both its background and its text. An alpha color changes only the background paint.

## Add a gradient overlay

A gradient can help text remain readable on top of an image:

```css
.image-card {
    position: relative;
    overflow: hidden;
}

.image-card::after {
    position: absolute;
    inset: 40% 0 0;
    background: linear-gradient(transparent, rgb(0 0 0 / 80%));
    content: "";
    pointer-events: none;
}
```

Keep the title and description in actual HTML elements above the overlay. Test text contrast against the different portions of the image.

## Understand opacity and stacking

An element with opacity below `1` creates a stacking context. Layering changes may therefore behave differently than expected when the transparent element has positioned descendants. Use a clear layer plan for overlapping content.

## Practice exercises

1. Set an image opacity to `0.5`.
2. Compare opacity values `0`, `0.35`, `0.7`, and `1`.
3. Add an opacity transition to an image.
4. Change an image opacity on hover.
5. Explain why the hover effect cannot be the only way to reveal a control.
6. Apply opacity to a parent with text and observe that the text fades too.
7. Replace parent opacity with an alpha background color.
8. Add a dark translucent caption behind white text.
9. Add a gradient overlay to the bottom of a photo card.
10. Put the heading and description in real HTML above the overlay.
11. Check text contrast over a light and a dark image region.
12. Add `pointer-events: none` to a purely decorative overlay.
13. Explain how opacity can create a stacking context.
14. Compare an image with built-in transparency and a CSS opacity effect.
15. Test the effect with keyboard focus and touch interaction.

## Coding challenges

### Challenge 1 - Photo caption card

Create a photo card with a gradient overlay and a caption in HTML. Keep the caption readable, fully opaque, and visible without relying on hover.

### Challenge 2 - Image state gallery

Build a gallery where images change opacity on hover and focus. Provide visible controls or labels that remain useful on touch devices.

### Challenge 3 - Layer check

Create a transparent image layer with a positioned badge. Inspect its stacking context and adjust the layer order without using arbitrary huge values.

## Quick review

- `opacity` affects the entire element and its descendants.
- Alpha colors can make only a background translucent.
- A gradient overlay can improve text contrast over an image.
- Keep important captions in HTML and readable in every interaction state.
- Opacity below `1` creates a stacking context.

| [Previous: Add Decorative Content with CSS](093-add-decorative-content-with-css.md) | [Next: Build a Hover-Reveal Feature Card](095-build-a-hover-reveal-feature-card.md) |
| --- | ---: |
## References

- [opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity)
