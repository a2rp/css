| [Previous: Choose Font Families for a Page](048-choose-font-families-for-a-page.md) | [Next: Build Reliable Font Fallbacks](050-build-reliable-font-fallbacks.md) |
| --- | ---: |

# 049 - Use Common System Font Choices

**Course section:** CSS text and typography  
**Prerequisites:** Chapter 048 - Choose Font Families for a Page  
**Core idea:** Familiar system fonts can provide a dependable starting point, but a font stack still needs fallbacks because installed fonts vary.

---

## What people mean by web-safe fonts

The phrase “web-safe font” commonly describes typefaces that are widely available across many computers. Availability is not guaranteed on every device, so use a fallback stack rather than relying on one name.

```css
body {
    font-family: Arial, Helvetica, sans-serif;
}

article {
    font-family: Georgia, "Times New Roman", serif;
}

code {
    font-family: "Courier New", Courier, monospace;
}
```

The browser uses the first available family. If a font is missing, it tries the next family and eventually the generic category.

## Common family examples

- Arial and Helvetica are common sans-serif choices.
- Georgia and Times New Roman are common serif choices.
- Courier New is a common monospace choice.
- Verdana, Tahoma, Trebuchet MS, and Impact are other familiar names.

The exact font metrics and availability vary between platforms, even when a font name is shared. A page can therefore wrap text differently across devices.

## Test the stack

Use developer tools to inspect the computed font and test the page on more than one platform when consistent layout matters. Keep line lengths flexible and avoid setting fixed heights that assume every font has identical metrics.

```css
.notice {
    max-width: 42rem;
    line-height: 1.55;
    font-family: Verdana, Arial, sans-serif;
}
```

## System interface fonts

`system-ui` asks for the operating system's interface font. It can create a familiar native look, but the exact typeface varies by platform:

```css
button,
input,
select {
    font: inherit;
}

body {
    font-family: system-ui, sans-serif;
}
```

Controls do not always inherit typography automatically, so `font: inherit` can make them match the page's chosen font.

## Practice exercises

1. Create a sans-serif stack with Arial and Helvetica fallbacks.
2. Create a serif stack using Georgia and Times New Roman.
3. Create a monospace stack for code using Courier New.
4. Explain why a widely installed font is still not guaranteed everywhere.
5. Add a generic family at the end of a stack.
6. Create a Verdana stack and test its fallback behavior.
7. Use `system-ui` for the body and compare it on two devices.
8. Apply `font: inherit` to form controls.
9. Explain why text may wrap differently on another platform.
10. Remove a fixed height that clips text when the font changes.
11. Compare Georgia and Arial on the same paragraph.
12. Choose a serif family for a long reading sample.
13. Choose a monospace family for a short code block.
14. Inspect the computed font in developer tools.
15. Put a multiword family name in quotes.
16. Make a fallback stack with three named choices and one generic family.
17. Explain how line-height can help tolerate different font metrics.
18. Test a page when the first family name is unavailable.
19. Choose between system-ui and a named stack for an interface.
20. Document the fallbacks in your font family declaration.

## Coding challenges

### Challenge 1 - System font specimen

Create a page that shows Arial, Georgia, Courier New, and system-ui stacks. Label each sample and test how the appearance changes between platforms if available.

### Challenge 2 - Resilient article layout

Build a reading page with a common system font stack, flexible line wrapping, and natural height. Avoid layout assumptions that depend on one exact font metric.

### Challenge 3 - Controls match the page

Create buttons, text fields, and a select menu. Make their fonts inherit the body family and verify consistent rendering.

### Challenge 4 - Fallback walkthrough

Use an unavailable made-up font name before a real common family. Inspect which font renders and explain how the stack is evaluated.

### Challenge 5 - Font availability review

Choose separate stacks for headings, paragraphs, and code. Keep the number of families small and make sure every stack ends with an appropriate generic family.

## Quick review

- Common system fonts are not available on every device.
- Use an ordered fallback list ending in a generic family.
- Font metrics vary, so let text wrap and components grow naturally.
- `system-ui` uses the platform's interface font.
- Form controls can use `font: inherit` to match surrounding text.

| [Previous: Choose Font Families for a Page](048-choose-font-families-for-a-page.md) | [Next: Build Reliable Font Fallbacks](050-build-reliable-font-fallbacks.md) |
| --- | ---: |
## References

- [System font keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family#system-ui)
