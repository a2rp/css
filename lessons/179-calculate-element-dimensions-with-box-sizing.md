| [Previous: Register Typed Custom Properties with @property](178-register-typed-custom-properties-with-property.md) | [Next: Calculate Values with CSS Functions](180-calculate-values-with-css-functions.md) |
| --- | ---: |

# 179 - Calculate Element Dimensions with Box Sizing

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 178 - Register Typed Custom Properties with @property  
**Core idea:** box-sizing controls whether a declared width includes padding and border or applies only to the content area.

## Compare the two sizing models

With content-box, width measures only the content. Padding and borders are added outside that width. With border-box, width includes content, padding, and border.

~~~css
.content-box {
    box-sizing: content-box;
    width: 20rem;
    padding: 1rem;
    border: 2px solid #294b5b;
}

.border-box {
    box-sizing: border-box;
    width: 20rem;
    padding: 1rem;
    border: 2px solid #294b5b;
}
~~~

The first element becomes wider than 20rem because padding and borders are added. The second remains 20rem wide and its content area becomes smaller.

## Use a predictable global reset

~~~css
*,
*::before,
*::after {
    box-sizing: border-box;
}
~~~

This makes common width calculations easier. It is a widely used project convention, but you can still set content-box on an element when its behavior specifically requires that model.

## Account for intrinsic minimum sizes

Grid and Flexbox children may refuse to shrink below their min-content size. For a flexible column, min-width: 0 can allow content to wrap or overflow as intended.

~~~css
.layout {
    display: grid;
    grid-template-columns: 16rem minmax(0, 1fr);
}

.layout__main {
    min-width: 0;
}
~~~

## Exercises

1. Compare two boxes with the same width and different box-sizing values.
2. Add padding and border to each box.
3. Apply border-box to all elements and pseudo-elements.
4. Measure the boxes in developer tools.
5. Override one element to content-box.
6. Add min-width: 0 to a grid child.
7. Put a long URL inside a narrow card and solve the overflow.
8. Compare width with max-width.
9. Explain what the declared width measures in each model.
10. Inspect how a border changes the content area.
11. Check a form control's box sizing.
12. Remove unnecessary fixed widths from a responsive layout.

## Coding challenges

### Challenge 1 - Equal cards

Create three cards with the same declared width, padding, and border. Use border-box so their outer edges align.

### Challenge 2 - Flexible two-column page

Build a sidebar and main area. Keep the main column shrinkable and prevent long content from widening the page.

### Challenge 3 - Box model diagram

Create a visual comparison of content, padding, border, and margin for content-box and border-box.

## Quick review

- content-box excludes padding and border from the declared width.
- border-box includes padding and border in that width.
- A global border-box reset makes layout sizing predictable.
- min-width: 0 can help grid and flex children shrink.

| [Previous: Register Typed Custom Properties with @property](178-register-typed-custom-properties-with-property.md) | [Next: Calculate Values with CSS Functions](180-calculate-values-with-css-functions.md) |
| --- | ---: |
## References

- [box-sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing)
