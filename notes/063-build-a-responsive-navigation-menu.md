| [Previous: Shape Readable Lists](062-shape-readable-lists.md) | [Next: Style Data Tables for Reading](064-style-data-tables-for-reading.md) |
| --- | ---: |

# 063 - Build a Responsive Navigation Menu

**Course section:** CSS links and lists  
**Prerequisites:** Chapter 062 - Shape Readable Lists  
**Core idea:** Combine a semantic navigation landmark, a list of links, and flexible CSS to create a menu that works at different widths and with keyboard input.

---

## Use navigation and list elements

Navigation is a set of destinations. Use a `nav` landmark with a list of anchors so the structure is clear to browsers, assistive technology, and people reading the markup:

```html
<nav class="site-nav" aria-label="Main navigation">
    <ul class="site-nav__list">
        <li><a href="index.html" aria-current="page">Home</a></li>
        <li><a href="courses.html">Courses</a></li>
        <li><a href="about.html">About</a></li>
        <li><a href="contact.html">Contact</a></li>
    </ul>
</nav>
```

Give a navigation landmark a useful label when a page has more than one navigation region. Mark the current page with `aria-current="page"` on its link.

## Reset list appearance and arrange links

Remove the default list markers and arrange list items in a row with flexbox:

```css
.site-nav__list {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin: 0;
    padding: 0;
    list-style: none;
}

.site-nav a {
    display: block;
    padding: 0.7rem 1rem;
    border-radius: 0.4rem;
    color: #174f85;
    text-decoration: none;
}
```

`flex-wrap: wrap` lets the links move to another row when the available width becomes small. Use a gap instead of adding spaces to the link text.

## Show hover, focus, and the current page

Give pointer and keyboard users clear interaction feedback. Use a persistent style for the current destination:

```css
.site-nav a:hover {
    background-color: #e5edf7;
}

.site-nav a:focus-visible {
    outline: 3px solid #b75a00;
    outline-offset: 2px;
}

.site-nav a[aria-current="page"] {
    background-color: #174f85;
    color: #fff;
    font-weight: 700;
}
```

Do not indicate the current page with color alone. You can add a border or another visual cue as well.

## Make a vertical menu

For a side navigation list, switch the direction and let each link fill the available width:

```css
.side-nav__list {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    margin: 0;
    padding: 0;
    list-style: none;
}

.side-nav a {
    display: block;
    padding: 0.65rem 0.85rem;
}
```

Use a separate class for a different menu arrangement rather than relying on fragile selectors based on where the nav appears in the page.

## Adapt to narrow screens

For a simple menu, wrapping can be enough. The layout remains visible and usable without requiring a script-driven toggle:

```css
.site-nav__list {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem;
}

@media (max-width: 34rem) {
    .site-nav__list {
        align-items: stretch;
        flex-direction: column;
    }

    .site-nav a {
        width: 100%;
    }
}
```

If a design hides links behind a menu button, that button must actually open and close the menu, expose its state, and support keyboard use. CSS alone does not provide the button's behavior.

## Practice exercises

1. Create a `nav` landmark with a descriptive label.
2. Put four navigation links inside a `ul` and `li` structure.
3. Mark the current destination with `aria-current="page"`.
4. Remove default markers and list indentation for the menu only.
5. Use flexbox to place links in a horizontal row.
6. Add a gap between links without adding spaces inside labels.
7. Add padding to make each link target easier to use.
8. Add separate hover and `:focus-visible` styles.
9. Give the current page a style that does not depend only on color.
10. Let the navigation links wrap when the row runs out of space.
11. Change the menu to a vertical list at a narrow breakpoint.
12. Create a side navigation variant with a separate class.
13. Test all links by pressing Tab and Enter.
14. Add a second navigation region and give it its own label.
15. Explain what behavior is required if a menu is collapsed behind a button.

## Coding challenges

### Challenge 1 - Course navigation

Build a four-link course navigation bar. Show the current chapter, create visible keyboard focus, and let the links wrap on narrow screens.

### Challenge 2 - Two navigation regions

Create a main navigation and a footer navigation. Give each a useful accessible label and style the two lists differently without changing their link behavior.

### Challenge 3 - Responsive menu comparison

Create one always-visible wrapping menu and one narrow-screen vertical menu. Test both at desktop and phone widths and explain how each handles limited space.

## Quick review

- Use `nav`, a list, and anchors for navigation.
- `aria-current="page"` identifies the current destination.
- Flexbox arranges links and wrapping helps narrow layouts.
- Keep hover and keyboard focus states visible.
- A collapsed menu needs working interaction behavior, not just a visual CSS change.

| [Previous: Shape Readable Lists](062-shape-readable-lists.md) | [Next: Style Data Tables for Reading](064-style-data-tables-for-reading.md) |
| --- | ---: |
## References

- [Responsive navigation](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
