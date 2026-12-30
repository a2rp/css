| [Previous: Set a Comfortable Content Width](071-set-a-comfortable-content-width.md) | [Next: Place Elements with Positioning](073-place-elements-with-positioning.md) |
| --- | ---: |

# 072 - Center a Content Panel

**Course section:** CSS tables and display  
**Prerequisites:** Chapter 071 - Set a Comfortable Content Width  
**Core idea:** Center a panel horizontally with auto margins, align its contents with layout tools, and avoid fixed offsets for ordinary page layout.

---

## Center a block horizontally

Give a block a width limit, let it shrink on narrow screens, and use automatic inline margins:

```css
.notice-card {
    width: min(100%, 36rem);
    margin-inline: auto;
    padding: 1.5rem;
    border: 1px solid #c5d1dc;
    border-radius: 0.75rem;
}
```

The width limit ensures there is extra space on wide screens for the auto margins to distribute. The `min()` function keeps the card inside its container on smaller screens.

## Center content with flexbox

Flexbox can align one or more child elements along and across its axes:

```css
.panel-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
    text-align: center;
}
```

`align-items` centers children across the cross axis. `text-align` centers the lines of text inside their boxes. These properties solve different alignment tasks.

## Center a group with grid

For a simple content area where both axes should align, grid can use `place-items`:

```css
.empty-state {
    display: grid;
    min-height: 16rem;
    place-items: center;
    padding: 1.5rem;
    text-align: center;
}
```

`place-items` sets both block and inline alignment for grid items. Ensure the container has enough size for centering to be visible.

## Center a panel in the viewport

Use a layout container for a full-page centered panel instead of nudging the panel with arbitrary offsets:

```css
.page-shell {
    display: grid;
    min-height: 100vh;
    min-height: 100dvh;
    place-items: center;
    padding: 1.25rem;
}
```

The `100dvh` value follows the dynamic viewport height on supporting browsers. Keeping the panel in normal layout lets it move naturally when its content grows.

## Avoid vertical centering traps

`margin-block: auto` may center a block inside a flex container when there is available space, but it does not center a normal block vertically by itself. For vertical centering, make the parent a flex or grid container and give it a meaningful height or minimum height.

## Practice exercises

1. Give a card `max-width` and `margin-inline: auto`.
2. Resize the viewport and verify the card stays inside its parent.
3. Center text inside a card with `text-align`.
4. Center children along a flex cross axis with `align-items`.
5. Create an empty state centered with grid `place-items`.
6. Explain the difference between centering text and centering an element.
7. Center a panel inside a page shell with grid.
8. Give the page shell a minimum viewport height.
9. Let the panel grow when its text wraps.
10. Add padding around a centered card at small widths.
11. Compare `margin-inline: auto` with `text-align: center`.
12. Try centering a panel vertically without a parent height and explain the result.
13. Use `width: min(100%, 36rem)` on a panel.
14. Create a two-column card body and center only its action row.
15. Remove arbitrary `top` and `left` values from an ordinary centered layout.

## Coding challenges

### Challenge 1 - Centered field note

Build a centered card that introduces a short field note. Limit its width, center it horizontally, and keep its text readable on phone and desktop widths.

### Challenge 2 - Empty state panel

Create a full-height empty state with an icon, heading, description, and link button. Center the group with grid and let the page scroll if the content needs more height.

### Challenge 3 - Alignment toolbox

Create three versions of one card: centered with auto margins, centered with flexbox, and centered with grid. Label which part each technique aligns.

## Quick review

- Auto inline margins center a block when its width is limited.
- `text-align` aligns text inside a box, not the box itself.
- Flexbox and grid can center child elements across one or both axes.
- Give a container enough available space for vertical centering to take effect.
- Prefer normal layout for page content instead of arbitrary positional offsets.

| [Previous: Set a Comfortable Content Width](071-set-a-comfortable-content-width.md) | [Next: Place Elements with Positioning](073-place-elements-with-positioning.md) |
| --- | ---: |
## References

- [Margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin)
