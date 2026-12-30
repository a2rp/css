| [Previous: Calculate Layouts with CSS Math Functions](119-calculate-layouts-with-css-math-functions.md) | [Next: Improve Layout Performance with CSS](121-improve-layout-performance-with-css.md) |
| --- | ---: |

# 120 - Keep CSS Rendering Efficient

**Course section:** CSS performance and accessibility  
**Prerequisites:** Chapter 119 - Calculate Layouts with CSS Math Functions  
**Core idea:** Efficient CSS starts with simple, maintainable rules and measured improvements to the properties that change during interaction.

---

## Understand the rendering work

When styles or DOM change, the browser may recalculate styles, recompute layout, paint pixels, and composite layers. A change can require one or several stages. The cost depends on the page, browser, device, and amount of affected content.

Do not optimize by folklore alone. Use browser performance tools to record a real interaction and identify where time is spent.

## Keep styles maintainable

- Prefer readable selectors that communicate component intent.
- Remove obsolete rules and repeated overrides when their behavior is understood.
- Avoid huge generated stylesheets when a small set of reusable rules works.
- Use classes for component styling rather than relying on fragile structural chains.
- Keep animations limited to meaningful interaction feedback.

Simple selectors are easier to maintain. Modern browsers handle many selector patterns efficiently, so selector micro-optimization should follow measurement rather than assumptions.

## Animate with care

Animations that change geometric properties such as `width`, `height`, `top`, or `left` can require layout and paint work. `transform` and `opacity` can often be composited efficiently, but this is not guaranteed in every situation.

```css
.tile {
    transition: transform 180ms ease, opacity 180ms ease;
}

.tile:hover {
    transform: translateY(-0.25rem);
}

@media (prefers-reduced-motion: reduce) {
    .tile {
        transition: none;
    }
}
```

Avoid animating large areas or many elements at once without testing. Do not apply `will-change` broadly; it can consume resources and should be used only for a measured, short-lived need.

## Reduce unnecessary visual work

- Avoid large blur filters and expansive shadows on many moving elements.
- Use appropriately sized image assets and responsive image choices.
- Avoid forcing new stacking or compositing layers without a reason.
- Keep offscreen content simple when it does not need expensive effects.
- Test on a lower-powered device when the audience may use one.

These are guidelines to investigate. The visible cost depends on the page and device.

## Measure an interaction

1. Open browser developer tools and record a Performance trace.
2. Perform the interaction that feels slow.
3. Inspect style recalculation, layout, paint, scripting, and long tasks.
4. Change one cause at a time.
5. Record another trace and compare the same interaction.

Use a repeatable action and viewport for a meaningful comparison.

## Exercises

1. Record a trace while opening a disclosure panel.
2. Compare an animation of `margin-left` with one using `transform`.
3. Enable reduced motion and verify that motion is limited.
4. Find a large shadow or blur and test its impact before removing it.
5. Check a stylesheet for duplicate obsolete rules.
6. Replace a long structural selector with a component class where appropriate.
7. Compare image sizes and displayed dimensions.
8. Inspect layout and paint events while scrolling a page with many cards.
9. Test a visual effect on a lower-powered device or throttled profile.
10. Remove a `will-change` rule and observe whether the trace changes.
11. Keep a record of the exact viewport and action used for each comparison.
12. Explain why source-code brevity alone does not prove faster rendering.

## Coding challenges

### Challenge 1 - Motion trace

Create a small interactive card grid with an entrance or hover effect. Record its behavior, add a reduced-motion alternative, and explain what the browser trace shows.

### Challenge 2 - CSS cleanup

Choose one page and remove redundant styles only after confirming they are unused. Keep a before and after screenshot and compare behavior.

### Challenge 3 - Evidence-based improvement

Identify one slow interaction, form a hypothesis, change one CSS cause, and measure again under the same conditions. Report the evidence even if the change makes no measurable difference.

## Quick review

- Browser work can include style calculation, layout, paint, and compositing.
- Measure real interactions before optimizing.
- `transform` and `opacity` can be efficient animation choices, but test the actual page.
- Respect reduced-motion preferences and avoid unnecessary visual effects.

| [Previous: Calculate Layouts with CSS Math Functions](119-calculate-layouts-with-css-math-functions.md) | [Next: Improve Layout Performance with CSS](121-improve-layout-performance-with-css.md) |
| --- | ---: |
## References

- [CSS performance](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/CSS)
