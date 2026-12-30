| [Previous: Define CSS Grid Containers](190-define-css-grid-containers.md) | [Next: Space Grid Tracks with Gaps](192-space-grid-tracks-with-gaps.md) |
| --- | ---: |

# 191 - Create Flexible Grid Tracks

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 190 - Define CSS Grid Containers  
**Core idea:** Grid tracks can use fixed, flexible, minimum, and maximum sizes to adapt to content and available space.

## Use fractional units

~~~css
.dashboard {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: 1rem;
}
~~~

The fr unit distributes leftover space after fixed sizes and gaps are accounted for. Here the second track receives twice the share of the first.

## Repeat a track pattern

~~~css
.card-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
}
~~~

repeat() avoids listing the same track several times. minmax() sets lower and upper track sizes. The zero minimum lets the track shrink below the automatic min-content size.

## Let the column count respond to available width

~~~css
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
    gap: 1rem;
}
~~~

auto-fit and auto-fill can create a responsive number of repeated tracks. auto-fit collapses empty repeated tracks after placement, allowing occupied tracks to expand. auto-fill keeps the empty tracks in the layout calculation.

## Exercises

1. Create a two-column grid with a one-to-two fraction ratio.
2. Repeat four equal tracks.
3. Set a track minimum and maximum with minmax().
4. Compare auto-fit and auto-fill.
5. Use min(100%, 15rem) for a narrow container.
6. Add a long word and inspect overflow.
7. Replace 1fr with minmax(0, 1fr).
8. Create a grid that adapts without a media query.
9. Set one fixed sidebar and one flexible track.
10. Test with different card counts.
11. Inspect track sizes in developer tools.
12. Choose track sizes based on the content they contain.

## Coding challenges

### Challenge 1 - Responsive collection

Build a card grid that fits as many cards as possible while keeping each card near a useful minimum width.

### Challenge 2 - Dashboard columns

Create a fixed navigation rail and flexible main panel. Prevent the main content from forcing the grid wider than its container.

### Challenge 3 - Auto-fit and auto-fill

Build two identical card grids, one with auto-fit and one with auto-fill. Compare the final row when it contains fewer cards.

## Quick review

- fr distributes available space among flexible tracks.
- repeat() repeats a track pattern.
- minmax() sets a track range.
- auto-fit and auto-fill create responsive repeated tracks.

| [Previous: Define CSS Grid Containers](190-define-css-grid-containers.md) | [Next: Space Grid Tracks with Gaps](192-space-grid-tracks-with-gaps.md) |
| --- | ---: |
## References

- [grid-template-columns](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-columns)
