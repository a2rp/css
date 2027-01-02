| [Previous: Define Flex Containers and Axes](184-define-flex-containers-and-axes.md) | [Next: Align Flex Items Across Axes](186-align-flex-items-across-axes.md) |
| --- | ---: |

# 185 - Distribute Items Along the Flex Main Axis

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 184 - Define Flex Containers and Axes  
**Core idea:** justify-content distributes remaining space among flex items along the main axis.

## Compare common distribution values

~~~css
.toolbar {
    display: flex;
    justify-content: flex-start;
    gap: 1rem;
}
~~~

Common values include flex-start, flex-end, center, space-between, space-around, and space-evenly. In newer code, start and end can express logical direction. The main axis depends on flex-direction.

~~~css
.toolbar--center {
    justify-content: center;
}

.toolbar--spread {
    justify-content: space-between;
}

.toolbar--even {
    justify-content: space-evenly;
}
~~~

If the items already fill the available space, there may be no extra room to distribute. Use gap for a consistent minimum separation and justify-content for remaining space.

## Avoid pushing items apart accidentally

A wide space-between layout can place two items at opposite edges. On a smaller screen, they may wrap or become crowded. Set a gap and consider a wrapping strategy.

~~~css
.toolbar {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    gap: 0.75rem 1.25rem;
}
~~~

## Exercises

1. Center items along a row's main axis.
2. Compare space-between and space-evenly.
3. Change flex-direction and notice how the axis changes.
4. Add a gap to a distributed row.
5. Add an item and observe space-between.
6. Let items wrap at a narrow width.
7. Center one item in a container.
8. Use start or end for logical direction.
9. Inspect the effect when items consume all available width.
10. Align a toolbar title and action.
11. Check the visual order against the HTML.
12. Choose a value based on the intended spatial relationship.

## Coding challenges

### Challenge 1 - Header toolbar

Place a brand at one side and actions at the other, with a useful wrap on narrow screens.

### Challenge 2 - Centered navigation

Create centered navigation links with a consistent gap. Ensure long labels wrap or scroll in a deliberate way.

### Challenge 3 - Distribution comparison

Show the same items with start, center, space-between, and space-evenly. Annotate where the free space goes.

## Quick review

- justify-content works along the main axis.
- The main axis follows flex-direction.
- Gap provides baseline spacing between items.
- Distribution values arrange remaining space.

| [Previous: Define Flex Containers and Axes](184-define-flex-containers-and-axes.md) | [Next: Align Flex Items Across Axes](186-align-flex-items-across-axes.md) |
| --- | ---: |
## References

- [justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content)
