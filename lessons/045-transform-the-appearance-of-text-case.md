| [Previous: Choose a Text Decoration Style](044-choose-a-text-decoration-style.md) | [Next: Control Space Between Text Characters and Lines](046-control-space-between-text-characters-and-lines.md) |
| --- | ---: |

# 045 - Transform the Appearance of Text Case

**Course section:** CSS text and typography  
**Prerequisites:** Chapter 041 - Style Text with CSS  
**Core idea:** `text-transform` changes the displayed capitalization of text without editing the source content.

---

## Transform to uppercase or lowercase

```css
.eyebrow {
    text-transform: uppercase;
}

.quiet-label {
    text-transform: lowercase;
}
```

The HTML text remains unchanged. CSS changes only its visual presentation, so copying or reading source text does not convert its stored characters.

## Capitalize words

```css
.place-name {
    text-transform: capitalize;
}
```

This capitalizes the first letter of each word according to CSS text processing. It does not know every proper name, acronym, or language-specific capitalization rule. Write important names and acronyms correctly in the HTML.

## Restore normal casing

Use `none` to avoid a transformation:

```css
button {
    text-transform: none;
}
```

This can be useful when a broad component rule transforms text but a particular label should preserve its written casing.

## Use casing sparingly

Uppercase can suit short category labels or compact buttons. Long uppercase passages are harder to read and take more horizontal space. Never use text transformation to correct inaccurate source text. Store content in the appropriate case and use CSS only for a presentational effect.

## Practice exercises

1. Transform a short eyebrow label to uppercase.
2. Transform a display-only label to lowercase.
3. Apply `capitalize` to a list of place names.
4. Explain why CSS transformation does not change the source text.
5. Write an acronym correctly in HTML and check its capitalized display.
6. Use `none` to restore normal casing on one button.
7. Compare a short uppercase label with a full uppercase paragraph.
8. Check whether uppercase text wraps earlier in a narrow button.
9. Create a category badge with uppercase presentation.
10. Explain why `capitalize` may not format every proper name correctly.
11. Use lowercase on an email address and compare the stored text.
12. Remove text-transform from a long article paragraph.
13. Create two labels that differ only by CSS transformation.
14. Keep a brand name's exact casing in HTML.
15. Reset a transformation applied by a parent or component rule.
16. Compare the browser's rendered text with the HTML source.
17. Choose a short UI label where uppercase adds hierarchy.
18. Explain why CSS should not be relied on to fix misspelled content.
19. Create a selector that transforms only `.eyebrow` elements.
20. Audit a page for long transformed text and improve readability.

## Coding challenges

### Challenge 1 - Editorial labels

Create article cards with a short uppercase category label, a correctly cased title, and normal body text. Keep the transformation scoped to the category.

### Challenge 2 - Brand casing

Write several brand names and acronyms in their correct source casing. Use CSS transformations only for decorative labels and explain why.

### Challenge 3 - Compact controls

Create buttons with uppercase labels. Test their width and readability on a narrow viewport, then adjust spacing without forcing overflow.

### Challenge 4 - Transform audit

Create a page that uses uppercase, lowercase, capitalize, and none. Add a note beside each sample describing whether the source HTML changed.

### Challenge 5 - International names

Build a list containing names with varied capitalization conventions. Keep each source name accurate and avoid relying on capitalize to repair them.

## Quick review

- `uppercase`, `lowercase`, and `capitalize` change displayed case.
- `none` applies no text transformation.
- CSS does not rewrite source text or repair proper names and acronyms.
- Keep long passages in normal casing for easier reading.

| [Previous: Choose a Text Decoration Style](044-choose-a-text-decoration-style.md) | [Next: Control Space Between Text Characters and Lines](046-control-space-between-text-characters-and-lines.md) |
| --- | ---: |
## References

- [text-transform](https://developer.mozilla.org/en-US/docs/Web/CSS/text-transform)
