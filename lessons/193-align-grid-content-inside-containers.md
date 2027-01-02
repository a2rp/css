| [Previous: Space Grid Tracks with Gaps](192-space-grid-tracks-with-gaps.md) | [Next: Place Items Across Grid Lines](194-place-items-across-grid-lines.md) |
| --- | ---: |

# 193 - Align Grid Content Inside Containers

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 192 - Space Grid Tracks with Gaps  
**Core idea:** Grid alignment properties position items inside their grid areas or distribute the tracks themselves inside the grid container.

## Align items within their cells

~~~css
.card-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    justify-items: stretch;
    align-items: start;
}
~~~

justify-items aligns items on the inline axis. align-items aligns them on the block axis. Their default behavior generally stretches items across the available area, if the item's size permits.

## Distribute tracks inside extra space

~~~css
.small-grid {
    display: grid;
    grid-template-columns: repeat(3, 8rem);
    justify-content: space-between;
    align-content: center;
    min-height: 24rem;
}
~~~

justify-content and align-content position the grid tracks as a group when the grid container has extra space. They do not align an item's contents inside its own grid area.

## Use place-content shorthand

~~~css
.centered-grid {
    display: grid;
    place-content: center;
}
~~~

place-content combines align-content and justify-content. If tracks already fill the container, content alignment may have no visible effect. For a particular item's alignment, see justify-self and align-self.

## Exercises

1. Set justify-items to start, center, and stretch.
2. Set align-items to center.
3. Give tracks a fixed width and use justify-content.
4. Add container height and use align-content.
5. Compare item alignment with content alignment.
6. Use place-content to center a small grid.
7. Check behavior when tracks fill the container.
8. Compare place-content with place-items.
9. Align a card's outer box in its cell.
10. Inspect extra space around tracks.
11. Remove an unnecessary fixed height.
12. Label each alignment axis in a diagram.

## Coding challenges

### Challenge 1 - Centered tile group

Create a small set of fixed-size tiles centered within a larger grid area.

### Challenge 2 - Uneven card content

Align card boxes consistently while allowing text within the cards to vary.

### Challenge 3 - Alignment comparison

Build examples of item alignment, self alignment, and content alignment. Describe what object each property moves.

## Quick review

- justify-items and align-items position items in their cells.
- justify-content and align-content position tracks in the container.
- place-content combines the two content alignment properties.
- Extra space is needed for alignment to have a visible effect.

| [Previous: Space Grid Tracks with Gaps](192-space-grid-tracks-with-gaps.md) | [Next: Place Items Across Grid Lines](194-place-items-across-grid-lines.md) |
| --- | ---: |
## References

- [Box alignment in grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_alignment/Box_alignment_in_grid_layout)
