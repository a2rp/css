| [Previous: Position Panels Around a 3D Carousel](146-position-panels-around-a-3d-carousel.md) | [Next: Shape Motion with Transition Timing Functions](148-shape-motion-with-transition-timing-functions.md) |
| --- | ---: |

# 147 - Animate State Changes with CSS Transitions

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 146 - Position Panels Around a 3D Carousel  
**Core idea:** A transition interpolates a property between computed values when a state changes, such as hover, focus, or an open class.

---

## Define a transition

```css
.action {
    background-color: #0f766e;
    transition: background-color 180ms ease;
}

.action:hover {
    background-color: #115e59;
}
```

The shorthand can set property, duration, timing function, and delay. Transitions do not create a state change by themselves. A hover rule, focus rule, class, or other style change provides the destination value.

## Transition more than one property

```css
.tile {
    transform: translateY(0);
    box-shadow: 0 2px 5px rgb(15 23 42 / 10%);
    transition:
        transform 180ms ease,
        box-shadow 180ms ease;
}

.tile:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 24px rgb(15 23 42 / 16%);
}
```

List only properties that should animate. `transition: all` can animate unexpected changes and makes behavior harder to audit.

## Duration and delay

```css
.notice {
    opacity: 0;
    transition: opacity 200ms ease 80ms;
}

.notice[data-visible="true"] {
    opacity: 1;
}
```

The first time is duration and the second is delay. Long delays can make an interface feel unresponsive.

## Some properties do not interpolate normally

Many numeric, color, and transform values can interpolate. Some properties switch discretely or require special handling. A transition does not make an element with `display: none` gradually appear by default. For a simple reveal, animate opacity or transform while managing visibility and focus correctly.

## Support reduced motion

```css
@media (prefers-reduced-motion: reduce) {
    .action,
    .tile,
    .notice {
        transition-duration: 0.01ms;
        transition-delay: 0ms;
    }
}
```

For substantial motion, remove or replace the effect rather than merely making a long animation slightly faster.

## Exercises

1. Transition a button background color.
2. Add a duration and compare a shorter and longer value.
3. Add a delay and observe the interaction response.
4. Transition two properties with separate duration values.
5. Replace `all` with specific property names.
6. Try transitioning a transform value.
7. Test the same state change on hover and keyboard focus.
8. Check a state that uses `display: none` and explain why it does not fade automatically.
9. Add reduced-motion behavior.
10. Compare a transition with an animation.
11. Make sure an opacity-zero element does not remain unexpectedly interactive.
12. Keep the interface responsive when the transition is removed.

## Coding challenges

### Challenge 1 - Button feedback

Create hover and focus states with a short transition on color and transform. Preserve a clear focus indicator.

### Challenge 2 - Expandable notice

Reveal a notice through a state selector and transition. Ensure hidden content cannot receive focus until shown.

### Challenge 3 - Motion audit

Review a component's transitions. Keep only purposeful properties and make the reduced-motion behavior immediate and clear.

## Quick review

- Transitions interpolate between two computed states.
- Set transitions on the initial rule and states on separate selectors.
- List the exact properties that should transition.
- Check focus, visibility, and reduced-motion behavior.

| [Previous: Position Panels Around a 3D Carousel](146-position-panels-around-a-3d-carousel.md) | [Next: Shape Motion with Transition Timing Functions](148-shape-motion-with-transition-timing-functions.md) |
| --- | ---: |
## References

- [CSS transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)
