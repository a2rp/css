| [Previous: Style a Dropdown Panel and Items](100-style-a-dropdown-panel-and-items.md) | [Next: Build an Image Sprite Control](102-build-an-image-sprite-control.md) |
| --- | ---: |

# 101 - Build a Responsive Image Gallery

**Course section:** CSS images and navigation  
**Prerequisites:** Chapter 100 - Style a Dropdown Panel and Items  
**Core idea:** Use grid, responsive image sizing, and consistent aspect ratios to create a gallery that adapts to different screen widths.

---

## Create a semantic gallery

Use figures and captions when each image has its own description:

```html
<section class="photo-gallery" aria-labelledby="gallery-title">
    <h1 id="gallery-title">Coastal field notes</h1>
    <div class="photo-gallery__grid">
        <figure class="photo-card">
            <img src="tidepool.jpg" alt="A shallow tidepool reflecting the evening sky">
            <figcaption>Light over the tidepool</figcaption>
        </figure>
        <figure class="photo-card">
            <img src="shoreline.jpg" alt="Small waves crossing a dark pebble shoreline">
            <figcaption>Evening shoreline</figcaption>
        </figure>
    </div>
</section>
```

Write alternative text that describes the image's purpose in context. Use empty alternative text for an image that is purely decorative and already explained by nearby text.

## Create responsive columns

Grid can automatically create as many columns as fit a minimum card size:

```css
.photo-gallery__grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
    gap: 1rem;
}
```

The columns grow to share remaining space and wrap when the container gets narrow.

## Keep image proportions consistent

Set a ratio and use `object-fit: cover` when each thumbnail should fill the same shape:

```css
.photo-card img {
    display: block;
    width: 100%;
    aspect-ratio: 4 / 3;
    object-fit: cover;
}
```

`cover` may crop the image. Use `object-position` to choose which part stays visible:

```css
.photo-card--portrait img {
    object-position: center 25%;
}
```

If the entire image must remain visible, choose `object-fit: contain` and provide a background for any empty space.

## Style captions and focus

```css
.photo-card {
    margin: 0;
    overflow: hidden;
    border: 1px solid #c6d0d9;
    border-radius: 0.75rem;
    background-color: #fff;
}

.photo-card figcaption {
    padding: 0.75rem 1rem;
}
```

If an image is inside a link, add a focus-visible outline to the link. Do not make hover the only way to discover a caption or destination.

## Practice exercises

1. Create a gallery section with a heading.
2. Add figures, images, and captions.
3. Write useful alternative text for informative images.
4. Give decorative images empty alternative text.
5. Build responsive columns with CSS grid and `auto-fit`.
6. Set a shared image aspect ratio.
7. Use `object-fit: cover` and observe image cropping.
8. Change `object-position` to keep a subject visible.
9. Compare `cover` and `contain`.
10. Add spacing between gallery items with `gap`.
11. Style captions without changing the image dimensions.
12. Make an image responsive inside a narrow gallery column.
13. Link an image to a larger version and add focus styling.
14. Explain why cropping should not hide important image content.
15. Test the gallery at phone, tablet, and desktop widths.

## Coding challenges

### Challenge 1 - Shoreline gallery

Create a responsive gallery of six coastal images with captions and useful alternative text. Use a consistent crop and adjust at least one image with `object-position`.

### Challenge 2 - Full-image collection

Create a second gallery where every full image must be visible. Use `object-fit: contain`, add a background for empty space, and compare it with the cropped gallery.

### Challenge 3 - Linked image cards

Make each gallery item a link to a detail page. Keep the image and caption understandable, provide a visible keyboard focus ring, and test the link with Tab and Enter.

## Quick review

- Use figure and caption markup when images have individual descriptions.
- Grid can create responsive gallery columns.
- `aspect-ratio` and `object-fit` control thumbnail shape and cropping.
- `object-position` chooses which part of a cropped image remains visible.
- Keep alternative text and link focus states meaningful.

| [Previous: Style a Dropdown Panel and Items](100-style-a-dropdown-panel-and-items.md) | [Next: Build an Image Sprite Control](102-build-an-image-sprite-control.md) |
| --- | ---: |
## References

- [CSS images](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_images)
