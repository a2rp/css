| [Previous: Layer and Shape Box Shadows](136-layer-and-shape-box-shadows.md) | [Next: Load Custom Fonts Responsibly](138-load-custom-fonts-responsibly.md) |
| --- | ---: |

# 137 - Keep Long Text Readable

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 136 - Layer and Shape Box Shadows  
**Core idea:** Text wrapping, overflow, and line-breaking rules help content fit its layout without hiding or damaging meaningful words.

---

## Wrap long words and URLs

`overflow-wrap: anywhere` allows a long unbroken string to wrap when it would otherwise overflow:

```css
article {
    overflow-wrap: anywhere;
}
```

Use it on containers that may contain URLs, identifiers, or user-provided text. It adds break opportunities only when needed.

`word-break: break-all` can break text between any characters. This often harms normal reading, so reserve it for narrow cases where arbitrary breaks are required.

## Control line layout

```css
.article-copy {
    max-width: 68ch;
    line-height: 1.65;
    hyphens: auto;
}
```

Automatic hyphenation depends on correct language metadata and browser support. Set the document language in HTML and test the desired languages.

## Truncate a single line

```css
.file-name {
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}
```

The element needs a constrained inline size for an ellipsis to appear. Truncation hides text visually, so preserve a way to access the full name, such as a details view or accessible label.

## Clamp a multi-line preview

```css
.summary-preview {
    display: -webkit-box;
    overflow: hidden;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 3;
}
```

Line clamping is appropriate for a visual preview when the complete content is available elsewhere. Do not make important instructions available only in clipped text.

## Text direction and writing modes

Use `direction` and `writing-mode` when the language or design calls for them, not as decoration on ordinary left-to-right prose. Logical sizing and spacing properties adapt more reliably to different writing directions.

```css
.vertical-label {
    writing-mode: vertical-rl;
    text-orientation: mixed;
}
```

## Exercises

1. Put a long URL inside a narrow card and prevent overflow with `overflow-wrap`.
2. Compare `overflow-wrap: anywhere` and `word-break: break-all`.
3. Use `hyphens: auto` with an appropriate document language.
4. Create a one-line filename with an ellipsis.
5. Make the full filename accessible outside the clipped preview.
6. Create a three-line summary preview.
7. Test long words at 200% zoom.
8. Use logical properties in a layout that supports RTL text.
9. Create a vertical label with `writing-mode`.
10. Check how truncation behaves with a narrow container.
11. Ensure critical text is not hidden by a line clamp.
12. Test with long translated strings.

## Coding challenges

### Challenge 1 - File list

Create a responsive file list with long names. Keep row layout stable, show an ellipsis where needed, and provide a way to inspect the full name.

### Challenge 2 - Article summaries

Create cards with multi-line summaries. Ensure the full story text remains available on the destination page.

### Challenge 3 - International text

Test a page with long translated strings and right-to-left text. Use wrapping and logical properties so nothing is clipped.

## Quick review

- `overflow-wrap` can prevent long unbroken text from overflowing.
- `word-break: break-all` can harm readability.
- Ellipses and line clamping hide visible text and need a full-content path.
- Set correct language metadata for hyphenation and test translated layouts.

| [Previous: Layer and Shape Box Shadows](136-layer-and-shape-box-shadows.md) | [Next: Load Custom Fonts Responsibly](138-load-custom-fonts-responsibly.md) |
| --- | ---: |
## References

- [overflow-wrap](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow-wrap)
