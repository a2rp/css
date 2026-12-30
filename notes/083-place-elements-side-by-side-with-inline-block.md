| [Previous: Create Classic Float-Based Layouts](082-create-classic-float-based-layouts.md) | [Next: Align Elements Across a Page](084-align-elements-across-a-page.md) |
| --- | ---: |

# 083 - Place Elements Side by Side with Inline-Block

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 082 - Create Classic Float-Based Layouts  
**Core idea:** Use `inline-block` when a box should flow beside other inline content while still accepting width, height, and box spacing.

---

## Combine inline flow with a box

Inline elements flow with surrounding text, while block elements usually begin on a new line. `inline-block` keeps an item in the inline flow and permits box dimensions:

```css
.topic-chip {
    display: inline-block;
    margin: 0.25rem;
    padding: 0.45rem 0.75rem;
    border: 1px solid #b6c6d5;
    border-radius: 999px;
}
```

This works well for short chips, compact labels, and small groups of elements.

## Place cards on one line

Give each item an inline-block display and a width:

```css
.mini-card {
    display: inline-block;
    width: 14rem;
    min-height: 8rem;
    margin: 0.5rem;
    padding: 1rem;
    vertical-align: top;
}
```

`vertical-align: top` aligns the tops of inline-block boxes. The default baseline alignment can make items with different heights appear uneven.

## Understand whitespace between boxes

Whitespace in the HTML source between inline-block elements is rendered like a space. It creates a small visible gap:

```html
<span class="topic-chip">Structure</span>
<span class="topic-chip">Layout</span>
<span class="topic-chip">Color</span>
```

This gap can be useful, but it may affect exact widths. If the combined item widths and spaces do not fit, the last item wraps to the next line. Use flexbox with `gap` when you need more precise control.

## Align inline-block content

The `vertical-align` property can align inline-block elements relative to the line box:

```css
.icon-box {
    display: inline-block;
    width: 2rem;
    height: 2rem;
    vertical-align: middle;
}
```

Values such as `top`, `middle`, and `bottom` can change alignment. Test the result with the actual font size and line height.

## Use inline-block for compact controls

An anchor can look like a label while remaining inline with text:

```css
.inline-action {
    display: inline-block;
    padding: 0.35rem 0.65rem;
    border-radius: 0.35rem;
    background-color: #175b49;
    color: #fff;
    text-decoration: none;
}
```

For complex navigation or card layouts, flexbox and grid usually provide better alignment and spacing control.

## Practice exercises

1. Change a `span` to `display: inline-block`.
2. Add width, height, padding, and a border to it.
3. Place three inline-block chips beside one another.
4. Observe the source whitespace gap between the chips.
5. Remove whitespace between inline-block elements and compare the row.
6. Add `vertical-align: top` to cards with different content heights.
7. Compare `top`, `middle`, and `baseline` alignment.
8. Make a compact link action with inline-block.
9. Add enough chips to make the row wrap.
10. Explain why small source spaces can affect the combined width.
11. Rebuild the chip row with flexbox and `gap`.
12. Compare how wrapping works in inline-block and flexbox.
13. Use `box-sizing: border-box` with a declared inline-block width.
14. Align an icon box with a line of text.
15. Choose inline-block or flexbox for four small interface examples.

## Coding challenges

### Challenge 1 - Topic chips

Build a responsive row of topic chips using inline-block. Let the chips wrap and keep each label padded and easy to read.

### Challenge 2 - Compact card row

Create three inline-block cards with different amounts of text. Align them at the top and observe how the row wraps at narrow widths.

### Challenge 3 - Layout comparison

Build a chip list with inline-block and a second version with flexbox. Compare source whitespace, spacing control, and alignment.

## Quick review

- `inline-block` flows alongside inline content but accepts box dimensions.
- Inline-block elements can align with `vertical-align`.
- Source whitespace between inline-block elements can appear as a gap.
- Items wrap when their combined widths and spaces do not fit.
- Flexbox is often easier when a layout needs precise gaps and alignment.

| [Previous: Create Classic Float-Based Layouts](082-create-classic-float-based-layouts.md) | [Next: Align Elements Across a Page](084-align-elements-across-a-page.md) |
| --- | ---: |
## References

- [inline-block](https://developer.mozilla.org/en-US/docs/Web/CSS/display#inline-block)
