| [Previous: Add Lines and Accents to Text](043-add-lines-and-accents-to-text.md) | [Next: Transform the Appearance of Text Case](045-transform-the-appearance-of-text-case.md) |
| --- | ---: |

# 044 - Choose a Text Decoration Style

**Course section:** CSS text and typography  
**Prerequisites:** Chapter 043 - Add Lines and Accents to Text  
**Core idea:** `text-decoration-style` controls the visual pattern of a text underline, overline, or line-through.

---

## Available decoration styles

Common values include `solid`, `double`, `dotted`, `dashed`, and `wavy`:

```css
.solid-link { text-decoration-style: solid; }
.double-title { text-decoration-style: double; }
.dotted-note { text-decoration-style: dotted; }
.dashed-mark { text-decoration-style: dashed; }
.wavy-warning { text-decoration-style: wavy; }
```

The style controls the line pattern, not whether an underline exists. Pair it with a decoration line such as `underline`:

```css
.term {
    text-decoration-line: underline;
    text-decoration-style: wavy;
    text-decoration-color: #b13a32;
}
```

## Choose patterns with purpose

Solid is a familiar choice for links. Wavy or dotted decoration can draw attention to an annotation or spelling example. Double and dashed styles can be decorative, but should not make text harder to read. Avoid creating a new visual convention for links that conflicts with the rest of a site.

## Shorthand and separate properties

`text-decoration-style` can be set separately. The `text-decoration` shorthand can also combine a line, style, color, and thickness:

```css
.example-link {
    text-decoration: underline wavy #1b65a8 0.08em;
}
```

Separate properties can be easier to understand when learning or when changing just one detail.

## Practice exercises

1. Set a solid underline style.
2. Create a double underline on a short heading.
3. Apply a dotted underline to a sample term.
4. Create a wavy underline and choose a contrasting color.
5. Explain why the style alone does not necessarily create an underline.
6. Pair `text-decoration-line` with `text-decoration-style`.
7. Compare dashed and dotted decoration on the same text.
8. Choose a decoration style for an ordinary link and explain why.
9. Use a wavy underline for a warning example, with a written label too.
10. Add a color and thickness to a decoration.
11. Rewrite a shorthand decoration as separate properties.
12. Rewrite separate decoration properties as shorthand.
13. Check whether a decorative underline conflicts with the site's link style.
14. Apply a solid style to one link and a double style to a title.
15. Explain why decoration should not reduce text legibility.
16. Make a dotted overline on a short label.
17. Add a dashed line-through to a sample word.
18. Compare a text underline with a border under a container.
19. Create a style board with all five decoration styles.
20. Review your examples and remove any decoration that has no clear purpose.

## Coding challenges

### Challenge 1 - Decoration board

Create five labeled text samples showing solid, double, dotted, dashed, and wavy decoration. Keep each label readable and visible.

### Challenge 2 - Consistent links

Style links in an article with a solid underline and add a separate hover treatment. Keep focus indication clear and consistent.

### Challenge 3 - Marked terminology

Create a glossary where one special term uses a dotted or wavy underline. Add a visible explanation so the pattern has a clear meaning.

### Challenge 4 - Shorthand comparison

Create two equivalent decoration rules, one shorthand and one longhand. Compare which is easier to change when only the style needs updating.

### Challenge 5 - Decoration audit

Apply at least three decoration patterns to a page, then review them for purpose, readability, and consistency with link conventions.

## Quick review

- `text-decoration-style` sets solid, double, dotted, dashed, or wavy patterns.
- A decoration line such as underline is needed for the style to be visible.
- Color and thickness can further refine the line.
- Use decoration patterns consistently and keep text readable.

| [Previous: Add Lines and Accents to Text](043-add-lines-and-accents-to-text.md) | [Next: Transform the Appearance of Text Case](045-transform-the-appearance-of-text-case.md) |
| --- | ---: |
## References

- [text-decoration-style](https://developer.mozilla.org/en-US/docs/Web/CSS/text-decoration-style)
