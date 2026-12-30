| [Previous: Create Repeating Motion with CSS Animations](149-create-repeating-motion-with-css-animations.md) | [Next: Configure CSS Animation Properties](151-configure-css-animation-properties.md) |
| --- | ---: |

# 150 - Control CSS Animation Timing

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 149 - Create Repeating Motion with CSS Animations  
**Core idea:** Animation duration, delay, iteration count, direction, and timing function determine when keyframes run and how motion progresses.

---

## Duration and delay

`animation-duration` sets one iteration's length. `animation-delay` waits before the first iteration begins. A negative delay starts the animation partway through its active time.

```css
.reveal {
    animation-name: arrive;
    animation-duration: 500ms;
    animation-delay: 120ms;
}
```

Keep delays short for user-triggered feedback. Long delays can make a control feel broken.

## Iteration count and direction

```css
.marker {
    animation: pulse-mark 900ms ease-in-out 3 alternate;
}
```

`animation-iteration-count` accepts a number or `infinite`. `animation-direction` can be `normal`, `reverse`, `alternate`, or `alternate-reverse`.

## Timing function

`animation-timing-function` can use `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier()`, or `steps()`. A timing function can also be assigned to individual keyframe segments.

```css
@keyframes staged-move {
    0% { transform: translateX(0); animation-timing-function: ease-in; }
    60% { transform: translateX(5rem); animation-timing-function: ease-out; }
    100% { transform: translateX(7rem); }
}
```

## Fill mode

`animation-fill-mode` determines whether keyframe styles apply before or after the active interval. `none` is the default. `forwards` keeps the final keyframe effect; `backwards` applies the first keyframe during a delay; `both` combines these.

## Shorthand order

```css
.entrance {
    animation: arrive 500ms ease-out 100ms 1 normal both;
}
```

The shorthand can include name, duration, timing function, delay, iteration count, direction, fill mode, and play state. When using two time values, the first is duration and the second is delay. Longhands can make complex motion easier to read.

## Exercises

1. Compare animation durations of 300ms and 2s.
2. Add a positive delay and check the first frame.
3. Use a negative delay and explain the starting point.
4. Set an iteration count of four.
5. Compare normal and alternate directions.
6. Use `steps()` for a four-stage indicator.
7. Add a timing function to one keyframe segment.
8. Compare fill modes after a one-time animation.
9. Pause an animation and resume it.
10. Rewrite a long shorthand using longhand properties.
11. Check that a delayed element does not flash the wrong state.
12. Remove animation under reduced-motion settings.

## Coding challenges

### Challenge 1 - Three-stage entrance

Create a three-stage entrance animation with separate timing behavior for its first and final movement. Keep the completed state visible.

### Challenge 2 - Timing controls

Create a demo with three labeled animation speeds and two directions. Keep the examples small and avoid continuous motion.

### Challenge 3 - Shorthand translator

Write one animation in shorthand, then rewrite it as longhands. Add a text explanation of each value.

## Quick review

- Duration is the length of one iteration; delay shifts its start.
- Direction and iteration count control repetition.
- Fill mode controls styles before and after the active animation.
- Longhands improve clarity when shorthand has many values.

| [Previous: Create Repeating Motion with CSS Animations](149-create-repeating-motion-with-css-animations.md) | [Next: Configure CSS Animation Properties](151-configure-css-animation-properties.md) |
| --- | ---: |
## References

- [animation-timing-function](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timing-function)
