| [Previous: Load Custom Fonts Responsibly](138-load-custom-fonts-responsibly.md) | [Next: Scale Elements Without Changing Their Layout](140-scale-elements-without-changing-their-layout.md) |
| --- | ---: |

# 139 - Move and Rotate Elements in Two Dimensions

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 138 - Load Custom Fonts Responsibly  
**Core idea:** Two-dimensional transform functions move, rotate, scale, and skew an element visually without changing its normal layout position.

---

## Translate an element

```css
.badge {
    transform: translate(0.5rem, -0.25rem);
}
```

`translateX()` and `translateY()` move along one axis. Percentages are based on the transformed element's own reference box for translation, which is useful for centering:

```css
.centered {
    position: absolute;
    inset-block-start: 50%;
    inset-inline-start: 50%;
    transform: translate(-50%, -50%);
}
```

## Rotate and set the origin

```css
.label {
    transform: rotate(-4deg);
    transform-origin: left center;
}
```

`transform-origin` chooses the point around which transforms occur. Rotation uses angles such as `deg`, `turn`, or `rad`.

## Combine transforms

```css
.tile:hover {
    transform: translateY(-0.25rem) rotate(1deg) scale(1.02);
}
```

Order matters because each transform changes the coordinate system for subsequent functions. Try reordering the functions and compare the result.

## Skew and matrix

`skewX()` and `skewY()` slant an element. The `matrix()` function can express a 2D transform with six numbers, but it is difficult to read and maintain. Prefer named functions for routine work.

```css
.slanted-tag {
    transform: skewX(-8deg);
}
```

Skewing text also distorts glyphs. Often a pseudo-element can create a slanted background while keeping the text upright.

## Transforms do not rearrange layout

A transformed element keeps its original layout space. It can overlap nearby content and can create a stacking context. Use grid, flexbox, margins, or positioning when the goal is to rearrange layout.

## Exercises

1. Move a badge with `translateX()`.
2. Rotate a decorative label around a custom origin.
3. Scale a card on hover and avoid covering nearby content.
4. Combine translation and rotation in two different orders.
5. Center an element with 50% positioning and negative translation.
6. Skew a background without skewing its text.
7. Compare transform movement with a margin change.
8. Check the element's layout space before and after transform.
9. Use `transform-origin` at each corner and compare rotations.
10. Add reduced-motion behavior to a transform transition.
11. Inspect stacking when a transformed element overlaps siblings.
12. Use named functions instead of an unreadable matrix.

## Coding challenges

### Challenge 1 - Tilted section label

Create a rotated tag that sits on a card edge. Keep the label readable and ensure it does not cover essential content.

### Challenge 2 - Centered overlay

Place a modal-like visual panel in the center of a container using positioning and translation. Add a narrow-screen width limit.

### Challenge 3 - Motion card

Create a small hover effect using translate and rotate. Keep the focus state visible and provide a reduced-motion alternative.

## Quick review

- Transforms change visual rendering, not normal flow layout.
- Translation, rotation, scale, and skew can be combined.
- Transform order and origin affect the result.
- Use layout tools for layout and transforms for visual movement.

| [Previous: Load Custom Fonts Responsibly](138-load-custom-fonts-responsibly.md) | [Next: Scale Elements Without Changing Their Layout](140-scale-elements-without-changing-their-layout.md) |
| --- | ---: |
## References

- [transform](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)
