| [Previous: Style Parts of Elements with Pseudo-Elements](091-style-parts-of-elements-with-pseudo-elements.md) | [Next: Add Decorative Content with CSS](093-add-decorative-content-with-css.md) |
| --- | ---: |

# 092 - Style First Lines and Letters in Text

**Course section:** CSS selectors and interaction  
**Prerequisites:** Chapter 091 - Style Parts of Elements with Pseudo-Elements  
**Core idea:** Style the first rendered line or first typographic letter of text without wrapping content in extra markup.

---

## Style a paragraph's first rendered line

`::first-line` selects the first line as it is currently laid out. The selected words can change when the width, font, or text size changes:

```css
.intro::first-line {
    color: #174f85;
    font-weight: 700;
}
```

The selector does not mean the first sentence or the first fixed number of words. It follows the line wrapping in the rendered layout.

## Style the first letter

`::first-letter` selects the first typographic letter or symbol in the element:

```css
.story-opening::first-letter {
    color: #8a4b12;
    font-size: 3.5rem;
    font-weight: 700;
    line-height: 0.9;
}
```

This is useful for a drop cap or a subtle opening accent. The exact first-letter box can depend on punctuation and text shaping.

## Create a drop cap with a float

A drop cap can sit beside several lines of text using a small float:

```css
.story-opening::first-letter {
    float: inline-start;
    margin-inline-end: 0.15em;
    font-size: 4rem;
    line-height: 0.85;
}
```

Test the result with different fonts and narrow widths. The first letter should not collide with punctuation or become too large for the paragraph.

## Use first-line and first-letter together

The two pseudo-elements can target different parts of the same paragraph:

```css
.story-opening::first-line {
    font-variant: small-caps;
}

.story-opening::first-letter {
    color: #a24d13;
    font-size: 3rem;
}
```

Keep decorative typography from reducing readability. Body text still needs comfortable size, line spacing, and contrast.

## Practice exercises

1. Make the first line of an introduction bold.
2. Change the container width and observe which words are in the first line.
3. Style the first letter with a larger font size.
4. Add a color to a drop cap.
5. Add a float and margin to make a drop cap sit beside text.
6. Test `::first-letter` on a paragraph that begins with quotation marks.
7. Apply both first-line and first-letter styles to one paragraph.
8. Explain why `::first-line` does not select a fixed sentence.
9. Compare the layout at a narrow and wide viewport.
10. Choose a type style that does not harm readability.
11. Add a second paragraph and verify it is not affected by the scoped selector.
12. Change the typeface and test the drop cap proportions.
13. Check a paragraph with a number at the beginning.
14. Reduce the drop cap size until it fits naturally with the text.
15. Decide whether an effect needs a pseudo-element or an HTML span.

## Coding challenges

### Challenge 1 - Story opening

Create a short story page with a decorated first line and drop cap. Test multiple viewport widths and fonts.

### Challenge 2 - Quote introduction

Build an article that begins with a quotation. Style its first letter and line while preserving the quote's punctuation and readability.

### Challenge 3 - Responsive typography test

Create a paragraph with first-line styling and compare the selected line at three widths. Record how line wrapping changes the result.

## Quick review

- `::first-line` targets the first rendered line, which changes with layout.
- `::first-letter` styles the first typographic letter or symbol.
- A floated first letter can form a drop cap beside text.
- Test the result with punctuation, different widths, and fonts.
- Decorative text styling should preserve comfortable reading.

| [Previous: Style Parts of Elements with Pseudo-Elements](091-style-parts-of-elements-with-pseudo-elements.md) | [Next: Add Decorative Content with CSS](093-add-decorative-content-with-css.md) |
| --- | ---: |
## References

- [::first-line](https://developer.mozilla.org/en-US/docs/Web/CSS/::first-line)
