| [Previous: Align Elements Across a Page](084-align-elements-across-a-page.md) | [Next: Align Elements Vertically](086-align-elements-vertically.md) |
| --- | ---: |

# 085 - Center Elements Horizontally

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 084 - Align Elements Across a Page  
**Core idea:** Center text, blocks, flex items, and grid items with the property that matches the element's layout context.

---

## Center text inside a box

`text-align: center` centers inline content such as text and links inside a block:

```css
.panel__heading {
    text-align: center;
}
```

The panel itself remains where it is. This property changes the alignment of its inline content.

## Center a block with auto margins

Limit the block's width so there is free space, then distribute that space with automatic inline margins:

```css
.article-card {
    width: min(100%, 38rem);
    margin-inline: auto;
}
```

This centers the block inside its containing block. If it already takes the full available width, there is no extra space for the margins to share.

## Center flex items horizontally

For a row flex container, `justify-content` aligns children along the horizontal main axis:

```css
.action-row {
    display: flex;
    justify-content: center;
    gap: 0.75rem;
}
```

If the flex direction changes to `column`, the main axis becomes vertical. The same `justify-content` property then controls vertical placement instead.

## Center items in a grid column

`justify-items` aligns each grid item within its grid area. `justify-content` aligns the grid tracks within the container when extra space exists:

```css
.card-grid {
    display: grid;
    grid-template-columns: repeat(3, 12rem);
    justify-content: center;
    justify-items: center;
    gap: 1rem;
}
```

Use `minmax(0, 1fr)` or flexible tracks when the columns should fill the available width instead of staying fixed.

## Center a responsive image

To center an image as a block, prevent it from exceeding its parent and use automatic margins:

```css
.article-image {
    display: block;
    width: min(100%, 32rem);
    height: auto;
    margin-inline: auto;
}
```

This preserves the image ratio and centers it when its rendered width is smaller than its parent.

## Practice exercises

1. Center a heading's text with `text-align`.
2. Center a block with `margin-inline: auto` and a maximum width.
3. Explain why a full-width block does not visibly move with auto margins.
4. Center two buttons in a flex row with `justify-content`.
5. Change the flex direction and observe which axis is controlled.
6. Center grid tracks with `justify-content`.
7. Center items inside grid cells with `justify-items`.
8. Center a responsive image with block display and automatic margins.
9. Compare centering an image with centering its parent's text.
10. Use logical auto margins instead of physical left and right margins.
11. Set a fixed-width grid and center its tracks within a wider parent.
12. Create a centered card that shrinks to fit a narrow screen.
13. Check the difference between `justify-items` and `justify-content`.
14. Choose the right method for a centered title, card, button row, and image.
15. Remove a hard-coded left offset from a centered layout.

## Coding challenges

### Challenge 1 - Centered illustration

Create an article illustration that is centered and responsive. Keep it inside the reading column and preserve its aspect ratio.

### Challenge 2 - Action group

Build a centered row of three actions with consistent gaps. Let the items wrap or stack when the available width is small.

### Challenge 3 - Centered card grid

Create a grid of cards with fixed maximum track sizes. Center the grid as a group and center each card's content independently.

## Quick review

- `text-align` centers inline content inside a box.
- Auto inline margins center a width-limited block.
- `justify-content` aligns flex main-axis content or grid tracks.
- `justify-items` aligns grid items inside their cells.
- Use block display and auto margins to center a responsive image.

| [Previous: Align Elements Across a Page](084-align-elements-across-a-page.md) | [Next: Align Elements Vertically](086-align-elements-vertically.md) |
| --- | ---: |
## References

- [CSS centering](https://developer.mozilla.org/en-US/docs/Web/CSS/Layout_cookbook/Center_an_element)
