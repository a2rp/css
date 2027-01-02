| [Previous: Fade Masks with CSS Gradients](164-fade-masks-with-css-gradients.md) | [Next: Design Clear CSS Buttons](166-design-clear-css-buttons.md) |
| --- | ---: |

# 165 - Shape Masks with SVG

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 164 - Fade Masks with CSS Gradients  
**Core idea:** An SVG mask asset can define a scalable silhouette or detailed transparency pattern for a CSS mask.

---

## Create an SVG silhouette mask

An SVG file used as an alpha mask can contain an opaque shape on a transparent canvas:

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300">
    <path fill="white" d="M0 35 Q200 -20 400 35 V265 Q200 320 0 265Z" />
</svg>
```

The shape's alpha channel determines visibility when the CSS mask uses alpha mode. White and black are both fully opaque if their alpha values are both one.

## Apply the SVG as a mask image

```css
.wave-photo {
    display: block;
    width: 100%;
    aspect-ratio: 4 / 3;
    object-fit: cover;
    mask-image: url("/images/wave-mask.svg");
    mask-mode: alpha;
    mask-repeat: no-repeat;
    mask-position: center;
    mask-size: 100% 100%;
}
```

Ensure the mask asset's viewBox and shape proportions fit the target element. Test its scaling at several aspect ratios.

## Inline SVG mask alternative

An SVG can define and apply its own mask:

```html
<svg viewBox="0 0 400 240" role="img" aria-labelledby="masked-title">
    <title id="masked-title">A landscape cropped to a soft arch</title>
    <defs>
        <mask id="arch-mask" mask-type="alpha">
            <path fill="white" d="M0 240V110a200 110 0 0 1 400 0v130Z" />
        </mask>
    </defs>
    <image href="/images/valley.jpg" width="400" height="240" mask="url(#arch-mask)" />
</svg>
```

Inline SVG gives direct control over the vector shape. Add an accessible title or surrounding text when the graphic carries information.

## Alpha and luminance masks

An alpha mask uses transparency to determine visibility. A luminance mask uses brightness, where lighter parts reveal more and darker parts conceal more. Specify the intended mode when using SVG mask sources and verify the asset behavior in target browsers.

## Exercises

1. Create an SVG with a transparent canvas and an opaque circle.
2. Use the SVG file as an alpha mask in CSS.
3. Change its viewBox and observe the scaling.
4. Compare `mask-size: contain` with `100% 100%`.
5. Make an inline SVG mask with a curved path.
6. Compare alpha and luminance behavior with suitable SVG content.
7. Keep the original image text alternative available.
8. Add a title to an informative inline SVG.
9. Test the mask at narrow and wide element ratios.
10. Provide a fallback appearance if the asset fails.
11. Use a vector shape instead of a large raster mask.
12. Keep SVG markup and IDs unique when multiple masks appear on one page.

## Coding challenges

### Challenge 1 - Arch portrait

Create an image with an arch-shaped SVG mask. Keep the image responsive and provide an appropriate caption and alt text.

### Challenge 2 - Logo reveal

Use an SVG silhouette to mask a colored panel. Keep the label outside the masked region so it remains readable.

### Challenge 3 - Mask format comparison

Create a CSS mask asset and an inline SVG mask for similar shapes. Compare scalability, markup, and fallback needs.

## Quick review

- SVG masks can provide detailed scalable shapes.
- In alpha mode, transparent pixels hide and opaque pixels reveal.
- Luminance mode uses brightness to determine visibility.
- Test mask sizing, accessibility, and fallback behavior.

| [Previous: Fade Masks with CSS Gradients](164-fade-masks-with-css-gradients.md) | [Next: Design Clear CSS Buttons](166-design-clear-css-buttons.md) |
| --- | ---: |
## References

- [SVG and CSS masking](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_masking)
