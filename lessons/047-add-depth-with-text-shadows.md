| [Previous: Control Space Between Text Characters and Lines](046-control-space-between-text-characters-and-lines.md) | [Next: Choose Font Families for a Page](048-choose-font-families-for-a-page.md) |
| --- | ---: |

# 047 - Add Depth with Text Shadows

**Course section:** CSS text and typography  
**Prerequisites:** Chapter 041 - Style Text with CSS  
**Core idea:** `text-shadow` adds one or more shadow effects behind the text glyphs.

---

## The parts of a text shadow

A text shadow takes horizontal offset, vertical offset, optional blur radius, and color:

```css
.title {
    text-shadow: 1px 2px 4px rgb(0 0 0 / 25%);
}
```

The first length moves the shadow horizontally. The second moves it vertically. The optional blur softens the shadow. The color determines its appearance. A shadow with no blur can appear crisp:

```css
.crisp-title {
    text-shadow: 2px 2px #c4a36a;
}
```

## Use more than one shadow

Separate multiple shadows with commas:

```css
.glow-label {
    text-shadow:
        0 0 0.4rem #a6dbff,
        0 0 1rem rgb(70 155 210 / 70%);
}
```

Multiple effects can create a glow or layered depth, but heavy effects can make text edges hard to read.

## Remove a shadow

Use `none` when no shadow should be applied:

```css
button {
    text-shadow: none;
}
```

This can override a broad decorative rule for controls where shadowed labels are unnecessary.

## Shadows do not replace contrast

A text shadow can help separate large text from a busy background, but it does not automatically make small text accessible. Start with a readable text and background color, then use a restrained shadow only if it improves clarity.

## Practice exercises

1. Add a small text shadow to a heading.
2. Identify the horizontal and vertical offsets in a shadow value.
3. Add a blur radius and describe how the shadow edge changes.
4. Create a crisp shadow by omitting the blur radius.
5. Use a semi-transparent shadow color.
6. Remove a shadow with `text-shadow: none`.
7. Add two comma-separated shadows to a short label.
8. Explain how a text shadow differs from `box-shadow`.
9. Make a shadow subtle enough that letter edges stay clear.
10. Put white text over a dark background and add a restrained shadow.
11. Compare a shadow on small body text and a large heading.
12. Change only the vertical offset and observe the direction.
13. Change only the blur radius and compare crispness.
14. Use an alpha color so the shadow blends softly.
15. Explain why shadow should not substitute for text/background contrast.
16. Add a glow with two shadows and reduce it if text becomes fuzzy.
17. Reset a shadow on one component while retaining it on a title.
18. Diagnose a shadow that makes text look doubled.
19. Test a shadow on a light and a dark background.
20. Write a concise shadow declaration and label each value.

## Coding challenges

### Challenge 1 - Hero title

Place a large title over a photo or gradient. Add a restrained shadow only if needed, and check every part of the title remains readable.

### Challenge 2 - Shadow value board

Create examples with no blur, a soft blur, a colored shadow, and multiple shadows. Label each value and keep the display text clear.

### Challenge 3 - Glow experiment

Build a short decorative label with two text shadows. Adjust blur and opacity until the effect adds depth without obscuring the letter shapes.

### Challenge 4 - Remove unnecessary effects

Create a page with overly strong text shadows. Replace them with adequate foreground/background contrast and keep only a subtle shadow where it helps.

### Challenge 5 - Text and box shadow comparison

Apply `text-shadow` to a heading and `box-shadow` to its container. Explain which property follows the glyphs and which follows the box.

## Quick review

- Text shadow values begin with horizontal and vertical offsets.
- Blur radius and color are optional refinements.
- Commas separate multiple text shadows.
- `text-shadow: none` removes the effect.
- Readable contrast matters more than decorative shadow.

| [Previous: Control Space Between Text Characters and Lines](046-control-space-between-text-characters-and-lines.md) | [Next: Choose Font Families for a Page](048-choose-font-families-for-a-page.md) |
| --- | ---: |
## References

- [text-shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/text-shadow)
