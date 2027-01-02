| [Previous: Adapt Flex Layouts Across Screen Sizes](188-adapt-flex-layouts-across-screen-sizes.md) | [Next: Define CSS Grid Containers](190-define-css-grid-containers.md) |
| --- | ---: |

# 189 - Build Layouts with CSS Grid

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 188 - Adapt Flex Layouts Across Screen Sizes  
**Core idea:** CSS Grid arranges items across rows and columns, making it useful for two-dimensional layouts and aligned card collections.

## Create a two-dimensional layout

~~~css
.dashboard {
    display: grid;
    grid-template-columns: 15rem minmax(0, 1fr);
    grid-template-rows: auto 1fr;
    gap: 1rem;
}
~~~

The first grid dimension describes columns and the second describes rows. Grid items can occupy one or more tracks. Explicit tracks are defined in CSS; implicit tracks are created when content needs additional rows or columns.

## Build a card grid

~~~css
.card-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1rem;
}
~~~

minmax(0, 1fr) gives each track a flexible share and permits it to shrink below its min-content width. The gap creates gutters between tracks.

## Choose Grid or Flexbox

Use Grid when items need to align in both dimensions, such as a dashboard or consistent card grid. Use Flexbox when items flow in one direction and distribute or wrap space. The tools can also be combined within a page.

## Exercises

1. Create a two-column grid with a sidebar and content region.
2. Add three equal card columns.
3. Compare grid-template-columns and grid-template-rows.
4. Add a gap between tracks.
5. Use minmax(0, 1fr) for a flexible column.
6. Add enough items to create an implicit row.
7. Make a grid item span two columns.
8. Compare the layout with a flex row.
9. Test long content in a grid track.
10. Use Grid for a two-dimensional relationship.
11. Keep meaningful source order in HTML.
12. Add borders to inspect track boundaries.

## Coding challenges

### Challenge 1 - Dashboard frame

Create a header, sidebar, main panel, and footer with Grid. Keep the source order useful.

### Challenge 2 - Aligned collection

Build a card collection with equal columns and consistent row and column gaps.

### Challenge 3 - Layout choice board

Show a list suited to Flexbox and a dashboard suited to Grid. Explain what relationship each layout needs.

## Quick review

- Grid supports rows and columns together.
- Explicit tracks are declared; implicit tracks appear as needed.
- minmax(0, 1fr) helps flexible tracks shrink.
- Choose a layout model based on how items relate.

| [Previous: Adapt Flex Layouts Across Screen Sizes](188-adapt-flex-layouts-across-screen-sizes.md) | [Next: Define CSS Grid Containers](190-define-css-grid-containers.md) |
| --- | ---: |
## References

- [CSS Grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
