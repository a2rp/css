| [Previous: Move and Rotate Elements in Two Dimensions](139-move-and-rotate-elements-in-two-dimensions.md) | [Next: Skew Shapes with Two-Dimensional Transforms](141-skew-shapes-with-two-dimensional-transforms.md) |
| --- | ---: |

# 140 - Scale Elements Without Changing Their Layout

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 139 - Move and Rotate Elements in Two Dimensions  
**Core idea:** Scale transforms enlarge or shrink an element visually while its original layout space remains unchanged.

---

## Scale in both directions

```css
.preview:hover {
    transform: scale(1.05);
}
```

A value above one enlarges the element; a value between zero and one shrinks it. Negative scale values can flip an element, but are rarely appropriate for ordinary UI text.

## Scale one axis

```css
.progress-fill {
    transform: scaleX(0.7);
    transform-origin: left center;
}
```

`scaleX()` and `scaleY()` change only one axis. Choose an origin so the element grows from the intended edge.

## Use the individual transform property

Modern CSS includes a standalone `scale` property:

```css
.tile {
    scale: 1;
    transition: scale 180ms ease;
}

.tile:hover {
    scale: 1.03;
}
```

Individual transform properties can be easier to compose with `translate` and `rotate`. Test interactions with any other transform declaration on the same element.

## Prevent overlap

Scaling does not reserve more space. A scaled item may overlap neighbors or be clipped by an ancestor. Add enough gap, adjust stacking intentionally, and avoid scaling essential controls so far that the pointer target becomes confusing.

```css
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
    gap: 1.5rem;
}

.card:hover {
    transform: scale(1.02);
}
```

## Respect motion preferences

```css
@media (prefers-reduced-motion: reduce) {
    .card {
        transition: none;
    }
}
```

Keep the state change visible without relying on movement alone.

## Exercises

1. Enlarge a card by five percent on hover.
2. Shrink an icon with `scale()` and compare it to `width` and `height` changes.
3. Scale a progress fill from its left edge.
4. Change `transform-origin` and inspect the expansion point.
5. Observe how scaling affects nearby layout space.
6. Add grid gap to prevent scaled cards from touching.
7. Check if an ancestor clips the scaled element.
8. Compare `scale` with `transform: scale()`.
9. Add a keyboard focus effect that is as clear as the hover effect.
10. Disable transitions for reduced motion.
11. Avoid scaling a tiny control so much that it overlaps.
12. Test the effect at narrow viewport widths.

## Coding challenges

### Challenge 1 - Product tile

Create a product tile that grows slightly on hover and focus. Make sure it does not overlap adjacent content or lose its outline.

### Challenge 2 - Progress indicator

Build a bar that scales from the start edge based on a fixed example value. Include a text percentage and an accessible progress element in the markup.

### Challenge 3 - Scale experiment

Create a grid that demonstrates scale factors 0.9, 1, 1.05, and 1.2. Add enough spacing to compare them without clipping.

## Quick review

- Scale changes visual size, not the element's normal layout footprint.
- `transform-origin` controls the point from which scaling occurs.
- Scaling may overlap or be clipped by surrounding layout.
- Keep focus visible and account for reduced motion.

| [Previous: Move and Rotate Elements in Two Dimensions](139-move-and-rotate-elements-in-two-dimensions.md) | [Next: Skew Shapes with Two-Dimensional Transforms](141-skew-shapes-with-two-dimensional-transforms.md) |
| --- | ---: |
## References

- [scale](https://developer.mozilla.org/en-US/docs/Web/CSS/scale)
