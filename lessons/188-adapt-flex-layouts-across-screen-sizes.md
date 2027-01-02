| [Previous: Control Flex Item Sizing and Order](187-control-flex-item-sizing-and-order.md) | [Next: Build Layouts with CSS Grid](189-build-layouts-with-css-grid.md) |
| --- | ---: |

# 188 - Adapt Flex Layouts Across Screen Sizes

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 187 - Control Flex Item Sizing and Order  
**Core idea:** Flex wrapping and flexible bases can create responsive arrangements, with media queries available when the content needs a deliberate change of direction.

## Let a row wrap naturally

~~~css
.topic-list {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
}

.topic-list a {
    flex: 1 1 12rem;
}
~~~

The items move to additional lines when there is not enough room. A basis gives each item a preferred size, while grow and shrink help use available space.

## Change direction when useful

~~~css
.account-panel {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

@media (min-width: 44rem) {
    .account-panel {
        flex-direction: row;
        align-items: center;
    }
}
~~~

This starts as a vertical stack and becomes a row when content can fit. Keep the markup order appropriate for both presentations.

## Prevent overflow and awkward last rows

Use min-width: 0 on flexible text columns, max-width: 100% on media, and gap for consistent spacing. Test a final row with fewer items than the others.

## Exercises

1. Build a naturally wrapping row of topic links.
2. Adjust the preferred basis until the row feels balanced.
3. Create a stack that changes to a row at a suitable width.
4. Check content at intermediate widths.
5. Keep the same logical reading order in both layouts.
6. Add min-width: 0 to a long text item.
7. Test a card list with an incomplete last line.
8. Compare wrapping with a media-query column change.
9. Prevent images from exceeding their flex items.
10. Test at 200% zoom.
11. Remove a breakpoint if wrapping solves the need.
12. Choose the layout based on content relationships.

## Coding challenges

### Challenge 1 - Team directory

Create profile cards that wrap naturally while retaining a useful minimum width.

### Challenge 2 - Contact summary

Stack contact details and an action on a narrow view, then place them in a row when space permits.

### Challenge 3 - Responsive navigation

Build a list of navigation links that wraps cleanly without reordering links or hiding essential destinations.

## Quick review

- flex-wrap can handle changing available space naturally.
- Use a media query for a meaningful change in layout direction.
- Preserve a logical order at every width.
- Check intermediate widths and zoom.

| [Previous: Control Flex Item Sizing and Order](187-control-flex-item-sizing-and-order.md) | [Next: Build Layouts with CSS Grid](189-build-layouts-with-css-grid.md) |
| --- | ---: |
## References

- [Flexbox responsive design](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
