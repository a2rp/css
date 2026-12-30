| [Previous: Style Interactive States with Pseudo-Classes](089-style-interactive-states-with-pseudo-classes.md) | [Next: Style Parts of Elements with Pseudo-Elements](091-style-parts-of-elements-with-pseudo-elements.md) |
| --- | ---: |

# 090 - Select Elements by Their Structure

**Course section:** CSS selectors and interaction  
**Prerequisites:** Chapter 089 - Style Interactive States with Pseudo-Classes  
**Core idea:** Use structural pseudo-classes to select an element by its position among siblings or by the type of element around it.

---

## Select the first and last child

`:first-child` and `:last-child` match an element based on its position among all element siblings:

```css
.chapter-list li:first-child {
    font-weight: 700;
}

.chapter-list li:last-child {
    border-block-end: 0;
}
```

The selector is based on element children, not text nodes or indentation in the source.

## Select a position with `:nth-child()`

`:nth-child()` can select a particular position or a repeating pattern:

```css
.card-list article:nth-child(3) {
    outline: 2px solid #1559a6;
}

.card-list article:nth-child(even) {
    background-color: #eef3f7;
}
```

Useful patterns include `odd`, `even`, and formulas such as `2n + 1`. The formula counts sibling elements in the parent.

## Count a specific element type

`:first-of-type`, `:last-of-type`, and `:nth-of-type()` count elements of the same type among siblings:

```css
.article p:first-of-type {
    font-size: 1.15rem;
}

.article p:nth-of-type(2) {
    color: #44576a;
}
```

The difference matters when the parent contains mixed elements such as headings, paragraphs, and images. `p:first-child` requires the paragraph to be the first element child. `p:first-of-type` selects the first paragraph even if another element comes before it.

## Select a one-item group or an empty element

`:only-child` matches an element with no element siblings. `:empty` matches an element with no child nodes, including no text:

```css
.results li:only-child {
    list-style: none;
}

.status-message:empty {
    display: none;
}
```

Whitespace text in an element can affect whether it matches `:empty`. Use the selector only when the markup state is predictable.

## Keep structural rules readable

Structural selectors are useful for patterns such as row striping and first/last item spacing. If an item has a special meaning such as "featured" or "current", a descriptive class or attribute may communicate intent more clearly than its position.

## Practice exercises

1. Style the first list item with `:first-child`.
2. Remove the bottom border from the last list item.
3. Highlight the third card with `:nth-child(3)`.
4. Create alternating row colors with `:nth-child(even)`.
5. Change the pattern to `odd` and compare.
6. Select every third item with an `An+B` expression.
7. Put a heading before the first paragraph and compare `:first-child` with `:first-of-type`.
8. Select the second paragraph with `:nth-of-type(2)`.
9. Create a one-item list and style its only child.
10. Test `:empty` with an empty element and with whitespace inside it.
11. Explain whether text nodes are counted by `:nth-child()`.
12. Add a new card at the start and observe how position styles change.
13. Add a `featured` class and compare it with selecting the third card.
14. Use a structural selector to style every other table row.
15. Draw the sibling order before predicting a structural selector result.

## Coding challenges

### Challenge 1 - Alternating lessons

Create a lesson list with at least eight items. Use `:nth-child()` to alternate backgrounds and style its first and last items.

### Challenge 2 - Mixed article content

Build an article with a heading, paragraphs, and an image. Use both child-position and type-position selectors, then explain their different results.

### Challenge 3 - Structural selector audit

Create a card list with one featured item. Style alternating cards structurally and the featured card with a descriptive class. Explain which selector communicates intent better.

## Quick review

- `:first-child` and `:last-child` count an element's position among siblings.
- `:nth-child()` selects a fixed or repeating sibling position.
- `:nth-of-type()` counts only siblings of the same element type.
- `:only-child` and `:empty` select special structural conditions.
- Use a class when a special role matters more than an item's position.

| [Previous: Style Interactive States with Pseudo-Classes](089-style-interactive-states-with-pseudo-classes.md) | [Next: Style Parts of Elements with Pseudo-Elements](091-style-parts-of-elements-with-pseudo-elements.md) |
| --- | ---: |
## References

- [Structural pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes#tree-structural_pseudo-classes)
