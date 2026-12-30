| [Previous: Build Layouts with CSS Grid](189-build-layouts-with-css-grid.md) | [Next: Create Flexible Grid Tracks](191-create-flexible-grid-tracks.md) |
| --- | ---: |

# 190 - Define CSS Grid Containers

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 189 - Build Layouts with CSS Grid  
**Core idea:** Grid container properties establish tracks, automatic placement, and the direction in which unplaced items flow.

## Turn an element into a grid

~~~css
.catalog {
    display: grid;
    grid-template-columns: 12rem 1fr;
    grid-template-rows: auto 1fr;
    gap: 1rem;
}
~~~

display: grid creates a block-level grid container. display: inline-grid creates an inline-level grid container. Both establish a grid formatting context for their direct children.

## Control automatic placement

~~~css
.gallery {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    grid-auto-flow: row;
    grid-auto-rows: minmax(12rem, auto);
    gap: 1rem;
}
~~~

Items are placed in source order by the auto-placement algorithm unless explicit placement changes their position. grid-auto-flow can place items by row or column. The dense value may fill earlier holes but can make visual order diverge from source order.

## Create implicit tracks intentionally

If an item needs more tracks than declared, the browser creates implicit tracks. Use grid-auto-rows or grid-auto-columns to define their sizing behavior.

## Exercises

1. Compare grid and inline-grid.
2. Define two columns and two rows.
3. Add items beyond the explicit row count.
4. Set grid-auto-rows.
5. Change grid-auto-flow from row to column.
6. Inspect source order and visual placement.
7. Avoid dense packing for a sequence that should be read in order.
8. Add a gap between all tracks.
9. Create a grid inside another grid item.
10. Inspect the grid overlay in developer tools.
11. Check behavior with content of different heights.
12. Explain explicit and implicit tracks.

## Coding challenges

### Challenge 1 - Schedule board

Create a simple schedule grid with defined columns and automatically created rows for additional entries.

### Challenge 2 - Photo gallery

Build a gallery that fills rows automatically and gives implicit rows a consistent minimum height.

### Challenge 3 - Placement review

Create a grid with one explicit placement and several auto-placed items. Verify that visual order remains understandable.

## Quick review

- grid establishes a block-level grid; inline-grid establishes an inline-level grid.
- Templates define explicit rows and columns.
- Auto-placement positions items without explicit coordinates.
- Implicit track rules control additional tracks.

| [Previous: Build Layouts with CSS Grid](189-build-layouts-with-css-grid.md) | [Next: Create Flexible Grid Tracks](191-create-flexible-grid-tracks.md) |
| --- | ---: |
## References

- [Grid layout: basic concepts](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Basic_concepts_of_grid_layout)
