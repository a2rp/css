| [Previous: Transform the Appearance of Text Case](045-transform-the-appearance-of-text-case.md) | [Next: Add Depth with Text Shadows](047-add-depth-with-text-shadows.md) |
| --- | ---: |

# 046 - Control Space Between Text Characters and Lines

**Course section:** CSS text and typography  
**Prerequisites:** Chapter 041 - Style Text with CSS  
**Core idea:** Letter spacing, word spacing, line height, and white-space rules control the density and wrapping of text.

---

## Space between characters

`letter-spacing` adds or removes space between characters:

```css
.eyebrow {
    letter-spacing: 0.12em;
}

.tight-label {
    letter-spacing: -0.02em;
}
```

Use small values for short labels. Excessive spacing can make words difficult to recognize, particularly for readers with low vision or dyslexia.

## Space between words

`word-spacing` adjusts the space between words:

```css
.wide-label {
    word-spacing: 0.2em;
}
```

Use it sparingly. Large word gaps can make a sentence feel fragmented and can worsen the spacing of justified paragraphs.

## Space between lines

`line-height` sets the height of a line box. A unitless value scales with the font size:

```css
body {
    line-height: 1.55;
}

h1 {
    line-height: 1.1;
}
```

Paragraphs often benefit from more line height than large headings. Test at the actual font size and with wrapped lines.

## Preserve or collapse whitespace

The `white-space` property controls how spaces and line breaks in the source are handled:

```css
.normal-copy { white-space: normal; }
.single-line { white-space: nowrap; }
.code-sample { white-space: pre; }
.wrapped-code { white-space: pre-wrap; }
```

`normal` collapses repeated spaces and wraps as needed. `nowrap` prevents wrapping and can cause overflow. `pre` preserves spaces and line breaks without wrapping. `pre-wrap` preserves them and allows wrapping. For a long code sample, combine `pre` with a scrollable container or use `pre-wrap` when wrapping is acceptable.

## Practice exercises

1. Add letter spacing to a short eyebrow label.
2. Add word spacing to a short sample phrase.
3. Set a unitless line-height on body copy.
4. Give a large heading a tighter line-height than a paragraph.
5. Explain why large letter spacing can make reading harder.
6. Compare `white-space: normal` and `nowrap` on the same sentence.
7. Explain how nowrap can create horizontal overflow.
8. Preserve line breaks with `white-space: pre`.
9. Use `pre-wrap` to preserve code indentation while allowing wrapping.
10. Explain the difference between `pre` and `pre-wrap`.
11. Add a long paragraph and adjust line-height for comfortable reading.
12. Compare unitless line-height with a fixed pixel value at two font sizes.
13. Reduce excessive word spacing in a justified paragraph.
14. Create a no-wrap pill label and constrain its available space.
15. Add a scrollable code sample instead of hiding its overflow.
16. Test letter spacing on a small uppercase label.
17. Use zero or normal spacing for regular paragraph text.
18. Identify which white-space value collapses repeated spaces.
19. Identify which white-space value preserves spaces and wraps.
20. Check a text component at narrow widths and correct unwanted overflow.

## Coding challenges

### Challenge 1 - Article reading rhythm

Create an article with a title, paragraphs, and captions. Give each type a suitable line height and keep letter and word spacing subtle.

### Challenge 2 - Code panel

Build a code panel that preserves spaces and line breaks. Choose between a scrollable `pre` block and a wrapping `pre-wrap` block, then explain the choice.

### Challenge 3 - No-wrap navigation

Create a navigation label that stays on one line but adapts to a narrow screen without forcing the whole page to overflow.

### Challenge 4 - Spacing comparison

Show normal, tight, and wide letter spacing, plus normal and increased word spacing. Label the values and evaluate readability.

### Challenge 5 - Text overflow repair

Create a long unbroken string and a no-wrap label that overflow their container. Add an appropriate wrapping, scrolling, or truncation strategy without hiding essential information.

## Quick review

- `letter-spacing` affects character gaps; `word-spacing` affects word gaps.
- `line-height` controls line-box spacing, and unitless values scale with font size.
- `white-space` determines how source spaces and line breaks are handled.
- `nowrap` and `pre` can overflow; preserve access to long content.
- Keep spacing adjustments modest so text remains readable.

| [Previous: Transform the Appearance of Text Case](045-transform-the-appearance-of-text-case.md) | [Next: Add Depth with Text Shadows](047-add-depth-with-text-shadows.md) |
| --- | ---: |
## References

- [letter-spacing and line-height](https://developer.mozilla.org/en-US/docs/Web/CSS/letter-spacing)
