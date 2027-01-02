| [Previous: Distribute Items Along the Flex Main Axis](185-distribute-items-along-flex-main-axis.md) | [Next: Control Flex Item Sizing and Order](187-control-flex-item-sizing-and-order.md) |
| --- | ---: |

# 186 - Align Flex Items Across Axes

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 185 - Distribute Items Along the Flex Main Axis  
**Core idea:** align-items, align-self, and align-content control cross-axis alignment at different levels of a flex layout.

## Align items on a line

~~~css
.toolbar {
    display: flex;
    align-items: center;
    min-height: 4rem;
}
~~~

align-items applies to all items on each flex line. Common values include stretch, flex-start, flex-end, center, and baseline. The cross axis changes when flex-direction changes.

## Override one item's alignment

~~~css
.toolbar__action {
    align-self: flex-start;
}
~~~

align-self sets the alignment for a single item. Use it when one item has a clear reason to differ from the rest.

## Align multiple flex lines

align-content distributes flex lines in the cross axis. It matters when wrapping creates multiple lines and there is extra cross-axis space. align-items aligns items within each line.

~~~css
.card-row {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
    align-items: stretch;
    min-height: 24rem;
    gap: 1rem;
}
~~~

If there is only one line, align-content has no visible distribution to perform.

## Exercises

1. Vertically center items in a row.
2. Compare stretch and center.
3. Align one item differently with align-self.
4. Wrap items and add a fixed container height.
5. Compare align-items and align-content.
6. Change flex-direction and identify the cross axis.
7. Align text baselines in a toolbar.
8. Remove extra height and observe align-content.
9. Use align-content with multiple lines.
10. Check card heights on the final flex line.
11. Keep content from stretching to an unwanted height.
12. Inspect how align-items defaults affect images.

## Coding challenges

### Challenge 1 - Navigation alignment

Align a logo, links, and account action on one row. Keep them centered across the cross axis.

### Challenge 2 - Card lines

Create a wrapping card list with two rows and use align-content to distribute those rows inside a taller container.

### Challenge 3 - Individual action

Align one toolbar action to the start while the remaining items stay centered. Keep the result understandable.

## Quick review

- align-items aligns items within each flex line.
- align-self changes one flex item's alignment.
- align-content distributes multiple lines in the cross axis.
- These properties depend on axis direction and available space.

| [Previous: Distribute Items Along the Flex Main Axis](185-distribute-items-along-flex-main-axis.md) | [Next: Control Flex Item Sizing and Order](187-control-flex-item-sizing-and-order.md) |
| --- | ---: |
## References

- [align-items](https://developer.mozilla.org/en-US/docs/Web/CSS/align-items)
