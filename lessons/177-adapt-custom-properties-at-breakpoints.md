| [Previous: Update CSS Custom Properties with JavaScript](176-update-css-custom-properties-with-javascript.md) | [Next: Register Typed Custom Properties with @property](178-register-typed-custom-properties-with-property.md) |
| --- | ---: |

# 177 - Adapt Custom Properties at Breakpoints

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 176 - Update CSS Custom Properties with JavaScript  
**Core idea:** Media queries can change custom-property values so components adapt without repeating their layout rules.

## Change tokens at a breakpoint

~~~css
:root {
    --page-gutter: 1rem;
    --section-space: 2rem;
    --card-columns: 1;
}

@media (min-width: 48rem) {
    :root {
        --page-gutter: 2rem;
        --section-space: 3.5rem;
        --card-columns: 2;
    }
}

@media (min-width: 72rem) {
    :root {
        --card-columns: 3;
    }
}

.card-list {
    display: grid;
    grid-template-columns: repeat(var(--card-columns), minmax(0, 1fr));
    gap: var(--section-space);
}
~~~

The media query changes token values, while the component rule remains in one place. Choose breakpoints when the content needs a different layout, not only because a device has a familiar screen size.

## Adapt to user preferences

~~~css
:root {
    --page-surface: #fff;
    --page-ink: #17242b;
}

@media (prefers-color-scheme: dark) {
    :root {
        --page-surface: #111a20;
        --page-ink: #edf3f6;
    }
}
~~~

A preference query can update design tokens. If the page offers a manual theme switch, define its tokens in a theme class so that explicit user choice can take priority.

## Keep fallback values useful

~~~css
.page {
    padding-inline: var(--page-gutter, 1rem);
}
~~~

A fallback protects a component when the expected token is absent. It is not necessary to repeat a fallback on every property when a stable root default is guaranteed.

## Exercises

1. Define a gutter token for small screens.
2. Increase the gutter at a wider breakpoint.
3. Use one token in several layout rules.
4. Change a card-column token at two breakpoints.
5. Add a dark color preference token set.
6. Check the cascade when a theme class is also present.
7. Choose breakpoints by observing content fit.
8. Add a fallback to a reusable layout component.
9. Reduce duplicate media-query declarations.
10. Test between the chosen breakpoints.
11. Check layout at 200% zoom.
12. Keep token names tied to design roles.

## Coding challenges

### Challenge 1 - Responsive spacing system

Create tokens for page gutter, card gap, and section spacing. Increase them gradually as the viewport grows.

### Challenge 2 - Adaptive card list

Use a custom property to control the number of card columns. Test one, two, and three-column states.

### Challenge 3 - Preference-aware surfaces

Create light and dark surface tokens and switch them with prefers-color-scheme. Keep text contrast clear in both modes.

## Quick review

- Media queries can override custom-property values.
- Components can reuse tokens without repeating breakpoint logic.
- Select breakpoints based on content needs.
- Consider user preferences and cascade order.

| [Previous: Update CSS Custom Properties with JavaScript](176-update-css-custom-properties-with-javascript.md) | [Next: Register Typed Custom Properties with @property](178-register-typed-custom-properties-with-property.md) |
| --- | ---: |
## References

- [Custom properties and media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties)
