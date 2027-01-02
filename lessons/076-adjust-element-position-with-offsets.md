| [Previous: Keep Navigation Visible While Scrolling](075-keep-navigation-visible-while-scrolling.md) | [Next: Control Which Layer Appears on Top](077-control-which-layer-appears-on-top.md) |
| --- | ---: |

# 076 - Adjust Element Position with Offsets

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 075 - Keep Navigation Visible While Scrolling  
**Core idea:** Use inset offsets to place positioned elements, understand how opposing offsets interact, and prefer logical properties when direction may change.

---

## Offsets need a positioned element

The physical properties `top`, `right`, `bottom`, and `left` locate positioned elements. They do not move a static element:

```css
.marker {
    position: relative;
    top: 0.25rem;
    left: 0.5rem;
}
```

With `relative`, the element keeps its original space. With `absolute` or `fixed`, offsets are measured from the relevant containing block or viewport.

## Set one or more offsets

The `inset` shorthand can set all four physical offsets in the same order as `margin` and `padding`:

```css
.overlay {
    position: absolute;
    inset: 0.75rem 1rem auto auto;
}
```

This places the overlay 0.75rem from the top and 1rem from the right. `auto` leaves the bottom and left sides unspecified.

One, two, three, or four values follow the familiar shorthand pattern:

```css
.one-value { inset: 1rem; }
.two-values { inset: 1rem 2rem; }
.three-values { inset: 1rem 2rem 3rem; }
.four-values { inset: 1rem 2rem 3rem 4rem; }
```

## Use logical offsets

Logical properties describe the block and inline axes rather than fixed physical directions:

```css
.badge {
    position: absolute;
    inset-block-start: 0.5rem;
    inset-inline-end: 0.5rem;
}
```

This keeps the badge at the start of the block axis and the end of the inline axis when writing direction changes. Use physical properties when a fixed screen edge is specifically intended.

## Understand opposing offsets

Setting both start and end offsets on an axis can stretch an absolutely positioned element when its size is `auto`:

```css
.bottom-strip {
    position: absolute;
    inset-inline: 0;
    inset-block-end: 0;
}
```

If an element has a fixed width and both left and right offsets, one side may take precedence based on writing direction. Avoid conflicting constraints unless you intend to control how the browser resolves them.

## Separate visual movement from layout spacing

`transform: translate()` can move a rendered element without changing the space it originally occupied:

```css
.slightly-raised {
    transform: translateY(-0.25rem);
}
```

Transforms are useful for visual effects. Use layout properties such as margins, grid, or flexbox when the surrounding content should move as part of the layout.

## Practice exercises

1. Add `top` to a static element and observe that it does not move.
2. Set `position: relative` and repeat the offset.
3. Use `inset: 1rem` to place an absolute element away from all edges.
4. Use two `inset` values and explain which sides they control.
5. Use three-value and four-value inset shorthands.
6. Place a badge with logical inset properties.
7. Change the document direction and observe the badge position.
8. Stretch a bottom strip with `inset-inline: 0`.
9. Compare offsets on relative and absolute elements.
10. Set both left and right on a fixed-width absolute element and inspect the result.
11. Explain why conflicting offsets can be difficult to maintain.
12. Move an element with `transform: translate()` and observe its original layout space.
13. Compare `transform` movement with a margin change.
14. Create an overlay with only one specified inset.
15. Choose between physical and logical offsets for three interface examples.

## Coding challenges

### Challenge 1 - Corner badges

Create a card with a badge in its upper inline-end corner. Position it with logical inset properties and test a right-to-left writing direction.

### Challenge 2 - Bottom caption

Build an image card with a caption strip spanning its inline axis and resting at the block end. Keep the caption within the image card.

### Challenge 3 - Offset comparison

Create two versions of a label. Move one with relative offsets and the other with a transform. Explain how each affects its original layout space.

## Quick review

- Offset properties apply to positioned elements, not static elements.
- `inset` is a shorthand for physical top, right, bottom, and left offsets.
- Logical inset properties follow writing direction.
- Opposing offsets can stretch auto-sized absolute elements.
- Transforms move the rendering without changing the element's original layout space.

| [Previous: Keep Navigation Visible While Scrolling](075-keep-navigation-visible-while-scrolling.md) | [Next: Control Which Layer Appears on Top](077-control-which-layer-appears-on-top.md) |
| --- | ---: |
## References

- [top, right, bottom, left](https://developer.mozilla.org/en-US/docs/Web/CSS/inset)
