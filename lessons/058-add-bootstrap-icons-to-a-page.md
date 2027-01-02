| [Previous: Add Icons to an Interface](057-add-icons-to-an-interface.md) | [Next: Use Google Material Symbols in CSS](059-use-google-material-symbols-in-css.md) |
| --- | ---: |

# 058 - Add Bootstrap Icons to a Page

**Course section:** CSS text and typography  
**Prerequisites:** Chapter 057 - Add Icons to an Interface  
**Core idea:** Bootstrap Icons is a standalone icon library that can be loaded as an icon font or used through its SVG assets.

---

## Bootstrap Icons is its own package

Bootstrap Icons can be used without the Bootstrap layout framework. It is a separate icon set. In a project using a package manager, install the icon package:

```sh
npm install bootstrap-icons
```

Then load its stylesheet from the installed package in the project entry HTML or stylesheet setup:

```html
<link rel="stylesheet" href="node_modules/bootstrap-icons/font/bootstrap-icons.css">
```

Use a package bundler's recommended asset handling when the project does not serve `node_modules` directly. Another option is to use individual SVG assets from the package.

## Load from a CDN

For a plain HTML learning example, the official Bootstrap Icons CDN stylesheet can be linked in the document head:

```html
<link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.2/font/bootstrap-icons.min.css"
>
```

A CDN requires a network connection. For a real project, choose a pinned version intentionally and consider whether a local package or selected SVG files fit its build and deployment setup better.

## Use an icon class

Add the `bi` base class and the icon's `bi-*` class:

```html
<a class="profile-link" href="/profile">
    <i class="bi bi-person-circle" aria-hidden="true"></i>
    <span>Profile</span>
</a>
```

The class name identifies the requested glyph. The icon inherits color from surrounding text. Size it with `font-size`:

```css
.profile-link {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    color: #245b83;
}

.profile-link .bi {
    font-size: 1.2em;
}
```

## Accessible icon-only actions

If an icon is the only visible content, label the interactive control:

```html
<button type="button" aria-label="Open settings">
    <i class="bi bi-gear" aria-hidden="true"></i>
</button>
```

Decorative icons next to visible text should be hidden from assistive technology to avoid repeating the label. Do not rely on a private-use font glyph as the button's accessible name.

## Choose the asset form

An icon font is convenient for many interface symbols and allows text-like styling. An SVG gives direct control over the vector and can avoid loading a whole font when only a few icons are needed. Use the format that best fits the app and its build process.

## Practice exercises

1. Explain why Bootstrap Icons can be used without Bootstrap's CSS framework.
2. Add the icon stylesheet to a plain HTML document.
3. Install the icon package in a package-based project.
4. Add `bi` and one `bi-*` icon class to an element.
5. Add a decorative icon beside visible link text.
6. Mark a decorative icon as hidden from assistive technology.
7. Label an icon-only settings button.
8. Use `font-size` to change the icon's visual size.
9. Use `currentColor` through the surrounding text color.
10. Explain one difference between icon font and SVG usage.
11. Verify that the icon stylesheet loaded in the browser.
12. Test an icon when the CDN is unavailable.
13. Replace an icon font glyph with an SVG for a single critical symbol.
14. Align an icon with adjacent text using flexbox.
15. Add a gap between icon and label without inserting spaces in the text.
16. Choose a pinned library version for a page and explain why versioning matters.
17. Explain why icon-only controls need accessible names.
18. Check that an icon does not receive keyboard focus independently.
19. Build three links with different Bootstrap Icons and clear text labels.
20. Compare loading a full icon font with using only a few SVG assets.

## Coding challenges

### Challenge 1 - Profile toolbar

Create a toolbar with profile, notifications, and settings actions. Use Bootstrap Icons, visible text where space allows, and clear labels for icon-only buttons.

### Challenge 2 - Accessible icon buttons

Build three icon-only buttons with distinct accessible names, hidden decorative glyphs, and visible keyboard focus styles.

### Challenge 3 - Package and CDN comparison

Create one local package example and one CDN example. Explain how each is loaded and what happens when the external network request fails.

### Challenge 4 - Responsive action links

Create a set of icon-and-text links that wrap on narrow screens. Keep glyph alignment, gap, and link focus clear.

### Challenge 5 - Font versus SVG choice

Use an icon font for several repeated interface symbols and an SVG for a custom mark. Explain why each format suits its role.

## Quick review

- Bootstrap Icons is a separate package from the Bootstrap CSS framework.
- Load its stylesheet through a package setup or a CDN.
- Use the `bi` class with a specific `bi-*` glyph class.
- Icons inherit text color and can be sized with font properties.
- Decorative icons should be hidden from assistive technology; icon-only controls need labels.

| [Previous: Add Icons to an Interface](057-add-icons-to-an-interface.md) | [Next: Use Google Material Symbols in CSS](059-use-google-material-symbols-in-css.md) |
| --- | ---: |
## References

- [Bootstrap Icons](https://icons.getbootstrap.com/)
