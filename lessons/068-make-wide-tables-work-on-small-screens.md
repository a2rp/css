| [Previous: Highlight Table Data with Style](067-highlight-table-data-with-style.md) | [Next: Control How Elements Join Layout](069-control-how-elements-join-layout.md) |
| --- | ---: |

# 068 - Make Wide Tables Work on Small Screens

**Course section:** CSS tables and display  
**Prerequisites:** Chapter 067 - Highlight Table Data with Style  
**Core idea:** Preserve useful table columns on narrow screens by allowing the table to scroll horizontally inside a clearly identified wrapper.

---

## Keep the table readable

Reducing every column until its text is cramped can make a data table harder to use. A scrollable wrapper lets the table keep a useful minimum width:

```html
<div class="table-scroll" role="region" aria-label="Workshop schedule" tabindex="0">
    <table class="schedule">
        <caption>Workshop schedule</caption>
        <!-- table head and body go here -->
    </table>
</div>
```

The `tabindex="0"` lets keyboard users focus the region and scroll it. A concise accessible label tells them what the region contains. Include the real table markup inside it.

## Add horizontal scrolling

Set horizontal overflow on the wrapper, not on individual cells:

```css
.table-scroll {
    max-width: 100%;
    overflow-x: auto;
}

.schedule {
    width: 100%;
    min-width: 42rem;
    border-collapse: collapse;
}
```

The wrapper only scrolls when the table is wider than the space available. The minimum width preserves enough room for column labels and values.

## Keep scroll feedback visible

Do not clip overflow with `overflow: hidden` if people need to reach hidden columns. Keep a visible boundary or hint so the scrollable area is discoverable:

```css
.table-scroll {
    border: 1px solid #b8c3cf;
    border-radius: 0.4rem;
}

.table-scroll:focus-visible {
    outline: 3px solid #b75a00;
    outline-offset: 3px;
}
```

Check horizontal scrolling with a mouse, touch, and keyboard. If the table has many columns, consider whether all the data belongs in one view or whether a summary would help.

## Do not turn a table into a tiny card

CSS can restyle cells at small widths, but changing the visual order may disconnect cell values from their headers. Preserve a meaningful row and column relationship, or provide a separate, accessible presentation intentionally.

## Practice exercises

1. Wrap a wide table in a `div` with a dedicated class.
2. Add `overflow-x: auto` to the wrapper.
3. Give the table a minimum width and compare it at phone size.
4. Keep the wrapper constrained to `max-width: 100%`.
5. Add a visible border around the scrolling region.
6. Add a concise accessible label to the region.
7. Make the region keyboard focusable with `tabindex="0"`.
8. Focus the region and try scrolling horizontally with the keyboard.
9. Test horizontal scrolling with a touch gesture.
10. Explain why `overflow: hidden` would prevent access to columns.
11. Decide whether a table needs horizontal scrolling or can fit naturally.
12. Add a visible focus style to the scroll container.
13. Check that the table caption remains associated with the table.
14. Test the wrapper at narrow and wide viewport sizes.
15. Identify one way to reduce unnecessary columns without hiding needed data.

## Coding challenges

### Challenge 1 - Mobile schedule

Create a schedule with at least five columns. Make it readable on a narrow viewport using a scroll wrapper and give the region a useful accessible label.

### Challenge 2 - Keyboard table navigation

Build a scrollable inventory table and test reaching the last column using only a keyboard. Add focus feedback and record the steps a reader can use.

### Challenge 3 - Responsive data decision

Create a wide comparison table. Decide which columns are essential, then make the table scroll rather than shrinking its text to an unreadable size.

## Quick review

- Keep important table data available at narrow widths.
- Put horizontal overflow on a wrapper around the table.
- A minimum table width can preserve legible columns.
- A labeled, keyboard-focusable region helps expose the scrolling area.
- Do not clip columns or alter table relationships without a clear alternative.

| [Previous: Highlight Table Data with Style](067-highlight-table-data-with-style.md) | [Next: Control How Elements Join Layout](069-control-how-elements-join-layout.md) |
| --- | ---: |
## References

- [Overflow in CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)
