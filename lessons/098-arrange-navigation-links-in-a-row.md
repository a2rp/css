| [Previous: Style a Vertical Navigation List](097-style-a-vertical-navigation-list.md) | [Next: Build a Layered Dropdown Menu](099-build-a-layered-dropdown-menu.md) |
| --- | ---: |

# 098 - Arrange Navigation Links in a Row

**Course section:** CSS images and navigation  
**Prerequisites:** Chapter 097 - Style a Vertical Navigation List  
**Core idea:** Use flexbox to lay out navigation links horizontally, distribute space, and allow the bar to adapt when the viewport narrows.

---

## Arrange links with flexbox

Keep the semantic list, then set it to a flex row:

```css
.top-nav__list {
    display: flex;
    align-items: center;
    gap: 0.4rem;
    margin: 0;
    padding: 0;
    list-style: none;
}
```

The list items become flex items, and `gap` controls the space between them.

## Style each link as a padded tab

```css
.top-nav a {
    display: block;
    padding: 0.7rem 0.9rem;
    border-radius: 0.4rem;
    color: #173d5a;
    text-decoration: none;
}

.top-nav a:hover,
.top-nav a:focus-visible {
    background-color: #e4edf4;
}

.top-nav a:focus-visible {
    outline: 2px solid #a64d12;
    outline-offset: 2px;
}
```

Keep the focus style visible even when links are tightly spaced. Do not remove the outline without providing an equally clear replacement.

## Distribute the links

Use `justify-content` to control how the row uses available space:

```css
.top-nav__list--spread {
    justify-content: space-between;
}

.top-nav__list--centered {
    justify-content: center;
}
```

`space-between` places free space between items. `center` groups the links in the middle. Use `gap` for a predictable minimum spacing.

## Add a brand and navigation group

The bar itself can use flexbox to separate a brand from its links:

```css
.top-nav__inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
}
```

Let the row wrap at narrow widths if a collapsed menu interaction has not been built:

```css
.top-nav__inner,
.top-nav__list {
    flex-wrap: wrap;
}
```

Keep every destination visible unless a functional menu button and its behavior are implemented.

## Practice exercises

1. Create a semantic list of four navigation links.
2. Set the list to `display: flex`.
3. Add a gap between list items.
4. Style each anchor as a block with padding.
5. Align the links vertically with `align-items`.
6. Center the row with `justify-content: center`.
7. Spread links across the bar with `space-between`.
8. Add hover and focus-visible backgrounds.
9. Add a visible focus outline.
10. Add a brand element beside the navigation list.
11. Let the bar wrap when its contents do not fit.
12. Test the bar at a narrow viewport without hiding links.
13. Explain why `gap` is more predictable than margins on each link.
14. Mark the current destination with `aria-current="page"`.
15. Compare centered and space-between link distribution.

## Coding challenges

### Challenge 1 - Journal top bar

Build a top bar with a site title and five navigation links. Align the title and links with flexbox and let them wrap cleanly at narrow widths.

### Challenge 2 - Current section tabs

Create a row of section links with a current-page treatment, hover style, and keyboard focus ring. Keep their labels understandable without color.

### Challenge 3 - Navigation width test

Create a horizontal menu with long labels. Test whether it wraps without overflow, then adjust gaps and padding while keeping comfortable click targets.

## Quick review

- Flexbox arranges navigation links in a row.
- `gap` controls predictable space between items.
- `justify-content` distributes or centers the link group.
- Use clear focus styles and mark the current destination.
- Keep links available on narrow screens unless a working menu interaction exists.

| [Previous: Style a Vertical Navigation List](097-style-a-vertical-navigation-list.md) | [Next: Build a Layered Dropdown Menu](099-build-a-layered-dropdown-menu.md) |
| --- | ---: |
## References

- [Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
