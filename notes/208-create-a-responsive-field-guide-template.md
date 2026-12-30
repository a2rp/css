| [Previous: Understand Responsive CSS Frameworks](207-understand-responsive-css-frameworks.md) | [Next: Adapt Components with Container Queries](209-adapt-components-with-container-queries.md) |
| --- | ---: |

# 208 - Create a Responsive Field Guide Template

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 207 - Understand Responsive CSS Frameworks  
**Core idea:** Combine semantic HTML, flexible sizing, Grid, responsive media, and accessible states into an original reusable page called Trailmark Field Guide.

## Build the page structure

~~~html
<div class="field-guide">
    <header class="site-header">
        <a class="brand" href="#top">Trailmark Field Guide</a>
        <nav aria-label="Main navigation">
            <a href="#routes">Routes</a>
            <a href="#notes">Field notes</a>
            <a href="#about">About</a>
        </nav>
    </header>

    <main id="top">
        <section class="intro" aria-labelledby="intro-title">
            <p class="eyebrow">A pocket guide to nearby places</p>
            <h1 id="intro-title">Find a slower way through the landscape.</h1>
            <p>Short route notes, small observations, and practical details for your next walk.</p>
            <a class="primary-link" href="#routes">Explore the routes</a>
        </section>

        <section class="route-section" id="routes" aria-labelledby="routes-title">
            <div class="section-heading">
                <p class="eyebrow">Choose your next walk</p>
                <h2 id="routes-title">Routes to begin with</h2>
            </div>
            <div class="route-grid">
                <article class="route-card">
                    <p class="route-card__tag">Coast</p>
                    <h3>Harbor to the northern rocks</h3>
                    <p>A breezy loop with wide views and a sheltered return path.</p>
                    <a href="#notes">Read route notes</a>
                </article>
                <article class="route-card" id="notes">
                    <p class="route-card__tag">Woodland</p>
                    <h3>Along the fern line</h3>
                    <p>A shaded trail with a gradual climb and quiet clearings.</p>
                    <a href="#about">Read field notes</a>
                </article>
                <article class="route-card">
                    <p class="route-card__tag">Hill</p>
                    <h3>Across the open ridge</h3>
                    <p>A short ascent with changing light and a broad horizon.</p>
                    <a href="#about">Check route details</a>
                </article>
            </div>
        </section>

        <section class="about" id="about">
            <h2>Go prepared, stay curious</h2>
            <p>Check local conditions, carry water, and follow posted access guidance.</p>
        </section>
    </main>

    <footer class="site-footer">
        <p>Trailmark Field Guide - Made for thoughtful days outdoors.</p>
    </footer>
</div>
~~~

## Add a responsive visual system

~~~css
:root {
    color-scheme: light;
    --ink: #1e2b27;
    --muted: #52635b;
    --paper: #f4f2e9;
    --surface: #fffdf6;
    --accent: #275d4b;
    --line: #c9d0c7;
    --page-gutter: clamp(1rem, 4vw, 3rem);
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

.field-guide {
    width: min(100% - 2 * var(--page-gutter), 76rem);
    margin-inline: auto;
}

.site-header {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding-block: 1.25rem;
    border-bottom: 1px solid var(--line);
}

.brand {
    color: var(--ink);
    font-weight: 800;
    text-decoration: none;
}

.site-header nav {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem 1.25rem;
}

.site-header nav a,
.route-card a {
    color: var(--accent);
    font-weight: 700;
}

.site-header a:focus-visible,
.route-card a:focus-visible,
.primary-link:focus-visible {
    outline: 3px solid #ad552c;
    outline-offset: 4px;
}

.intro {
    max-width: 54rem;
    padding-block: clamp(4rem, 12vw, 9rem);
}

.eyebrow,
.route-card__tag {
    color: var(--accent);
    font-size: 0.8rem;
    font-weight: 800;
    letter-spacing: 0.12em;
    text-transform: uppercase;
}

.intro h1 {
    max-width: 14ch;
    margin-block: 0.5rem 1rem;
    font-size: clamp(2.5rem, 8vw, 6rem);
    line-height: 0.98;
}

.intro > p:not(.eyebrow) {
    max-width: 55ch;
    color: var(--muted);
    font-size: 1.1rem;
}

.primary-link {
    display: inline-flex;
    min-height: 2.9rem;
    align-items: center;
    margin-top: 1rem;
    padding: 0.65rem 1rem;
    border-radius: 999px;
    color: #fff;
    background: var(--accent);
    font-weight: 750;
    text-decoration: none;
}

.route-section {
    padding-block: 2rem 4rem;
}

.section-heading {
    margin-bottom: 1.25rem;
}

.section-heading h2,
.about h2 {
    margin-block: 0;
    font-size: clamp(1.7rem, 4vw, 2.6rem);
}

.route-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 17rem), 1fr));
    gap: 1rem;
}

.route-card {
    padding: clamp(1.25rem, 3vw, 2rem);
    border: 1px solid var(--line);
    border-radius: 1rem;
    background: var(--surface);
}

.route-card h3 {
    max-width: 18ch;
    line-height: 1.2;
}

.route-card p:not(.route-card__tag) {
    color: var(--muted);
}

.about {
    max-width: 48rem;
    padding-block: 2rem 4rem;
}

.site-footer {
    padding-block: 1.25rem;
    border-top: 1px solid var(--line);
    color: var(--muted);
}

@media (prefers-reduced-motion: reduce) {
    html {
        scroll-behavior: auto;
    }
}
~~~

## Refine the template

Use original route descriptions and adjust the palette to suit the project's identity. Add an image only when it contributes information. Give each image useful alternative text, and use responsive sources when multiple crops or resolutions are available.

Check that the links point to actual sections or destinations. If a destination does not exist, correct the link or provide the page. Test keyboard focus, zoom, narrow widths, and long labels. Keep the site usable without hover.

## Exercises

1. Build the semantic header, navigation, main, sections, and footer.
2. Add a fluid page width and responsive gutter.
3. Create a route card grid using auto-fit and minmax.
4. Scale the main heading with clamp().
5. Add visible focus indicators.
6. Respect reduced-motion preference.
7. Check that every fragment link targets an existing id.
8. Test card widths at several viewport sizes.
9. Add one responsive image with dimensions and alt text.
10. Check keyboard navigation from top to footer.
11. Test at 200% zoom and prevent horizontal scrolling.
12. Replace the sample route copy with original details.

## Coding challenges

### Challenge 1 - Add a route detail

Create a route detail page with distance, estimated time, terrain, and preparation notes. Use a responsive two-column layout when it fits.

### Challenge 2 - Add a featured landscape

Add a featured image with responsive sources and appropriate crop behavior. Keep the image descriptive and avoid layout shift.

### Challenge 3 - Theme variations

Create a second color theme using custom properties. Check text, links, borders, and focus indicators in both themes.

## Quick review

- Semantic structure provides clear page regions.
- Fluid sizing and Grid adapt content to available space.
- Focus, zoom, reduced motion, and meaningful links support accessibility.
- Responsive design is a combination of layout, media, and content choices.

| [Previous: Understand Responsive CSS Frameworks](207-understand-responsive-css-frameworks.md) | [Next: Adapt Components with Container Queries](209-adapt-components-with-container-queries.md) |
| --- | ---: |
## References

- [CSS layout cookbook](https://developer.mozilla.org/en-US/docs/Web/CSS/Layout_cookbook)
