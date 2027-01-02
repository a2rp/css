| [Previous: Scale Videos and Embedded Media](206-scale-videos-and-embedded-media.md) | [Next: Create a Responsive Field Guide Template](208-create-a-responsive-field-guide-template.md) |
| --- | ---: |

# 207 - Understand Responsive CSS Frameworks

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 206 - Scale Videos and Embedded Media  
**Core idea:** A CSS framework packages reusable layout rules, components, and conventions, but a framework does not replace understanding how the browser lays out content.

## Recognize common framework parts

A framework may provide a container, a grid, spacing utilities, typography defaults, and reusable components. A grid often uses rows and columns or responsive utility classes.

~~~html
<div class="container">
    <div class="row">
        <main class="column column--wide">Article</main>
        <aside class="column column--narrow">Related links</aside>
    </div>
</div>
~~~

The class names above are illustrative. Each framework has its own API, naming rules, breakpoints, and version behavior. Read the documentation for the version actually installed.

## Compare with plain CSS

~~~css
.layout {
    width: min(100% - 2rem, 70rem);
    margin-inline: auto;
    display: grid;
    grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr);
    gap: 1.5rem;
}
~~~

Plain CSS can be enough for a small page. A framework may help a larger team share conventions or build a consistent component system. The choice depends on project needs, maintenance, accessibility, customization, and bundle cost.

## Avoid unnecessary framework code

Use only the framework features the project needs. Check whether utilities produce a large stylesheet, whether components match the design, and whether the generated markup remains accessible. Do not add a dependency only to create a simple row or card.

## Exercises

1. Identify a framework's container, grid, and spacing conventions.
2. Find its responsive breakpoint documentation.
3. Build a two-column layout in plain CSS.
4. Compare the plain CSS version with a framework grid.
5. Check framework version-specific class names.
6. Inspect the final CSS bundle size.
7. Test keyboard focus on framework components.
8. Review whether component markup uses semantic elements.
9. Customize one token or theme value.
10. Avoid loading unused framework features.
11. Choose a framework only when it solves a project need.
12. Explain which underlying CSS layout model the framework uses.

## Coding challenges

### Challenge 1 - Framework-free layout

Build a responsive article and sidebar with Grid, then describe the CSS rules that a framework might otherwise abstract.

### Challenge 2 - Utility class audit

Take a page with many utility classes and group the repeated visual decisions into a small set of reusable component classes.

### Challenge 3 - Framework evaluation

Compare two approaches for a small project. Consider learning cost, customization, accessibility, maintenance, and output size.

## Quick review

- Frameworks package conventions and reusable CSS.
- Framework APIs and breakpoints vary by version.
- Understand the underlying CSS model.
- Use dependencies only when they serve a project need.

| [Previous: Scale Videos and Embedded Media](206-scale-videos-and-embedded-media.md) | [Next: Create a Responsive Field Guide Template](208-create-a-responsive-field-guide-template.md) |
| --- | ---: |
## References

- [CSS frameworks](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/What_is_CSS)
