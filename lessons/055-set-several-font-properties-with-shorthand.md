| [Previous: Pair Fonts with a Clear Visual Purpose](054-pair-fonts-with-a-clear-visual-purpose.md) | [Next: Build a Typography-Focused Story Page](056-build-a-typography-focused-story-page.md) |
| --- | ---: |

# 055 - Set Several Font Properties with Shorthand

**Course section:** CSS text and typography  
**Prerequisites:** Chapters 048 to 054 - Font families, size, style, weight, and pairings  
**Core idea:** The `font` shorthand combines several font properties, with font size and family required for a complete declaration.

---

## A basic font shorthand

```css
.article-copy {
    font: 400 1rem/1.6 Arial, sans-serif;
}
```

The shorthand includes weight, size, line height, and family. The slash separates font size from line height. The family list comes last.

## Add style and variant

Optional style, variant, weight, and stretch values can appear before the size:

```css
.small-caps-note {
    font: italic small-caps 700 1.1rem/1.4 Georgia, serif;
}
```

The value order is flexible for these optional descriptors, but the size must appear before the family. Use a consistent order so readers can parse the rule quickly.

## Shorthand resets omitted properties

The shorthand resets related font properties that are not supplied. A later `font` declaration can replace a line-height or style set earlier:

```css
.example {
    line-height: 1.8;
    font: 1rem Arial, sans-serif;
}
```

The shorthand resets line-height to its initial value because no line height is included. Put all desired font settings in the shorthand or write clear longhand declarations after it.

## When longhand is clearer

Use shorthand for a complete, repeated font recipe. Use longhand when changing one property independently or when the shorthand becomes difficult to read. The shorthand does not replace `color`, `text-align`, or other text properties.

## Practice exercises

1. Write a shorthand with size and family.
2. Add weight, size, line-height, and family to a declaration.
3. Explain what the slash separates.
4. Add italic style to a font shorthand.
5. Add small-caps variant before the size.
6. Correct a shorthand that places family before size.
7. Explain why size and family are required in a complete font shorthand.
8. Rewrite font size, weight, and family longhands as shorthand.
9. Explain how a shorthand can reset a previously set line-height.
10. Fix a rule where a longhand line-height is unintentionally reset.
11. Create a monospace code font shorthand with line-height.
12. Keep `color` as a separate text property.
13. Compare a complete shorthand with separate declarations.
14. Add a fallback family list after the shorthand size.
15. Use a shorthand for a heading and longhand for its color.
16. Identify style, weight, size, line-height, and family in a declaration.
17. Remove duplicated font properties after consolidating a rule.
18. Write a shorthand using a quoted multiword family name.
19. Explain why consistent value order improves readability.
20. Inspect a stylesheet and find shorthand declarations that reset earlier settings.

## Coding challenges

### Challenge 1 - Font recipe cards

Create a set of labels using different complete font shorthands. Include regular body text, italic notes, bold headings, and monospace code.

### Challenge 2 - Shorthand reset bug

Create a rule where a font shorthand unexpectedly resets a line-height. Diagnose it and rewrite the rule so all intended values remain explicit.

### Challenge 3 - Readable article system

Use a complete shorthand for body copy and a separate shorthand for headings. Keep color and alignment in their own declarations.

### Challenge 4 - Longhand comparison

Build two equivalent components, one using font longhands and one using shorthand. Compare which version is easier to maintain when only the weight changes.

### Challenge 5 - Code specimen

Create a code block and explanatory prose. Use appropriate font shorthands, fallbacks, and line heights for both.

## Quick review

- `font` combines style, variant, weight, stretch, size, line-height, and family options.
- Font size and family are required for a complete shorthand.
- A slash separates size from line-height.
- Shorthand resets omitted related font properties.
- Keep color and alignment separate from the font shorthand.

| [Previous: Pair Fonts with a Clear Visual Purpose](054-pair-fonts-with-a-clear-visual-purpose.md) | [Next: Build a Typography-Focused Story Page](056-build-a-typography-focused-story-page.md) |
| --- | ---: |
## References

- [font shorthand](https://developer.mozilla.org/en-US/docs/Web/CSS/font)
