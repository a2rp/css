| [Previous: Adjust Image Appearance with CSS Filters](159-adjust-image-appearance-with-css-filters.md) | [Next: Fit Images into Fixed Frames with Object Fit](161-fit-images-into-fixed-frames-with-object-fit.md) |
| --- | ---: |

# 160 - Wrap Text around CSS Image Shapes

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 159 - Adjust Image Appearance with CSS Filters  
**Core idea:** `shape-outside` changes how inline text flows around a floated element, while `clip-path` changes what part of an element is visibly painted.

---

## Wrap text around a circle

`shape-outside` works with floated elements. It defines the area that surrounding inline content flows around.

```html
<article class="story">
    <img class="story__portrait" src="/images/guide.jpg" alt="Field guide Mara Chen beside a trail marker.">
    <h2>Walking the ridge path</h2>
    <p>The trail rises above the valley and follows the curve of the old ridge...</p>
</article>
```

```css
.story__portrait {
    float: left;
    width: 10rem;
    aspect-ratio: 1;
    margin: 0 1.25rem 1rem 0;
    border-radius: 50%;
    object-fit: cover;
    shape-outside: circle(50%);
    shape-margin: 0.75rem;
}
```

`shape-margin` adds space around the shape used for text flow. Keep the image's margin as well if needed for the float's box.

## Use ellipse and polygon shapes

```css
.oval-image {
    shape-outside: ellipse(48% 38% at 50% 50%);
}

.angled-image {
    shape-outside: polygon(0 0, 100% 12%, 85% 100%, 0 82%);
}
```

The shape coordinates are based on the float's reference box. Adjust the values to match the visible image silhouette.

## `shape-outside` is not `clip-path`

`shape-outside` affects text flow around a float. It does not hide the image pixels. `clip-path` clips the visible rendering but does not by itself make nearby text wrap around the clipped contour.

```css
.clipped-art {
    clip-path: circle(48% at 50% 50%);
}
```

You can use both properties when the visual shape and text wrapping should match, but test the result with different image ratios and text lengths.

## Use image alpha as a shape

`shape-outside: url(...)` can derive a shape from the alpha channel of an image. The image must be available and have transparent regions that define a useful contour. Provide a fallback shape where possible.

```css
.leaf-image {
    shape-outside: circle(48%);
    shape-outside: url("/images/leaf-silhouette.png");
}
```

## Exercises

1. Float an image to the left of a paragraph.
2. Add `shape-outside: circle()` and compare the text flow.
3. Set `shape-margin` to create additional clearance.
4. Use an ellipse for a wide image.
5. Create a polygon shape and adjust each point.
6. Apply `clip-path` and observe that text flow does not follow it by itself.
7. Use both clipping and text wrapping on a matching shape.
8. Check the layout when the text is much shorter.
9. Confirm the float does not obscure a heading.
10. Add a cleared section after the article if needed.
11. Test a fallback when the shape image cannot load.
12. Keep the page readable if the shape effect is unsupported.

## Coding challenges

### Challenge 1 - Portrait article

Create a short article with a circular portrait floated into the text. Use `shape-outside` and enough spacing to keep words clear of the image.

### Challenge 2 - Polygon wrap

Design a text wrap around a polygon-shaped image. Compare the flow shape with a visible `clip-path` outline.

### Challenge 3 - Editorial image

Build a long-form article with an image shape on desktop and a normal block image on a narrow screen. Keep DOM reading order unchanged.

## Quick review

- `shape-outside` controls text flow around a float.
- `shape-margin` adds distance between the shape and text.
- `clip-path` changes visible pixels, not surrounding text flow.
- Test text length, image ratio, and a simple narrow-screen fallback.

| [Previous: Adjust Image Appearance with CSS Filters](159-adjust-image-appearance-with-css-filters.md) | [Next: Fit Images into Fixed Frames with Object Fit](161-fit-images-into-fixed-frames-with-object-fit.md) |
| --- | ---: |
## References

- [shape-outside](https://developer.mozilla.org/en-US/docs/Web/CSS/shape-outside)
