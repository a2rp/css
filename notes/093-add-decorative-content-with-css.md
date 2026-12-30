| [Previous: Style First Lines and Letters in Text](092-style-first-lines-and-letters-in-text.md) | [Next: Adjust Image Transparency and Overlays](094-adjust-image-transparency-and-overlays.md) |
| --- | ---: |

# 093 - Add Decorative Content with CSS

**Course section:** CSS selectors and interaction  
**Prerequisites:** Chapter 092 - Style First Lines and Letters in Text  
**Core idea:** Use `::before` and `::after` with `content` for small decorative boxes, while keeping meaningful content in the HTML.

---

## Add content before or after an element

`::before` creates a generated child near the beginning of an element, while `::after` creates one at the end. A `content` declaration is required:

```css
.external-link::after {
    content: " ↗";
    font-size: 0.8em;
}
```

The generated symbol is decorative. The link text itself must still explain where it goes.

## Add a decorative shape

Use an empty string for a generated box that is styled entirely with CSS:

```css
.section-title::after {
    display: block;
    width: 3rem;
    height: 0.2rem;
    margin-block-start: 0.5rem;
    background-color: #24724b;
    content: "";
}
```

The pseudo-element is useful for an accent line or small decoration that does not need a separate HTML node.

## Read an attribute with `attr()`

`attr()` can insert an attribute value as generated text:

```html
<span class="file-tag" data-kind="PDF">Annual report</span>
```

```css
.file-tag::after {
    margin-inline-start: 0.5rem;
    color: #536779;
    content: "(" attr(data-kind) ")";
}
```

Use this for supplemental decoration or a repeated visual cue. Put essential labels and instructions in the HTML so they are available without generated content.

## Add quotation marks with CSS

Quotation marks can be decorative when the actual quote is in the document:

```css
.quotation::before {
    content: open-quote;
}

.quotation::after {
    content: close-quote;
}
```

The HTML should still identify the quotation with appropriate markup. Do not use pseudo-elements to insert a quote that is the only version of the content.

## Know where pseudo-elements apply

Generated `::before` and `::after` boxes behave like children of their originating element. They do not work on every element type, especially replaced elements such as images and form controls. Wrap an image in a regular element if it needs an overlay decoration.

## Practice exercises

1. Add an arrow after an external link with `::after`.
2. Add an accent line after a heading with an empty generated box.
3. Set a display value for a generated box and change its dimensions.
4. Use `attr(data-kind)` to display a file type.
5. Explain why generated content needs `content`.
6. Create decorative opening and closing quotation marks.
7. Keep the real quotation text in the HTML.
8. Remove the generated content and check that essential meaning remains.
9. Try adding `::before` to an image and observe the limitation.
10. Wrap an image in a regular element and add a decorative overlay to the wrapper.
11. Add spacing around a generated symbol with logical margins.
12. Explain which generated elements are decorative and which might be announced.
13. Replace a generated instruction with real HTML text.
14. Use a class to add a decorative status dot.
15. Review a page and remove pseudo-element text that carries essential information.

## Coding challenges

### Challenge 1 - File type labels

Create a list of file links with `data-kind` attributes. Use `::after` to display each file type, while keeping a clear link label in HTML.

### Challenge 2 - Editorial quote

Build a quotation block with decorative quote marks and an attribution. Keep the quote and author information in semantic HTML.

### Challenge 3 - Section accents

Create a documentation page with headings that receive a short accent line from `::after`. Ensure the decoration does not replace or overlap the heading text.

## Quick review

- `::before` and `::after` create generated child boxes.
- Generated content requires a `content` declaration.
- `content: ""` can create a decorative shape styled with CSS.
- `attr()` can display an attribute value as supplemental generated text.
- Essential information belongs in HTML, not only in generated content.

| [Previous: Style First Lines and Letters in Text](092-style-first-lines-and-letters-in-text.md) | [Next: Adjust Image Transparency and Overlays](094-adjust-image-transparency-and-overlays.md) |
| --- | ---: |
## References

- [Generated content](https://developer.mozilla.org/en-US/docs/Web/CSS/content)
