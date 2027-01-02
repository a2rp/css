| [Previous: Flow Content into Multiple Columns](171-flow-content-into-multiple-columns.md) | [Next: Resize and Outline Interface Elements](173-resize-and-outline-interface-elements.md) |
| --- | ---: |

# 172 - Separate Columns with Rules

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 171 - Flow Content into Multiple Columns  
**Core idea:** A column rule draws a visual line between multicolumn columns without changing the column gap or document structure.

## Set a column rule

~~~css
.reading-columns {
    columns: 3 15rem;
    column-gap: 2rem;
    column-rule: 1px solid #9baab3;
}
~~~

The column-rule shorthand combines width, style, and color. You can also set each part separately:

~~~css
.reading-columns {
    column-rule-width: 0.15rem;
    column-rule-style: dotted;
    column-rule-color: #527186;
}
~~~

The rule is drawn in the middle of the gap. It does not take up additional layout space. The rule style must not be none or hidden for it to appear.

## Use the rule as decoration

A line can help readers distinguish columns, but it does not create a semantic division. Avoid making it so dark or thick that it competes with the text. On a single-column layout there is no column boundary to mark.

~~~css
@media (max-width: 40rem) {
    .reading-columns {
        columns: 1;
        column-rule: 0;
    }
}
~~~

## Exercises

1. Add three columns to a long text block.
2. Add a thin solid column rule.
3. Compare dotted and double rule styles.
4. Change the column gap and observe rule placement.
5. Use a subtle rule color with enough contrast to see.
6. Remove the rule when the layout changes to one column.
7. Explain why a column rule does not add a content divider.
8. Try a wide rule and then choose a more restrained style.
9. Check the layout at different widths.
10. Use a heading that spans all columns.
11. Add a long list and inspect how it flows.
12. Compare with a border between Grid columns.

## Coding challenges

### Challenge 1 - Recipe archive

Create a multi-column archive with a subtle dashed rule on wide layouts and no rule on a narrow screen.

### Challenge 2 - Style experiment

Make three copies of a paragraph layout, each with a different rule style. Keep the text and gap consistent for a fair comparison.

### Challenge 3 - Readability review

Choose a column count, width, gap, and rule for a long article. Explain how each decision helps reading.

## Quick review

- Column rules are drawn within the column gap.
- The shorthand controls width, style, and color.
- A rule is decorative and does not change semantics.
- Remove or soften it when it no longer helps the layout.

| [Previous: Flow Content into Multiple Columns](171-flow-content-into-multiple-columns.md) | [Next: Resize and Outline Interface Elements](173-resize-and-outline-interface-elements.md) |
| --- | ---: |
## References

- [column-rule](https://developer.mozilla.org/en-US/docs/Web/CSS/column-rule)
