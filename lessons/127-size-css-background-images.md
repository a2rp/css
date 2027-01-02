| [Previous: Layer Images and Colors in CSS Backgrounds](126-layer-images-and-colors-in-css-backgrounds.md) | [Next: Set the Background Painting Origin](128-set-the-background-painting-origin.md) |
| --- | ---: |

# 127 - Size CSS Background Images

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 126 - Layer Images and Colors in CSS Backgrounds  
**Core idea:** `background-size` controls how a background image fits its positioning area, with `cover` and `contain` serving different goals.

---

## Specify dimensions

Set one length to control width while the other dimension remains `auto`, preserving the image ratio. Set two lengths to control both dimensions, which may distort the image.

```css
.banner {
    background-image: url("/images/river.jpg");
    background-size: 24rem auto;
}
```

Percentages size the image relative to its background positioning area:

```css
.banner {
    background-size: 100% auto;
}
```

## `cover` and `contain`

- `cover` scales the image until the positioning area is fully covered. Some image edges may be cropped.
- `contain` scales the image until the entire image fits. Empty space may remain around it.

```css
.photo-cover {
    background-size: cover;
    background-position: center;
}

.logo-tile {
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
}
```

Choose `cover` for a full surface image when cropping is acceptable. Choose `contain` when the whole graphic must remain visible.

## Multiple background sizes

Each comma-separated size corresponds to a background image layer:

```css
.poster {
    background-image:
        radial-gradient(circle, #fff 1px, transparent 2px),
        url("/images/night-sky.jpg");
    background-size: 24px 24px, cover;
    background-position: 0 0, center;
    background-repeat: repeat, no-repeat;
}
```

## Choose the crop with position

Sizing and positioning work together. A `cover` image centered on its subject may crop differently from one aligned to the top:

```css
.portrait-cover {
    background-size: cover;
    background-position: center 30%;
}
```

If the image is meaningful, use an HTML image with `object-fit` and `object-position` instead of a background so assistive technology can receive its text alternative.

## Exercises

1. Set a background image to `cover` and resize its container.
2. Change `cover` to `contain` and note the empty space.
3. Set a specific width and keep the image ratio with `auto`.
4. Set two numeric dimensions and observe the distortion.
5. Align a cover image to the top rather than the center.
6. Set sizes for two background layers.
7. Create a logo tile that shows the entire graphic without repeating.
8. Compare `background-size: 100% 100%` with `cover`.
9. Test a portrait image inside a wide card.
10. Consider which crop keeps the subject visible at mobile width.
11. Replace an informative background with an HTML image and `object-fit`.
12. Check the fallback surface if the image cannot load.

## Coding challenges

### Challenge 1 - Responsive cover

Create a page cover that fills its container at three aspect ratios. Adjust `background-position` to keep the important subject visible.

### Challenge 2 - Logo panel

Make a logo tile where the full image remains visible across several container sizes. Use `contain`, prevent repetition, and choose a fallback color.

### Challenge 3 - Two-layer poster

Combine a repeating texture with a cover photograph. Set each layer's size, position, and repeat mode independently.

## Quick review

- `cover` fills the area and may crop.
- `contain` shows the full image and may leave empty space.
- Width and height values can preserve or distort the source ratio.
- Use position to choose the crop and HTML images for meaningful imagery.

| [Previous: Layer Images and Colors in CSS Backgrounds](126-layer-images-and-colors-in-css-backgrounds.md) | [Next: Set the Background Painting Origin](128-set-the-background-painting-origin.md) |
| --- | ---: |
## References

- [background-size](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size)
