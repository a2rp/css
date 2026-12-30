| [Previous: Arrange Elements in Three Dimensions](142-arrange-elements-in-three-dimensions.md) | [Next: Build an Interactive Flip Card](144-build-an-interactive-flip-card.md) |
| --- | ---: |

# 143 - Add Depth with CSS Perspective

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 142 - Arrange Elements in Three Dimensions  
**Core idea:** Perspective controls how strongly 3D depth appears, and its origin sets the viewer's vanishing point relative to a container.

---

## Perspective on a parent

```css
.scene {
    perspective: 800px;
}

.object {
    transform: rotateY(35deg);
}
```

A smaller perspective distance creates a stronger sense of depth; a larger distance appears flatter. Choose a distance that keeps the object recognizable and avoids extreme distortion.

## Change the perspective origin

```css
.scene {
    perspective: 800px;
    perspective-origin: left center;
}
```

The origin controls the viewer's vanishing point. Keywords, percentages, and lengths can position it. Compare `center`, `left center`, and `right center` with the same rotated object.

## Perspective in the transform list

The `perspective()` transform function applies perspective as part of one element's transform list:

```css
.object {
    transform: perspective(800px) rotateY(35deg);
}
```

This differs from the `perspective` property on a parent, which establishes a perspective for its transformed children. Transform order matters.

## Compare depth settings

```css
.scene--strong { perspective: 300px; }
.scene--soft { perspective: 1200px; }
```

Use these values as a visual experiment, not universal recommendations. Container size and rotation angle affect the result.

## Avoid perspective problems

- Keep the 3D element inside the scene bounds.
- Avoid extreme rotations that make text hard to read.
- Keep focus outlines visible around transformed interactive items.
- Provide a non-3D fallback when the effect is decorative.
- Respect reduced-motion preferences for animated perspective changes.

## Exercises

1. Compare a rotated element with no perspective and with a perspective parent.
2. Try three perspective distances.
3. Move `perspective-origin` to the left and right.
4. Compare parent perspective with the `perspective()` function.
5. Reorder perspective and rotation in the transform list.
6. Adjust the scene size to keep the object inside the container.
7. Check text readability on a tilted panel.
8. Add a visible focus outline to an interactive transformed element.
9. Remove the 3D transform in reduced-motion mode.
10. Test the scene at a phone width.
11. Use a border around the scene to see its perspective origin.
12. Explain why one perspective distance does not fit every scene.

## Coding challenges

### Challenge 1 - Perspective study

Create three identical scenes with different perspective distances and the same rotation. Label each distance and compare distortion.

### Challenge 2 - Off-center vanishing point

Build a decorative object whose perspective origin is at one side of its container. Keep the object and its text inside safe bounds.

### Challenge 3 - Transform function comparison

Demonstrate parent perspective and `perspective()` on separate objects. Document their behavior and transform ordering.

## Quick review

- The perspective property establishes depth for children in a scene.
- A shorter perspective distance creates a stronger visual effect.
- `perspective-origin` moves the vanishing point.
- The `perspective()` function belongs to an element's transform list.

| [Previous: Arrange Elements in Three Dimensions](142-arrange-elements-in-three-dimensions.md) | [Next: Build an Interactive Flip Card](144-build-an-interactive-flip-card.md) |
| --- | ---: |
## References

- [perspective](https://developer.mozilla.org/en-US/docs/Web/CSS/perspective)
