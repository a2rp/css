| [Previous: Align Grid Content Inside Containers](193-align-grid-content-inside-containers.md) | [Next: Name Grid Areas for Page Layouts](195-name-grid-areas-for-page-layouts.md) |
| --- | ---: |

# 194 - Place Items Across Grid Lines

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 193 - Align Grid Content Inside Containers  
**Core idea:** Grid items can be placed by numbered grid lines and can span one or more tracks.

## Place an item by line numbers

~~~css
.feature {
    grid-column: 1 / 3;
    grid-row: 1 / 2;
}
~~~

Grid lines are numbered from the start of each explicit grid. A start and end line define the item's placement. The item covers tracks between those lines.

## Span a number of tracks

~~~css
.feature {
    grid-column: span 2;
}

.sidebar {
    grid-row: 2 / span 3;
}
~~~

A span can tell the item how many tracks to occupy. Grid can create implicit tracks when placement extends beyond the explicit grid.

## Avoid accidental overlap

Two items placed in the same grid cells can overlap. That can be intentional for a caption overlay, but accidental placement may hide content. Inspect line numbers in developer tools and keep a clear source order.

~~~css
.photo-card {
    display: grid;
}

.photo-card img,
.photo-card figcaption {
    grid-area: 1 / 1;
}

.photo-card figcaption {
    align-self: end;
}
~~~

## Exercises

1. Make a feature item span two columns.
2. Place a sidebar across three rows.
3. Compare line numbers with track numbers.
4. Use span for a card placement.
5. Create an intentional image caption overlay.
6. Add padding so overlay text remains readable.
7. Inspect an accidental overlap and fix it.
8. Add a fifth item to a small explicit grid.
9. Observe implicit track creation.
10. Keep the source order meaningful.
11. Use negative line numbers for the final explicit line.
12. Label grid lines in a sketch.

## Coding challenges

### Challenge 1 - Featured tile

Build a card grid where one item spans two columns and two rows. Keep the visual hierarchy sensible.

### Challenge 2 - Photo caption

Overlay a caption on an image using a shared grid cell. Add a darkened surface behind the caption.

### Challenge 3 - Schedule highlight

Create a weekly schedule grid and make one event span multiple time tracks.

## Quick review

- Grid lines mark the boundaries around tracks.
- Line numbers set an item's start and end.
- span sets how many tracks an item occupies.
- Overlap should be intentional and should not hide content.

| [Previous: Align Grid Content Inside Containers](193-align-grid-content-inside-containers.md) | [Next: Name Grid Areas for Page Layouts](195-name-grid-areas-for-page-layouts.md) |
| --- | ---: |
## References

- [Grid line-based placement](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Grid_layout_using_line-based_placement)
