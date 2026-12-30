| [Previous: Align Text for Clear Reading](042-align-text-for-clear-reading.md) | [Next: Choose a Text Decoration Style](044-choose-a-text-decoration-style.md) |
| --- | ---: |

# 043 - Add Lines and Accents to Text

**Course section:** CSS text and typography  
**Prerequisites:** Chapter 041 - Style Text with CSS  
**Core idea:** Text decoration properties add underlines, overlines, or line-through marks to text.

---

## Choose a decoration line

`text-decoration-line` selects the kind of line:

```css
.link { text-decoration-line: underline; }
.section-label { text-decoration-line: overline; }
.removed-item { text-decoration-line: line-through; }
```

The value `none` removes text decoration. More than one line can be combined, although combining effects is uncommon in everyday interface text.

## Keep links recognizable

Underlines are a familiar way to show that text is a link. If you remove a link underline, provide another consistent cue such as a clear color difference and a visible hover or focus treatment. Do not make readers guess which text is interactive.

```css
a {
    color: #185c8a;
    text-decoration: underline;
    text-underline-offset: 0.15em;
}
```

## Decorate selected words carefully

```css
.editorial-title {
    text-decoration-line: underline;
    text-decoration-color: #bd7958;
    text-decoration-thickness: 0.12em;
}
```

Decoration color and thickness can create a small accent without changing the text color. Avoid using line-through alone to signal completion or deletion; include the state in the content or semantics when it matters.

## Decoration is not a border

Text decoration follows the text and its line boxes. A border belongs to an element's box and can affect its dimensions. Use text decoration for a line associated with words, and a border for a component edge or divider.

## Practice exercises

1. Underline a link with `text-decoration-line`.
2. Add an overline to a short label.
3. Add a line-through to a completed item.
4. Explain why text decoration differs from a border.
5. Give a link a color and underline that remain distinguishable.
6. Remove a link underline and add another consistent visual cue.
7. Change the underline color without changing the text color.
8. Set the decoration thickness on a heading.
9. Add an underline offset to a link.
10. Combine two decoration lines on a sample word.
11. Explain why line-through alone may not communicate a task state.
12. Use `text-decoration: none` on a non-interactive label.
13. Compare a heading underline with a bottom border.
14. Correct a rule that uses text decoration to draw a full-width divider.
15. Add a focus style that keeps a link visibly identifiable.
16. Use a subtle accent underline on an editorial title.
17. Apply line-through to a price and add the new price as separate text.
18. Identify the text decoration line used by a browser's default link style.
19. Create a hover underline for links that remain obvious when focused.
20. Review a page and ensure interactive text is consistently recognizable.

## Coding challenges

### Challenge 1 - Link states

Style normal, hovered, and keyboard-focused links. Keep links recognizable without relying on color alone.

### Challenge 2 - Editorial underline

Create a title with a colored underline that is slightly thicker and offset from the glyphs. Ensure it does not overlap descenders.

### Challenge 3 - Price comparison

Show an old price with a line-through and a new price with a clear label. Make the meaning understandable without color or decoration alone.

### Challenge 4 - Decoration or border

Create one word underline and one component divider. Use text decoration for the word and a border for the component, then explain the difference.

### Challenge 5 - Accessible link audit

Build a short article with links in paragraphs and navigation. Ensure each link remains easy to identify in normal, hover, and focus states.

## Quick review

- `text-decoration-line` sets underline, overline, line-through, or none.
- Decoration color, thickness, and offset can refine an underline.
- Keep links recognizable when changing their decoration.
- Text decoration follows words; borders belong to element boxes.

| [Previous: Align Text for Clear Reading](042-align-text-for-clear-reading.md) | [Next: Choose a Text Decoration Style](044-choose-a-text-decoration-style.md) |
| --- | ---: |
## References

- [text-decoration](https://developer.mozilla.org/en-US/docs/Web/CSS/text-decoration)
