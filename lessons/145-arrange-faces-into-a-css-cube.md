| [Previous: Build an Interactive Flip Card](144-build-an-interactive-flip-card.md) | [Next: Position Panels Around a 3D Carousel](146-position-panels-around-a-3d-carousel.md) |
| --- | ---: |

# 145 - Arrange Faces into a CSS Cube

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 144 - Build an Interactive Flip Card  
**Core idea:** A CSS cube places six panels around a center by rotating each face and translating it half the cube's side length.

---

## Markup for six faces

```html
<div class="cube-scene" aria-label="Six-sided color cube">
    <div class="cube">
        <div class="cube__face cube__front">North</div>
        <div class="cube__face cube__back">South</div>
        <div class="cube__face cube__right">East</div>
        <div class="cube__face cube__left">West</div>
        <div class="cube__face cube__top">Above</div>
        <div class="cube__face cube__bottom">Below</div>
    </div>
</div>
```

If the cube is decorative, mark it appropriately and avoid repeating confusing text. If it conveys information, provide an equivalent text explanation.

## Establish the scene and cube size

```css
.cube-scene {
    --side: 12rem;
    width: var(--side);
    height: var(--side);
    margin: 5rem auto;
    perspective: 800px;
}

.cube {
    position: relative;
    width: 100%;
    height: 100%;
    transform-style: preserve-3d;
    transform: rotateX(-20deg) rotateY(30deg);
}
```

## Place each face

```css
.cube__face {
    position: absolute;
    inset: 0;
    display: grid;
    place-items: center;
    border: 2px solid #fff;
    background: rgb(14 116 144 / 82%);
    color: #fff;
    font-weight: 700;
}

.cube__front  { transform: translateZ(calc(var(--side) / 2)); }
.cube__back   { transform: rotateY(180deg) translateZ(calc(var(--side) / 2)); }
.cube__right  { transform: rotateY(90deg) translateZ(calc(var(--side) / 2)); }
.cube__left   { transform: rotateY(-90deg) translateZ(calc(var(--side) / 2)); }
.cube__top    { transform: rotateX(90deg) translateZ(calc(var(--side) / 2)); }
.cube__bottom { transform: rotateX(-90deg) translateZ(calc(var(--side) / 2)); }
```

The translate distance is half the side length because the cube is centered around its transform origin.

## Animate only when useful

```css
@keyframes cube-turn {
    to { transform: rotateX(340deg) rotateY(390deg); }
}

.cube--moving {
    animation: cube-turn 18s linear infinite;
}

@media (prefers-reduced-motion: reduce) {
    .cube--moving { animation: none; }
}
```

An endlessly rotating object can distract from nearby content. Provide a pause or avoid autoplay when motion is not essential.

## Exercises

1. Build six face elements and label them.
2. Set a perspective value on the scene.
3. Translate the front face by half the side length.
4. Add the back and side faces with the correct rotations.
5. Change the side length and confirm all transforms use the same custom property.
6. Rotate the cube to reveal different faces.
7. Remove `preserve-3d` and observe the flattening.
8. Add transparent face colors and check the overlap.
9. Add an optional rotation animation.
10. Disable motion for reduced-motion preference.
11. Provide text that explains meaningful cube content.
12. Make the cube fit a narrow viewport.

## Coding challenges

### Challenge 1 - Color cube

Create a six-face cube with distinct colors and labels. Add a legend in normal document flow.

### Challenge 2 - One-turn animation

Animate the cube through one slow turn, then stop. Add a control if the movement repeats or distracts.

### Challenge 3 - Responsive cube

Use a custom property and a responsive maximum so the cube scales down on narrow screens without face positions becoming inconsistent.

## Quick review

- A cube needs six faces arranged around a common center.
- Each face is translated half the side length after rotation.
- Perspective and `preserve-3d` reveal the depth.
- Keep motion purposeful and provide a text equivalent for meaningful content.

| [Previous: Build an Interactive Flip Card](144-build-an-interactive-flip-card.md) | [Next: Position Panels Around a 3D Carousel](146-position-panels-around-a-3d-carousel.md) |
| --- | ---: |
## References

- [transform-style](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-style)
