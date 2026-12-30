| [Previous: Organize Styles with Cascade Layers](211-organize-styles-with-cascade-layers.md) | [Next: Control Scrolling with CSS](213-control-scrolling-with-css.md) |
| --- | ---: |

# 212 - Nest Related CSS Rules

**Course section:** Modern CSS and reusable layouts  
**Prerequisites:** Chapter 211 - Organize Styles with Cascade Layers  
**Core idea:** Native CSS nesting keeps related rules together while preserving browser-readable CSS, with the ampersand representing the parent selector when needed.

## Nest a child selector

~~~css
.card {
    padding: 1.25rem;
    border: 1px solid #bdc9ce;
    border-radius: 0.75rem;

    .card-title {
        margin-block: 0 0.5rem;
        font-size: 1.4rem;
    }

    .card-copy {
        color: #53636a;
    }
}
~~~

The nested selector is treated as a descendant of the parent. This is similar to writing .card .card-title and .card .card-copy as separate top-level rules.

## Use the nesting selector

The ampersand (&) represents the parent selector. Use it to attach a pseudo-class or create a direct-child selector.

~~~css
.card {
    &:hover {
        border-color: #276b86;
    }

    &:focus-within {
        outline: 3px solid #276b86;
        outline-offset: 3px;
    }

    & > .card-title {
        color: #183d50;
    }
}
~~~

The ampersand makes the relationship explicit. It is also required for patterns where the nested selector is combined with the parent rather than written as a descendant.

## Nest a media query

~~~css
.profile-card {
    display: grid;
    gap: 1rem;

    @media (min-width: 38rem) {
        grid-template-columns: 9rem minmax(0, 1fr);
        align-items: center;
    }
}
~~~

Nested media and supports rules can keep component-specific conditions near the component styles. Avoid deep nesting because it can make selector scope and the cascade harder to understand.

## Pay attention to specificity

When a parent selector list is used with nesting, the nesting selector's specificity is based on the most specific selector in that parent list, similar to :is(). Keep parent selector lists simple, and check the compiled meaning mentally or in developer tools.

## Exercises

1. Nest a title rule inside a card rule.
2. Rewrite a nested descendant as a top-level selector.
3. Add a hover state using &.
4. Add a focus-within state to a card.
5. Nest a direct child selector with & >.
6. Put a media query inside a component rule.
7. Compare the nesting selector with a Sass example.
8. Avoid nesting more than a few levels deep.
9. Inspect the specificity of a nested selector list.
10. Group rules only when they share a clear component scope.
11. Test support in the browsers your project targets.
12. Keep the generated selector readable.

## Coding challenges

### Challenge 1 - Card component

Write a card's base, title, link, hover, and focus-within styles with native CSS nesting.

### Challenge 2 - Responsive component

Nest one width-based media query inside a profile card rule. Keep the base layout readable on narrow containers.

### Challenge 3 - Refactor nesting

Take a deeply nested stylesheet and flatten the rules that do not belong to the same component. Keep only the useful nesting.

## Quick review

- Native nesting keeps related CSS rules together.
- A nested selector without & is a descendant.
- Use & to refer to the parent selector explicitly.
- Keep nesting shallow and consider its specificity.

| [Previous: Organize Styles with Cascade Layers](211-organize-styles-with-cascade-layers.md) | [Next: Control Scrolling with CSS](213-control-scrolling-with-css.md) |
| --- | ---: |
## References

- [CSS nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting)
