| [Previous: Calculate Element Dimensions with Box Sizing](179-calculate-element-dimensions-with-box-sizing.md) | [Next: Respond to Device and Viewport Conditions](181-respond-to-device-and-viewport-conditions.md) |
| --- | ---: |

# 180 - Calculate Values with CSS Functions

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 179 - Calculate Element Dimensions with Box Sizing  
**Core idea:** CSS functions calculate values, provide fallbacks, build colors, and generate other CSS values at the point where a property is declared.

## Calculate lengths

calc() can combine compatible units and arithmetic operators. Leave spaces around addition and subtraction operators.

~~~css
.page-content {
    width: calc(100% - 2rem);
    max-width: 72rem;
    margin-inline: auto;
}
~~~

The browser resolves the available percentage against the element's containing block. A calculation must produce a value type accepted by the property.

## Set a flexible range

min() chooses the smallest supplied value, while max() chooses the largest. clamp() keeps a value between a minimum and maximum, preferring the middle value.

~~~css
.title {
    font-size: clamp(2rem, 5vw, 4.5rem);
}

.content {
    width: min(100% - 2rem, 70rem);
    margin-inline: auto;
}

.sidebar {
    padding: max(1rem, 3vw);
}
~~~

## Use functions for colors and values

~~~css
:root {
    --accent: hsl(196 68% 32%);
}

.card {
    color: rgb(24 38 45);
    border-color: color-mix(in srgb, var(--accent) 50%, white);
    padding: var(--card-padding, 1rem);
}
~~~

Other CSS functions include url() for external resources, gradients for image values, and transform functions such as rotate(). Functions can be nested, but deeply nested expressions are harder to maintain.

## Exercises

1. Use calc() to subtract page gutters from a full width.
2. Create a fluid heading with clamp().
3. Limit a content wrapper with min().
4. Use max() to provide a minimum amount of padding.
5. Add a fallback to a custom property with var().
6. Create an HSL color and use it in a border.
7. Combine a color function with a custom property.
8. Compare a fixed value with a fluid value.
9. Test calculations at narrow and wide widths.
10. Remove a calculation that duplicates a simpler property.
11. Check that units in an expression are compatible.
12. Format a nested calculation so its purpose is easy to read.

## Coding challenges

### Challenge 1 - Fluid article

Build an article width that fills small screens with gutters and stops growing at a comfortable reading width.

### Challenge 2 - Responsive type scale

Use clamp() to scale a title smoothly between a minimum and maximum size.

### Challenge 3 - Flexible card padding

Use max() or clamp() to keep card spacing comfortable across several viewport widths.

## Quick review

- CSS functions return values for properties.
- calc() combines compatible value types.
- min(), max(), and clamp() help make fluid ranges.
- Prefer readable expressions that match the property's accepted value type.

| [Previous: Calculate Element Dimensions with Box Sizing](179-calculate-element-dimensions-with-box-sizing.md) | [Next: Respond to Device and Viewport Conditions](181-respond-to-device-and-viewport-conditions.md) |
| --- | ---: |
## References

- [CSS math functions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_values_and_units/CSS_value_functions)
