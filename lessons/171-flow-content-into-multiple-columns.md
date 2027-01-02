| [Previous: Style Current and Nearby Pages](170-style-current-and-nearby-pages.md) | [Next: Separate Columns with Rules](172-separate-columns-with-rules.md) |
| --- | ---: |

# 171 - Flow Content into Multiple Columns

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 170 - Style Current and Nearby Pages  
**Core idea:** CSS multicolumn layout flows text through newspaper-like columns, while keeping one continuous content stream in the document.

## Choose a column count or width

~~~css
.article-copy {
    columns: 2;
    column-gap: 2rem;
}

@media (max-width: 42rem) {
    .article-copy {
        columns: 1;
    }
}
~~~

The columns shorthand accepts a count, a width, or both. A browser can use the requested count and balance the available width. For a responsive count that adjusts to container width, set a preferred column width:

~~~css
.glossary {
    columns: 16rem;
    column-gap: 1.5rem;
}
~~~

The browser creates as many columns of roughly that width as can fit. Column count is a hint about layout, not a promise that every column will contain the same amount of text.

## Keep items from splitting

~~~css
.notice {
    break-inside: avoid;
}

.chapter-title {
    break-after: avoid;
}
~~~

Break controls are best-effort. A very tall item may still need to split to fit. Test them with realistic content.

Multicolumn layout fills down one column, then continues in the next. It is useful for continuous reading, such as prose or compact glossaries. Use Grid or Flexbox when each item must have a specific row and column relationship.

## Span a heading across columns

~~~css
.article-title {
    column-span: all;
}
~~~

The heading remains in normal flow and spans the columns. Use this sparingly so the reading sequence remains clear.

## Exercises

1. Flow a long article into two columns.
2. Change the column gap.
3. Set a preferred column width instead of a fixed count.
4. Switch to one column on a narrow viewport.
5. Keep a short notice together with break-inside.
6. Make a heading span all columns.
7. Compare multicolumn layout with CSS Grid.
8. Check the reading order with a screen reader or text selection.
9. Add enough sample text to create several columns.
10. Verify links and lists do not become awkwardly split.
11. Test a very tall content card.
12. Decide whether prose or a grid is appropriate for the content.

## Coding challenges

### Challenge 1 - Field guide

Create a glossary that flows into columns on a wide screen and becomes one column on a phone.

### Challenge 2 - Magazine article

Build a multi-column article with a title spanning all columns and one callout that tries to stay together.

### Challenge 3 - Layout comparison

Show the same set of information once as continuous multicolumn text and once as Grid cards. Explain which reading order is clearer.

## Quick review

- Multicolumn layout flows continuous content vertically through columns.
- Use columns or column-count and column-width to define the layout.
- Use break properties to influence, not guarantee, item breaks.
- Choose Grid when individual row and column placement matters.

| [Previous: Style Current and Nearby Pages](170-style-current-and-nearby-pages.md) | [Next: Separate Columns with Rules](172-separate-columns-with-rules.md) |
| --- | ---: |
## References

- [CSS multicol layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_multicol_layout)
