| [Previous: Match Elements with Attribute Selectors](103-match-elements-with-attribute-selectors.md) | [Next: Style Forms as Clear Interface Groups](105-style-forms-as-clear-interface-groups.md) |
| --- | ---: |

# 104 - Match Attribute Values with CSS

**Course section:** CSS selectors and forms  
**Prerequisites:** Chapter 103 - Match Elements with Attribute Selectors  
**Core idea:** Use attribute substring operators to match prefixes, suffixes, included text, and optional case behavior in attribute values.

---

## Match a prefix with `^=`

The `^=` operator matches an attribute value that begins with the specified text:

```css
a[href^="https://"] {
    text-decoration-style: dotted;
}
```

This can identify secure external destinations. It does not verify whether a destination is safe or correct.

## Match a suffix with `$=`

The `$=` operator matches a value that ends with the specified text:

```css
a[href$=".pdf"]::after {
    content: " PDF";
    font-size: 0.8em;
}
```

Keep the actual link label meaningful. The generated suffix is supplemental and may not replace a visible file description.

## Match included text with `*=`

The `*=` operator matches when the substring appears anywhere in the value:

```css
img[src*="thumbnail"] {
    border: 1px solid #c4ced7;
}
```

Substring matching can also match unintended values. Prefer exact or more specific matching when possible.

## Use case-sensitivity modifiers

Add `i` before the closing bracket to request an ASCII case-insensitive match, or `s` to request an ASCII case-sensitive match:

```css
a[href$=".PDF" i] {
    font-weight: 700;
}

[data-code="A7" s] {
    outline: 1px solid #1559a6;
}
```

Without a modifier, matching behavior depends on the attribute and its rules. Do not assume every HTML attribute value uses the same case behavior.

## Choose a precise operator

The substring operators solve different match jobs:

| Operator | Meaning | Example |
| --- | --- | --- |
| `^=` | Starts with | `[href^="mailto:"]` |
| `$=` | Ends with | `[href$=".pdf"]` |
| `*=` | Contains text anywhere | `[src*="small"]` |
| `~=` | Contains a whole whitespace-separated token | `[class~="card"]` |
| `|=` | Exact value or followed by a hyphen | `[lang|="fr"]` |

Keep selectors narrow so a style does not unexpectedly match unrelated content.

## Practice exercises

1. Select links whose `href` begins with `mailto:`.
2. Select image sources that end in `.webp`.
3. Select links whose value contains `download`.
4. Add an `i` modifier to match `.PDF` without case sensitivity.
5. Add an `s` modifier to request a case-sensitive match.
6. Compare `^=`, `$=`, and `*=` with the same sample value.
7. Explain why substring matching can select unintended values.
8. Use `~=` to match one class token in a class list.
9. Use `|=` to match a language prefix and its hyphenated variant.
10. Create two URLs, one matching a prefix and one not matching it.
11. Create file links with several extensions and style only PDF links.
12. Test selector behavior with uppercase and lowercase file extensions.
13. Add a descriptive file label instead of relying on generated content.
14. Scope a substring selector to a particular component.
15. Choose the narrowest operator for five attribute matching tasks.

## Coding challenges

### Challenge 1 - File link collection

Create links to PDF, HTML, and image files. Use suffix selectors to style each file type and keep every link label descriptive.

### Challenge 2 - Protocol indicators

Build a small list containing email, telephone, internal, and secure external links. Use prefix selectors to distinguish them without changing their destinations.

### Challenge 3 - Selector precision test

Create several data attribute values that are similar. Compare exact, prefix, suffix, and substring selectors and identify where a broad selector matches too much.

## Quick review

- `^=` matches the beginning of an attribute value.
- `$=` matches the end of a value and `*=` matches contained text.
- `i` and `s` modifiers request ASCII case-insensitive or case-sensitive matching.
- `~=` matches a complete whitespace-separated token and `|=` matches a hyphenated prefix.
- Prefer a precise selector and descriptive HTML labels.

| [Previous: Match Elements with Attribute Selectors](103-match-elements-with-attribute-selectors.md) | [Next: Style Forms as Clear Interface Groups](105-style-forms-as-clear-interface-groups.md) |
| --- | ---: |
## References

- [Attribute selector value matching](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors)
