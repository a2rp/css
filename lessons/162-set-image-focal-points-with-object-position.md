| [Previous: Fit Images into Fixed Frames with Object Fit](161-fit-images-into-fixed-frames-with-object-fit.md) | [Next: Mask Elements with CSS](163-mask-elements-with-css.md) |
| --- | ---: |

# 162 - Set Image Focal Points with Object Position

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 161 - Fit Images into Fixed Frames with Object Fit  
**Core idea:** `object-position` controls which part of an image or video is aligned inside its content box when the source does not fit exactly.

---

## Start with a fixed frame

`object-position` matters most when the replaced content is cropped or letterboxed by `object-fit`:

```css
.portrait img {
    width: 100%;
    height: 18rem;
    object-fit: cover;
    object-position: center;
}
```

The initial position is centered. `cover` may crop the source to fill the box, so moving the object position changes which part remains visible.

## Use keywords and percentages

```css
.portrait--high img { object-position: center 20%; }
.landscape--left img { object-position: 25% center; }
.landscape--right img { object-position: right center; }
```

Position can use one or two values. Percentages align a point in the source with the corresponding point in the content box. Length offsets are also possible for more specific alignment.

## Apply a focal point per image

```html
<img class="gallery-photo" style="--focus-x: 62%; --focus-y: 28%;"
     src="/images/climber.jpg" alt="A climber approaching a ridge.">
```

```css
.gallery-photo {
    width: 100%;
    aspect-ratio: 4 / 3;
    object-fit: cover;
    object-position: var(--focus-x, 50%) var(--focus-y, 50%);
}
```

Per-image focal values are useful when a set of photographs has different subjects. Keep these values in a class or data model if inline styles do not fit the project conventions.

## Check different aspect ratios

One focal point may not work for every crop. Test the image at the narrowest and widest card sizes and make sure the subject remains visible. If a crop removes important context, choose another aspect ratio or show the full image with `contain`.

## Exercises

1. Make a portrait image fill a wide frame with `cover`.
2. Move its focal point toward the top.
3. Compare `left`, `center`, and percentage positions.
4. Set different focal points for two images in the same grid.
5. Create a custom property for horizontal and vertical focus.
6. Resize the frame and observe how the crop changes.
7. Try `contain` and explain why position may be less visible.
8. Keep a face visible across a narrow and wide layout.
9. Check the source image's intrinsic ratio.
10. Add useful alt text that does not depend on the crop.
11. Test a video element with `object-position`.
12. Choose another image if the necessary subject cannot fit the crop.

## Coding challenges

### Challenge 1 - Portrait collection

Create three portrait cards with different focal points. Keep each subject visible at phone and desktop widths.

### Challenge 2 - Art direction decision

Build one card where cropping works and another where the full image must be visible. Use `cover` and `contain` accordingly.

### Challenge 3 - Focal point controls

Create a small demo with three labeled focal positions. Show how the crop changes without altering the source image.

## Quick review

- `object-position` aligns image content inside its element box.
- It is most noticeable when `object-fit` crops or letterboxes the source.
- Percentages and keywords set the focal point.
- Test focal points across the actual responsive frame sizes.

| [Previous: Fit Images into Fixed Frames with Object Fit](161-fit-images-into-fixed-frames-with-object-fit.md) | [Next: Mask Elements with CSS](163-mask-elements-with-css.md) |
| --- | ---: |
## References

- [object-position](https://developer.mozilla.org/en-US/docs/Web/CSS/object-position)
