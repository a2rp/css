| [Previous: Build a Responsive Editorial Grid Project](199-build-a-responsive-editorial-grid-project.md) | [Next: Design for Fluid Screens and Layouts](201-design-for-fluid-screens-and-layouts.md) |
| --- | ---: |

# 200 - Provide Fallbacks with CSS Supports

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 199 - Build a Responsive Editorial Grid Project  
**Core idea:** The @supports rule applies declarations when a browser supports a CSS feature, enabling progressive enhancement with a simpler fallback.

## Add a baseline first

~~~css
.story-list {
    display: block;
}

.story-list > article + article {
    margin-top: 1rem;
}
~~~

A baseline layout should remain readable even if an enhancement is unavailable. Then add a feature query.

~~~css
@supports (display: grid) {
    .story-list {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
        gap: 1rem;
    }

    .story-list > article + article {
        margin-top: 0;
    }
}
~~~

The browser checks whether the declaration in parentheses is supported. The query tests parsing support, not whether every visual detail behaves exactly as expected.

## Combine support conditions

~~~css
@supports (display: grid) and (gap: 1rem) {
    .layout {
        display: grid;
        gap: 1rem;
    }
}
~~~

not can negate a condition, and or can test alternatives. Keep feature queries focused and avoid duplicating large stylesheets unnecessarily.

## Exercises

1. Create a simple block fallback.
2. Add a Grid enhancement in @supports.
3. Test a property and value pair.
4. Combine two support conditions with and.
5. Test alternatives with or.
6. Use not for a fallback branch.
7. Keep content usable without the enhancement.
8. Check the browser's computed style.
9. Avoid detecting a browser brand.
10. Distinguish support detection from media queries.
11. Keep fallback selectors concise.
12. Explain how progressive enhancement works.

## Coding challenges

### Challenge 1 - Card layout fallback

Create a stacked card fallback and enhance it to a responsive Grid when the feature is supported.

### Challenge 2 - Decorative enhancement

Build a plain solid background, then add a gradient inside @supports if the browser supports the needed value.

### Challenge 3 - Feature query review

Write one positive and one negated support query. Explain what declaration each browser path receives.

## Quick review

- @supports checks whether a CSS declaration is recognized.
- Write a readable baseline before optional enhancements.
- Feature queries test CSS capability, not device identity.
- Keep essential information available in the fallback.

| [Previous: Build a Responsive Editorial Grid Project](199-build-a-responsive-editorial-grid-project.md) | [Next: Design for Fluid Screens and Layouts](201-design-for-fluid-screens-and-layouts.md) |
| --- | ---: |
## References

- [@supports](https://developer.mozilla.org/en-US/docs/Web/CSS/@supports)
