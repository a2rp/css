| [Previous: Build Accessible CSS Interfaces](122-build-accessible-css-interfaces.md) | [All chapters](./) |
| --- | ---: |

# 123 - Compose a Complete Responsive Page Layout

**Course section:** CSS performance and accessibility  
**Prerequisites:** Chapter 122 - Build Accessible CSS Interfaces  
**Core idea:** Combine semantic page regions, responsive layout, readable sizing, clear interaction states, and accessibility preferences into a complete page.

---

## Project: Northstar Field Journal

Build a responsive editorial homepage for a fictional outdoor field journal. The page includes a site header, navigation, featured story, a collection of article cards, a newsletter form, and a footer. The design should adapt from a narrow phone to a wide desktop without losing reading order or keyboard access.

## Start with meaningful structure

```html
<header class="site-header">
    <a class="brand" href="#home">Northstar Field Journal</a>
    <nav aria-label="Main navigation">
        <a href="#stories">Stories</a>
        <a href="#field-notes">Field notes</a>
        <a href="#newsletter">Newsletter</a>
    </nav>
</header>

<main id="home">
    <section class="feature" aria-labelledby="feature-title">
        <p class="eyebrow">From the highlands</p>
        <h1 id="feature-title">A slower way to follow the trail</h1>
        <p>Field stories about landscapes, people, and the details we notice on foot.</p>
        <a class="action" href="#stories">Explore the stories</a>
    </section>

    <section id="stories" class="story-section" aria-labelledby="stories-title">
        <h2 id="stories-title">Recent field notes</h2>
        <div class="story-grid">
            <article class="story-card"><h3>Reading a changing shoreline</h3><p>Small clues from a morning walk beside the water.</p></article>
            <article class="story-card"><h3>What the old path remembers</h3><p>Following a route through a quiet forest.</p></article>
            <article class="story-card"><h3>Weather in the open valley</h3><p>Learning to notice the sky before the rain arrives.</p></article>
        </div>
    </section>

    <section id="newsletter" class="newsletter" aria-labelledby="newsletter-title">
        <h2 id="newsletter-title">A note from the trail</h2>
        <form>
            <label for="email">Email address</label>
            <input id="email" name="email" type="email" autocomplete="email" required>
            <button type="submit">Join the list</button>
        </form>
    </section>
</main>

<footer class="site-footer"><p>Northstar Field Journal - Stories for curious walkers.</p></footer>
```

This is a visual learning project, not a working newsletter service. A real subscription needs a server or trusted form provider.

## Create design tokens

```css
:root {
    color-scheme: light;
    --ink: #1f2b26;
    --muted: #52635a;
    --paper: #f6f4ed;
    --surface: #fffefa;
    --accent: #315c49;
    --line: #d5ddd4;
    --page-gutter: clamp(1rem, 4vw, 3rem);
    --content-width: 76rem;
}

*,
*::before,
*::after {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
    color: var(--ink);
    background: var(--paper);
    font-family: system-ui, sans-serif;
    line-height: 1.6;
}

button,
input {
    font: inherit;
}

a {
    color: inherit;
}
```

## Build the page shell and header

```css
.site-header,
main,
.site-footer {
    width: min(calc(100% - 2 * var(--page-gutter)), var(--content-width));
    margin-inline: auto;
}

.site-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding-block: 1.25rem;
}

.site-header nav {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
}

.site-header a {
    text-decoration-thickness: 0.08em;
    text-underline-offset: 0.2em;
}
```

Use semantic navigation and a visible link underline so that links remain recognizable without color alone.

## Style the feature and card grid

```css
.feature {
    display: grid;
    align-content: end;
    min-height: min(68vh, 42rem);
    padding: clamp(1.5rem, 6vw, 5rem);
    color: #fff;
    background:
        linear-gradient(90deg, rgb(15 30 23 / 82%), rgb(15 30 23 / 12%)),
        linear-gradient(135deg, #55715c, #c1a77d);
    border-radius: 1.5rem;
}

.feature h1 {
    max-width: 13ch;
    margin-block: 0.3em;
    font-size: clamp(2.3rem, 1.2rem + 5vw, 5.5rem);
    line-height: 1.05;
}

.story-section,
.newsletter {
    padding-block: clamp(3rem, 8vw, 6rem);
}

.story-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 17rem), 1fr));
    gap: clamp(1rem, 2vw, 1.5rem);
}

.story-card {
    padding: 1.5rem;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 1rem;
}
```

The color gradients are placeholders for a custom visual direction. If you add photographs, provide appropriate alternative text when informative and use empty alternative text when decorative.

## Style controls and interaction states

```css
.action,
.newsletter button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 2.75rem;
    padding: 0.65rem 1rem;
    color: #fff;
    background: var(--accent);
    border: 2px solid transparent;
    border-radius: 999px;
    cursor: pointer;
}

.newsletter form {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto;
    max-width: 38rem;
    gap: 0.75rem;
}

.newsletter label {
    grid-column: 1 / -1;
}

.newsletter input {
    min-width: 0;
    min-height: 2.75rem;
    padding-inline: 0.8rem;
    border: 1px solid #718176;
    border-radius: 0.5rem;
}

:where(a, button, input):focus-visible {
    outline: 3px solid #155eef;
    outline-offset: 3px;
}

@media (hover: hover) {
    .action:hover,
    .newsletter button:hover {
        background: #244635;
    }
}
```

The form label remains visible and associated with its input. The focus outline is visible for keyboard navigation.

## Make the layout adapt

```css
@media (max-width: 42rem) {
    .site-header {
        align-items: flex-start;
        flex-direction: column;
    }

    .newsletter form {
        grid-template-columns: 1fr;
    }

    .newsletter label {
        grid-column: auto;
    }
}

@media (prefers-reduced-motion: reduce) {
    html {
        scroll-behavior: auto;
    }
}

@media (prefers-color-scheme: dark) {
    :root {
        color-scheme: dark;
        --ink: #e8eee9;
        --muted: #bac8bf;
        --paper: #121915;
        --surface: #1b241e;
        --accent: #47765d;
        --line: #3c4b41;
    }
}
```

Test the dark theme for contrast, especially text placed over the feature background. Do not assume changing tokens alone makes every combination accessible.

## Final review checklist

- Content order remains sensible when the grid becomes one column.
- Navigation and controls work with a keyboard.
- Focus is visible against every surface.
- Text can zoom and reflow without horizontal scrolling.
- Form labels and required states are clear.
- Motion preferences are respected.
- Color contrast is checked in both themes.
- Decorative elements do not carry essential information.
- The newsletter form is clearly understood as a visual demo until connected to a service.

## Exercises

1. Build the semantic header, main, sections, form, and footer.
2. Create a fluid page gutter with `clamp()`.
3. Use a maximum width for the page shell.
4. Make the story grid adapt with `auto-fit` and `minmax()`.
5. Add a narrow-screen header layout.
6. Ensure the email control has a visible label and native email validation.
7. Add keyboard focus styles to every interactive control.
8. Add a dark color scheme and check all text contrast.
9. Verify the reduced-motion behavior.
10. Test at 320px, 768px, and a wide desktop viewport.
11. Zoom the page and verify that nothing is clipped.
12. Use a keyboard and check that the visual and reading order agree.
13. Replace the feature gradient with an image and choose appropriate alternative text.
14. Identify which styles should be tokens and which belong to components.
15. Record one performance measurement before making an optimization.

## Coding challenges

### Challenge 1 - Add a field note detail

Build a story detail page with a readable text measure, responsive image, semantic article structure, and navigation back to the journal.

### Challenge 2 - Improve the theme

Add a stronger visual identity with a type scale, spacing tokens, and a second card variation. Preserve contrast and keyboard focus in both themes.

### Challenge 3 - Full quality review

Review the complete page at small and large sizes, keyboard-only, reduced motion, dark scheme, and 200% zoom. Fix every issue you can reproduce and document any remaining limitation.

## Quick review

- Semantic HTML establishes content and interaction structure.
- CSS units, grid, flexbox, and math functions create responsive layout.
- Cascade, inheritance, and specificity help keep styles predictable.
- Accessibility and performance are part of the finished interface.

| [Previous: Build Accessible CSS Interfaces](122-build-accessible-css-interfaces.md) | [All chapters](./) |
| --- | ---: |
## References

- [CSS layout cookbook](https://developer.mozilla.org/en-US/docs/Web/CSS/Layout_cookbook)
