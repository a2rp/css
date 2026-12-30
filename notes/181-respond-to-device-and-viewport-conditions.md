| [Previous: Calculate Values with CSS Functions](180-calculate-values-with-css-functions.md) | [Next: Build Layout Variations with Media Queries](182-build-layout-variations-with-media-queries.md) |
| --- | ---: |

# 181 - Respond to Device and Viewport Conditions

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 180 - Calculate Values with CSS Functions  
**Core idea:** Media queries apply CSS when the viewport, output medium, or user and device capabilities match a condition.

## Query a viewport width

~~~css
.article-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
}

@media (min-width: 48rem) {
    .article-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}
~~~

A media query can test width, height, orientation, and more. Choose a breakpoint when the content needs a different arrangement.

## Combine conditions

~~~css
@media screen and (min-width: 48rem) and (orientation: landscape) {
    .feature {
        grid-template-columns: 1fr 1fr;
    }
}
~~~

A comma separates query alternatives, like a logical OR. The and keyword combines conditions. The not keyword negates a media query. Parentheses surround most feature tests.

## Respond to capabilities and preferences

~~~css
@media (hover: hover) and (pointer: fine) {
    .card-link:hover {
        text-decoration-thickness: 0.15em;
    }
}

@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        scroll-behavior: auto;
        animation-duration: 0.01ms;
        transition-duration: 0.01ms;
    }
}
~~~

Other useful features include prefers-color-scheme, pointer precision, and forced-colors. Use these to improve usability, not to infer a specific device brand or exact model.

## Exercises

1. Add a min-width query for a two-column layout.
2. Add a max-width query for a compact navigation style.
3. Combine width and orientation conditions.
4. Create two comma-separated alternatives.
5. Add an optional hover effect for a fine pointer.
6. Respect reduced-motion preference.
7. Check a dark color scheme preference.
8. Test with the browser responsive viewport.
9. Choose a breakpoint based on content fit.
10. Compare media types screen and print.
11. Verify the default styles work without a query match.
12. Avoid device-name assumptions in query logic.

## Coding challenges

### Challenge 1 - Adaptive reading page

Create a page that changes from one column to two columns at the width where the text and sidebar fit comfortably.

### Challenge 2 - Preference-aware controls

Add hover feedback only for hover-capable pointers and reduce animation when requested.

### Challenge 3 - Print stylesheet

Use a print media query to hide navigation and ensure article text prints in a simple one-column flow.

## Quick review

- Media queries test viewport, output, and user preference features.
- Use and to combine conditions and commas for alternatives.
- Build useful base styles that work before a query applies.
- Select breakpoints based on content.

| [Previous: Calculate Values with CSS Functions](180-calculate-values-with-css-functions.md) | [Next: Build Layout Variations with Media Queries](182-build-layout-variations-with-media-queries.md) |
| --- | ---: |
## References

- [Media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries)
