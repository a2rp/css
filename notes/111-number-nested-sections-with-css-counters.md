| [Previous: Number Sections with CSS Counters](110-number-sections-with-css-counters.md) | [Next: Choose CSS Units for Layouts](112-choose-css-units-for-layouts.md) |
| --- | ---: |

# 111 - Number Nested Sections with CSS Counters

**Course section:** CSS details and page structure  
**Prerequisites:** Chapter 110 - Number Sections with CSS Counters  
**Core idea:** Nested counters create hierarchical labels such as 1, 1.1, and 1.1.1 for nested sections.

---

## Why nested counters?

A document can contain sections, subsections, and smaller topics. A single counter can number one level, but it does not express the parent-child path. CSS provides `counters()` to join the values of nested counters with a chosen separator.

## Nested markup

```html
<ol class="contents">
    <li class="chapter">
        <h2>Getting ready</h2>
        <ol>
            <li><h3>Choose a goal</h3></li>
            <li><h3>Gather materials</h3></li>
        </ol>
    </li>
    <li class="chapter">
        <h2>Making a draft</h2>
        <ol>
            <li><h3>Arrange the parts</h3></li>
        </ol>
    </li>
</ol>
```

## Reset a counter at every nesting level

```css
.contents {
    counter-reset: section;
    list-style: none;
    padding: 0;
}

.contents li {
    counter-increment: section;
    counter-reset: subsection;
}

.contents > li > h2::before {
    content: counter(section) " ";
}

.contents li li {
    counter-increment: subsection;
}

.contents li li > h3::before {
    content: counter(section) "." counter(subsection) " ";
}
```

This shows a fixed two-level scheme. When nesting can continue to an unknown depth, use one counter name at each nested list level and the `counters()` function.

## Use `counters()` for arbitrary depth

```css
.outline,
.outline ol {
    counter-reset: item;
    list-style: none;
}

.outline li {
    counter-increment: item;
}

.outline li > h2::before,
.outline li > h3::before,
.outline li > h4::before {
    content: counters(item, ".") " ";
    font-variant-numeric: tabular-nums;
}
```

`counter(item)` returns the current value at one level. `counters(item, ".")` returns the values from all active levels separated by a period, such as `2.1.3`.

## Give levels visual hierarchy

The numbering and indentation are separate concerns. Use layout properties for spacing and typography for hierarchy:

```css
.outline {
    padding-inline-start: 0;
}

.outline ol {
    margin-block: 0.5rem 0.75rem;
    padding-inline-start: 1.5rem;
}

.outline h2,
.outline h3,
.outline h4 {
    margin: 0.4rem 0;
}

.outline ol ol {
    border-inline-start: 1px solid #cbd5e1;
}
```

Use the real heading levels that match the document structure. Do not pick heading levels only to get a particular font size.

## Common mistakes

- Forgetting to reset the counter for each nested list.
- Using `counter()` where the entire parent path is needed.
- Resetting the same counter on a selector that matches every item and unintentionally restarting it.
- Styling headings in generated content while leaving the actual headings out of HTML.
- Creating deeply nested outlines that are hard to navigate.

## Exercises

1. Create two top-level sections, each with two subsections.
2. Use a dot to format hierarchical values such as 1.2.
3. Add a third nesting level and generate a value such as 1.2.1.
4. Replace `counter()` with `counters()` and compare the output.
5. Change the separator to a hyphen.
6. Style nested levels with different text sizes while keeping the semantic headings appropriate.
7. Add another top-level section between existing sections.
8. Confirm that child counters restart under each new parent.
9. Use a border or indentation to clarify each level.
10. Inspect how numbering behaves if a nested list is empty.
11. Try a custom counter style for the final level.
12. Keep the headings understandable if CSS is disabled.

## Coding challenges

### Challenge 1 - Learning path outline

Build a three-level learning path with at least two sections, two topics per section, and two tasks under one topic. Generate the complete dotted numbers with `counters()`.

### Challenge 2 - Policy document

Create a small policy outline with two nesting levels. Use CSS counters for numbering and HTML heading levels for structure. Keep the labels and body text meaningful without CSS.

### Challenge 3 - Numbering comparison

Show the same outline with simple per-level numbers and full hierarchical numbers. Explain which is easier to reference and why.

## Quick review

- Nested lists create nested counter scopes.
- `counter()` prints the current counter at one level.
- `counters()` joins active values from every level.
- Heading structure belongs in HTML; numbering is presentation.

| [Previous: Number Sections with CSS Counters](110-number-sections-with-css-counters.md) | [Next: Choose CSS Units for Layouts](112-choose-css-units-for-layouts.md) |
| --- | ---: |
## References

- [counter-reset](https://developer.mozilla.org/en-US/docs/Web/CSS/counter-reset)
