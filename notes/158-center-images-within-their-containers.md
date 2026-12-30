| [Previous: Show Images in a Responsive Dialog](157-show-images-in-a-responsive-dialog.md) | [Next: Adjust Image Appearance with CSS Filters](159-adjust-image-appearance-with-css-filters.md) |
| --- | ---: |

# 158 - Center Images within Their Containers

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 157 - Show Images in a Responsive Dialog  
**Core idea:** Choose a centering method based on whether the image is a standalone element or one item within a layout.

---

## Center a block image horizontally

```css
.photo {
    display: block;
    width: min(100%, 42rem);
    margin-inline: auto;
}
```

`margin-inline: auto` distributes remaining inline space when the block has a constrained width. `display: block` removes inline baseline behavior.

## Center the image with flexbox

```css
.photo-frame {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 20rem;
}

.photo-frame img {
    max-width: 100%;
    max-height: 100%;
    object-fit: contain;
}
```

Flexbox centers the child within the available main and cross axes. Ensure the container has a size in the axis where vertical centering is expected.

## Center with grid

```css
.photo-frame {
    display: grid;
    place-items: center;
    min-height: 20rem;
}
```

Grid's `place-items` is a concise way to center a single item on both axes.

## Center a captioned image

```html
<figure class="figure">
    <img src="/images/forest.jpg" alt="A narrow trail under tall trees.">
    <figcaption>A quiet walk beneath the canopy.</figcaption>
</figure>
```

```css
.figure {
    display: grid;
    justify-items: center;
    gap: 0.5rem;
    margin-inline: auto;
    text-align: center;
}

.figure img {
    max-width: 100%;
    height: auto;
}
```

## Avoid centering hacks

Do not add arbitrary left margins or position offsets when flexbox, grid, or auto margins express the layout directly. If an image has an intrinsic width wider than the viewport, constrain it before centering.

## Exercises

1. Center a block image with auto inline margins.
2. Set a maximum width and preserve the image ratio.
3. Center an image in both axes with flexbox.
4. Center a single image with grid `place-items`.
5. Add a caption and center the figure as a group.
6. Remove the container height and observe vertical centering behavior.
7. Test a portrait image and a wide landscape image.
8. Ensure images shrink on narrow screens.
9. Compare a centered image with `text-align: center` on its parent.
10. Avoid absolute positioning when normal layout can center the image.
11. Add a border to the frame and inspect the centered space.
12. Check that a long caption still aligns and wraps correctly.

## Coding challenges

### Challenge 1 - Centered feature image

Create a centered feature figure with a maximum width, responsive image sizing, and a caption that remains aligned at phone width.

### Challenge 2 - Preview frame

Build a fixed-height preview frame that centers both portrait and landscape images without distortion.

### Challenge 3 - Method comparison

Create three panels demonstrating auto margins, flexbox, and grid centering. Add a label describing when each method is useful.

## Quick review

- Use auto margins for a constrained block image.
- Use flexbox or grid to center within a container on two axes.
- Give the container a size for vertical centering.
- Constrain image dimensions and preserve its ratio.

| [Previous: Show Images in a Responsive Dialog](157-show-images-in-a-responsive-dialog.md) | [Next: Adjust Image Appearance with CSS Filters](159-adjust-image-appearance-with-css-filters.md) |
| --- | ---: |
## References

- [object-fit](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit)
