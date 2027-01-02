| [Previous: Name Grid Areas for Page Layouts](195-name-grid-areas-for-page-layouts.md) | [Next: Control Grid Placement and Order](197-control-grid-placement-and-order.md) |
| --- | ---: |

# 196 - Align Individual Grid Items

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 195 - Name Grid Areas for Page Layouts  
**Core idea:** Self-alignment properties position one grid item inside its assigned area without changing the position of other items.

## Align an item on both axes

~~~css
.tile--featured {
    justify-self: center;
    align-self: center;
}
~~~

justify-self aligns an item on the inline axis. align-self aligns it on the block axis. Common values include start, end, center, and stretch. The default behavior generally stretches the item when its size allows.

## Use the place-self shorthand

~~~css
.badge {
    place-self: start end;
}
~~~

place-self sets align-self first and justify-self second. One value applies to both axes.

## Distinguish item alignment from content alignment

Self-alignment moves an item within its grid area. It does not align the contents inside that item. Use Flexbox or Grid on the item itself when its children also need alignment.

~~~css
.tile--featured {
    display: grid;
    place-items: center;
}
~~~

## Exercises

1. Center one item within a grid area.
2. Align one item to the end of its area.
3. Use place-self with one value.
4. Use two values and identify their order.
5. Compare self-alignment with justify-items.
6. Compare item alignment with justify-content.
7. Give the item a fixed size to make alignment visible.
8. Add Grid to the item to align its children.
9. Reset the item to stretch.
10. Check how intrinsic image size affects alignment.
11. Use logical start and end values.
12. Explain the difference between moving a card and its content.

## Coding challenges

### Challenge 1 - Featured badge

Place a badge in the top-right corner of a card's grid area with self-alignment.

### Challenge 2 - Centered icon tile

Center an icon tile within a larger grid cell, then center its own icon.

### Challenge 3 - Alignment gallery

Show start, center, end, and stretch for individual items. Keep the cell size constant.

## Quick review

- justify-self and align-self affect one item.
- place-self combines both self-alignment axes.
- These properties position the item inside its grid area.
- Use a layout on the item to align its children.

| [Previous: Name Grid Areas for Page Layouts](195-name-grid-areas-for-page-layouts.md) | [Next: Control Grid Placement and Order](197-control-grid-placement-and-order.md) |
| --- | ---: |
## References

- [Aligning items in CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Box_alignment_in_grid_layout)
