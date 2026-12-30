| [Previous: Add Directional Arrows to CSS Tooltips](153-add-directional-arrows-to-css-tooltips.md) | [Next: Apply Visual Effects to Images](155-apply-visual-effects-to-images.md) |
| --- | ---: |

# 154 - Style Images for Responsive Pages

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 153 - Add Directional Arrows to CSS Tooltips  
**Core idea:** Responsive image rules let images fit their containers while preserving their ratio, alignment, and visual role.

---

## Prevent images from overflowing

```css
img {
    max-width: 100%;
    height: auto;
}
```

`max-width: 100%` lets an image shrink to fit its containing block. `height: auto` preserves the intrinsic aspect ratio when width changes.

## Style images in figures

```html
<figure class="story-figure">
    <img src="/images/river-path.jpg" alt="A footpath follows a river through a green valley.">
    <figcaption>The river path after a morning rain.</figcaption>
</figure>
```

```css
.story-figure {
    margin: 0;
}

.story-figure img {
    display: block;
    width: 100%;
    border-radius: 1rem;
}

.story-figure figcaption {
    margin-block-start: 0.5rem;
    color: #52635a;
}
```

Use a useful `alt` for an informative image. Use empty alt text for an image that is purely decorative and repeats no essential information.

## Rounded image styles

```css
.portrait {
    width: 8rem;
    aspect-ratio: 1;
    border-radius: 50%;
    object-fit: cover;
}

.thumbnail {
    border: 1px solid #cbd5e1;
    border-radius: 0.75rem;
}
```

`object-fit` is useful when an image has a fixed box and should crop or contain inside it. It is covered in detail in a later chapter.

## Align an image

An image is inline by default. `display: block` removes the baseline gap and makes centering with auto margins straightforward:

```css
.centered-photo {
    display: block;
    width: min(100%, 42rem);
    margin-inline: auto;
}
```

## Exercises

1. Make all images shrink within their container.
2. Add `height: auto` and resize the image.
3. Use `display: block` to remove the inline baseline gap.
4. Center a fixed maximum-width image.
5. Create a circular portrait with `aspect-ratio`.
6. Add a border and rounded corners to a thumbnail.
7. Place a photo in a `figure` with a caption.
8. Write useful alt text for an informative photo.
9. Use an empty alt for a decorative divider image.
10. Compare an image with intrinsic sizing and one cropped to a fixed ratio.
11. Check that captions wrap on narrow screens.
12. Avoid setting both width and height without choosing how to fit the image.

## Coding challenges

### Challenge 1 - Responsive story image

Build a figure with a full-width image, caption, rounded corners, and useful alt text. Confirm it fits a phone viewport.

### Challenge 2 - Portrait set

Create square, rounded-square, and circular portraits with consistent dimensions. Use `object-fit` for images that have different source ratios.

### Challenge 3 - Image alignment page

Create left-aligned, centered, and full-bleed image examples. Keep captions and reading order consistent.

## Quick review

- `max-width: 100%` helps images fit containers.
- `height: auto` preserves intrinsic ratio when width changes.
- `figure` and `figcaption` group an image and its caption.
- Alternative text depends on whether the image conveys information.

| [Previous: Add Directional Arrows to CSS Tooltips](153-add-directional-arrows-to-css-tooltips.md) | [Next: Apply Visual Effects to Images](155-apply-visual-effects-to-images.md) |
| --- | ---: |
## References

- [Responsive images](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Responsive_images)
