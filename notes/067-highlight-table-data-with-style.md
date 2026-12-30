| [Previous: Align Table Content](066-align-table-content.md) | [Next: Make Wide Tables Work on Small Screens](068-make-wide-tables-work-on-small-screens.md) |
| --- | ---: |

# 067 - Highlight Table Data with Style

**Course section:** CSS tables and display  
**Prerequisites:** Chapter 066 - Align Table Content  
**Core idea:** Use borders, backgrounds, spacing, and subtle row highlights to make table patterns visible without distracting from the data.

---

## Create a clear visual hierarchy

Give the table header a distinct appearance, keep body rows calmer, and style a summary row separately:

```css
.results {
    width: 100%;
    border-collapse: collapse;
    color: #1d2935;
}

.results th,
.results td {
    border-bottom: 1px solid #c8d2dc;
    padding: 0.75rem 1rem;
}

.results thead th {
    background-color: #193e59;
    color: #fff;
    text-align: start;
}

.results tfoot {
    font-weight: 700;
}
```

Use a limited set of colors so the table's hierarchy is clear. The text and backgrounds need enough contrast.

## Add alternating row colors

The `:nth-child()` pseudo-class can select even or odd rows:

```css
.results tbody tr:nth-child(even) {
    background-color: #f0f4f7;
}

.results tbody tr:nth-child(odd) {
    background-color: #fff;
}
```

Apply row striping to the table body rather than all rows if the header or footer should keep its own treatment.

## Highlight a row on hover

A hover background can help follow a row with a pointer:

```css
.results tbody tr:hover {
    background-color: #dceaf5;
}
```

Hover is temporary and pointer-specific. Keep important meaning in the text and markup instead of communicating it only through a hover color.

## Add a strong boundary

An outer border can frame the data while inner borders remain subtle:

```css
.results {
    border: 1px solid #aebbc7;
}

.results th + th,
.results td + td {
    border-inline-start: 1px solid #d4dce3;
}
```

When using collapsed borders, adjacent border rules combine according to the table border model. Test the result in the browser and avoid too many competing lines.

## Emphasize one important value

Use a class for a specific status or total rather than relying on row position alone:

```html
<td class="status status--ready">Ready</td>
```

```css
.status--ready {
    color: #145b3b;
    font-weight: 700;
}
```

Include text such as "Ready" or "Delayed" so the state is still understandable without color.

## Practice exercises

1. Give a table header a background and contrasting text color.
2. Add padding and a bottom border to each cell.
3. Create subtle alternating body row colors.
4. Highlight a body row on hover.
5. Explain why important information should not appear only on hover.
6. Add a distinct footer style for a summary row.
7. Create an outer table border and subtle inner separators.
8. Compare borders with `border-collapse: collapse` and `separate`.
9. Add a text status and a matching visual style.
10. Check that all text remains readable against each row background.
11. Style a numeric total with bold text and a top border.
12. Keep header and footer colors separate from body striping.
13. Use a class to emphasize a particular status cell.
14. Remove one unnecessary border and compare the visual result.
15. Create a table with hierarchy from caption to header to data to summary.

## Coding challenges

### Challenge 1 - Class results

Build a results table with a header, alternating body rows, and a total row. Use subtle colors and maintain clear contrast.

### Challenge 2 - Order tracking

Create an order status table with text labels for each state. Give statuses distinct styles, but make sure the words remain enough to understand the state.

### Challenge 3 - Compare table treatments

Make two versions of the same small data table. Use many borders in one and restrained borders with row striping in the other. Explain which is easier to scan and why.

## Quick review

- Use a small number of styles to establish table hierarchy.
- `:nth-child()` can create alternating row treatments.
- Hover can aid pointer tracking but cannot carry essential information by itself.
- Use text labels with status colors.
- Check the contrast and avoid decorative lines that compete with the data.

| [Previous: Align Table Content](066-align-table-content.md) | [Next: Make Wide Tables Work on Small Screens](068-make-wide-tables-work-on-small-screens.md) |
| --- | ---: |
## References

- [background-color](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color)
