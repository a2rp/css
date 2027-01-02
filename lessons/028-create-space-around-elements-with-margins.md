| [Previous: Round Element Corners with CSS](027-round-element-corners-with-css.md) | [Next: Understand Collapsing Vertical Margins](029-understand-collapsing-vertical-margins.md) |
| --- | ---: |

# 028 - Create Space Around Elements with Margins

**Course section:** CSS box model  
**Prerequisites:** Chapter 027 - Round Element Corners with CSS  
**Core idea:** Margins create space outside an element's border and separate it from nearby content.

---

## Margin and padding are different

Margin is outside the border. Padding is between the content and the border. Use margin to separate neighboring elements and padding to give content room inside a component.

```css
.card {
    margin: 1.5rem;
    padding: 1rem;
    border: 1px solid #ccd5cf;
}
```

The card has space around it and inside it. The margin is transparent and does not receive the card's background color.

## Set each side

Use the longhand properties when each side needs a specific value:

```css
.article {
    margin-top: 2rem;
    margin-right: 1rem;
    margin-bottom: 3rem;
    margin-left: 1rem;
}
```

The `margin` shorthand uses the same one-to-four value order as padding and border widths: top, right, bottom, left.

```css
.same-all { margin: 1rem; }
.vertical-horizontal { margin: 2rem 1rem; }
.top-horizontal-bottom { margin: 1rem 2rem 3rem; }
.clockwise { margin: 1rem 2rem 3rem 4rem; }
```

With two values, the first sets top and bottom, and the second sets right and left. With three values, the middle value sets both horizontal sides.

## Center a block with auto margins

When a block has a constrained width, auto left and right margins can center it in its containing block:

```css
.reading-column {
    width: min(100% - 2rem, 42rem);
    margin-inline: auto;
}
```

`margin-inline: auto` is a logical property that applies to the inline start and end sides. It is a useful way to center a block without hard-coding physical left and right properties.

## Negative margins and percentages

Negative margins can pull boxes closer or make them overlap. They are valid, but can make layouts harder to understand, so use them only when the relationship is intentional.

```css
.overlap-label {
    margin-top: -0.75rem;
}
```

Percentage margins are based on the inline size of the containing block, even for top and bottom margins. This can surprise beginners. Lengths such as `rem` are often more predictable for vertical rhythm.

## Margin collapse preview

In normal block layout, adjacent vertical margins can collapse into one margin instead of adding together. Horizontal margins do not collapse this way. The next chapter studies when vertical margins collapse and how to reason about the result.

## Practice exercises

1. Add space around a card with `margin`.
2. Add space inside the same card with `padding` and explain the difference.
3. Write four longhand margin properties with different values.
4. Explain how two values map in the margin shorthand.
5. Decode `margin: 1rem 2rem 3rem` into four sides.
6. Set only the bottom margin of a heading.
7. Center a fixed-width block using auto inline margins.
8. Explain why `margin: auto` does not always center an element vertically.
9. Create a negative top margin and describe the overlap it causes.
10. Replace a negative margin used for simple spacing with a clearer layout rule.
11. Use `margin-inline` to set horizontal spacing.
12. Explain what margin area receives from the element background.
13. Compare two adjacent vertical margins and predict whether they add.
14. Identify the top, right, bottom, and left values in a four-value margin.
15. Use a percentage margin and describe its containing-block basis.
16. Set consistent spacing between several article sections.
17. Remove a margin that causes unexpected overflow.
18. Use `margin-block` to set vertical spacing.
19. Explain why vertical rhythm is easier to maintain with a spacing scale.
20. Inspect a card and label its content, padding, border, and margin areas.

## Coding challenges

### Challenge 1 - Reading column

Create a centered article column with a maximum readable width, auto inline margins, and consistent vertical spacing between sections.

### Challenge 2 - Card spacing comparison

Create two cards. Use margin to separate the cards and padding to space text from the borders. Make the two spaces visually distinct.

### Challenge 3 - Margin shorthand board

Build four boxes that demonstrate one-, two-, three-, and four-value margin shorthand. Label the side mapping next to each box.

### Challenge 4 - Intentional overlap

Create a badge that overlaps a card edge using a negative margin. Keep the overlap deliberate and ensure it does not hide nearby content.

### Challenge 5 - Spacing cleanup

Build a short article with inconsistent margins, then replace them with a small consistent spacing scale and logical margin properties.

## Quick review

- Margin is outside the border; padding is inside it.
- The margin shorthand uses top, right, bottom, left order.
- Auto inline margins can center a block with a constrained width.
- Negative and percentage margins are valid but should be used with care.
- Adjacent vertical margins can collapse in normal block layout.

| [Previous: Round Element Corners with CSS](027-round-element-corners-with-css.md) | [Next: Understand Collapsing Vertical Margins](029-understand-collapsing-vertical-margins.md) |
| --- | ---: |
## References

- [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin)
