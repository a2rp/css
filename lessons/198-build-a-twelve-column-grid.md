| [Previous: Control Grid Placement and Order](197-control-grid-placement-and-order.md) | [Next: Build a Responsive Editorial Grid Project](199-build-a-responsive-editorial-grid-project.md) |
| --- | ---: |

# 198 - Build a Twelve-column Grid

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 197 - Control Grid Placement and Order  
**Core idea:** A twelve-track grid provides reusable spans for varied layouts, but smaller screens often need fewer columns or a simpler structure.

## Define the tracks

~~~css
.content-grid {
    display: grid;
    grid-template-columns: repeat(12, minmax(0, 1fr));
    gap: 1rem;
}

.content-grid__main {
    grid-column: span 8;
}

.content-grid__aside {
    grid-column: span 4;
}
~~~

The zero minimum helps prevent long content from forcing a track beyond its fraction. The number twelve is a convenient division system, not a requirement.

## Collapse tracks on narrower screens

~~~css
@media (max-width: 48rem) {
    .content-grid__main,
    .content-grid__aside {
        grid-column: 1 / -1;
    }
}
~~~

The -1 line refers to the final explicit grid line. Items span the full grid at the smaller size. Adjust the gap and track count when the content becomes cramped.

## Use spans as proportions

An eight-column region and a four-column region create a two-to-one relationship. Other spans such as 6/6, 9/3, or 3/6/3 can express different layouts.

## Exercises

1. Create twelve equal tracks.
2. Make an 8/4 main and aside layout.
3. Try 6/6 and 9/3 spans.
4. Collapse the spans to one column on a narrow view.
5. Use 1 / -1 for a full-width item.
6. Add a card spanning four tracks.
7. Set a consistent gap.
8. Check text measure in the main region.
9. Inspect track lines in developer tools.
10. Test long content.
11. Change the number of tracks to eight and compare.
12. Keep the number of columns meaningful to the design.

## Coding challenges

### Challenge 1 - Article with sidebar

Create a twelve-column page with an eight-column article and four-column related-links area.

### Challenge 2 - Feature composition

Build a feature row with a large image, title, and detail panel using different spans.

### Challenge 3 - Responsive span system

Create desktop spans that become a single column at a content-driven breakpoint. Preserve source order.

## Quick review

- A twelve-column grid provides reusable fractional spans.
- minmax(0, 1fr) allows tracks to shrink.
- Use spans to express layout proportions.
- Simplify the layout when a narrow screen cannot support it.

| [Previous: Control Grid Placement and Order](197-control-grid-placement-and-order.md) | [Next: Build a Responsive Editorial Grid Project](199-build-a-responsive-editorial-grid-project.md) |
| --- | ---: |
## References

- [CSS Grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
