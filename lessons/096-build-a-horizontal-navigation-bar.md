| [Previous: Build a Hover-Reveal Feature Card](095-build-a-hover-reveal-feature-card.md) | [Next: Style a Vertical Navigation List](097-style-a-vertical-navigation-list.md) |
| --- | ---: |

# 096 - Build a Horizontal Navigation Bar

**Course section:** CSS images and navigation  
**Prerequisites:** Chapter 095 - Build a Hover-Reveal Feature Card  
**Core idea:** Start a navigation bar with semantic links and a list, then use CSS to remove default list spacing and provide consistent interaction styles.

---

## Write navigation markup

Use a navigation landmark containing a list of links. The list represents a set of related destinations:

```html
<nav class="primary-nav" aria-label="Main navigation">
    <ul class="primary-nav__list">
        <li><a href="index.html" aria-current="page">Home</a></li>
        <li><a href="journal.html">Journal</a></li>
        <li><a href="field-guide.html">Field guide</a></li>
        <li><a href="about.html">About</a></li>
    </ul>
</nav>
```

If a page has multiple navigation landmarks, give each a distinct accessible label. Use real links with meaningful destinations.

## Reset list spacing

Lists have browser-provided margins, padding, and markers. Reset only the navigation list:

```css
.primary-nav__list {
    margin: 0;
    padding: 0;
    list-style: none;
}
```

Avoid a broad `ul` rule if other lists on the page should keep their markers and indentation.

## Style the navigation links

Give each link a comfortable target and clear default appearance:

```css
.primary-nav a {
    display: block;
    padding: 0.75rem 1rem;
    color: #153c59;
    text-decoration: none;
}

.primary-nav a:hover {
    background-color: #e5edf4;
}

.primary-nav a:focus-visible {
    outline: 3px solid #ae4f11;
    outline-offset: 2px;
}

.primary-nav a[aria-current="page"] {
    font-weight: 700;
    text-decoration: underline;
    text-underline-offset: 0.25em;
}
```

The current page remains identifiable even when the pointer is not over it. Keep a visible focus style for keyboard users.

## Choose a bar container

A navigation bar can have a border, background, or centered inner width without changing the link structure:

```css
.primary-nav {
    border-block: 1px solid #c5d0d9;
    background-color: #f6f8fa;
}

.primary-nav__list {
    width: min(100% - 2rem, 70rem);
    margin-inline: auto;
}
```

This chapter builds the shared foundation. The next chapters arrange the list vertically and horizontally.

## Practice exercises

1. Create a navigation landmark with an accessible label.
2. Add a list with four destination links.
3. Mark the current page with `aria-current="page"`.
4. Remove list markers from only the navigation list.
5. Reset the list's margin and padding.
6. Make each link a block with padding.
7. Add a hover background.
8. Add a focus-visible outline.
9. Give the current page a persistent visual style.
10. Add a border and background to the navigation region.
11. Center the inner list within a maximum width.
12. Create a second footer navigation with a different accessible label.
13. Test every link with Tab and Enter.
14. Explain why navigation links should have real destinations.
15. Review whether any unrelated lists were affected by your reset.

## Coding challenges

### Challenge 1 - Journal navigation

Create a four-link navigation for a field journal. Use a semantic list, mark the current page, and style hover and keyboard focus states.

### Challenge 2 - Shared site shell

Build a header navigation and a footer navigation. Give each landmark a clear name and keep their link styles visually related but distinct.

### Challenge 3 - Navigation audit

Check a navigation bar at keyboard focus, pointer hover, current page, and narrow viewport. Improve any link that is hard to identify or activate.

## Quick review

- Use a navigation landmark, list, and real links.
- Reset only the list used for navigation.
- Style links with adequate padding and clear interaction states.
- Mark the current page with `aria-current="page"`.
- Give multiple navigation landmarks distinct labels.

| [Previous: Build a Hover-Reveal Feature Card](095-build-a-hover-reveal-feature-card.md) | [Next: Style a Vertical Navigation List](097-style-a-vertical-navigation-list.md) |
| --- | ---: |
## References

- [Navigation and list styling](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Navigation)
