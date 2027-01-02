| [Previous: Add Space Between an Outline and Its Border](040-add-space-between-outline-and-border.md) | [Next: Align Text for Clear Reading](042-align-text-for-clear-reading.md) |
| --- | ---: |

# 041 - Style Text with CSS

**Course section:** CSS text and typography  
**Prerequisites:** Chapters 012 to 015 - CSS color values  
**Core idea:** Text properties control how written content is aligned, decorated, transformed, spaced, and shaded.

---

## Text color and alignment

The `color` property sets text color. `text-align` positions inline content within its block container:

```css
.article-title {
    color: #243d35;
    text-align: left;
}

.caption {
    text-align: center;
}
```

Common alignment values are `left`, `right`, `center`, and `justify`. In a long paragraph, justified text can create uneven word spacing, so use it only when it improves readability for the chosen line length.

## Decoration and transformation

`text-decoration` can draw an underline, overline, or line through text. `text-transform` changes how letters appear without changing the source text:

```css
.external-link { text-decoration: underline; }
.eyebrow { text-transform: uppercase; }
.completed { text-decoration: line-through; }
```

Do not remove link underlines without providing another clear visual distinction. Avoid using uppercase transformation for long passages because it can reduce readability.

## Spacing and line height

`letter-spacing` changes the space between characters, `word-spacing` changes the space between words, and `line-height` controls the distance between text lines:

```css
.eyebrow {
    letter-spacing: 0.12em;
}

.reading-copy {
    line-height: 1.65;
}
```

Unitless line height scales with the element's font size and is a useful default for paragraphs.

## Text shadows

`text-shadow` accepts horizontal offset, vertical offset, blur radius, and color:

```css
.display-title {
    text-shadow: 0 2px 8px rgb(0 0 0 / 25%);
}
```

Keep shadows subtle. A strong shadow can make letter edges muddy or reduce contrast.

## Text direction

For right-to-left language content, mark the language and direction in HTML where possible. CSS `direction` and `unicode-bidi` are specialized tools. Do not use direction just to move a left-to-right layout item; use layout alignment for that purpose.

## Practice exercises

1. Set a heading color and align it left.
2. Center a short caption under an image.
3. Explain why justified alignment can create uneven word gaps.
4. Underline a link using a text decoration property.
5. Transform a short label to uppercase.
6. Explain why CSS uppercase does not change the original text content.
7. Add a line-through style to a completed task label.
8. Set letter spacing on a short eyebrow label.
9. Set a unitless line-height for a paragraph.
10. Add subtle text shadow to a heading over a dark background.
11. Remove an overstrong shadow and compare legibility.
12. Keep link text identifiable when changing its decoration.
13. Create a right-aligned date label.
14. Compare `line-height: 1.4` and `line-height: 24px` on two font sizes.
15. Adjust word spacing on a short sample and describe the effect.
16. Use text-transform on a category label, not its long description.
17. Mark a right-to-left sample in HTML with direction metadata.
18. Explain why direction is not a substitute for layout alignment.
19. Use separate classes for title, body text, and caption treatments.
20. Review a text style and remove any effect that makes reading harder.

## Coding challenges

### Challenge 1 - Article typography

Style an article title, eyebrow, body copy, caption, and link. Use color, alignment, spacing, and decoration with readability as the priority.

### Challenge 2 - Task list states

Create a list with active and completed items. Use text decoration for completed items and include text or semantic state information beyond the visual line-through.

### Challenge 3 - Hero heading

Place a heading on a colored or image-backed hero. Use a restrained text shadow only if needed to keep the words readable.

### Challenge 4 - Alignment study

Show left, center, right, and justified paragraphs. Compare line lengths and choose the most comfortable reading treatment.

### Challenge 5 - Direction-aware content

Create a short right-to-left text sample and a left-to-right page layout. Mark the text direction appropriately and keep unrelated layout alignment controlled separately.

## Quick review

- CSS text properties control color, alignment, decoration, transformation, spacing, and shadow.
- Unitless `line-height` is useful for scalable text.
- Transform changes visual case, not the source text.
- Keep links distinguishable and text effects readable.
- Use document direction for language flow, not as a layout hack.

| [Previous: Add Space Between an Outline and Its Border](040-add-space-between-outline-and-border.md) | [Next: Align Text for Clear Reading](042-align-text-for-clear-reading.md) |
| --- | ---: |
## References

- [CSS text](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_text)
