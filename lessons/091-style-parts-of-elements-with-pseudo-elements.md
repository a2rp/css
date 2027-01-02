| [Previous: Select Elements by Their Structure](090-select-elements-by-their-structure.md) | [Next: Style First Lines and Letters in Text](092-style-first-lines-and-letters-in-text.md) |
| --- | ---: |

# 091 - Style Parts of Elements with Pseudo-Elements

**Course section:** CSS selectors and interaction  
**Prerequisites:** Chapter 090 - Select Elements by Their Structure  
**Core idea:** Use pseudo-elements to style a part of an element or add decorative generated content without adding a separate HTML element.

---

## Pseudo-class or pseudo-element?

A pseudo-class selects an element in a state or structural position. A pseudo-element targets a part of an element or a generated box. Modern pseudo-elements use two colons:

```css
a:hover {
    color: #174f85;
}

p::first-line {
    font-weight: 700;
}
```

The first selector describes a link state. The second targets the first rendered line of a paragraph.

## Style selected text

`::selection` styles the portion of text a person highlights:

```css
::selection {
    color: #fff;
    background-color: #174f85;
}
```

Keep selected text readable. Browsers limit the properties allowed on some highlight pseudo-elements.

## Style list markers and placeholders

`::marker` targets a list item's marker. `::placeholder` targets placeholder text inside a form control:

```css
li::marker {
    color: #a24d13;
}

input::placeholder {
    color: #586b7d;
    opacity: 1;
}
```

Placeholder text is a hint, not a replacement for a visible label. Make its contrast adequate while keeping it visually distinct from entered text.

## Add a decorative before or after box

`::before` and `::after` create generated child boxes on an element. They usually need a `content` declaration:

```css
.external-link::after {
    content: " ↗";
    font-size: 0.85em;
}
```

Use generated content for decoration such as a small symbol or accent. Put meaningful words and essential information in HTML so they remain available when styles are unavailable.

## Choose the right tool

Pseudo-elements can reduce purely decorative markup. Use an HTML element when the content has meaning, needs its own accessible name, or must be controlled independently. Do not use generated content as the only label for a button or link.

## Practice exercises

1. Style the first line of a paragraph with `::first-line`.
2. Style selected text with `::selection`.
3. Change a list marker with `::marker`.
4. Style placeholder text with `::placeholder`.
5. Add a decorative symbol after an external link.
6. Explain why generated content needs a `content` declaration.
7. Compare the syntax of a pseudo-class and pseudo-element.
8. Remove a pseudo-element's `content` and observe the result.
9. Check selected text for readable foreground and background colors.
10. Add a visible label to an input that also has placeholder text.
11. Explain why essential instructions belong in HTML, not generated content.
12. Use `::before` for a decorative accent line.
13. Use `::after` for a small status decoration.
14. Identify which generated decorations should be hidden from assistive technology.
15. Choose a real HTML element or pseudo-element for six content examples.

## Coding challenges

### Challenge 1 - External link cue

Create a set of external links and add a decorative arrow with `::after`. Keep each link label meaningful without the generated symbol.

### Challenge 2 - Reading styles

Create a reading page that styles the first line, selected text, and list markers. Keep each effect subtle and readable.

### Challenge 3 - Labeled form field

Build a form field with a visible label and a placeholder hint. Style the placeholder, then explain why the placeholder cannot replace the label.

## Quick review

- Pseudo-elements target parts of elements or generated boxes.
- Modern pseudo-element syntax uses two colons.
- `::before` and `::after` usually need `content` to create a box.
- Use generated text for decoration, not essential information or control names.
- `::marker`, `::placeholder`, and `::selection` target specific rendered parts.

| [Previous: Select Elements by Their Structure](090-select-elements-by-their-structure.md) | [Next: Style First Lines and Letters in Text](092-style-first-lines-and-letters-in-text.md) |
| --- | ---: |
## References

- [Pseudo-elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)
