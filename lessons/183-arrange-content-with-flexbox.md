| [Previous: Build Layout Variations with Media Queries](182-build-layout-variations-with-media-queries.md) | [Next: Define Flex Containers and Axes](184-define-flex-containers-and-axes.md) |
| --- | ---: |

# 183 - Arrange Content with Flexbox

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 182 - Build Layout Variations with Media Queries  
**Core idea:** Flexbox lays out items in one primary direction and distributes available space along a main axis and a cross axis.

## Create a flex container

~~~css
.toolbar {
    display: flex;
    gap: 1rem;
}
~~~

The direct children of the flex container become flex items. In the default row direction, the main axis runs horizontally and the cross axis runs vertically. If the direction changes to column, those axes change too.

## Compare Flexbox and Grid

Flexbox is useful when a group of items follows one direction and can share or wrap space. Grid is useful when a layout needs rows and columns to work together. A navigation row, button group, or card row often fits Flexbox. A page with a header, sidebar, and content area may be clearer with Grid.

## Center a simple row

~~~css
.toolbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
}
~~~

The direct children are arranged in a row by default. Use align-items for cross-axis alignment and justify-content for main-axis distribution.

## Exercises

1. Turn a navigation list into a flex container.
2. Add a gap between the links.
3. Align an icon and label in one control.
4. Change the direction to column and identify the new axes.
5. Center items vertically in a row.
6. Distribute items across the main axis.
7. Compare a flex row with an inline-block layout.
8. Decide whether a given layout is one-dimensional or two-dimensional.
9. Inspect which elements are direct flex items.
10. Add a border to the container to see its size.
11. Test long item labels.
12. Make the toolbar fit a narrow viewport.

## Coding challenges

### Challenge 1 - Compact toolbar

Build a toolbar with a title, search control, and action. Align them on a wide screen and allow a useful wrap on a narrow one.

### Challenge 2 - Icon and label

Create a button with an icon and text, using Flexbox to align them with a consistent gap.

### Challenge 3 - Choose a layout tool

Build a layout once with Flexbox and once with Grid. Explain which model better describes the relationship between its items.

## Quick review

- Flexbox arranges direct children along a main axis.
- The cross axis is perpendicular to the main axis.
- Flexbox is suited to one-direction layouts.
- Choose Grid when both rows and columns need coordinated control.

| [Previous: Build Layout Variations with Media Queries](182-build-layout-variations-with-media-queries.md) | [Next: Define Flex Containers and Axes](184-define-flex-containers-and-axes.md) |
| --- | ---: |
## References

- [Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
