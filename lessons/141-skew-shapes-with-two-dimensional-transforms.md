| [Previous: Scale Elements Without Changing Their Layout](140-scale-elements-without-changing-their-layout.md) | [Next: Arrange Elements in Three Dimensions](142-arrange-elements-in-three-dimensions.md) |
| --- | ---: |

# 141 - Skew Shapes with Two-Dimensional Transforms

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 140 - Scale Elements Without Changing Their Layout  
**Core idea:** Skew transforms slant an element along an axis, while `matrix()` combines two-dimensional transform components in a compact but less readable form.

---

## Skew along an axis

```css
.slanted-panel {
    transform: skewX(-8deg);
}
```

`skewX()` slants horizontal edges and `skewY()` slants vertical edges. Values are angles. Large angles can distort content and make controls difficult to use.

## Keep text upright

Skewing a container also skews its text. For a slanted label, create a transformed pseudo-element behind the normal text:

```css
.ribbon {
    position: relative;
    isolation: isolate;
    padding: 0.5rem 1rem;
}

.ribbon::before {
    position: absolute;
    z-index: -1;
    inset: 0;
    background: #dbeafe;
    transform: skewX(-10deg);
    content: "";
}
```

`isolation: isolate` creates a local stacking context so the decorative pseudo-element can sit behind the label without falling behind unrelated content.

## The matrix function

`matrix(a, b, c, d, tx, ty)` represents a 2D affine transformation. The first four values influence scale, skew, and rotation; the last two represent translation. Most authors should use named functions such as `translate()`, `rotate()`, `scale()`, and `skew()` because they communicate intent.

```css
.example {
    transform: translate(1rem, 0.5rem) rotate(4deg);
}
```

## Transform origin and order

Skewing around different origins produces different results. Multiple transform functions are applied in order and can produce a different coordinate relationship when reordered.

```css
.tag {
    transform-origin: left center;
    transform: skewX(-7deg) translateX(0.5rem);
}
```

## Exercises

1. Apply `skewX()` to a box and inspect its text.
2. Apply `skewY()` and compare the slanted edges.
3. Change the transform origin.
4. Create a slanted background while leaving the text upright.
5. Add `isolation: isolate` to the decorative label.
6. Compare two transform function orders.
7. Replace an unreadable matrix with named transform functions.
8. Check whether a transformed element overlaps nearby content.
9. Test a skewed button with keyboard focus.
10. Reduce the angle until the label remains readable.
11. Observe whether the transform changes normal layout size.
12. Check stacking of the pseudo-element and surrounding content.

## Coding challenges

### Challenge 1 - Editorial ribbon

Build a ribbon label with a skewed background, upright text, a visible focus style if interactive, and no overlap with the card content.

### Challenge 2 - Transform order gallery

Show the same element with skew-then-translate and translate-then-skew. Label each result and explain the visual difference.

### Challenge 3 - Matrix translation

Use named transforms to make an example, then inspect its computed matrix in developer tools. Explain why the matrix is less convenient to author.

## Quick review

- Skew transforms slant an element around an origin.
- A skew affects the element's contents too.
- Pseudo-elements can create a skewed shape behind upright text.
- Prefer named transforms over hand-written matrices.

| [Previous: Scale Elements Without Changing Their Layout](140-scale-elements-without-changing-their-layout.md) | [Next: Arrange Elements in Three Dimensions](142-arrange-elements-in-three-dimensions.md) |
| --- | ---: |
## References

- [transform functions](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function)
