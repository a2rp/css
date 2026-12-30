| [Previous: Style Data Tables for Reading](064-style-data-tables-for-reading.md) | [Next: Align Table Content](066-align-table-content.md) |
| --- | ---: |

# 065 - Size Table Columns and Rows

**Course section:** CSS tables and display  
**Prerequisites:** Chapter 064 - Style Data Tables for Reading  
**Core idea:** Set useful table and column widths, understand automatic table sizing, and let row height respond to its content.

---

## Set the table width

Tables can use intrinsic sizing or a width you provide. A percentage width adapts to the containing block:

```css
.inventory {
    width: 100%;
}
```

A maximum width can keep a table from becoming too wide on a large page:

```css
.inventory {
    width: 100%;
    max-width: 56rem;
}
```

Avoid setting a fixed pixel width without considering smaller screens. A wide table may need a responsive scrolling wrapper, which is covered in a later chapter.

## Size columns with a `colgroup`

Use `colgroup` and `col` to express a column's width as part of the table structure:

```html
<table class="inventory">
    <colgroup>
        <col class="item-column">
        <col class="count-column">
        <col class="status-column">
    </colgroup>
    <thead>
        <tr><th>Item</th><th>Count</th><th>Status</th></tr>
    </thead>
    <tbody>
        <tr><td>Notebook</td><td>12</td><td>Available</td></tr>
    </tbody>
</table>
```

```css
.item-column {
    width: 55%;
}

.count-column {
    width: 15%;
}

.status-column {
    width: 30%;
}
```

Column widths are suggestions within the table sizing algorithm. Long content and the total width can affect the final result.

## Understand automatic table layout

With the default automatic table layout, browsers consider cell contents when determining column sizes. This is useful when content length varies:

```css
.inventory {
    table-layout: auto;
}
```

The table may expand to accommodate long words or wide content. If columns need more predictable widths, try the fixed algorithm with an explicit table width:

```css
.inventory--fixed {
    width: 100%;
    table-layout: fixed;
}
```

In fixed layout, the first row or explicit column widths guide the column sizes. Check that long content still wraps and remains readable.

## Let rows fit their content

Rows usually grow to contain their cell content. A minimum height can provide a consistent baseline without clipping text:

```css
.inventory th,
.inventory td {
    min-height: 3rem;
    padding: 0.75rem;
}
```

`min-height` does not apply to table row and cell boxes in the same way it does to ordinary block boxes across all layout cases. Prefer cell padding for a dependable minimum visual height. Avoid fixed row heights when content may wrap.

## Keep long values readable

Long content can make columns very wide. Allow words to wrap where appropriate:

```css
.inventory td {
    overflow-wrap: anywhere;
}
```

For numbers or short codes that should stay together, use `white-space: nowrap` selectively:

```css
.inventory .count {
    white-space: nowrap;
}
```

Do not apply no-wrap to every cell if it makes the table overflow its container.

## Practice exercises

1. Set a table to fill its container with `width: 100%`.
2. Limit a table with `max-width`.
3. Add a `colgroup` with one `col` for each column.
4. Assign proportional widths to three columns.
5. Compare automatic and fixed table layout.
6. Set `table-layout: fixed` and give the table an explicit width.
7. Add a long label and observe how auto layout adjusts columns.
8. Test the same content with fixed layout.
9. Add padding instead of a fixed row height.
10. Allow long words to wrap in one description column.
11. Keep a short numeric value on one line.
12. Explain why a fixed height can clip table content.
13. Try a very long URL or identifier in a table cell.
14. Verify the chosen column widths at both narrow and wide viewport sizes.
15. Create a table where the first column is wider than the other two.

## Coding challenges

### Challenge 1 - Product inventory

Create a three-column inventory table. Use a `colgroup` to set proportional widths, add a long item description, and ensure it wraps without hiding any content.

### Challenge 2 - Fixed layout comparison

Build two copies of a table with the same data. Use automatic layout in one and fixed layout in the other. Record how long content changes column sizing.

### Challenge 3 - Timetable sizing

Build a weekly timetable with a wide session column and narrow time column. Use a percentage width, padding, and wrapping rules that remain readable on small screens.

## Quick review

- A table can have a fluid width and a maximum width.
- `colgroup` and `col` can suggest column sizing.
- Automatic layout considers content; fixed layout uses more predictable column sizing.
- Let rows grow with their content and use padding for comfortable cell height.
- Wrap long content selectively and keep important values visible.

| [Previous: Style Data Tables for Reading](064-style-data-tables-for-reading.md) | [Next: Align Table Content](066-align-table-content.md) |
| --- | ---: |
## References

- [table-layout](https://developer.mozilla.org/en-US/docs/Web/CSS/table-layout)
