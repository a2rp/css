| [Previous: Mask Elements with CSS](163-mask-elements-with-css.md) | [Next: Shape Masks with SVG](165-shape-masks-with-svg.md) |
| --- | ---: |

# 164 - Fade Masks with CSS Gradients

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 163 - Mask Elements with CSS  
**Core idea:** A gradient used as a mask makes an element fully visible, partly visible, or transparent across a chosen direction.

---

## Fade one edge

```css
.fade-photo {
    mask-image: linear-gradient(to bottom, #000 70%, transparent 100%);
}
```

For the default alpha behavior of a CSS gradient mask, opaque stops reveal the element and transparent stops hide it. The actual color's brightness is not the key; alpha transparency is.

## Fade multiple edges

```css
.soft-frame {
    mask-image: linear-gradient(#000, transparent 8%, #000 22%, #000 78%, transparent 100%);
}
```

Color stops shape where the fade begins and ends. Use transparent color syntax explicitly when more complex colors are involved.

## Combine mask layers

```css
.spotlight-photo {
    mask-image:
        radial-gradient(ellipse at center, #000 45%, transparent 78%),
        linear-gradient(#000, #000);
    mask-composite: intersect;
}
```

Mask compositing values and behavior can be advanced and may differ from simple background layering. Start with one mask layer and add composition only when the effect requires it. Test target browsers.

## Fade a scrollable preview

```css
.preview-fade {
    max-height: 18rem;
    overflow: hidden;
    mask-image: linear-gradient(to bottom, #000 82%, transparent);
}
```

Do not mask text in a way that hides essential instructions without another way to read the full content. A disclosure or explicit “show more” control is often better for text.

## Tune the direction and stops

Use `to right`, `to bottom`, angle values, or radial gradients to choose the fade direction. Short stop ranges make a sharper transition; longer ranges make a gradual fade.

## Exercises

1. Fade an image at the bottom edge.
2. Reverse the fade to reveal only the lower part.
3. Change the transition length by moving the stop positions.
4. Use an angle instead of a direction keyword.
5. Create a radial reveal from the center.
6. Add a mask to an image with `object-fit: cover`.
7. Compare a mask fade with a semi-transparent overlay.
8. Use two mask layers only after confirming the desired composition.
9. Test the effect at different image ratios.
10. Keep a full version accessible if the fade hides text or data.
11. Check the contrast of text placed over a faded image.
12. Provide a fallback if mask rendering is unavailable.

## Coding challenges

### Challenge 1 - Edge fade gallery

Create top, bottom, and side fade examples using linear gradients as masks. Label each direction outside the image.

### Challenge 2 - Spotlight portrait

Create a radial mask that reveals the center of a portrait and softens its edge. Keep the alt text and caption meaningful.

### Challenge 3 - Content preview

Make a visual preview of a long card description. Add an explicit control or destination to access the complete text.

## Quick review

- Gradient masks use alpha to vary visibility.
- Opaque stops reveal; transparent stops conceal.
- Stop positions control how quickly the fade occurs.
- Do not hide essential text without a full-content path.

| [Previous: Mask Elements with CSS](163-mask-elements-with-css.md) | [Next: Shape Masks with SVG](165-shape-masks-with-svg.md) |
| --- | ---: |
## References

- [mask-image](https://developer.mozilla.org/en-US/docs/Web/CSS/mask-image)
