| [Previous: Skew Shapes with Two-Dimensional Transforms](141-skew-shapes-with-two-dimensional-transforms.md) | [Next: Add Depth with CSS Perspective](143-add-depth-with-css-perspective.md) |
| --- | ---: |

# 142 - Arrange Elements in Three Dimensions

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 141 - Skew Shapes with Two-Dimensional Transforms  
**Core idea:** 3D transform functions move or rotate an element along the X, Y, and Z axes, while perspective makes depth visible.

---

## Rotate in three dimensions

```css
.card-tilt {
    transform: rotateX(8deg) rotateY(-12deg);
}
```

`rotateX()` tips an element around its horizontal axis, `rotateY()` turns it around its vertical axis, and `rotateZ()` rotates it in the plane like a 2D rotation. `rotate3d(x, y, z, angle)` uses an axis vector and angle.

## Translate along Z

```css
.front-layer {
    transform: translateZ(2rem);
}
```

Positive and negative `translateZ()` values move an element closer to or farther from the viewer within a 3D context. Without perspective, depth may not be visually apparent.

## Preserve a shared 3D space

```css
.scene {
    perspective: 900px;
}

.object {
    transform-style: preserve-3d;
    transform: rotateY(25deg);
}

.object__face {
    position: absolute;
    backface-visibility: hidden;
}
```

`transform-style: preserve-3d` allows descendants to remain positioned in the parent's 3D space. Some grouping properties can flatten descendants, so test the full component.

## Backface visibility

`backface-visibility: hidden` hides the rear side of a rotated element. It is useful for card faces, but ensure the front and back contain clear and accessible content.

## 3D transforms and interaction

3D effects are visual. They should not change the DOM reading order or be the only way to reach information. Make state changes available through buttons or links and support keyboard input.

## Exercises

1. Rotate a panel around the X axis.
2. Rotate another around the Y axis.
3. Compare Z rotation with a 2D rotation.
4. Add perspective to a parent scene.
5. Translate a face along the Z axis.
6. Use `transform-style: preserve-3d` on a parent.
7. Hide the backface of a rotated panel.
8. Test how a grouping property affects preserve-3d behavior.
9. Keep content understandable without the 3D effect.
10. Add a reduced-motion mode that removes the rotation transition.
11. Check the scene at narrow screen sizes.
12. Use developer tools to inspect each transform property.

## Coding challenges

### Challenge 1 - Rotating tile

Create a 3D tilted tile with a static readable label. Use perspective and a small rotation that does not obscure content.

### Challenge 2 - Two-sided panel

Create two faces positioned in 3D space. Hide the reverse side and provide an explicit control to change which face is shown.

### Challenge 3 - Depth comparison

Make three objects with different `translateZ()` distances in the same perspective scene and label the depth values in HTML.

## Quick review

- 3D transforms operate on X, Y, and Z axes.
- Perspective makes depth differences visible.
- `preserve-3d` keeps descendants in a shared 3D context.
- Keep content accessible and usable without the visual effect.

| [Previous: Skew Shapes with Two-Dimensional Transforms](141-skew-shapes-with-two-dimensional-transforms.md) | [Next: Add Depth with CSS Perspective](143-add-depth-with-css-perspective.md) |
| --- | ---: |
## References

- [CSS transforms](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transforms)
