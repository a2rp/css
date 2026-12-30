| [Previous: Combine Background Settings with Shorthand](020-combine-background-settings-with-shorthand.md) | [Next: Draw Clear Borders Around Elements](022-draw-clear-borders-around-elements.md) |
| --- | ---: |

# 021 - Build a Color Study Page

**Course section:** Color and backgrounds  
**Prerequisites:** Chapters 012 to 020 - CSS colors and backgrounds  
**Core idea:** Combine color values and background techniques in a small visual guide that presents a palette clearly.

---

## Project brief

Create **Fieldnotes Color Atlas**, a single-page color study for a fictional outdoor journal. The page should introduce a small palette, show swatches and their color values, and explain how the colors work together. Use original labels and sample colors. Keep the page focused on CSS color and background skills rather than adding unrelated features.

## Plan the page

Use a simple semantic structure:

```html
<main class="atlas">
    <header class="intro">
        <p class="eyebrow">Fieldnotes / Color study 01</p>
        <h1>Colors gathered outdoors</h1>
        <p>A quiet palette inspired by stone, leaves, and late light.</p>
    </header>
    <section class="palette" aria-labelledby="palette-title">
        <h2 id="palette-title">The palette</h2>
        <article class="swatch swatch-moss">
            <h3>Moss path</h3>
            <code>#42634f</code>
        </article>
        <article class="swatch swatch-clay">
            <h3>Warm clay</h3>
            <code>rgb(177 113 78)</code>
        </article>
    </section>
</main>
```

Add at least four swatches. Each needs a descriptive name and a visible color value. Keep headings and descriptions as real HTML text.

## Define design colors

Start with custom properties so the palette can be updated in one place:

```css
:root {
    --ink: #202a27;
    --paper: #f2f0e9;
    --moss: #42634f;
    --clay: rgb(177 113 78);
    --mist: hsl(165, 18%, 80%);
    --line: #c9cec7;
}

body {
    color: var(--ink);
    background-color: var(--paper);
    font-family: Arial, sans-serif;
}
```

Use hex for one swatch, RGB for another, and HSL for another. Add a named-color sample if it fits the visual direction. This lets the page demonstrate different notations while keeping the palette intentional.

## Style the swatch cards

```css
.palette {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(13rem, 1fr));
    gap: 1rem;
}

.swatch {
    min-height: 13rem;
    display: flex;
    flex-direction: column;
    justify-content: end;
    padding: 1.25rem;
    border: 1px solid var(--line);
    border-radius: 1rem;
}

.swatch-moss {
    color: white;
    background-color: var(--moss);
}

.swatch-clay {
    color: var(--ink);
    background-color: var(--clay);
}
```

Create individual classes for each swatch background. Check text contrast for every chosen color instead of assuming one text color suits all swatches.

## Add a background feature

Give the page intro a layered background with a gradient and a decorative image or texture. Include a fallback color and make sure the copy stays readable:

```css
.intro {
    color: white;
    background-color: #243c35;
    background-image:
        linear-gradient(110deg, rgb(12 30 24 / 82%), rgb(12 30 24 / 20%)),
        url("../images/field-texture.jpg");
    background-size: cover;
    background-position: center;
    padding: clamp(2rem, 7vw, 6rem);
}
```

If no decorative asset is available, use a CSS gradient instead of inventing a missing file path. A meaningful landscape photo should be an HTML image with useful alternative text, not a CSS background.

## Project acceptance checklist

- The page has a distinct title, short introduction, and at least four color swatches.
- Swatches display color names and their CSS values as readable text.
- The page demonstrates at least three CSS color notations.
- Backgrounds include a deliberate fallback and remain readable.
- Layout adapts to narrow widths without horizontal overflow.
- Color is not the only way a swatch is identified.

## Practice exercises

1. Add two new colors to the palette and give each a role-based name.
2. Convert one swatch from hex to RGB notation.
3. Convert another swatch to HSL notation.
4. Add a named-color sample and compare how easy it is to tune.
5. Create a light and dark text treatment for different swatch backgrounds.
6. Use a custom property for the page surface and apply it to the body.
7. Add an alpha background to one small label.
8. Add a gradient background to the intro panel.
9. Explain why the intro background has a fallback color.
10. Check all swatch labels for text contrast.
11. Create a muted version of one color using HSL saturation.
12. Create a lighter shade by changing HSL lightness.
13. Add a border color that separates the swatch from the page surface.
14. Make the swatch grid adapt to available space.
15. Describe which image in your page is decorative and why.
16. Replace a meaningful background image with an HTML image and alternative text.
17. Add one transparent background sample over two different surfaces.
18. Change a palette variable and identify the components that use it.
19. Give each palette color a clear text label and CSS value.
20. Review the finished page at a narrow width and correct any overflow.

## Coding challenges

### Challenge 1 - Four-color story

Create four swatches that tell a visual story: a dark anchor, a light surface, a natural accent, and a warm highlight. Use a different color notation for at least three of them.

### Challenge 2 - Palette scale

Choose one hue and create five related shades with HSL. Show the values and use the shades for backgrounds, borders, and text accents.

### Challenge 3 - Overlay readability

Build a layered photo or gradient intro. Test its text over the lightest and darkest areas, then adjust the overlay until the entire message stays clear.

### Challenge 4 - Theme swap

Put all page colors in custom properties. Create a second palette by changing only those variables, preserving the page structure and component rules.

### Challenge 5 - Color explanation

For every color in your page, document its role, its CSS notation, and which text color remains readable on it.

## Quick review

- A palette page makes color values visible and purposeful.
- Custom properties keep a palette together and make updates easier.
- Swatch labels need text, not color alone.
- Layered backgrounds should have fallbacks and readable content.

| [Previous: Combine Background Settings with Shorthand](020-combine-background-settings-with-shorthand.md) | [Next: Draw Clear Borders Around Elements](022-draw-clear-borders-around-elements.md) |
| --- | ---: |
## References

- [CSS color module](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors)
