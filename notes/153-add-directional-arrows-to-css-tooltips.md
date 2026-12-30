| [Previous: Reveal Helpful CSS Tooltips](152-reveal-helpful-css-tooltips.md) | [Next: Style Images for Responsive Pages](154-style-images-for-responsive-pages.md) |
| --- | ---: |

# 153 - Add Directional Arrows to CSS Tooltips

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 152 - Reveal Helpful CSS Tooltips  
**Core idea:** A tooltip arrow is decorative geometry that can be drawn with a pseudo-element using borders or `clip-path`.

---

## Use a border triangle

```css
.help-tip__bubble {
    position: absolute;
    background: #172033;
}

.help-tip__bubble::after {
    position: absolute;
    inset-block-start: 100%;
    inset-inline-start: 50%;
    width: 0;
    height: 0;
    border: 0.45rem solid transparent;
    border-block-start-color: #172033;
    transform: translateX(-50%);
    content: "";
}
```

The transparent border sides form a triangle. The colored side determines which direction it points toward.

## Use a rotated square

```css
.help-tip__bubble::after {
    position: absolute;
    inset-block-end: -0.3rem;
    inset-inline-start: calc(50% - 0.3rem);
    width: 0.6rem;
    height: 0.6rem;
    background: inherit;
    transform: rotate(45deg);
    content: "";
}
```

The rotated square can blend with the tooltip background, but check that it does not cover the text or create an unwanted seam.

## Use `clip-path`

```css
.tooltip-arrow {
    width: 1rem;
    height: 0.6rem;
    background: #172033;
    clip-path: polygon(0 0, 100% 0, 50% 100%);
}
```

An explicit element offers more control than a pseudo-element when the arrow placement is complex. The arrow should be decorative and not contain necessary text.

## Position arrows in other directions

For a tooltip above a trigger, the arrow points down. For a tooltip below, the arrow points up. Side placements need a triangle rotated or shaped toward the trigger. Use logical properties so start and end placement adapts to writing direction.

## Exercises

1. Draw a downward arrow with transparent borders.
2. Change the colored border side to point upward.
3. Center the arrow under its tooltip.
4. Make a rotated-square arrow and compare its seams.
5. Draw a triangle with `clip-path`.
6. Move the tooltip below its trigger and reverse the arrow direction.
7. Keep the arrow clear of tooltip text.
8. Check arrow alignment when tooltip content wraps.
9. Test left and right placement near viewport edges.
10. Use logical properties for inline alignment.
11. Confirm the arrow does not convey information by itself.
12. Remove the arrow and verify that the tooltip still makes sense.

## Coding challenges

### Challenge 1 - Placement set

Create top, bottom, left, and right tooltip variants with arrows pointing to the trigger. Keep the content inside a narrow viewport.

### Challenge 2 - Arrow construction comparison

Build the same arrow using borders, a rotated square, and `clip-path`. Compare alignment and background seams.

### Challenge 3 - Reusable tooltip component

Style a tooltip with a custom property for its surface color and arrow size. Keep its accessible behavior from the previous chapter.

## Quick review

- A pseudo-element can draw a decorative tooltip arrow.
- Border triangles use one visible border and transparent sides.
- `clip-path` can define a clear polygon.
- Match arrow direction to tooltip placement and keep it decorative.

| [Previous: Reveal Helpful CSS Tooltips](152-reveal-helpful-css-tooltips.md) | [Next: Style Images for Responsive Pages](154-style-images-for-responsive-pages.md) |
| --- | ---: |
## References

- [CSS borders and generated content](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_borders_and_box_decorations)
