| [Previous: Stop Floats from Affecting Following Content](081-stop-floats-from-affecting-following-content.md) | [Next: Place Elements Side by Side with Inline-Block](083-place-elements-side-by-side-with-inline-block.md) |
| --- | ---: |

# 082 - Create Classic Float-Based Layouts

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 081 - Stop Floats from Affecting Following Content  
**Core idea:** Read and build older float-based columns, then understand how their sizing and clearing rules differ from modern layout systems.

---

## Build a two-column float layout

Older pages often used floats to create columns. Use border-box sizing so padding and borders are included in the declared percentages:

```html
<main class="legacy-layout">
    <aside class="legacy-layout__sidebar">Course topics</aside>
    <section class="legacy-layout__main">Lesson content</section>
</main>
```

```css
.legacy-layout {
    display: flow-root;
}

.legacy-layout__sidebar {
    float: left;
    width: 28%;
    padding: 1rem;
}

.legacy-layout__main {
    float: left;
    width: 72%;
    padding: 1rem;
}
```

Floated columns need widths that fit together. Without border-box sizing, padding and borders may make their combined width exceed the container.

## Add a gap between columns

Subtract some space from the column widths or add a wrapper grid today. With floats, percentage widths plus margins need careful arithmetic:

```css
.legacy-layout__sidebar {
    width: 27%;
    margin-inline-end: 2%;
}

.legacy-layout__main {
    width: 71%;
}
```

The widths and margins must fit inside the parent. If they add up to more than the available width, the later float may move to the next line.

## Clear the layout on small screens

Floats can be returned to normal flow at a small breakpoint:

```css
@media (max-width: 42rem) {
    .legacy-layout__sidebar,
    .legacy-layout__main {
        float: none;
        width: auto;
        margin: 0;
    }
}
```

This makes a simple stacked layout. For modern multi-column interfaces, grid and flexbox usually need less width arithmetic and provide more direct alignment controls.

## Recognize the old clearfix approach

Older examples may add a clearing element after float columns or use a pseudo-element clearfix:

```css
.legacy-layout::after {
    display: table;
    clear: both;
    content: "";
}
```

The parent can now use `display: flow-root` to contain floated children more directly.

## Compare with grid

The same two-column design is simpler with grid:

```css
.modern-layout {
    display: grid;
    grid-template-columns: minmax(12rem, 1fr) minmax(0, 3fr);
    gap: 1.25rem;
}

@media (max-width: 42rem) {
    .modern-layout {
        grid-template-columns: 1fr;
    }
}
```

Understanding floats helps maintain older stylesheets, while grid or flexbox is usually a clearer choice for new page layout.

## Practice exercises

1. Build a sidebar and main column with floats.
2. Make the parent contain the floated columns with `flow-root`.
3. Apply border-box sizing to both columns.
4. Calculate column widths and margins so they fit within the parent.
5. Observe what happens when their total width is too large.
6. Add a narrow-screen rule that removes the floats.
7. Replace a clearfix pseudo-element with `flow-root`.
8. Recreate the same layout with CSS grid.
9. Compare the responsive rules for float and grid versions.
10. Explain why floats were used for columns in older layouts.
11. Use a float only for text wrapping in a new example.
12. Add borders and padding without causing columns to wrap unexpectedly.
13. Build three columns and calculate their widths.
14. Inspect an older float layout and locate its clearing technique.
15. Decide whether a design should use a float, flexbox, or grid.

## Coding challenges

### Challenge 1 - Legacy course page

Create a two-column course page with a topic sidebar and lesson content using floats. Contain the floats and stack the columns at a narrow breakpoint.

### Challenge 2 - Float versus grid

Build the same course page once with floats and once with grid. Compare width calculations, gaps, clearing, and responsive behavior.

### Challenge 3 - Maintain an old layout

Create a three-column float layout with a clearfix. Then modernize only the float containment with `flow-root` and document the difference in the CSS.

## Quick review

- Float-based columns require width calculations and float containment.
- Padding and borders affect total width unless border-box sizing is used.
- Breakpoints can remove floats and stack columns.
- `flow-root` can replace older float containment patterns.
- Use grid or flexbox for new general-purpose layouts; understand floats for text wrapping and legacy styles.

| [Previous: Stop Floats from Affecting Following Content](081-stop-floats-from-affecting-following-content.md) | [Next: Place Elements Side by Side with Inline-Block](083-place-elements-side-by-side-with-inline-block.md) |
| --- | ---: |
## References

- [CSS layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout)
