| [Previous: Build a Responsive Navigation Menu](063-build-a-responsive-navigation-menu.md) | [Next: Size Table Columns and Rows](065-size-table-columns-and-rows.md) |
| --- | ---: |

# 064 - Style Data Tables for Reading

**Course section:** CSS tables and display  
**Prerequisites:** Chapter 063 - Build a Responsive Navigation Menu  
**Core idea:** Give a semantic data table clear boundaries, readable spacing, and consistent colors so people can compare related values.

---

## Start with table structure

Use a table for information where rows and columns describe relationships. Add a caption and header cells so people can understand the data:

```html
<table class="schedule">
    <caption>Workshop schedule</caption>
    <thead>
        <tr>
            <th scope="col">Session</th>
            <th scope="col">Time</th>
            <th scope="col">Room</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Design basics</th>
            <td>09:30</td>
            <td>Studio A</td>
        </tr>
    </tbody>
</table>
```

CSS can improve presentation, but it does not replace meaningful table markup. Do not use a data table only to position page sections.

## Add borders and collapse shared edges

Separate cell borders can look doubled. Set a border on the table and cells, then use `border-collapse` to make shared edges join:

```css
.schedule {
    width: 100%;
    border: 1px solid #b8c3cf;
    border-collapse: collapse;
}

.schedule th,
.schedule td {
    border: 1px solid #b8c3cf;
}
```

With `border-collapse: separate`, cells keep independent borders and the `border-spacing` property controls the gaps. Choose one model intentionally.

## Add cell padding

Text that touches cell edges is difficult to scan. Add padding to header and data cells:

```css
.schedule th,
.schedule td {
    padding: 0.75rem 1rem;
}
```

Use logical padding properties when you want spacing to adapt to text direction:

```css
.schedule th,
.schedule td {
    padding-block: 0.7rem;
    padding-inline: 1rem;
}
```

## Distinguish headers from data

Give header cells a clear but restrained background and align them consistently:

```css
.schedule thead th {
    background-color: #183b56;
    color: #fff;
    text-align: left;
}

.schedule tbody th {
    text-align: left;
}
```

For numeric columns, right alignment can make values easier to compare. Later chapters will explore alignment and visual treatments in more detail.

## Improve row scanning

Alternating row colors can help track across a wide row. Keep the difference subtle and preserve enough contrast:

```css
.schedule tbody tr:nth-child(even) {
    background-color: #eef3f7;
}

.schedule caption {
    margin-block-end: 0.75rem;
    font-weight: 700;
    text-align: left;
}
```

Use `:hover` as a supplementary pointer cue, not as the only way to understand which row is selected. A printed page or keyboard interaction will not use a pointer hover.

## Practice exercises

1. Build a table with a caption, three column headers, and three data rows.
2. Add `scope="col"` to column header cells.
3. Add a row header with `scope="row"`.
4. Set the table width to `100%`.
5. Add borders to the table and its cells.
6. Compare `border-collapse: collapse` and `separate`.
7. Add padding to every cell.
8. Use logical padding properties for cell spacing.
9. Style the header row with a contrasting background.
10. Align text labels to the left and numeric values to the right.
11. Add a subtle alternating row color using `:nth-child`.
12. Move the caption above the table and align it to the left.
13. Explain why CSS grid is not a substitute for table semantics in data.
14. Review your colors for readable text contrast.
15. Add a footer row with a total and make it visually distinct.

## Coding challenges

### Challenge 1 - Workshop schedule

Create a schedule table with a caption, column headers, row headers, and at least five sessions. Style borders, spacing, and alternate rows.

### Challenge 2 - Monthly expenses

Build an expenses table with category, planned amount, and actual amount. Align numbers for comparison and add a total row.

### Challenge 3 - Table readability audit

Create a deliberately crowded table, then improve it with padding, header contrast, border treatment, and a clear caption. Explain each improvement.

## Quick review

- Use tables for related row and column data, not general page layout.
- Captions and header cells help explain table structure.
- `border-collapse` controls how adjacent cell borders meet.
- Padding and restrained row contrast make dense information easier to scan.
- Keep color contrast and table semantics clear.

| [Previous: Build a Responsive Navigation Menu](063-build-a-responsive-navigation-menu.md) | [Next: Size Table Columns and Rows](065-size-table-columns-and-rows.md) |
| --- | ---: |
## References

- [Styling tables](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_tables)
