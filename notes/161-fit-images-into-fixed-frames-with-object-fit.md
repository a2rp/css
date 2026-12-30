| [Previous: Wrap Text around CSS Image Shapes](160-wrap-text-around-css-image-shapes.md) | [All chapters](./) |
| --- | ---: |

# 161 - Fit Images into Fixed Frames with Object Fit

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 160 - Wrap Text around CSS Image Shapes  
**Core idea:** `object-fit` controls how replaced content such as an image fits its element box, and `object-position` chooses the visible alignment.

---

## Give the image a frame

`object-fit` is visible when the image has a box whose dimensions may not match the source ratio:

```css
.preview img {
    width: 100%;
    height: 15rem;
    object-fit: cover;
}
```

Without a constrained frame, an image usually keeps its intrinsic ratio and simply sizes itself.

## The object-fit values

- `fill` is the initial value. It stretches content to fill the box and can distort its ratio.
- `contain` fits the entire source inside the box, possibly leaving empty space.
- `cover` fills the box while preserving ratio, cropping excess content.
- `none` uses the object's natural size.
- `scale-down` chooses between `none` and `contain` so the result is not larger than the source.

```css
.fit-contain { object-fit: contain; background: #e2e8f0; }
.fit-cover { object-fit: cover; }
.fit-fill { object-fit: fill; }
```

## Select the crop with object-position

```css
.portrait img {
    width: 100%;
    height: 18rem;
    object-fit: cover;
    object-position: 50% 25%;
}
```

`object-position` accepts keywords, percentages, and lengths. Adjust it so the important subject remains in frame.

## Responsive card images

```css
.gallery-card img {
    display: block;
    width: 100%;
    aspect-ratio: 4 / 3;
    object-fit: cover;
    border-radius: 0.8rem;
}
```

Using `aspect-ratio` reserves a consistent frame. Choose a crop that is appropriate for the image content and provide suitable alternative text.

## Object fit versus background size

`object-fit` applies to the content of replaced elements such as `img` and `video`. `background-size` controls CSS background images. Prefer an HTML image when the image conveys information or needs alternative text.

## Exercises

1. Give an image a fixed frame and compare default sizing with `cover`.
2. Use `contain` and inspect the empty space around a portrait.
3. Use `fill` and identify any ratio distortion.
4. Try `none` and `scale-down` on a small source image.
5. Change `object-position` to focus on a face near the top of an image.
6. Create a consistent 4:3 card image.
7. Compare square and wide frame ratios.
8. Use a background color behind a contained image.
9. Make a video fill a fixed preview area without distortion.
10. Explain when an HTML image is more appropriate than a background.
11. Add alternative text describing an informative image.
12. Test image frames at narrow and wide viewport sizes.

## Coding challenges

### Challenge 1 - Portrait cards

Create a set of cards with different portrait source ratios. Use `cover` and adjust `object-position` so each subject remains visible.

### Challenge 2 - Product preview

Build two product image frames, one using `contain` and one using `cover`. Make the tradeoff clear and ensure the product is not distorted.

### Challenge 3 - Responsive media gallery

Create a responsive grid with a consistent aspect ratio. Use `object-fit` for images and provide captions and meaningful alt text.

## Quick review

- `object-fit` controls content inside a replaced element's box.
- `cover` crops; `contain` may leave empty space; `fill` can distort.
- `object-position` controls which part of the source is visible.
- Use HTML images for meaningful imagery and provide text alternatives.

| [Previous: Wrap Text around CSS Image Shapes](160-wrap-text-around-css-image-shapes.md) | [All chapters](./) |
| --- | ---: |
## References

- [object-fit](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit)
