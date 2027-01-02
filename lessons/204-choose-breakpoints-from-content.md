| [Previous: Build Responsive Grid Systems](203-build-responsive-grid-systems.md) | [Next: Serve Responsive Images for Different Screens](205-serve-responsive-images-for-different-screens.md) |
| --- | ---: |

# 204 - Choose Breakpoints from Content

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 203 - Build Responsive Grid Systems  
**Core idea:** A breakpoint is useful when the current composition stops working, so choose it by observing content rather than targeting a particular device model.

## Find the point where the layout needs to change

~~~css
.site-header {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 1rem;
}

@media (min-width: 48rem) {
    .site-header {
        flex-wrap: nowrap;
        justify-content: space-between;
    }
}
~~~

This example begins with wrapping and changes only when the available width supports a single row. The precise value should be tested with the real logo, navigation labels, and page padding.

## Prefer fluid rules when possible

~~~css
.title {
    font-size: clamp(2rem, 4vw, 4rem);
}

.cards {
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 17rem), 1fr));
}
~~~

Fluid sizing can handle gradual changes without a breakpoint. Add a query for a real structural transition, not for every small visual adjustment.

## Check more than a default viewport

Test long translations, browser zoom, text enlargement, narrow windows, and embedded contexts. Container queries may be more appropriate when a component depends on its own available width rather than the entire viewport.

## Exercises

1. Find where a navigation row begins to collide.
2. Choose a breakpoint just before the collision.
3. Test an intermediate width.
4. Replace one unnecessary breakpoint with fluid sizing.
5. Check the page at 200% zoom.
6. Test a longer translated label.
7. Compare viewport and container needs.
8. Add a max-width for a readable paragraph.
9. Document why each breakpoint exists.
10. Avoid labels such as phone or tablet in code comments when a content reason is clearer.
11. Check side-by-side browser windows.
12. Remove an unused breakpoint.

## Coding challenges

### Challenge 1 - Header fit

Build a header that wraps naturally, then select a breakpoint only if a specific one-row arrangement is needed.

### Challenge 2 - Breakpoint investigation

Inspect a content layout at changing widths. Record where it becomes cramped, then make one targeted layout change.

### Challenge 3 - Viewport versus container

Create a reusable card that appears in both a wide and narrow container. Decide whether a container query or viewport query better reflects its needs.

## Quick review

- Breakpoints should respond to content and composition.
- Fluid values can remove unnecessary query steps.
- Test zoom, translations, and intermediate widths.
- Use container queries when a component depends on its container.

| [Previous: Build Responsive Grid Systems](203-build-responsive-grid-systems.md) | [Next: Serve Responsive Images for Different Screens](205-serve-responsive-images-for-different-screens.md) |
| --- | ---: |
## References

- [Responsive design breakpoints](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries)
