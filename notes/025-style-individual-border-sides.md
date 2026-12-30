| [Previous: Set Border Colors with CSS](024-set-border-colors-with-css.md) | [Next: Combine Border Settings with Shorthand](026-combine-border-settings-with-shorthand.md) |
| --- | ---: |

# 025 - Style Individual Border Sides

**Course section:** CSS borders  
**Prerequisites:** Chapters 022 to 024 - Border style, width, and color  
**Core idea:** CSS can style the top, right, bottom, and left borders independently.

---

## The four sides

Each border side has its own style, width, and color properties:

```css
.note {
    border-left-style: solid;
    border-left-width: 4px;
    border-left-color: #42634f;
}
```

This is useful for a quote, warning, or selected item that needs one emphasized edge without a full outline.

## Use the side shorthand

Each side also has a combined shorthand:

```css
.notice {
    border-left: 4px solid #42634f;
}
```

The side shorthand sets its width, style, and color together. It is easier to read when all three values belong to the same side.

```css
.top-rule { border-top: 2px dashed #87968e; }
.right-marker { border-right: 0.25rem solid #bd7958; }
.bottom-divider { border-bottom: 1px solid #c9cec7; }
.left-accent { border-left: 5px solid #28624d; }
```

## Different values on selected sides

You can combine side shorthands with general border properties. Keep the order clear because later declarations can override earlier ones:

```css
.selected-card {
    border: 1px solid #c9cec7;
    border-left: 4px solid #28624d;
}
```

The first declaration sets all sides. The second replaces only the left side's width, style, and color. Reverse the declarations and the general border would overwrite the left accent.

## Logical sides for writing direction

Properties such as `border-inline-start` and `border-block-end` describe a side according to the writing direction rather than physical left or right. For an interface that supports right-to-left languages, logical properties can keep an accent at the start of the text flow. This lesson mainly practices physical sides; logical properties are useful when page direction can change.

```css
.direction-aware-note {
    border-inline-start: 4px solid #28624d;
}
```

## Practice exercises

1. Add a 2px solid top border to a heading.
2. Give a card a 4px left accent.
3. Add a dotted bottom border to a list item.
4. Explain the difference between `border-left-color` and `border-left`.
5. Set a top border style, width, and color using separate properties.
6. Rewrite those top border declarations with the side shorthand.
7. Add a general border and then override only its left side.
8. Reverse the declaration order and explain the result.
9. Create a selected list item with a colored left edge.
10. Use `border-inline-start` for a direction-aware callout.
11. Add a bottom divider without outlining the other sides.
12. Make a quote block with a strong left edge and no other border.
13. Give top and bottom borders different colors.
14. Correct a `border-right` declaration missing its style.
15. Explain how a later general `border` shorthand can replace side-specific settings.
16. Create a card with thin borders around three sides and a wide left border.
17. Replace a physical left accent with a logical inline-start accent.
18. Write a rule that changes only the right border's color.
19. Compare border sides on a card in a right-to-left document direction.
20. Inspect a component and identify which side-specific declaration wins.

## Coding challenges

### Challenge 1 - Quote panel

Create a quote panel with a strong left edge, comfortable padding, and no border on the other sides. Add a citation beneath the quote.

### Challenge 2 - Section separators

Build a list of sections separated only by bottom borders. Remove the final divider with a class or another appropriate selector.

### Challenge 3 - Selected navigation item

Create vertical navigation with a clear left or inline-start marker for the selected item. Make the selected state understandable with text or semantic markup as well.

### Challenge 4 - Declaration order experiment

Create one general border rule and one side override. Swap their order and explain why the visual result changes.

### Challenge 5 - Four-side style board

Create a single sample box where each side has a different border style and width. Label each side and keep the code organized.

## Quick review

- Each side has separate style, width, and color properties.
- `border-left` and its equivalents set the width, style, and color for one side.
- A later general border shorthand can overwrite earlier side settings.
- Logical side properties adapt to writing direction.

| [Previous: Set Border Colors with CSS](024-set-border-colors-with-css.md) | [Next: Combine Border Settings with Shorthand](026-combine-border-settings-with-shorthand.md) |
| --- | ---: |
## References

- [border-side properties](https://developer.mozilla.org/en-US/docs/Web/CSS/border)
