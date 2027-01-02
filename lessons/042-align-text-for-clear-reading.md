| [Previous: Style Text with CSS](041-style-text-with-css.md) | [Next: Add Lines and Accents to Text](043-add-lines-and-accents-to-text.md) |
| --- | ---: |

# 042 - Align Text for Clear Reading

**Course section:** CSS text and typography  
**Prerequisites:** Chapter 041 - Style Text with CSS  
**Core idea:** `text-align` controls how inline content is aligned inside a block, while direction-aware values follow the text flow.

---

## Common text alignment values

```css
.left { text-align: left; }
.center { text-align: center; }
.right { text-align: right; }
.justified { text-align: justify; }
```

The alignment applies to inline content inside the block, including text and inline-level children. It does not move the block itself. To center a block with a limited width, use auto margins or a layout method.

## Start and end alignment

`start` and `end` are direction-aware values:

```css
.label { text-align: start; }
.trailing-note { text-align: end; }
```

In a left-to-right context, start is left and end is right. In a right-to-left context, they switch. These values work well for multilingual content where physical left or right may not be the text's beginning or end.

## Justified text

`justify` stretches lines so both edges align, except typically the final line. Large spaces can appear in short columns or when text has long unbreakable words. Use it only when the line width and language make the result comfortable to read.

```css
.long-form {
    max-width: 68ch;
    text-align: justify;
}
```

For most web paragraphs, left or start alignment is an easier default to scan.

## Align a block, not its text

To center a block itself, set a width limit and center its margins:

```css
.article {
    width: min(100%, 42rem);
    margin-inline: auto;
}
```

The `text-align` property changes the inline content inside `.article`; it does not center the article box.

## Direction metadata

Set document or content direction in HTML when the language requires it:

```html
<p lang="ar" dir="rtl">مرحبا بكم في صفحة الملاحظات.</p>
```

CSS can adjust text alignment, but direction is part of how text and punctuation flow. Avoid using `direction: rtl` only to visually move a component to the right.

## Practice exercises

1. Center the text inside a page title block.
2. Right-align a short date label.
3. Explain why `text-align: center` does not center the block itself.
4. Use `text-align: start` for a navigation label.
5. Explain how start and end change in a right-to-left context.
6. Compare left alignment with justified alignment on a narrow paragraph.
7. Set a maximum line width before testing justified text.
8. Center a constrained article box using auto inline margins.
9. Center the text within the centered article as a separate choice.
10. Use `dir="rtl"` on a right-to-left language sample.
11. Explain why direction should be specified on content when needed.
12. Use `text-align-last` to align the final line of a paragraph.
13. Write a paragraph with long words and inspect its justified spacing.
14. Use start and end to align labels in a multilingual component.
15. Create a centered heading and a start-aligned body paragraph.
16. Correct a layout that uses text-align to try to move a card box.
17. Explain how inline children are affected by text alignment.
18. Choose a readable alignment for a long article.
19. Compare start alignment to physical left alignment in RTL direction.
20. Review a page and make alignment choices consistent with content purpose.

## Coding challenges

### Challenge 1 - Article alignment

Create an article with a centered title, start-aligned body copy, and end-aligned date. Constrain the article width separately from its text alignment.

### Challenge 2 - Direction-aware labels

Build a small information card with labels aligned to start and values aligned to end. Test the card in both left-to-right and right-to-left direction.

### Challenge 3 - Justified text test

Create two justified text columns with different widths. Compare the gaps and choose whether justification is suitable for either one.

### Challenge 4 - Text versus box alignment

Show a narrow content block inside a wide page. Center the block with margins, then independently change the alignment of the text inside it.

### Challenge 5 - Multilingual snippet

Create a page with one left-to-right paragraph and one right-to-left paragraph. Mark language and direction in the HTML and make the surrounding layout remain stable.

## Quick review

- `text-align` positions inline content inside a block.
- `start` and `end` follow the text direction.
- Justified text can create uneven word gaps, especially in narrow columns.
- Center a block with layout and margins, not text alignment.
- Set direction as document or content metadata when the language requires it.

| [Previous: Style Text with CSS](041-style-text-with-css.md) | [Next: Add Lines and Accents to Text](043-add-lines-and-accents-to-text.md) |
| --- | ---: |
## References

- [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align)
