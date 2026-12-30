| [Previous: Group CSS Selectors for Shared Styles](004-group-css-selectors-for-shared-styles.md) | [Next: Connect a Stylesheet to an HTML Page](006-connect-a-stylesheet-to-an-html-page.md) |
| --- | ---: |

# 005 - Practice Choosing CSS Selectors

**Course section:** CSS foundations  
**Prerequisites:** Chapters 003 and 004 - CSS selectors and grouped styles  
**Core idea:** Choose the narrowest clear selector that matches the elements intended to share a style.

---

## A page to work with

Use this small page as the starting point for the practice tasks:

```html
<header class="site-header">
    <a class="brand" href="/">Northstar Journal</a>
    <nav class="primary-nav">
        <a href="/stories">Stories</a>
        <a href="/about">About</a>
    </nav>
</header>
<main id="main-content">
    <h1 class="page-title">Field notes</h1>
    <article class="story-card">
        <h2>First light</h2>
        <p class="story-summary">A quiet walk before sunrise.</p>
        <a class="read-link" href="/stories/first-light">Read story</a>
    </article>
    <aside class="notice">New entries arrive on Fridays.</aside>
</main>
<footer class="site-footer">
    <a href="/contact">Contact</a>
</footer>
```

Before writing CSS, identify which elements are unique, which roles may repeat, and which elements share a tag.

## Selector decisions

### Style all instances of an element

Use the element selector when the styling is appropriate for every instance:

```css
body {
    font-family: Arial, sans-serif;
}
```

This affects the document body and sets a font inherited by most text descendants.

### Style a reusable role

Use a class where the same role may be used in more than one place:

```css
.notice {
    padding: 1rem;
    border: 1px solid #9bb9ae;
}
```

If the page later contains several notices, this selector still expresses the intended role.

### Style a unique region

An id can target the unique main region:

```css
#main-content {
    width: min(100% - 2rem, 70rem);
    margin-inline: auto;
}
```

For a visual style likely to be reused, a class is usually more flexible than an id.

### Target elements inside a component

```css
.story-card h2 {
    margin-block: 0 0.5rem;
}

.primary-nav a {
    text-decoration: none;
}
```

These selectors match headings inside story cards and links inside the primary navigation. A heading elsewhere is not matched by `.story-card h2`.

### Group independent targets

```css
.brand,
.page-title {
    color: #1d4942;
}
```

Both targets share the color. Commas separate selectors; they do not create a parent-child relationship.

## Read selector specificity in plain terms

For now, use this practical order when choosing a selector: element selector for broad defaults, class selector for reusable component styling, and id selector for a unique target when needed. If a selector becomes a long chain of ids and classes, first ask whether a simpler class can express the role. Later cascade lessons will explain which rule wins when multiple selectors match.

## Worked selection map

| Goal | Selector | Why |
| --- | --- | --- |
| Set the base font | `body` | Applies a document-wide default |
| Style each story card | `.story-card` | Names a reusable component role |
| Style story headings | `.story-card h2` | Restricts headings to story cards |
| Style every navigation link | `.primary-nav a` | Targets links within the navigation |
| Share a title color | `.brand, .page-title` | Two independent targets share a declaration |
| Set main content width | `#main-content` | Targets the unique main region |

## Practice exercises

1. Select all `article` elements and give them a bottom margin.
2. Write a class selector for every element with class `story-card`.
3. Select only `h2` elements inside `.story-card`.
4. Select links inside `.site-footer`.
5. Group `.brand` and `.page-title` so they share a font weight.
6. Write a selector for the unique `main` element with id `main-content`.
7. Explain why `main a` matches a different set than `main, a`.
8. Add a second `.notice` in the HTML and explain which rule applies to it.
9. Write a selector for every paragraph, then one for `.story-summary` only.
10. Use a grouped selector for `h1` and `.brand`.
11. Describe why `.primary-nav a` is more focused than `a` for navigation styling.
12. Find a visual role that could recur and choose a class name for it.
13. Find a unique page landmark and decide whether an id or class communicates the target better.
14. Correct the selector `story-card h2` for an element with class `story-card`.
15. Correct the selector `#notice` when the HTML uses `class="notice"`.
16. Write a rule that selects a link inside a story card, but not the footer link.
17. Group `.read-link` and `.primary-nav a` for a shared underline offset.
18. Explain what the universal selector would match in the sample page.
19. Replace an overly specific selector chain with a reusable class selector.
20. For each rule in your sample stylesheet, list the exact HTML elements that match it.

## Coding challenges

### Challenge 1 - Style the journal shell

Use the sample HTML. Write clear selectors for the page width, header brand, navigation links, story card, and footer links. Keep each selector tied to a meaningful role.

### Challenge 2 - Repeatable alert cards

Add three notices with the same class and one with an additional class such as `notice-important`. Use the shared class for common styles and the extra class for one difference.

### Challenge 3 - Selector map from HTML

Create a page with a header, navigation, main content, two articles, and footer. Make a table of at least eight selectors and the elements each matches. Then implement the table in CSS.

### Challenge 4 - Refactor brittle selectors

Write a deliberately long selector for a button in a card. Add a class to the button, replace the long chain with that class, and confirm the appearance stays the same.

### Challenge 5 - Find and fix mismatches

Create at least four intentional mismatches between class or id values in HTML and CSS. Diagnose each one and fix it. Keep a short note describing why the original rule matched nothing.

## Quick review

- Use element selectors for broad tag defaults and classes for reusable roles.
- Use descendant selectors to target an element within a component.
- Use commas when independent targets share declarations.
- Match the spelling and punctuation of HTML class and id values exactly.
- Prefer simple selectors that make the styling intent easy to understand.

| [Previous: Group CSS Selectors for Shared Styles](004-group-css-selectors-for-shared-styles.md) | [Next: Connect a Stylesheet to an HTML Page](006-connect-a-stylesheet-to-an-html-page.md) |
| --- | ---: |
## References

- [Selectors and combinators](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Basic_selectors)
