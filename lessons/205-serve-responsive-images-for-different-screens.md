| [Previous: Choose Breakpoints from Content](204-choose-breakpoints-from-content.md) | [Next: Scale Videos and Embedded Media](206-scale-videos-and-embedded-media.md) |
| --- | ---: |

# 205 - Serve Responsive Images for Different Screens

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 204 - Choose Breakpoints from Content  
**Core idea:** Responsive images can select a suitable source file for the rendered size or choose a different crop for a different viewport.

## Offer resolution choices with srcset

~~~html
<img
    src="/images/harbor-800.jpg"
    srcset="/images/harbor-400.jpg 400w,
            /images/harbor-800.jpg 800w,
            /images/harbor-1400.jpg 1400w"
    sizes="(max-width: 40rem) 100vw, 50vw"
    alt="Boats tied along the harbor wall at sunrise">
~~~

The width descriptors describe each source file's intrinsic width. sizes tells the browser how wide the image is expected to render at different viewport conditions. The browser uses this information and device resolution to choose a source.

## Use art direction with picture

~~~html
<picture>
    <source media="(max-width: 40rem)" srcset="/images/climber-tall.jpg">
    <img
        src="/images/climber-wide.jpg"
        alt="A climber crossing a ridge above the valley">
</picture>
~~~

The picture element can select a composition suited to a viewport. The img remains the fallback and carries the alternative text.

## Make images fit their container

~~~css
img {
    display: block;
    max-width: 100%;
    height: auto;
}
~~~

Use width and height attributes in HTML when known so browsers can reserve the correct aspect ratio before the image loads. Use object-fit when a fixed crop is part of the design.

## Exercises

1. Add three image candidates with width descriptors.
2. Write a sizes value for a full-width image on small screens.
3. Use picture for a different mobile crop.
4. Keep alt text on the img element.
5. Add width and height attributes.
6. Make images fluid with max-width.
7. Compare a candidate set with a single oversized image.
8. Test at multiple viewport widths.
9. Check whether the image is cropped or resized.
10. Choose meaningful art direction.
11. Avoid duplicating a source candidate unnecessarily.
12. Verify the fallback image works.

## Coding challenges

### Challenge 1 - Responsive landscape

Serve several resolutions of a landscape image and describe its rendered width with sizes.

### Challenge 2 - Portrait art direction

Use a taller crop on narrow screens and a wider crop on desktop while preserving an appropriate alt description.

### Challenge 3 - Image performance review

Audit a page for oversized image files, missing dimensions, and images that should use responsive source selection.

## Quick review

- srcset with width descriptors offers resolution choices.
- sizes describes the rendered slot width.
- picture supports art direction.
- Keep alternative text and intrinsic dimensions on the img.

| [Previous: Choose Breakpoints from Content](204-choose-breakpoints-from-content.md) | [Next: Scale Videos and Embedded Media](206-scale-videos-and-embedded-media.md) |
| --- | ---: |
## References

- [Responsive images](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Responsive_images)
