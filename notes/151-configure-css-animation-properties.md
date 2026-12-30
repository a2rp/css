| [Previous: Control CSS Animation Timing](150-control-css-animation-timing.md) | [Next: Reveal Helpful CSS Tooltips](152-reveal-helpful-css-tooltips.md) |
| --- | ---: |

# 151 - Configure CSS Animation Properties

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 150 - Control CSS Animation Timing  
**Core idea:** Animation longhands let you configure a keyframe name, duration, timing, delay, repetition, direction, fill behavior, and play state.

---

## The main animation properties

| Property | What it controls |
| --- | --- |
| `animation-name` | The `@keyframes` sequence to use |
| `animation-duration` | How long one iteration lasts |
| `animation-timing-function` | The progress curve between keyframes |
| `animation-delay` | How long to wait before starting |
| `animation-iteration-count` | How many times to run |
| `animation-direction` | Whether each iteration runs forward or backward |
| `animation-fill-mode` | Whether keyframe styles apply outside the active interval |
| `animation-play-state` | Whether the animation is running or paused |

## Configure each property

```css
.signal {
    animation-name: signal-pulse;
    animation-duration: 1.4s;
    animation-timing-function: ease-in-out;
    animation-delay: 0ms;
    animation-iteration-count: 2;
    animation-direction: alternate;
    animation-fill-mode: both;
    animation-play-state: running;
}

@keyframes signal-pulse {
    from { transform: scale(1); opacity: 0.75; }
    to { transform: scale(1.15); opacity: 1; }
}
```

## Pause and resume

```css
.signal[data-paused="true"] {
    animation-play-state: paused;
}
```

If motion repeats or runs for a long time, provide a usable pause control. A CSS selector can style the paused state, but an actual button or other control must expose and change that state through appropriate markup and behavior.

## Run multiple animations

Comma-separated animation values create multiple animations on one element:

```css
.badge {
    animation-name: drift, fade;
    animation-duration: 2s, 500ms;
    animation-timing-function: ease-in-out, linear;
    animation-iteration-count: infinite, 1;
}
```

Values in the longhand lists correspond by position. Keep multi-animation rules documented and consider separate elements when independent effects become difficult to understand.

## Exercises

1. Configure every longhand property for one animation.
2. Set the animation to run exactly once.
3. Make it alternate direction over several iterations.
4. Use `animation-fill-mode: both` with a delay.
5. Pause the animation with a data attribute.
6. Add a real button for pausing a persistent animation.
7. Add two animations with separate durations.
8. Inspect the computed animation properties.
9. Compare shorthand and longhand readability.
10. Remove a redundant animation property.
11. Test the effect when the animation name is misspelled.
12. Disable motion under reduced-motion preferences.

## Coding challenges

### Challenge 1 - Pausable signal

Create a small animated signal with a pause button. The button must clearly communicate whether motion is paused, and the status must remain understandable without animation.

### Challenge 2 - Two-stage badge

Run a short entrance animation followed by a slower decorative effect. Keep the code readable by using a separate child element if needed.

### Challenge 3 - Animation inspector

Build a page with one animation and a text panel that lists its configured property values. Keep the explanation in HTML rather than generated content.

## Quick review

- Animation properties can be set individually or with the shorthand.
- Play state pauses an animation but needs an actual control to change it.
- Multiple animation values match by list position.
- Keep complex motion understandable and support reduced motion.

| [Previous: Control CSS Animation Timing](150-control-css-animation-timing.md) | [Next: Reveal Helpful CSS Tooltips](152-reveal-helpful-css-tooltips.md) |
| --- | ---: |
## References

- [animation shorthand](https://developer.mozilla.org/en-US/docs/Web/CSS/animation)
