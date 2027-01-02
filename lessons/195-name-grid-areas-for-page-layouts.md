| [Previous: Place Items Across Grid Lines](194-place-items-across-grid-lines.md) | [Next: Align Individual Grid Items](196-align-individual-grid-items.md) |
| --- | ---: |

# 195 - Name Grid Areas for Page Layouts

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 194 - Place Items Across Grid Lines  
**Core idea:** Named grid areas describe the regions of a page layout directly in CSS and can be rearranged at different viewport sizes.

## Name the layout regions

~~~css
.page-layout {
    display: grid;
    grid-template-columns: 15rem minmax(0, 1fr);
    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
    gap: 1rem;
}

.site-header { grid-area: header; }
.site-sidebar { grid-area: sidebar; }
.site-main { grid-area: main; }
.site-footer { grid-area: footer; }
~~~

Each quoted row in grid-template-areas describes a grid row. Repeating a name makes an area span several cells. Use a period for an intentionally empty cell. Each row must describe the same number of columns.

## Rearrange areas responsively

~~~css
.page-layout {
    grid-template-columns: minmax(0, 1fr);
    grid-template-areas:
        "header"
        "main"
        "sidebar"
        "footer";
}

@media (min-width: 52rem) {
    .page-layout {
        grid-template-columns: 15rem minmax(0, 1fr);
        grid-template-areas:
            "header header"
            "sidebar main"
            "footer footer";
    }
}
~~~

Keep the HTML source order sensible. A visual rearrangement does not change the reading order for assistive technology.

## Exercises

1. Name header, main, and footer areas.
2. Add a sidebar that spans several rows.
3. Create an empty grid cell with a period.
4. Make every template row contain the same number of cells.
5. Rearrange a layout at a breakpoint.
6. Compare named areas with line-number placement.
7. Keep source order meaningful.
8. Inspect visual and keyboard order.
9. Add a second sidebar.
10. Make the main track shrink with minmax(0, 1fr).
11. Test a narrow view.
12. Fix an invalid template caused by mismatched row lengths.

## Coding challenges

### Challenge 1 - Documentation layout

Create a header, navigation, article, related-links region, and footer using named areas.

### Challenge 2 - Responsive dashboard

Arrange dashboard regions in one column on a small screen and a sidebar plus main panel on a wide screen.

### Challenge 3 - Area diagram

Write a grid-template-areas declaration from a hand-drawn layout diagram and verify that every row has the correct number of cells.

## Quick review

- grid-template-areas names rectangular grid regions.
- Repeat an area name to make it span multiple cells.
- Use a period to leave a cell empty.
- Visual rearrangement does not alter source reading order.

| [Previous: Place Items Across Grid Lines](194-place-items-across-grid-lines.md) | [Next: Align Individual Grid Items](196-align-individual-grid-items.md) |
| --- | ---: |
## References

- [Grid template areas](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Grid_template_areas)
