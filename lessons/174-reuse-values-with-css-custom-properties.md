| [Previous: Resize and Outline Interface Elements](173-resize-and-outline-interface-elements.md) | [Next: Override Custom Properties by Scope](175-override-custom-properties-by-scope.md) |
| --- | ---: |

# 174 - Reuse Values with CSS Custom Properties

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 173 - Resize and Outline Interface Elements  
**Core idea:** CSS custom properties store reusable values that can participate in the cascade and be substituted where they are used.

## Define reusable tokens

A custom property name begins with two hyphens. Define it on a selector, then read it with var().

~~~css
:root {
    --ink: #18252e;
    --surface: #f3f6f7;
    --accent: #176284;
    --space-card: 1.25rem;
}

.card {
    color: var(--ink);
    background: var(--surface);
    padding: var(--space-card);
    border-top: 0.25rem solid var(--accent);
}
~~~

Properties defined on :root are available throughout the document through inheritance. Custom property names are case-sensitive.

## Provide a fallback value

~~~css
.notice {
    color: var(--notice-ink, #31434d);
}
~~~

The fallback is used when the referenced property is missing or invalid for substitution. It does not repair every invalid final value: if a defined custom property substitutes into a declaration that is invalid for that property, the declaration becomes invalid at computed-value time.

## Store values, not whole selector logic

Custom properties can hold many token types, including colors, lengths, and comma-separated lists. They cannot dynamically create a selector name or property name.

~~~css
:root {
    --content-width: 68rem;
    --card-radius: 0.8rem;
    --shadow-soft: 0 0.5rem 1.5rem rgb(0 0 0 / 12%);
}

.layout {
    width: min(100% - 2rem, var(--content-width));
    margin-inline: auto;
}
~~~

Use meaningful names that describe the role of a value. A short token list is easier to maintain than repeating the same literal across many selectors.

## Exercises

1. Define three color tokens on :root.
2. Use a spacing token in a card.
3. Add a fallback to a custom property.
4. Create a width token with a meaningful name.
5. Compare inherited tokens with locally defined tokens.
6. Change one token and inspect every place it is used.
7. Check case sensitivity by using a differently cased name.
8. Create a token for a border radius.
9. Try an invalid value for a color token and observe the result.
10. Use tokens for a light and dark surface.
11. Avoid names that describe only the current color if they represent a design role.
12. Inspect computed styles in developer tools.

## Coding challenges

### Challenge 1 - Small design system

Build a page with tokens for text, surfaces, accent, spacing, and radius. Use them consistently in a header, card, and button.

### Challenge 2 - Fallback test

Use a missing custom property with a fallback, then define the property and compare the rendered result.

### Challenge 3 - Token cleanup

Find repeated literal colors and spacing values in a small stylesheet. Replace repeated values with clear custom properties.

## Quick review

- Define tokens with names that begin with two hyphens.
- Read a token using var().
- Custom properties participate in inheritance and the cascade.
- A fallback handles missing or invalid substitution values, not every final declaration error.

| [Previous: Resize and Outline Interface Elements](173-resize-and-outline-interface-elements.md) | [Next: Override Custom Properties by Scope](175-override-custom-properties-by-scope.md) |
| --- | ---: |
## References

- [Using CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties)
