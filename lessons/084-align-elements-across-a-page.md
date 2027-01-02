| [Previous: Place Elements Side by Side with Inline-Block](083-place-elements-side-by-side-with-inline-block.md) | [Next: Center Elements Horizontally](085-center-elements-horizontally.md) |
| --- | ---: |

# 084 - Align Elements Across a Page

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 083 - Place Elements Side by Side with Inline-Block  
**Core idea:** Choose an alignment property based on whether you are aligning text, a block, flex or grid items, or inline-level boxes.

---

## Match the alignment property to the job

Different CSS properties align different things. Use the layout system that owns the items you want to align:

| Goal | Common property | Applies to |
| --- | --- | --- |
| Align text inside a box | `text-align` | Inline content inside a block |
| Center a width-limited block | `margin-inline: auto` | A block with available space around it |
| Align items along a flex row | `justify-content` | Flex container children |
| Align items across the flex row | `align-items` | Flex container children |
| Align a grid item in both axes | `place-items` | Grid container children |

Do not start by adding random margins. First identify the element or content that should move and the layout context it belongs to.

## Align text inside a block

`text-align` controls inline content such as text and inline links inside the element:

```css
.article-heading {
    text-align: center;
}
```

This centers the heading text within its box. It does not center the heading box itself.

## Center a block with automatic margins

Give a block a constrained width and let its inline margins share the available space:

```css
.article-body {
    width: 100%;
    max-width: 42rem;
    margin-inline: auto;
}
```

This is a simple way to center a content column while letting it shrink to fit narrower parents.

## Align flex items

Flexbox uses `justify-content` along the main axis and `align-items` across the cross axis:

```css
.toolbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
}
```

The axes change when `flex-direction` changes. With a column direction, the main axis is vertical and the cross axis is horizontal.

## Align grid items

Grid can align individual items or all items within their grid areas:

```css
.dashboard {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    place-items: start stretch;
    gap: 1rem;
}
```

`place-items` combines block-axis and inline-axis alignment. Use `align-items` and `justify-items` separately when you need to set them independently.

## Use `vertical-align` for inline-level content

`vertical-align` applies to inline, inline-block, and table-cell boxes. It does not vertically center a regular block in its parent:

```css
.status-icon {
    display: inline-block;
    vertical-align: middle;
}
```

Use flexbox or grid for general two-axis alignment of block elements.

## Practice exercises

1. Center a heading's text with `text-align`.
2. Center a width-limited content column with auto margins.
3. Explain the difference between centering a box and centering its text.
4. Align a toolbar with flexbox `justify-content`.
5. Align toolbar items on the cross axis with `align-items`.
6. Change `flex-direction` and note how the axes change.
7. Center grid items with `place-items`.
8. Set grid row and column alignment independently.
9. Align an inline icon with `vertical-align`.
10. Explain why `vertical-align` does not center an ordinary block.
11. Create the same alignment with flexbox and grid.
12. Use logical auto margins to center a content column.
13. Identify the layout context for five alignment examples.
14. Remove unnecessary fixed margins from a misaligned component.
15. Choose a property for text, block, flex, grid, and inline alignment.

## Coding challenges

### Challenge 1 - Article header

Create an article title centered within a left-aligned reading column. Use one property for text alignment and another for the column's position.

### Challenge 2 - Toolbar alignment

Build a toolbar with a logo, navigation links, and one action. Align items vertically and distribute space along the main axis.

### Challenge 3 - Alignment gallery

Build a page showing text alignment, auto-margin centering, flex alignment, grid alignment, and inline `vertical-align`. Label the purpose of each method.

## Quick review

- `text-align` aligns inline content, not the containing block.
- Auto margins can center a width-limited block.
- Flexbox alignment properties depend on the main and cross axes.
- Grid can align items within their grid areas.
- `vertical-align` is for inline-level and table-cell alignment, not general block centering.

| [Previous: Place Elements Side by Side with Inline-Block](083-place-elements-side-by-side-with-inline-block.md) | [Next: Center Elements Horizontally](085-center-elements-horizontally.md) |
| --- | ---: |
## References

- [CSS box alignment](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_alignment)
