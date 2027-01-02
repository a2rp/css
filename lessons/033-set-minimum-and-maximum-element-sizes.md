| [Previous: Set Element Width and Height](032-set-element-width-and-height.md) | [Next: Understand the CSS Box Model](034-understand-the-css-box-model.md) |
| --- | ---: |

# 033 - Set Minimum and Maximum Element Sizes

**Course section:** CSS box model  
**Prerequisites:** Chapter 032 - Set Element Width and Height  
**Core idea:** Minimum and maximum size properties place lower or upper limits on an element's dimensions while allowing it to adapt between them.

---

## Keep a layout flexible within limits

`min-width` and `max-width` constrain the used width. The browser can size the element within those bounds based on its declared width and available space.

```css
.reading-column {
    width: 100%;
    max-width: 44rem;
    margin-inline: auto;
}
```

The column can shrink to fit its containing block, but stops growing after 44rem. This pattern is useful for readable content areas.

## Set a minimum width

`min-width` prevents an element from becoming narrower than a chosen value:

```css
.data-panel {
    min-width: 18rem;
}
```

A minimum width can preserve a useful component size, but it may cause horizontal overflow on smaller screens. Check whether wrapping, scrolling, or a different layout is more suitable before setting a hard minimum.

## Bound a height

`min-height` and `max-height` put similar limits on height:

```css
.intro-panel {
    min-height: 18rem;
}

.scrolling-log {
    max-height: 20rem;
    overflow: auto;
}
```

Minimum height can make a panel visually substantial while allowing more content to expand it. A maximum height can constrain a scrollable region, but content must remain accessible and discoverable.

## Useful responsive image sizing

```css
img {
    display: block;
    max-width: 100%;
    height: auto;
}
```

The image can shrink to fit its container and keeps its aspect ratio. `max-width: 100%` alone does not enlarge a small image beyond its intrinsic size.

## Which constraint wins?

If width, min-width, and max-width conflict, the minimum and maximum constraints can override the declared width to keep the used size within the allowed range. Avoid contradictory combinations. Test how a component responds at the narrowest and widest expected container sizes.

## Practice exercises

1. Give an article a maximum width and center it.
2. Make an image shrink to its container while preserving its ratio.
3. Set a minimum height for a welcome panel.
4. Add a maximum height and scrolling to a log panel.
5. Explain how `max-width: 100%` differs from `width: 100%` on an image.
6. Create a minimum width and test whether it overflows a narrow screen.
7. Set both `width` and `max-width` for a fluid card.
8. Predict what happens when the declared width is larger than max-width.
9. Explain how min-width can override a smaller width.
10. Keep an article between a practical minimum and maximum width.
11. Add a `min-height` to a card and then add more text.
12. Choose whether a long table should wrap, scroll, or force a minimum width.
13. Make a responsive image fit its parent.
14. Explain why a max-height can hide content if overflow is not handled.
15. Create a panel with `max-height` and `overflow: auto`.
16. Compare min-width with max-width at two viewport sizes.
17. Correct a layout that overflows because every child has a large fixed min-width.
18. Use a maximum content width so lines do not span the full desktop screen.
19. Identify contradictory width constraints in a sample rule.
20. Inspect a component at narrow, medium, and wide widths and record which constraint applies.

## Coding challenges

### Challenge 1 - Reading layout

Build a fluid article column that uses the full available mobile width but stops growing at a readable maximum width on desktop.

### Challenge 2 - Responsive image gallery

Create a gallery with images that never exceed their cards and preserve their aspect ratios. Test the layout at narrow and wide widths.

### Challenge 3 - Bounded activity panel

Create a panel with a minimum height for short content and a maximum height with scrolling for long content. Ensure all content remains reachable.

### Challenge 4 - Minimum width investigation

Create a card with a minimum width that causes overflow in a narrow container. Revise the layout so the card can adapt or the content can scroll intentionally.

### Challenge 5 - Sizing constraint board

Build four panels demonstrating min-width, max-width, min-height, and max-height. Label the rule and explain how content or container size affects each one.

## Quick review

- Minimum sizes prevent an element from shrinking below a chosen limit.
- Maximum sizes prevent it from growing beyond a chosen limit.
- `max-width: 100%` helps images fit their containers without enlarging small images.
- Height constraints need an intentional overflow strategy when content may exceed them.
- Test constraints at the smallest and largest expected layouts.

| [Previous: Set Element Width and Height](032-set-element-width-and-height.md) | [Next: Understand the CSS Box Model](034-understand-the-css-box-model.md) |
| --- | ---: |
## References

- [min-width and max-width](https://developer.mozilla.org/en-US/docs/Web/CSS/min-width)
