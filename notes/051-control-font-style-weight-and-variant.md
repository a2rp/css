| [Previous: Build Reliable Font Fallbacks](050-build-reliable-font-fallbacks.md) | [Next: Choose Responsive Font Sizes](052-choose-responsive-font-sizes.md) |
| --- | ---: |

# 051 - Control Font Style, Weight, and Variant

**Course section:** CSS text and typography  
**Prerequisites:** Chapters 048 to 050 - Font families and fallback stacks  
**Core idea:** Font style, weight, and variant properties control slant, stroke emphasis, and small-cap presentation.

---

## Set normal, italic, or oblique style

`font-style` accepts `normal`, `italic`, or `oblique`:

```css
.emphasis { font-style: italic; }
.upright { font-style: normal; }
.slanted { font-style: oblique; }
```

Italic often uses a designed italic face, while oblique generally slants an upright face. The exact result depends on which font faces are available.

## Set font weight

`font-weight` controls the thickness of letter strokes:

```css
.regular { font-weight: 400; }
.medium { font-weight: 500; }
.bold { font-weight: 700; }
```

Common keywords are `normal` and `bold`. Numeric values often range from 100 to 900 in steps of 100, but a chosen font may not provide every weight. The browser may select or synthesize the closest available face.

## Use small caps

`font-variant: small-caps` displays lowercase letters as smaller capital forms when the font supports them:

```css
.chapter-label {
    font-variant: small-caps;
}
```

Small caps can add a quiet editorial treatment to short labels. They should not replace correct source casing for acronyms or names.

## Inheritance and emphasis

These properties inherit through text content. Use semantic HTML such as `<em>` and `<strong>` when meaning or emphasis is part of the content, then use CSS to control its appearance. Do not use italic or bold styling as a replacement for semantic meaning.

```css
em { font-style: italic; }
strong { font-weight: 700; }
```

## Practice exercises

1. Set a paragraph to italic.
2. Reset a nested label to normal font style.
3. Set a heading to weight 700.
4. Compare `normal`, `italic`, and `oblique` on the same family.
5. Use numeric weights 400, 500, and 700 in a type specimen.
6. Explain how a font with only a few weights may render an unavailable weight.
7. Apply small caps to a short chapter label.
8. Explain why acronyms should be correctly written in the source.
9. Use `<em>` for meaningful emphasis and style it with CSS.
10. Use `<strong>` for important text and set its font weight.
11. Compare the visual result of `bold` with numeric 700.
12. Create a weight scale using 300, 400, 500, 600, and 700.
13. Identify whether italic or oblique is being used in a font sample.
14. Reset an italic child inside a component using `font-style: normal`.
15. Choose a subtle weight for metadata and a stronger one for headings.
16. Inspect the rendered font face when a weight is unavailable.
17. Explain why weight values do not always look identical across families.
18. Use small caps on a short label and keep body copy unchanged.
19. Create a semantic emphasis example with a custom style.
20. Review a page and ensure visual emphasis aligns with content meaning.

## Coding challenges

### Challenge 1 - Font weight specimen

Create a labeled specimen of at least five numeric font weights using one family. Note which values the selected font actually provides.

### Challenge 2 - Editorial emphasis

Build a short article with emphasized terms, strong warnings, and small-cap labels. Use semantic HTML for meaning and CSS for presentation.

### Challenge 3 - Style comparison

Show normal, italic, and oblique text with the same font family. Compare the shapes and explain which style is appropriate for an emphasis sample.

### Challenge 4 - Weight hierarchy

Create a page with a title, section headings, body text, and captions. Use a restrained weight hierarchy that remains clear without relying on size alone.

### Challenge 5 - Semantic cleanup

Start with decorative `<b>` and `<i>` elements used everywhere. Replace meaningful emphasis with `<strong>` and `<em>` where appropriate, then style their appearance consistently.

## Quick review

- `font-style` controls upright and slanted text.
- `font-weight` controls stroke emphasis and may depend on available font faces.
- Numeric font weights commonly range from 100 to 900.
- `font-variant: small-caps` changes the display of lowercase letters when supported.
- Use semantic emphasis elements when emphasis carries meaning.

| [Previous: Build Reliable Font Fallbacks](050-build-reliable-font-fallbacks.md) | [Next: Choose Responsive Font Sizes](052-choose-responsive-font-sizes.md) |
| --- | ---: |
## References

- [font-style, font-weight, and font-variant](https://developer.mozilla.org/en-US/docs/Web/CSS/font)
