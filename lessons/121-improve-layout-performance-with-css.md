| [Previous: Keep CSS Rendering Efficient](120-keep-css-rendering-efficient.md) | [Next: Build Accessible CSS Interfaces](122-build-accessible-css-interfaces.md) |
| --- | ---: |

# 121 - Improve Layout Performance with CSS

**Course section:** CSS performance and accessibility  
**Prerequisites:** Chapter 120 - Keep CSS Rendering Efficient  
**Core idea:** Improve layout responsiveness by keeping changes predictable, limiting unnecessary work, and validating each idea with performance measurements.

---

## Start with a user-visible problem

Choose an interaction that has a clear symptom: scrolling stutters, a menu opens slowly, or a large panel shifts the page. Record the browser, viewport, content amount, and action. Performance depends on all of these conditions.

## Layout changes versus visual changes

Properties such as `width`, `height`, `padding`, and `grid-template-columns` can change element geometry and affect nearby layout. A transform changes visual position without changing the normal flow. These choices produce different behavior, so do not substitute one for another without checking the design.

```css
.drawer {
    transform: translateX(100%);
    transition: transform 220ms ease;
}

.drawer[data-open="true"] {
    transform: translateX(0);
}
```

The drawer remains in layout in this example. If the drawer should not occupy space while closed, choose an appropriate structure and visibility behavior.

## Avoid forced geometry churn

Repeatedly changing layout-affecting properties on many items can trigger repeated layout work. Batch application logic and avoid reading layout measurements between successive writes when authoring scripts. CSS transitions should target only the properties that need motion.

```css
.accordion-panel {
    transition: opacity 160ms ease;
}
```

Opacity alone does not collapse layout. If the content must expand and collapse, use a suitable disclosure pattern and verify the behavior rather than hiding the interaction's real cost.

## Content visibility for long pages

For long documents, `content-visibility: auto` can allow a browser to skip rendering work for offscreen content in supporting browsers:

```css
.chapter-section {
    content-visibility: auto;
    contain-intrinsic-size: auto 32rem;
}
```

This is an optimization to test, not a universal default. Intrinsic size estimates help avoid large scroll jumps. Check focus navigation, find-in-page, printing, and browser support for the intended audience.

## Containment is a boundary with tradeoffs

CSS containment can limit how changes affect other parts of a page, but containment changes layout, paint, or stacking behavior. Apply it only where the component boundary is correct and test positioning, overflow, and layering.

```css
.independent-widget {
    contain: layout paint;
}
```

Do not add containment everywhere without understanding its effects.

## Compare before and after

- Keep the viewport and data set the same.
- Record a trace before the change.
- Change one thing.
- Repeat the same interaction and inspect the trace.
- Check visual output and keyboard access as well as timing.

## Exercises

1. Identify a layout change in a CSS transition.
2. Replace a positional animation with a transform and verify the final geometry.
3. Record a trace for a page with many content cards.
4. Test `content-visibility: auto` on a long section and inspect scroll stability.
5. Check find-in-page and keyboard navigation after applying content visibility.
6. Apply containment to one isolated widget and inspect its stacking behavior.
7. Compare a layout animation with a transform animation.
8. Test the same action on a throttled CPU profile.
9. Remove any `will-change` declaration that has no measured reason.
10. Check printing when using offscreen rendering optimizations.
11. Record visual and performance results before and after one change.
12. Explain an optimization that you rejected because it changed the design behavior.

## Coding challenges

### Challenge 1 - Long resource list

Create a page with many sections. Test whether `content-visibility` improves initial rendering, then check navigation, printing, and scroll position.

### Challenge 2 - Animated side panel

Build an accessible side panel with an intentional open and close animation. Respect reduced motion and confirm it does not cause horizontal overflow.

### Challenge 3 - Performance notebook

Measure one real interaction, test two possible changes separately, and write down which change helped under the recorded conditions.

## Quick review

- Layout properties and visual transforms affect the page differently.
- `content-visibility` and containment have behavior tradeoffs.
- Optimize one measured cause at a time.
- Recheck accessibility and output after performance changes.

| [Previous: Keep CSS Rendering Efficient](120-keep-css-rendering-efficient.md) | [Next: Build Accessible CSS Interfaces](122-build-accessible-css-interfaces.md) |
| --- | ---: |
## References

- [Rendering performance](https://web.dev/articles/animations-and-performance)
