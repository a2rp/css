| [Previous: Arrange Faces into a CSS Cube](145-arrange-faces-into-a-css-cube.md) | [Next: Animate State Changes with CSS Transitions](147-animate-state-changes-with-css-transitions.md) |
| --- | ---: |

# 146 - Position Panels Around a 3D Carousel

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 145 - Arrange Faces into a CSS Cube  
**Core idea:** A 3D carousel arranges panels around a circular path by rotating each panel and moving it outward from the center.

---

## Markup for a static ring

```html
<div class="carousel-scene" aria-label="Three field notes arranged in a 3D ring">
    <div class="carousel-ring">
        <article class="carousel-panel" style="--panel-angle: 0deg"><h2>Coast</h2></article>
        <article class="carousel-panel" style="--panel-angle: 120deg"><h2>Forest</h2></article>
        <article class="carousel-panel" style="--panel-angle: 240deg"><h2>Highlands</h2></article>
    </div>
</div>
```

This demonstrates spatial positioning only. A visual 3D ring is not a complete accessible carousel control. If users need to browse items, provide real previous and next buttons and a way to identify the current item.

## Position panels around a circle

```css
.carousel-scene {
    --radius: 15rem;
    position: relative;
    width: 100%;
    height: 26rem;
    perspective: 900px;
    overflow: hidden;
}

.carousel-ring {
    position: absolute;
    inset: 50% auto auto 50%;
    transform-style: preserve-3d;
    transform: translate(-50%, -50%);
}

.carousel-panel {
    position: absolute;
    inset: -6rem -8rem;
    display: grid;
    place-items: center;
    border: 1px solid #cbd5e1;
    border-radius: 1rem;
    background: #f8fafc;
    transform: rotateY(var(--panel-angle)) translateZ(var(--radius));
}
```

The panel count and angles should be coordinated. For `n` evenly spaced panels, the angle step is `360deg / n`.

## Rotate the ring

```css
.carousel-ring--turning {
    animation: ring-turn 24s linear infinite;
}

@keyframes ring-turn {
    to { transform: translate(-50%, -50%) rotateY(360deg); }
}

@media (prefers-reduced-motion: reduce) {
    .carousel-ring--turning { animation: none; }
}
```

Avoid automatically rotating important content. Real interactive carousels should allow pause and manual navigation.

## Prefer a responsive 2D fallback

On small screens, a normal horizontal scroll-snap list is often easier to use than a 3D carousel:

```css
@media (max-width: 42rem) {
    .carousel-scene {
        height: auto;
        perspective: none;
        overflow-x: auto;
        scroll-snap-type: x mandatory;
    }

    .carousel-ring {
        position: static;
        display: flex;
        gap: 1rem;
        transform: none;
    }

    .carousel-panel {
        position: static;
        flex: 0 0 min(82vw, 20rem);
        min-height: 16rem;
        transform: none;
        scroll-snap-align: start;
    }
}
```

## Exercises

1. Position three panels at 0, 120, and 240 degrees.
2. Change the radius and compare how the ring opens.
3. Add a fourth panel with a 90-degree step.
4. Rotate the ring once and then stop.
5. Turn off automatic rotation for reduced motion.
6. Add a 2D scroll-snap fallback for narrow screens.
7. Check whether the content is still understandable in DOM order.
8. Add manual controls if the ring is a real carousel.
9. Ensure focus is not trapped on hidden panels.
10. Compare a 3D carousel with a regular horizontal list.
11. Keep a visible indication of the current item.
12. Test with keyboard and screen reader.

## Coding challenges

### Challenge 1 - Rotating study gallery

Create a non-essential decorative ring with four labeled panels. Add a reduced-motion style and a readable static arrangement for narrow screens.

### Challenge 2 - Accessible content carousel

Build a usable carousel with previous and next buttons, current-item status, keyboard support, and a non-3D mobile presentation. Do not rely on CSS rotation alone for behavior.

### Challenge 3 - Ring geometry

Calculate angles for five panels and position each evenly. Show the angle values in a small explanatory list.

## Quick review

- Each panel rotates and translates outward from the center.
- The angle step depends on the number of panels.
- CSS geometry alone does not provide carousel controls or state.
- Provide manual access, a reduced-motion option, and a 2D fallback.

| [Previous: Arrange Faces into a CSS Cube](145-arrange-faces-into-a-css-cube.md) | [Next: Animate State Changes with CSS Transitions](147-animate-state-changes-with-css-transitions.md) |
| --- | ---: |
## References

- [CSS 3D transforms](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transforms/Using_CSS_transforms)
