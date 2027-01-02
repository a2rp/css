| [Previous: Animate State Changes with CSS Transitions](147-animate-state-changes-with-css-transitions.md) | [Next: Create Repeating Motion with CSS Animations](149-create-repeating-motion-with-css-animations.md) |
| --- | ---: |

# 148 - Shape Motion with Transition Timing Functions

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 147 - Animate State Changes with CSS Transitions  
**Core idea:** A transition timing function controls how an animated value changes over time between its start and end.

---

## Built-in timing keywords

- `linear` uses a constant rate.
- `ease` starts and ends more slowly, with a faster middle.
- `ease-in` starts slowly and speeds up.
- `ease-out` starts quickly and slows near the end.
- `ease-in-out` slows at both ends.

```css
.panel {
    transform: translateY(0);
    transition: transform 240ms ease-out;
}

.panel:hover {
    transform: translateY(-0.5rem);
}
```

## Use a cubic Bezier curve

```css
.control {
    transition: transform 220ms cubic-bezier(0.2, 0.8, 0.2, 1);
}
```

`cubic-bezier(x1, y1, x2, y2)` defines two control points. The x coordinates must be within 0 and 1, while y coordinates can extend beyond that range for overshoot effects.

## Use step timing

`steps()` changes through discrete jumps rather than a smooth interpolation:

```css
.ticker {
    transition: steps(4, end) 400ms;
}
```

Step timing can be useful for frame-like changes or segmented indicators, but it may look abrupt when used on position or size.

## Different properties can use different curves

```css
.card {
    transition:
        transform 220ms cubic-bezier(0.2, 0.8, 0.2, 1),
        opacity 150ms linear;
}
```

When timing functions and durations are comma-separated, keep each value aligned with the matching transition property.

## Exercises

1. Compare `linear`, `ease`, and `ease-out` on the same movement.
2. Set an explicit duration and timing function.
3. Try a cubic Bezier curve that overshoots and inspect the result.
4. Create a four-step transition using `steps()`.
5. Use different timing functions for opacity and transform.
6. Add a delay and identify when the duration begins.
7. Compare motion on hover and keyboard focus.
8. Keep the end state clear if motion is disabled.
9. Use developer tools to adjust a cubic Bezier curve.
10. Avoid a long easing curve on a small control.
11. Test interaction response on a touch device.
12. Document why a timing curve suits one component.

## Coding challenges

### Challenge 1 - Motion sampler

Create five identical controls using each built-in timing keyword. Trigger them together and label their curves.

### Challenge 2 - Custom easing

Make a card move quickly at first and settle gently. Tune a cubic Bezier curve and compare it with `ease-out`.

### Challenge 3 - Discrete indicator

Create a segmented indicator that changes in steps, with a textual value so the state is clear without animation.

## Quick review

- Timing functions shape the progress of a transition.
- Built-in keywords cover common motion patterns.
- `cubic-bezier()` defines a custom curve and `steps()` makes jumps.
- Use timing that supports clarity and does not delay feedback.

| [Previous: Animate State Changes with CSS Transitions](147-animate-state-changes-with-css-transitions.md) | [Next: Create Repeating Motion with CSS Animations](149-create-repeating-motion-with-css-animations.md) |
| --- | ---: |
## References

- [transition-timing-function](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-timing-function)
