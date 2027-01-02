| [Previous: Set Image Focal Points with Object Position](162-set-image-focal-points-with-object-position.md) | [Next: Fade Masks with CSS Gradients](164-fade-masks-with-css-gradients.md) |
| --- | ---: |

# 163 - Mask Elements with CSS

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 162 - Set Image Focal Points with Object Position  
**Core idea:** A CSS mask controls which parts of an element remain visible by using the transparency or brightness of another image.

---

## Apply an image mask

```css
.masked-photo {
    width: min(100%, 36rem);
    mask-image: url("/images/soft-circle-mask.png");
    mask-repeat: no-repeat;
    mask-size: contain;
    mask-position: center;
}
```

In an alpha mask, transparent mask pixels hide the element and opaque pixels reveal it. Partly transparent pixels create partly visible areas. The mask itself is not a replacement for meaningful content or alternative text.

## Mask a generated shape

```css
.fade-card {
    mask-image: linear-gradient(to bottom, #000 65%, transparent 100%);
}
```

For mask images, alpha controls visibility. Black and white are both opaque in alpha mode unless transparency differs. A later lesson focuses on gradient masks.

## Mask sizing and positioning

```css
.badge-art {
    mask-image: url("/images/badge-shape.svg");
    mask-repeat: no-repeat;
    mask-size: 100% 100%;
    mask-position: center;
}
```

Treat the source shape like a background image: size, repeat, and position affect how the mask aligns. If the asset is not available, the masked content may not appear as intended, so provide a fallback appearance.

## Mask versus clip path

`clip-path` defines a geometric clipping region with sharp boundaries. A mask can use partial transparency for soft fades and textured edges. Choose the simpler option for the effect.

## Exercises

1. Apply a transparent PNG as an alpha mask.
2. Move the mask with `mask-position`.
3. Resize it with `mask-size`.
4. Repeat the mask and compare with `no-repeat`.
5. Create a simple gradient mask.
6. Compare a hard `clip-path` shape with a soft mask.
7. Check how transparent and opaque pixels affect visibility.
8. Add a fallback background behind a masked shape.
9. Keep text content available outside the masked effect.
10. Test the mask source at different element aspect ratios.
11. Inspect the result if the mask file path is invalid.
12. Decide whether a simple clip path would be easier to maintain.

## Coding challenges

### Challenge 1 - Soft-edge photo

Create a photo with a soft circular or irregular edge using an alpha mask. Keep informative alt text in the image element.

### Challenge 2 - Decorative logo reveal

Mask a decorative colored panel with a logo silhouette. Ensure the surrounding heading or label remains readable without the effect.

### Challenge 3 - Mask comparison

Show an alpha mask, a gradient mask, and a clip path. Add labels explaining the visible differences.

## Quick review

- A mask controls visibility through image alpha or mask luminance mode.
- Size, repeat, and position determine how the mask aligns.
- Masks can create soft edges; clip paths define geometric clipping.
- Important content needs a fallback that does not depend on masking.

| [Previous: Set Image Focal Points with Object Position](162-set-image-focal-points-with-object-position.md) | [Next: Fade Masks with CSS Gradients](164-fade-masks-with-css-gradients.md) |
| --- | ---: |
## References

- [CSS masking](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_masking)
