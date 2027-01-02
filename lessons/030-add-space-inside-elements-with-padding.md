| [Previous: Understand Collapsing Vertical Margins](029-understand-collapsing-vertical-margins.md) | [Next: Include Padding in the Declared Box Size](031-include-padding-in-the-declared-box-size.md) |
| --- | ---: |

# 030 - Add Space Inside Elements with Padding

**Course section:** CSS box model  
**Prerequisites:** Chapter 028 - Create Space Around Elements with Margins  
**Core idea:** Padding adds space between an element's content and its border.

---

## Padding inside the border

Padding creates breathing room inside a box. The element's background is painted behind its content and padding. Margin sits outside the border and separates neighboring boxes.

```css
.message {
    padding: 1rem;
    border: 1px solid #9aaba1;
    background-color: #f1f5f2;
}
```

The text moves away from the border as padding increases. Padding values cannot be negative.

## Set each side

Use longhands when the sides need different amounts:

```css
.card {
    padding-top: 1.5rem;
    padding-right: 1rem;
    padding-bottom: 2rem;
    padding-left: 1rem;
}
```

The shorthand accepts one to four values in top, right, bottom, left order:

```css
.all-sides { padding: 1rem; }
.vertical-horizontal { padding: 1.5rem 1rem; }
.top-horizontal-bottom { padding: 1rem 2rem 3rem; }
.four-sides { padding: 1rem 1.5rem 2rem 2.5rem; }
```

Two values set top and bottom, then left and right. Three values set top, horizontal sides, and bottom. Four values go clockwise from top.

## Logical padding

Logical properties describe the start and end of the text flow:

```css
.notice {
    padding-block: 1rem;
    padding-inline: 1.25rem;
}
```

`padding-block` sets the before and after sides, and `padding-inline` sets the start and end sides. Logical properties adapt to writing direction and are useful for multilingual layouts.

## Padding affects size

With the default `content-box` sizing, padding adds to a declared width and height. For example, a `width: 200px` box with 20px padding on each horizontal side becomes 240px wide before borders are counted. Chapter 031 explores `box-sizing` and how to control the total dimensions.

## Practice exercises

1. Add 16px of padding to a callout.
2. Explain how padding differs from margin.
3. Write four different values using the padding shorthand.
4. Decode `padding: 1rem 2rem` into its four sides.
5. Set more top padding than bottom padding on a card.
6. Use `padding-inline` for horizontal breathing room.
7. Use `padding-block` for vertical breathing room.
8. Create a button with enough padding for a comfortable hit area.
9. Explain why negative padding is invalid.
10. Calculate a content-box width with horizontal padding added.
11. Add a background and border to show the padding area.
12. Replace four equal longhands with one shorthand.
13. Write a three-value padding declaration and identify each side.
14. Give a form field equal padding on all sides.
15. Compare `padding-left` with `padding-inline-start` in a right-to-left context.
16. Add padding to a heading and observe its background area.
17. Separate cards using margin while keeping their text inset with padding.
18. Identify whether padding or margin should create space inside a button.
19. Use a consistent spacing unit for several components.
20. Label the content, padding, border, and margin areas of a sample card.

## Coding challenges

### Challenge 1 - Comfortable button

Create a button with readable text, adequate padding on both axes, and a visible border. Ensure the label does not touch the button edge.

### Challenge 2 - Card spacing diagram

Build a card with text, padding, border, and margin. Use distinct background colors temporarily to identify the content and padding regions.

### Challenge 3 - Responsive notice

Create a notice panel with logical padding properties. Check it at a narrow width and in a right-to-left direction.

### Challenge 4 - Padding shorthand practice

Make four panels using one, two, three, and four padding values. Label how each declaration maps to the sides.

### Challenge 5 - Box width calculation

Build a fixed-width content-box panel with padding and a border. Calculate its rendered width, then repeat after setting `box-sizing: border-box`.

## Quick review

- Padding is inside the border and creates room around content.
- Padding cannot be negative.
- One to four shorthand values map clockwise from top.
- Padding contributes to declared dimensions under `content-box` sizing.
- Logical padding properties adapt to writing direction.

| [Previous: Understand Collapsing Vertical Margins](029-understand-collapsing-vertical-margins.md) | [Next: Include Padding in the Declared Box Size](031-include-padding-in-the-declared-box-size.md) |
| --- | ---: |
## References

- [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding)
