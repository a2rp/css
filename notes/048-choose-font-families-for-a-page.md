| [Previous: Add Depth with Text Shadows](047-add-depth-with-text-shadows.md) | [Next: Use Common System Font Choices](049-use-common-system-font-choices.md) |
| --- | ---: |

# 048 - Choose Font Families for a Page

**Course section:** CSS text and typography  
**Prerequisites:** Chapter 041 - Style Text with CSS  
**Core idea:** `font-family` sets the typeface and should include fallback choices that end with a generic family.

---

## Choose a font family

```css
body {
    font-family: Arial, sans-serif;
}

article {
    font-family: Georgia, serif;
}
```

The browser tries family names from left to right. If the first family is unavailable, it tries the next. The final generic family asks the browser for a suitable font category.

## Generic font families

Common generic families include:

- `serif` - letterforms with small finishing strokes.
- `sans-serif` - letterforms without those finishing strokes.
- `monospace` - characters use equal-width spacing.
- `cursive` - a handwriting-inspired family.
- `fantasy` - a decorative display family.
- `system-ui` - the platform's interface font family.

The exact typeface chosen for a generic family can differ by operating system and browser.

## Quote family names when needed

Family names containing spaces should be quoted:

```css
.interface {
    font-family: "Trebuchet MS", Arial, sans-serif;
}

.code {
    font-family: "Courier New", Courier, monospace;
}
```

Single-word names do not need quotes, though consistency is useful. Use a generic fallback so the browser can still choose a font if none of the named families are available.

## Inheritance and component choices

Text usually inherits its font family from its parent. Set a sensible base family on `body`, then override it for a specific component only when the visual role calls for it:

```css
body {
    font-family: system-ui, sans-serif;
}

code,
pre {
    font-family: "Courier New", monospace;
}
```

Limit the number of families in a design. Many competing typefaces can make a page feel disjointed.

## Practice exercises

1. Set a sans-serif family on the body.
2. Add a serif fallback stack to an article title.
3. Explain why a font stack contains more than one family.
4. Add quotes around a family name that contains a space.
5. End a font stack with `monospace` for code.
6. Compare `serif` and `sans-serif` text on the same page.
7. Use `system-ui` for interface controls.
8. Create a distinct monospace style for an inline code sample.
9. Explain why the selected generic font may differ by operating system.
10. Add a generic fallback to a stack that is missing one.
11. Set a base font on `body` and override it only on code.
12. Explain how font family inheritance works for child text.
13. Correct a family name with spaces that is missing quotation marks.
14. Build a short fallback stack with two named families and one generic family.
15. Choose a family for a long article and check readability.
16. Choose a family for a compact navigation label.
17. Remove unnecessary font-family overrides from nested components.
18. Compare monospace and proportional text for a short data table.
19. Explain why having many unrelated families can weaken visual consistency.
20. Inspect your page and list the computed family stack for body copy and code.

## Coding challenges

### Challenge 1 - Reading and code fonts

Create an article with a readable body font and a monospace code sample. Include appropriate fallback stacks for both.

### Challenge 2 - Three family categories

Build a specimen showing serif, sans-serif, and monospace text. Label the generic category and describe a suitable use for each.

### Challenge 3 - Font inheritance map

Set a body family and create nested headings, paragraphs, and code. Override only the elements that need a distinct family.

### Challenge 4 - Fallback simulation

Use a fictional first family name followed by common fallbacks. Observe which family the browser uses and explain why fallback order matters.

### Challenge 5 - Family cleanup

Create a page with too many font-family overrides. Refactor it to one base stack and one intentional display or code stack.

## Quick review

- `font-family` sets the typeface using an ordered list of choices.
- Family names with spaces need quotes.
- End each stack with a generic family such as `serif`, `sans-serif`, or `monospace`.
- Font family usually inherits, so set a base and override selectively.

| [Previous: Add Depth with Text Shadows](047-add-depth-with-text-shadows.md) | [Next: Use Common System Font Choices](049-use-common-system-font-choices.md) |
| --- | ---: |
## References

- [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family)
