| [Previous: Arrange Content with Flexbox](183-arrange-content-with-flexbox.md) | [Next: Distribute Items Along the Flex Main Axis](185-distribute-items-along-flex-main-axis.md) |
| --- | ---: |

# 184 - Define Flex Containers and Axes

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 183 - Arrange Content with Flexbox  
**Core idea:** A flex container's direction and wrapping rules define its axes and how its direct children form lines.

## Choose a direction

~~~css
.row {
    display: flex;
    flex-direction: row;
}

.column {
    display: flex;
    flex-direction: column;
}
~~~

row is the default direction. row-reverse and column-reverse reverse visual order, so they should not be used to repair an incorrect document order. Keep the HTML reading order meaningful.

## Allow items to wrap

~~~css
.card-row {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
}

.card-row > article {
    flex: 1 1 15rem;
}
~~~

With nowrap, items remain on one line and may overflow. With wrap, items can move to another flex line. The flex-flow shorthand combines direction and wrapping.

~~~css
.card-row {
    flex-flow: row wrap;
}
~~~

## Use flex gap

gap creates spacing between flex items and lines without adding space around the outside of the group.

~~~css
.card-row {
    row-gap: 1.25rem;
    column-gap: 1rem;
}
~~~

## Exercises

1. Create row and column flex containers.
2. Identify main and cross axes in each.
3. Make a row wrap at narrow widths.
4. Compare nowrap overflow with wrapping.
5. Use flex-flow to set direction and wrapping.
6. Add both row-gap and column-gap.
7. Create cards with a useful minimum basis.
8. Inspect how many flex lines form.
9. Use HTML order that remains logical without CSS.
10. Replace a reverse direction with corrected source order.
11. Check a single item on the last line.
12. Compare flex wrapping with a grid of cards.

## Coding challenges

### Challenge 1 - Flexible card row

Create a row of cards that wraps naturally based on an item basis and container width.

### Challenge 2 - Vertical action list

Create a column of actions with a consistent gap. Add a row layout at a content-driven breakpoint.

### Challenge 3 - Direction and wrapping lab

Create four examples for row, column, row-wrap, and column-wrap. Label their main and cross axes.

## Quick review

- flex-direction sets the main axis direction.
- flex-wrap controls whether items can form more lines.
- flex-flow combines direction and wrapping.
- Gap separates items without external margins.

| [Previous: Arrange Content with Flexbox](183-arrange-content-with-flexbox.md) | [Next: Distribute Items Along the Flex Main Axis](185-distribute-items-along-flex-main-axis.md) |
| --- | ---: |
## References

- [Basic concepts of flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox)
