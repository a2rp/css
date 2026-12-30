| [Previous: Size Table Columns and Rows](065-size-table-columns-and-rows.md) | [Next: Highlight Table Data with Style](067-highlight-table-data-with-style.md) |
| --- | ---: |

# 066 - Align Table Content

**Course section:** CSS tables and display  
**Prerequisites:** Chapter 065 - Size Table Columns and Rows  
**Core idea:** Align text and values in table cells so headers, labels, and numbers are easy to compare.

---

## Align text horizontally

The `text-align` property aligns inline content within a cell. Common values are `left`, `center`, and `right`:

```css
.report th {
    text-align: left;
}

.report .amount {
    text-align: right;
}

.report .status {
    text-align: center;
}
```

Use alignment to clarify the kind of information. Labels are usually easiest to read when left aligned, while values with similar digit lengths can be easier to compare when right aligned.

## Align content vertically

The `vertical-align` property controls how inline content or table-cell content aligns along the cell's vertical axis:

```css
.report th,
.report td {
    vertical-align: top;
}
```

For a row containing wrapped descriptions, `top` places content at the top of the cell. `middle` can suit short labels in uniform rows, and `bottom` aligns content at the lower edge.

## Use logical text alignment

For layouts that may use right-to-left writing, `start` and `end` follow the text direction:

```css
.report th {
    text-align: start;
}

.report .amount {
    text-align: end;
}
```

Physical values such as `left` and `right` always refer to physical sides. Logical values can adapt when the document's writing direction changes.

## Align a row of values

Use classes on cells when one column needs a distinct alignment:

```html
<tr>
    <th scope="row">Sketchbook</th>
    <td class="quantity">4</td>
    <td class="price">12.50</td>
    <td class="availability">In stock</td>
</tr>
```

```css
.quantity,
.price {
    text-align: end;
    font-variant-numeric: tabular-nums;
}

.availability {
    text-align: center;
}
```

Tabular numerals use digits with equal widths in fonts that support them, helping columns of figures line up more cleanly.

## Position the caption

`caption-side` can place a table caption at the top or bottom of a table:

```css
.report caption {
    caption-side: bottom;
    padding-block-start: 0.5rem;
    text-align: start;
}
```

Keep the caption close to the table so readers can connect its description to the data.

## Practice exercises

1. Left align the headers of a table.
2. Right align a column of prices.
3. Center align a column of short status labels.
4. Top align cells containing multi-line descriptions.
5. Compare `top`, `middle`, and `bottom` in a tall row.
6. Use `text-align: start` on a label column.
7. Use `text-align: end` on a numeric column.
8. Compare logical alignment with physical `left` and `right` values.
9. Apply `font-variant-numeric: tabular-nums` to a column of figures.
10. Add a table caption and move it to the bottom.
11. Use classes to align only selected columns.
12. Explain why numbers often benefit from right alignment.
13. Align a table containing wrapped text at the top of each cell.
14. Change the page direction and observe logical alignment.
15. Build a score table with aligned team names, scores, and outcomes.

## Coding challenges

### Challenge 1 - Price comparison

Create a table of five products with name, monthly price, and availability. Left align names, align prices to the end, and center the short availability values.

### Challenge 2 - Long descriptions

Build a table with descriptions that wrap onto multiple lines. Align cells to the top and make the header alignment match the data beneath it.

### Challenge 3 - Direction-aware table

Create a table whose text uses logical alignment. Test it in left-to-right and right-to-left document directions and explain which properties adapt.

## Quick review

- `text-align` aligns inline content horizontally inside a cell.
- `vertical-align` can align content within a table cell.
- `start` and `end` follow the writing direction.
- Align numeric values consistently to make comparison easier.
- Keep captions close to the table they describe.

| [Previous: Size Table Columns and Rows](065-size-table-columns-and-rows.md) | [Next: Highlight Table Data with Style](067-highlight-table-data-with-style.md) |
| --- | ---: |
## References

- [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align)
