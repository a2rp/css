| [Previous: Center Elements Horizontally](085-center-elements-horizontally.md) | [Next: All chapters](../) |
| --- | ---: |

# 086 - Align Elements Vertically

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 085 - Center Elements Horizontally  
**Core idea:** Use flexbox or grid to align block children vertically, and reserve `vertical-align` for inline-level boxes and table cells.

---

## Align flex items on the cross axis

In a row flex container, `align-items` controls the vertical cross axis:

```css
.toolbar {
    display: flex;
    align-items: center;
    gap: 0.75rem;
}
```

In a column flex container, the cross axis is horizontal. Flexbox axes depend on `flex-direction` and writing mode.

## Align one flex item differently

Use `align-self` when one child needs an alignment different from the other items:

```css
.toolbar__help {
    align-self: flex-start;
}
```

Values such as `flex-start`, `center`, `flex-end`, and `stretch` control how the item sits across the cross axis.

## Align grid items vertically

Grid uses `align-items` for the block axis and `justify-items` for the inline axis. `place-items` sets both:

```css
.feature-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    align-items: center;
    gap: 1rem;
}
```

Use `align-self` on one grid item when it needs its own vertical alignment.

## Center a block in a taller area

A grid container can center a child in both directions when it has extra space:

```css
.welcome-panel {
    display: grid;
    min-height: 18rem;
    place-items: center;
    padding: 1.5rem;
}
```

Flexbox can do the same with `align-items` and `justify-content`. Ensure the parent has a height or minimum height; otherwise there may be no extra vertical space to distribute.

## Use `vertical-align` for inline content

`vertical-align` aligns inline or inline-block boxes with the surrounding line, and it can align content in a table cell. It does not vertically center a normal block element inside its parent:

```css
.inline-icon {
    display: inline-block;
    vertical-align: middle;
}

.table-cell {
    vertical-align: middle;
}
```

Values such as `baseline`, `middle`, `top`, `bottom`, `sub`, and `super` align against the line box or baseline. Test icon alignment with the actual font and line height.

## Practice exercises

1. Center items vertically in a row flex container with `align-items`.
2. Change the flex direction and observe which axis `align-items` affects.
3. Use `align-self` to move one flex child to the start.
4. Align grid items vertically with `align-items`.
5. Use `place-items` to center a grid child in both directions.
6. Give the parent a minimum height and observe vertical centering.
7. Remove the parent's height and explain why the visual centering changes.
8. Align an inline icon with `vertical-align: middle`.
9. Compare `baseline`, `middle`, `top`, and `bottom` on an inline image.
10. Use `vertical-align` in a table cell.
11. Explain why `vertical-align` does not center a block element in a parent.
12. Center a status icon and label in a flex row.
13. Compare grid and flexbox for a centered empty state.
14. Check vertical alignment when a sibling wraps to two lines.
15. Choose between `align-items`, `align-self`, and `vertical-align` for five examples.

## Coding challenges

### Challenge 1 - Centered welcome panel

Create a welcome panel with an icon, heading, description, and link. Center the group vertically and horizontally inside a panel with a minimum height.

### Challenge 2 - Toolbar alignment

Build a toolbar with a logo, title, and action control. Align all items vertically, then use `align-self` to position a small secondary label differently.

### Challenge 3 - Inline icon baseline

Create a paragraph with several inline icons beside text. Compare `vertical-align` values and choose the one that best matches the text baseline.

## Quick review

- `align-items` aligns flex or grid children across the relevant axis.
- Flexbox axes depend on its direction.
- `align-self` overrides alignment for one item.
- Use grid or flexbox for vertical block alignment and centering.
- `vertical-align` aligns inline-level boxes and table cell content, not ordinary blocks.

| [Previous: Center Elements Horizontally](085-center-elements-horizontally.md) | [Next: All chapters](../) |
| --- | ---: |
## References

- [CSS box alignment](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_alignment)
