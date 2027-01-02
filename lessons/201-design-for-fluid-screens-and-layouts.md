| [Previous: Provide Fallbacks with CSS Supports](200-provide-fallbacks-with-css-supports.md) | [Next: Set the Responsive Viewport](202-set-the-responsive-viewport.md) |
| --- | ---: |

# 201 - Design for Fluid Screens and Layouts

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 200 - Provide Fallbacks with CSS Supports  
**Core idea:** Responsive design lets content and layout adapt to available space, input methods, and user preferences rather than assuming one screen size.

## Build flexible foundations

~~~css
.page {
    width: min(100% - 2rem, 72rem);
    margin-inline: auto;
}

img,
video {
    max-width: 100%;
    height: auto;
}

.content-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr));
    gap: 1rem;
}
~~~

Flexible percentages, max-widths, fractional tracks, and intrinsic sizing help layouts adapt. Avoid fixed page widths that force horizontal scrolling.

## Let content guide changes

A layout should change when its text, controls, or columns no longer fit comfortably. Use a breakpoint to make that change. A design may need several steps, or none if intrinsic sizing already works.

~~~css
.article-layout {
    display: grid;
    gap: 2rem;
}

@media (min-width: 54rem) {
    .article-layout {
        grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr);
    }
}
~~~

## Check more than width

Test keyboard access, zoom, long labels, right-to-left text, color scheme, and reduced motion. Responsive behavior includes more than changing columns.

## Exercises

1. Replace a fixed page width with a flexible max-width.
2. Make media scale within its container.
3. Build a card grid using auto-fit and minmax.
4. Add a breakpoint based on content fit.
5. Test at a narrow width and a wide width.
6. Test at 200% zoom.
7. Check long translated labels.
8. Test keyboard focus through the page.
9. Check a reduced-motion preference.
10. Remove horizontal overflow.
11. Compare intrinsic layout with breakpoint-based layout.
12. Write down the content need for each breakpoint.

## Coding challenges

### Challenge 1 - Responsive profile page

Create a profile page with a flexible content wrapper, responsive card collection, and readable small-screen layout.

### Challenge 2 - Zoom test

Inspect a layout at 200% and 400% zoom. Adjust fixed widths and spacing where content becomes unavailable.

### Challenge 3 - Content-first breakpoint

Choose a breakpoint from observed text and column fit. Record what fails before the breakpoint and how the new layout resolves it.

## Quick review

- Responsive design adapts to the available environment.
- Flexible dimensions provide a strong foundation.
- Breakpoints should solve content-fit problems.
- Test zoom, keyboard use, preferences, and varied content.

| [Previous: Provide Fallbacks with CSS Supports](200-provide-fallbacks-with-css-supports.md) | [Next: Set the Responsive Viewport](202-set-the-responsive-viewport.md) |
| --- | ---: |
## References

- [Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
