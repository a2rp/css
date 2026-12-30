| [Previous: Make Wide Tables Work on Small Screens](068-make-wide-tables-work-on-small-screens.md) | [Next: Hide or Remove Content with CSS](070-hide-or-remove-content-with-css.md) |
| --- | ---: |

# 069 - Control How Elements Join Layout

**Course section:** CSS tables and display  
**Prerequisites:** Chapter 068 - Make Wide Tables Work on Small Screens  
**Core idea:** Use `display` to choose an element's outer layout behavior and, for many values, how its children are arranged.

---

## Block and inline behavior

Block elements normally start on a new line and can stretch across available width. Inline elements flow within text and generally do not accept width and height in the same way:

```css
.notice {
    display: block;
}

.text-link {
    display: inline;
}
```

Headings, paragraphs, and `div` elements are commonly block-level by default. Anchors and `span` elements are commonly inline by default. HTML elements still keep their semantic meaning when you change their display.

## Use inline-block for a compact box

`inline-block` flows alongside text or other inline-level boxes while allowing width, height, and box spacing:

```css
.tag {
    display: inline-block;
    margin: 0.25rem;
    padding: 0.35rem 0.65rem;
    border-radius: 999px;
    background-color: #e6edf4;
}
```

Inline-block is useful for short labels and compact controls. For flexible rows and columns, flexbox is usually easier to manage.

## Arrange children with flexbox

`display: flex` creates a flex formatting context for the element's direct children:

```css
.toolbar {
    display: flex;
    align-items: center;
    gap: 0.75rem;
}
```

Use `flex-wrap: wrap` when items should move to another line if space is limited:

```css
.tag-list {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
}
```

## Arrange children with grid

`display: grid` creates rows and columns for an element's direct children:

```css
.feature-list {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
}
```

Flexbox is useful for a row or column of items. Grid is useful when you want to define a two-dimensional arrangement. Both can be combined with responsive rules.

## Display list items and tables

Other display values include `list-item` and table-specific roles such as `table`, `table-row`, and `table-cell`. These change the visual formatting model, but do not turn arbitrary elements into semantic HTML lists or data tables for assistive technology.

```css
.custom-item {
    display: list-item;
    list-style-type: square;
}
```

Prefer semantic `ul`, `ol`, and `table` markup when that structure matches the content.

## Practice exercises

1. Change a `div` to `display: inline` and observe line flow.
2. Change a `span` to `display: block` and observe line breaks.
3. Create an inline-block label and give it padding.
4. Create a flex row with three items and a gap.
5. Make a flex row wrap when the viewport becomes narrow.
6. Create a two-column grid with `repeat()`.
7. Explain the difference between a flex container and its children.
8. Explain when a two-dimensional grid is useful.
9. Change a visual display value without changing the element's HTML meaning.
10. Create a compact row of tags with inline-block.
11. Rebuild the tag row with flexbox and compare spacing.
12. Try `display: list-item` on an element and observe its marker.
13. Explain why a visual `table-cell` is not a semantic data table by itself.
14. Use `minmax(0, 1fr)` in a grid and test long content.
15. Choose between block, inline, inline-block, flex, and grid for five example layouts.

## Coding challenges

### Challenge 1 - Toolbar layout

Create a toolbar with a title, two actions, and a status label. Use flexbox, alignment, gap, and wrapping so it remains usable at narrow widths.

### Challenge 2 - Feature cards

Create a grid of four feature cards. Use a responsive column count and compare the result with a flex layout.

### Challenge 3 - Tag display comparison

Build the same set of tags using inline-block and flexbox. Compare spacing, wrapping, and alignment, then explain which layout is easier to control.

## Quick review

- `display` controls how an element participates in layout.
- Inline-block permits box sizing while flowing inline with siblings.
- Flexbox arranges children along a primary axis; grid organizes rows and columns.
- Changing display does not change HTML semantics.
- Use semantic list and table elements when the content represents those structures.

| [Previous: Make Wide Tables Work on Small Screens](068-make-wide-tables-work-on-small-screens.md) | [Next: Hide or Remove Content with CSS](070-hide-or-remove-content-with-css.md) |
| --- | ---: |
## References

- [display](https://developer.mozilla.org/en-US/docs/Web/CSS/display)
