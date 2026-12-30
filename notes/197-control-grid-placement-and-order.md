| [Previous: Align Individual Grid Items](196-align-individual-grid-items.md) | [Next: Build a Twelve-column Grid](198-build-a-twelve-column-grid.md) |
| --- | ---: |

# 197 - Control Grid Placement and Order

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 196 - Align Individual Grid Items  
**Core idea:** Grid placement can reserve space for important items, while source order should remain the reliable reading and keyboard sequence.

## Place important items explicitly

~~~css
.feature-story {
    grid-column: 1 / 3;
}

.sidebar-story {
    grid-row: span 2;
}
~~~

Explicit placement can make a feature span several tracks while other items use automatic placement. Do not use placement to make a confusing HTML sequence look correct.

## Understand auto-placement

By default, Grid places items in source order across a row, then continues on the next row. grid-auto-flow: column changes the fill direction. grid-auto-flow: dense can backfill empty spaces, but may place later items before earlier ones visually.

~~~css
.story-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    grid-auto-flow: row;
    gap: 1rem;
}
~~~

The order property can influence grid placement order. Like visual placement, it does not update document order, screen-reader order, or keyboard focus order.

## Keep the sequence understandable

Use source order to express the intended narrative or task flow. Use explicit placement for visual emphasis when the result still makes sense in that sequence. Avoid dense placement for content where the order is meaningful.

## Exercises

1. Make one grid item span two columns.
2. Use auto-placement for the remaining items.
3. Change row flow to column flow.
4. Add dense flow and compare visual order.
5. Use order on one item, then inspect focus order.
6. Keep a numbered list in logical source order.
7. Fix an awkward visual order by changing the markup.
8. Create a feature card without obscuring later content.
9. Inspect layout with CSS disabled.
10. Check keyboard order.
11. Add an incomplete final row.
12. Decide whether dense packing is appropriate for the content.

## Coding challenges

### Challenge 1 - Editorial card grid

Create a featured story with several automatically placed cards. Keep the intended reading sequence clear.

### Challenge 2 - Product assortment

Build a product grid with a tall feature card and an understandable source order for every product.

### Challenge 3 - Order audit

Use dense placement in a non-sequential decorative gallery, then compare with a numbered learning sequence and explain why it should remain ordered.

## Quick review

- Explicit placement can span tracks.
- Auto-placement fills unpositioned items.
- Dense packing can change visual sequence.
- CSS order does not change DOM or keyboard order.

| [Previous: Align Individual Grid Items](196-align-individual-grid-items.md) | [Next: Build a Twelve-column Grid](198-build-a-twelve-column-grid.md) |
| --- | ---: |
## References

- [Grid auto-placement](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Auto-placement_in_grid_layout)
