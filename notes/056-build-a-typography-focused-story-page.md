| [Previous: Set Several Font Properties with Shorthand](055-set-several-font-properties-with-shorthand.md) | [Next: Add Icons to an Interface](057-add-icons-to-an-interface.md) |
| --- | ---: |

# 056 - Build a Typography-Focused Story Page

**Course section:** CSS text and typography  
**Prerequisites:** Chapters 041 to 055 - Text styling, font families, sizing, and shorthand  
**Core idea:** A strong reading page uses text styling and font choices to create hierarchy while keeping long-form content comfortable.

---

## Project brief

Create **The Slow Signal**, a one-page editorial story about noticing small changes in a city neighborhood. The design should feel like a quiet printed journal brought to the web. Use original writing, a deliberate type pairing, readable spacing, and understated decoration. Keep the project focused on typography rather than adding unrelated interface features.

## Plan the content hierarchy

```html
<main class="story-page">
    <header class="story-header">
        <p class="publication-label">The Slow Signal / Field report 04</p>
        <h1>When the street begins to bloom</h1>
        <p class="story-deck">A short walk reveals the first signs of spring.</p>
        <p class="story-meta"><time datetime="2026-03-18">March 18, 2026</time> / 6 minute read</p>
    </header>

    <article class="story-body">
        <p class="story-lead">The change arrived one small detail at a time.</p>
        <p>At the corner, a tree held its first pale leaves against the brickwork...</p>
        <blockquote>“A season is easiest to see when you stop looking for a grand entrance.”</blockquote>
    </article>
</main>
```

Write a title, short deck, metadata, several paragraphs, and one quotation. Keep headings and text in semantic HTML. Do not use CSS to generate essential words.

## Set a small type system

```css
:root {
    --font-display: Georgia, "Times New Roman", serif;
    --font-body: system-ui, sans-serif;
    --color-ink: #252b28;
    --color-muted: #63716a;
    --color-accent: #8b4f37;
}

body {
    margin: 0;
    color: var(--color-ink);
    font-family: var(--font-body);
    line-height: 1.65;
}

.story-page {
    width: min(100% - 2rem, 46rem);
    margin-inline: auto;
    padding-block: clamp(3rem, 9vw, 7rem);
}

.story-header h1 {
    max-width: 13ch;
    margin: 0;
    font-family: var(--font-display);
    font-size: clamp(2.5rem, 8vw, 5rem);
    line-height: 0.98;
    letter-spacing: -0.04em;
}
```

The display family distinguishes the headline. The system family keeps body text familiar. The fluid title size is bounded and the reading width remains limited.

## Style labels and article text

```css
.publication-label {
    color: var(--color-accent);
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.14em;
    text-transform: uppercase;
}

.story-deck {
    max-width: 38ch;
    color: var(--color-muted);
    font-size: 1.2rem;
    line-height: 1.45;
}

.story-body {
    max-width: 68ch;
    margin: 4rem auto 0;
    font-family: var(--font-display);
    font-size: 1.15rem;
    line-height: 1.8;
}

.story-body blockquote {
    margin: 2.5rem 0;
    padding-inline-start: 1.25rem;
    border-inline-start: 3px solid var(--color-accent);
    font-size: 1.4rem;
    font-style: italic;
}
```

Use letter spacing for the short label, not the paragraphs. Use an appropriate line length and line height for long-form content. The quote has a decorative edge, but its words remain real text.

## Project checklist

- The story has a clear publication label, title, deck, metadata, body, and quotation.
- The title and body typography have a purposeful hierarchy.
- The body copy has a comfortable measure and line height.
- Text remains readable when the viewport narrows or the user zooms.
- Font stacks include suitable fallbacks.
- Decoration supports hierarchy without replacing semantic markup.

## Practice exercises

1. Write a new publication label and apply uppercase styling.
2. Add a title with a bounded fluid font size.
3. Give the body copy a different font family from the display title.
4. Add a short deck with a slightly larger size and muted color.
5. Limit the article width with a character-based maximum.
6. Set a unitless line-height on the body paragraphs.
7. Add a letter-spaced eyebrow label.
8. Remove letter spacing from long body paragraphs.
9. Add a visible text-decoration treatment to one link.
10. Style a quote with italic text and a side border.
11. Use a semantic `time` element for the date.
12. Add a focus-visible style to a link in the story.
13. Test the title at 320px wide and prevent overflow.
14. Increase browser zoom and make sure the page grows naturally.
15. Compare left alignment with justified body text.
16. Use a font shorthand for the metadata line.
17. Add a restrained text shadow only if the title sits over a background.
18. Check the contrast of muted text against the page surface.
19. Change the preferred display font and inspect line wrapping.
20. Remove any text effect that competes with the story content.

## Coding challenges

### Challenge 1 - Complete editorial story

Build the full page with at least five original paragraphs, metadata, a quotation, and a related link. Establish hierarchy with type, size, spacing, and alignment.

### Challenge 2 - Narrow screen edition

Adapt the story page for a narrow screen. Check headline wrapping, side padding, body measure, and metadata so nothing overflows.

### Challenge 3 - Pairing experiment

Create two versions of the article with different font pairings. Keep the content and layout the same and choose the more coherent pairing.

### Challenge 4 - Type-only hierarchy

Create title, deck, section heading, body, caption, and metadata treatments using only text properties. Keep colors and decorative lines subtle.

### Challenge 5 - Accessible editorial finish

Review the page for semantic headings, readable link styling, visible focus, adequate contrast, and behavior at 200% zoom.

## Quick review

- Typography can create hierarchy without extra interface elements.
- A display family and body family should each have a clear role.
- Limit line length and use comfortable line-height for reading.
- Keep important words in HTML and use CSS for presentation.
- Test the page with fallbacks, narrow widths, and enlarged text.

| [Previous: Set Several Font Properties with Shorthand](055-set-several-font-properties-with-shorthand.md) | [Next: Add Icons to an Interface](057-add-icons-to-an-interface.md) |
| --- | ---: |
## References

- [Styling text](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling)
