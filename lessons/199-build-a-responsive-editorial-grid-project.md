| [Previous: Build a Twelve-column Grid](198-build-a-twelve-column-grid.md) | [Next: Provide Fallbacks with CSS Supports](200-provide-fallbacks-with-css-supports.md) |
| --- | ---: |

# 199 - Build a Responsive Editorial Grid Project

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 198 - Build a Twelve-column Grid  
**Core idea:** Combine Grid tracks, areas, spacing, and responsive changes to build an original editorial front page called Northline Fieldnotes.

## Plan the page regions

The page contains a masthead, topic navigation, one featured story, two smaller stories, and a footer. Keep the markup in a meaningful reading order.

~~~html
<div class="fieldnotes">
    <header class="masthead">
        <p class="masthead__eyebrow">Northline Fieldnotes</p>
        <h1>Ideas for curious places</h1>
    </header>

    <nav class="topics" aria-label="Story topics">
        <a href="#coast">Coast</a>
        <a href="#forest">Forest</a>
        <a href="#city">City</a>
    </nav>

    <main class="stories">
        <article class="story story--feature" id="coast">
            <p class="story__label">Field report</p>
            <h2>Reading the shoreline after rain</h2>
            <p>Follow the small marks left by water, wind, and passing birds.</p>
        </article>
        <article class="story" id="forest">
            <p class="story__label">Notebook</p>
            <h2>A quieter path through the pines</h2>
        </article>
        <article class="story" id="city">
            <p class="story__label">Dispatch</p>
            <h2>Gardens growing above the street</h2>
        </article>
    </main>

    <footer class="colophon">Northline Fieldnotes - Independent stories for slow looking.</footer>
</div>
~~~

## Build the grid composition

~~~css
*,
*::before,
*::after {
    box-sizing: border-box;
}

.fieldnotes {
    width: min(100% - 2rem, 76rem);
    margin-inline: auto;
    padding-block: 1.5rem 3rem;
}

.masthead {
    padding-block: 2rem;
    border-bottom: 1px solid #87939a;
}

.topics {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem 1.5rem;
    padding-block: 1rem 2rem;
}

.topics a {
    color: #174a65;
}

.stories {
    display: grid;
    grid-template-columns: repeat(12, minmax(0, 1fr));
    gap: 1rem;
}

.story {
    grid-column: span 6;
    min-height: 15rem;
    padding: clamp(1rem, 3vw, 2rem);
    background: #e9eff0;
}

.story--feature {
    grid-column: span 12;
    min-height: 24rem;
    background: #d5e2e3;
}

.story h2 {
    max-width: 18ch;
    font-size: clamp(1.5rem, 4vw, 3rem);
}

.colophon {
    margin-top: 2rem;
    padding-top: 1rem;
    border-top: 1px solid #87939a;
}

@media (max-width: 42rem) {
    .story,
    .story--feature {
        grid-column: 1 / -1;
        min-height: auto;
    }
}
~~~

## Improve and personalize the project

Use original story titles and details. Add a local color system, focus-visible states for links, and clear spacing. A visual image can be added later with meaningful alternative text. Keep headings in a logical order and make each navigation link point to a real section.

## Exercises

1. Create the page regions in a meaningful source order.
2. Make a 12-column story grid.
3. Give one feature story the full width.
4. Let two secondary stories share a row.
5. Collapse all stories to one column on narrow screens.
6. Add consistent page and card spacing.
7. Use clamp() for a responsive heading.
8. Add a visible focus state to topic links.
9. Make every topic link target an existing section.
10. Test at intermediate viewport sizes.
11. Keep the footer below the story grid.
12. Replace placeholder copy with original content.

## Coding challenges

### Challenge 1 - Add a lead image

Add an image to the feature story. Preserve its aspect ratio and include alt text that describes its relevant content.

### Challenge 2 - Change the composition

Make the feature story span eight columns and a supporting story span four columns on wide screens. Return to a single column on narrow screens.

### Challenge 3 - Editorial polish

Add a date, author line, card labels, and a distinct hover style. Keep contrast and reading order clear.

## Quick review

- Grid can express the page's two-dimensional editorial composition.
- Named regions and source order keep structure understandable.
- Responsive spans should change when the content needs it.
- Use original content and preserve accessible link and heading behavior.

| [Previous: Build a Twelve-column Grid](198-build-a-twelve-column-grid.md) | [Next: Provide Fallbacks with CSS Supports](200-provide-fallbacks-with-css-supports.md) |
| --- | ---: |
## References

- [Responsive design with grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Realizing_common_layouts_using_grids)
