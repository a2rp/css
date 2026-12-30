| [Previous: Align Flex Items Across Axes](186-align-flex-items-across-axes.md) | [Next: Adapt Flex Layouts Across Screen Sizes](188-adapt-flex-layouts-across-screen-sizes.md) |
| --- | ---: |

# 187 - Control Flex Item Sizing and Order

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 186 - Align Flex Items Across Axes  
**Core idea:** Flex items grow, shrink, and start from a basis according to available space, while visual ordering should remain consistent with document reading order.

## Set the flex basis and growth

~~~css
.results {
    display: flex;
    gap: 1rem;
}

.results__main {
    flex: 2 1 30rem;
}

.results__aside {
    flex: 1 1 15rem;
}
~~~

flex-basis sets an initial main size. flex-grow determines how an item may receive extra space. flex-shrink determines how it may give up space. The flex shorthand sets all three.

## Allow long content to shrink

A flex item's automatic minimum size may be based on its content. Use min-width: 0 when a flexible item must shrink below a long unbroken word or image.

~~~css
.results__main {
    min-width: 0;
}

.results img {
    max-width: 100%;
}
~~~

## Use order carefully

The order property changes visual placement, but it does not change the source or keyboard reading order. Keep the HTML order logical and use order only for a visual adjustment that does not confuse users.

~~~css
.action--secondary {
    order: 1;
}
~~~

Avoid using row-reverse or order to move content into an order that differs substantially from how it is read.

## Exercises

1. Give two items different flex-basis values.
2. Compare flex-grow values.
3. Set flex-shrink to zero and observe overflow.
4. Use the flex shorthand.
5. Add min-width: 0 to a long content item.
6. Allow an image to shrink within a flex item.
7. Change an item's visual order and inspect keyboard order.
8. Restore the source order if the mismatch is confusing.
9. Create a sidebar that wraps below content.
10. Compare percentage and length flex-basis.
11. Inspect flex item size in devtools.
12. Explain why order does not change semantic reading order.

## Coding challenges

### Challenge 1 - Article and details

Build a main article and a detail panel with different bases and growth. Stack them when they do not fit.

### Challenge 2 - Uneven cards

Create cards that share extra space but begin from a preferred width. Test a final row with only one card.

### Challenge 3 - Order audit

Create a layout that visually rearranges an item, then verify that keyboard and reading order remain sensible.

## Quick review

- flex-basis sets the starting main size.
- grow and shrink distribute available-space changes.
- min-width: 0 can allow content to shrink.
- Visual order does not change document or keyboard order.

| [Previous: Align Flex Items Across Axes](186-align-flex-items-across-axes.md) | [Next: Adapt Flex Layouts Across Screen Sizes](188-adapt-flex-layouts-across-screen-sizes.md) |
| --- | ---: |
## References

- [Flex item properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox#the_flex_items)
