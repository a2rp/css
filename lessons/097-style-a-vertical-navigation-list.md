| [Previous: Build a Horizontal Navigation Bar](096-build-a-horizontal-navigation-bar.md) | [Next: Arrange Navigation Links in a Row](098-arrange-navigation-links-in-a-row.md) |
| --- | ---: |

# 097 - Style a Vertical Navigation List

**Course section:** CSS images and navigation  
**Prerequisites:** Chapter 096 - Build a Horizontal Navigation Bar  
**Core idea:** Arrange navigation links as a vertical list with full-width targets, clear current-page styling, and visible keyboard focus.

---

## Use the navigation list structure

Keep destinations as anchors inside list items. The list structure helps communicate that the links form a group:

```html
<nav class="side-menu" aria-label="Guide sections">
    <ul>
        <li><a href="overview.html" aria-current="page">Overview</a></li>
        <li><a href="materials.html">Materials</a></li>
        <li><a href="care.html">Care notes</a></li>
    </ul>
</nav>
```

## Remove default list styling

Scope the reset to this menu and arrange its items in a column:

```css
.side-menu ul {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    margin: 0;
    padding: 0;
    list-style: none;
}
```

Flexbox provides a consistent gap between rows and avoids needing margins on each link.

## Make the whole row clickable

Set links to `display: block` so their padding extends the target across the menu width:

```css
.side-menu a {
    display: block;
    padding: 0.75rem 1rem;
    border-inline-start: 0.2rem solid transparent;
    color: #173d5a;
    text-decoration: none;
}
```

Use a state style that does not depend only on color:

```css
.side-menu a:hover,
.side-menu a:focus-visible {
    background-color: #e7eff5;
}

.side-menu a:focus-visible {
    outline: 2px solid #a64d12;
    outline-offset: 2px;
}

.side-menu a[aria-current="page"] {
    border-inline-start-color: #17664e;
    font-weight: 700;
}
```

## Add nested navigation carefully

Nested links can show a hierarchy, but each level needs clear indentation and focus feedback:

```css
.side-menu ul ul {
    margin-inline-start: 1rem;
    padding-inline-start: 0.75rem;
    border-inline-start: 1px solid #c4d0d9;
}
```

Avoid deep nesting that makes labels difficult to scan. If each item is a destination, keep it a link.

## Practice exercises

1. Create a vertical navigation with three links.
2. Reset the list markers, margin, and padding.
3. Use flexbox with `flex-direction: column`.
4. Add a consistent gap between links.
5. Set each anchor to `display: block`.
6. Increase the link padding and test the click target.
7. Add hover and focus-visible styles.
8. Mark the current page with `aria-current="page"`.
9. Add a non-color current-page indicator such as a border.
10. Add one nested list and style its indentation.
11. Test keyboard focus through all menu links.
12. Check that focus outlines are not clipped by the menu container.
13. Give the navigation landmark a useful label.
14. Explain why links should remain anchors rather than styled text.
15. Make the vertical menu fill a sidebar without forcing the page to overflow.

## Coding challenges

### Challenge 1 - Guide sidebar

Create a vertical guide menu with five sections and one nested group. Make the current destination distinct and the full link row clickable.

### Challenge 2 - Keyboard navigation

Build a vertical menu with hover, focus-visible, and active page styles. Test it without a mouse and confirm the focused link is always obvious.

### Challenge 3 - Narrow-screen side menu

Create a page with a vertical side menu and main content. At narrow widths, place the menu above the content while preserving the same link order.

## Quick review

- A vertical menu can use a flex column with a gap.
- Block links make the full padded row clickable.
- Keep focus visible and identify the current page with `aria-current`.
- Use borders or weight as additional cues beyond color.
- Keep nested navigation shallow and easy to scan.

| [Previous: Build a Horizontal Navigation Bar](096-build-a-horizontal-navigation-bar.md) | [Next: Arrange Navigation Links in a Row](098-arrange-navigation-links-in-a-row.md) |
| --- | ---: |
## References

- [Navigation and list styling](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Navigation)
