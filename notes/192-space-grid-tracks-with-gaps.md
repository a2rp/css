| [Previous: Create Flexible Grid Tracks](191-create-flexible-grid-tracks.md) | [Next: Align Grid Content Inside Containers](193-align-grid-content-inside-containers.md) |
| --- | ---: |

# 192 - Space Grid Tracks with Gaps

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 191 - Create Flexible Grid Tracks  
**Core idea:** Grid gaps create consistent gutters between rows and columns without adding space around the outside edges of the grid.

## Set one gap or separate gaps

~~~css
.card-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1.25rem;
}
~~~

The gap shorthand sets row and column gaps to the same value. Two values set row-gap first and column-gap second.

~~~css
.card-grid {
    row-gap: 1.5rem;
    column-gap: 1rem;
}
~~~

A gap exists between tracks, not before the first or after the last track. Use container padding when the layout needs space around its outside edge.

## Use logical spacing deliberately

Gap works with both Grid and Flexbox. It does not collapse like vertical margins can. This makes it useful for consistent spacing in a grid or a wrapping row.

~~~css
.toolbar {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem 1rem;
}
~~~

## Exercises

1. Add one gap to a grid.
2. Set row and column gaps separately.
3. Compare gap with child margins.
4. Add padding around the whole grid.
5. Use gap in a wrapping Flexbox row.
6. Test a very narrow container.
7. Use a custom property for spacing.
8. Compare a large and small gap.
9. Inspect gaps in the Grid overlay.
10. Add a final incomplete row.
11. Keep gap distinct from track sizing.
12. Check the layout at different zoom levels.

## Coding challenges

### Challenge 1 - Gallery spacing

Create a responsive gallery with equal row and column gaps and a separate outer page gutter.

### Challenge 2 - Responsive toolbar

Build a wrapping toolbar where buttons keep a consistent gap when they move to a new line.

### Challenge 3 - Spacing scale

Define three gap tokens and apply them to a compact list, card grid, and page sections.

## Quick review

- gap sets space between tracks or flex items.
- One value sets both directions; two values set row then column.
- Gaps do not add space around the outside of the grid.
- Use container padding for outer spacing.

| [Previous: Create Flexible Grid Tracks](191-create-flexible-grid-tracks.md) | [Next: Align Grid Content Inside Containers](193-align-grid-content-inside-containers.md) |
| --- | ---: |
## References

- [gap](https://developer.mozilla.org/en-US/docs/Web/CSS/gap)
