| [Previous: Shape Motion with Transition Timing Functions](148-shape-motion-with-transition-timing-functions.md) | [Next: Control CSS Animation Timing](150-control-css-animation-timing.md) |
| --- | ---: |

# 149 - Create Repeating Motion with CSS Animations

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 148 - Shape Motion with Transition Timing Functions  
**Core idea:** CSS keyframe animations define named stages of motion that can run once, repeat, pause, reverse, or fill their final state.

---

## Define keyframes

```css
@keyframes pulse-mark {
    from { transform: scale(1); }
    to { transform: scale(1.08); }
}
```

Keyframes can use `from` and `to`, or percentage points:

```css
@keyframes arrive {
    0% { opacity: 0; transform: translateY(0.75rem); }
    70% { opacity: 1; transform: translateY(-0.15rem); }
    100% { opacity: 1; transform: translateY(0); }
}
```

## Apply an animation

```css
.status-mark {
    animation-name: pulse-mark;
    animation-duration: 1.2s;
    animation-iteration-count: infinite;
    animation-timing-function: ease-in-out;
}
```

The animation shorthand can combine these values:

```css
.status-mark {
    animation: pulse-mark 1.2s ease-in-out infinite alternate;
}
```

## Control the end state

`animation-fill-mode` controls styling before and after an animation. `forwards` keeps the final keyframe's animated values after completion. `backwards` applies the first keyframe during a delay. `both` applies both behaviors.

```css
.intro {
    animation: arrive 450ms ease-out 100ms both;
}
```

Animation effects can override normal property declarations while active. Check how the final state interacts with later styles.

## Pause and respect reduced motion

```css
.status-mark:hover {
    animation-play-state: paused;
}

@media (prefers-reduced-motion: reduce) {
    .status-mark,
    .intro {
        animation: none;
    }
}
```

Do not animate continuously unless the motion conveys useful, non-distracting information. Provide a way to pause persistent motion when required by the experience.

## Exercises

1. Define a two-keyframe pulse.
2. Add a middle keyframe at 60 percent.
3. Set the animation to run once.
4. Make the animation repeat three times.
5. Reverse direction on alternating iterations.
6. Add a short delay and choose a fill mode.
7. Pause an animation on hover and focus.
8. Remove motion under reduced-motion preference.
9. Check how animation styles interact with normal declarations.
10. Use a meaningful class name for each keyframe sequence.
11. Avoid animating a large area indefinitely.
12. Keep an important status understandable without its motion.

## Coding challenges

### Challenge 1 - Arrival notice

Animate a notice into view once using opacity and transform. Make sure it remains visible after the animation ends.

### Challenge 2 - Status pulse

Create a small status pulse that is not the only indicator of status. Add a reduced-motion alternative and a pause behavior.

### Challenge 3 - Keyframe story

Create an animation with four stages and explain the role of each percentage stop.

## Quick review

- `@keyframes` defines named animation stages.
- Animation properties control timing, repetition, direction, and fill.
- Persistent motion should be purposeful and pauseable when needed.
- Respect reduced-motion preferences and preserve meaning without animation.

| [Previous: Shape Motion with Transition Timing Functions](148-shape-motion-with-transition-timing-functions.md) | [Next: Control CSS Animation Timing](150-control-css-animation-timing.md) |
| --- | ---: |
## References

- [CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations/Using_CSS_animations)
