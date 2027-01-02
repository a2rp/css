| [Previous: Use Common System Font Choices](049-use-common-system-font-choices.md) | [Next: Control Font Style, Weight, and Variant](051-control-font-style-weight-and-variant.md) |
| --- | ---: |

# 050 - Build Reliable Font Fallbacks

**Course section:** CSS text and typography  
**Prerequisites:** Chapters 048 and 049 - Font families and system choices  
**Core idea:** A font stack provides ordered alternatives so text remains available when a preferred typeface cannot be used.

---

## A font stack is an ordered list

The browser checks each family from left to right and uses an available match:

```css
body {
    font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
}
```

The stack first requests `Avenir Next`, then tries alternatives, then falls back to a generic sans-serif. Put the most preferred family first and the broad category last.

## Match the generic category

Use a generic fallback that fits the intended family:

```css
.reading-copy {
    font-family: Georgia, "Times New Roman", serif;
}

.code-sample {
    font-family: "SFMono-Regular", Consolas, "Liberation Mono", monospace;
}
```

Serif text should generally end in `serif`, interface text in `sans-serif` or `system-ui`, and code in `monospace`.

## Quote names with spaces

```css
.heading {
    font-family: "Palatino Linotype", "Book Antiqua", Palatino, serif;
}
```

Family names containing spaces need quotes. If a name is misspelled or unavailable, the browser continues to the next entry.

## Test a fallback

Temporarily place an unavailable family first to see the next fallback. Inspect the rendered font in browser developer tools. Check line wrapping, button widths, and component heights because different font metrics can change layout.

```css
.demo {
    font-family: "Font That Is Not Installed", Arial, sans-serif;
}
```

Do not put a made-up name in a production stack except as a test. A fallback is a planned alternative, not an error recovery for broken content.

## Keep layout tolerant of font changes

Prefer flexible widths, natural heights, and line-height values that scale with the font. Avoid fixed heights that assume the preferred font will always be present. When a custom web font is loaded later, a fallback can display first and then be replaced, so compare their shapes and line lengths where stability matters.

## Practice exercises

1. Write a font stack with two sans-serif choices and a generic fallback.
2. Write a serif stack with a quoted family name.
3. Create a monospace stack for a code block.
4. Explain why the generic family belongs at the end.
5. Correct a stack whose generic family comes before its named alternatives.
6. Add quotes around a family name containing spaces.
7. Add a fallback when a preferred family is unavailable.
8. Use developer tools to inspect the rendered font.
9. Explain how a fallback font can change line wrapping.
10. Replace a fixed-height paragraph panel with natural height.
11. Choose the right generic family for code text.
12. Test a made-up family name and observe the next fallback.
13. Build a system-ui fallback stack for interface text.
14. Explain why font fallback is not the same as loading a web font.
15. Compare two fallback families for similar visual proportions.
16. Check a button label's width under two font families.
17. Keep a custom font stack to a small number of intentional choices.
18. Correct an unquoted multiword family name.
19. Add a fallback for an italic serif heading.
20. Review a stylesheet and ensure each stack ends with a suitable generic family.

## Coding challenges

### Challenge 1 - Robust reading stack

Create a long-form article with a preferred serif family, at least two fallbacks, and a final generic family. Make the layout adapt to different text widths.

### Challenge 2 - Code font stack

Build code examples using a monospace stack. Test a missing preferred font and ensure indentation and overflow remain understandable.

### Challenge 3 - Fallback simulation

Use an unavailable first family and two available alternatives. Inspect the computed font and explain the order the browser follows.

### Challenge 4 - Font metric resilience

Create a navigation bar and card grid. Test at least two font families and revise fixed dimensions that cause wrapping or clipping.

### Challenge 5 - Stack audit

Review a sample page's font declarations. Quote multiword names, remove unnecessary choices, and add an appropriate generic fallback to each stack.

## Quick review

- Font families are tried from left to right.
- Put preferred names first and a matching generic family last.
- Quote names that contain spaces.
- Font metrics can change wrapping and component dimensions.
- Flexible layout helps content survive missing or substituted fonts.

| [Previous: Use Common System Font Choices](049-use-common-system-font-choices.md) | [Next: Control Font Style, Weight, and Variant](051-control-font-style-weight-and-variant.md) |
| --- | ---: |
## References

- [Font family fallback list](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family)
