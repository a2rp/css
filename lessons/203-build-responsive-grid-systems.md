| [Previous: Set the Responsive Viewport](202-set-the-responsive-viewport.md) | [Next: Choose Breakpoints from Content](204-choose-breakpoints-from-content.md) |
| --- | ---: |

# 203 - Build Responsive Grid Systems

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 202 - Set the Responsive Viewport  
**Core idea:** Responsive Grid layouts can adapt through intrinsic track sizing, explicit breakpoint changes, or a combination of both.

## Let Grid choose a useful column count

~~~css
.resource-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 17rem), 1fr));
    gap: 1rem;
}
~~~

The browser creates as many columns as fit while keeping each track near the preferred minimum. The min() value allows one column to shrink to the container width.

## Use a breakpoint for a deliberate layout change

~~~css
.page-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 1.5rem;
}

@media (min-width: 56rem) {
    .page-grid {
        grid-template-columns: minmax(0, 2fr) minmax(15rem, 1fr);
        gap: 2rem;
    }
}
~~~

Intrinsic sizing works well for repeated cards. A breakpoint can introduce a sidebar, navigation region, or other structural change that depends on more than the number of columns.

## Prevent track overflow

Use minmax(0, 1fr) for flexible tracks, min-width: 0 for difficult grid children, and max-width: 100% for media. Avoid fixed widths that exceed the available space.

## Exercises

1. Build an auto-fit card grid.
2. Adjust the preferred card minimum.
3. Add a sidebar at a content-driven breakpoint.
4. Use minmax(0, 1fr) in a main track.
5. Add min-width: 0 to a long text item.
6. Test with different numbers of cards.
7. Compare auto-fit with an explicit three-column query.
8. Check an incomplete final row.
9. Keep outer page gutters separate from track gaps.
10. Test at intermediate viewport widths.
11. Avoid horizontal overflow.
12. Choose which parts should adapt intrinsically and which need a breakpoint.

## Coding challenges

### Challenge 1 - Resource cards

Create a card grid that automatically changes its column count while preserving a useful minimum card width.

### Challenge 2 - Reading page

Build a single-column reading layout that gains a related-links sidebar when the text measure remains comfortable.

### Challenge 3 - Responsive layout plan

Sketch three viewport sizes and label the track count and layout relationships at each size before writing CSS.

## Quick review

- Auto-fit and minmax can create fluid responsive grids.
- Breakpoints are useful for structural changes.
- Flexible tracks should not be forced wider by content.
- Test intermediate widths and incomplete rows.

| [Previous: Set the Responsive Viewport](202-set-the-responsive-viewport.md) | [Next: Choose Breakpoints from Content](204-choose-breakpoints-from-content.md) |
| --- | ---: |
## References

- [CSS Grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
