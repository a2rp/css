| [Previous: Add Bootstrap Icons to a Page](058-add-bootstrap-icons-to-a-page.md) | [Next: Style Links for Every State](060-style-links-for-every-state.md) |
| --- | ---: |

# 059 - Use Google Material Symbols in CSS

**Course section:** CSS text and typography  
**Prerequisites:** Chapter 058 - Add Bootstrap Icons to a Page  
**Core idea:** Load Material Symbols as a web font, turn words into icons with ligatures, and style the icons with CSS.

---

## Load the icon font

Material Symbols can be loaded from Google Fonts with a stylesheet link in the document head. This example requests the Outlined style:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link
    href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined"
    rel="stylesheet"
>
```

This font is delivered over the network, so the browser needs an internet connection to fetch it. A project can instead download and serve font files according to its licensing and deployment needs.

## Turn a ligature into an icon

Write a supported icon name inside an element with the `material-symbols-outlined` class. The font uses a text ligature to display the matching symbol:

```html
<span class="material-symbols-outlined" aria-hidden="true">home</span>
<span class="material-symbols-outlined" aria-hidden="true">search</span>
<span class="material-symbols-outlined" aria-hidden="true">calendar_month</span>
```

The words are icon names, not page content. The icon font must load for the words to become symbols.

## Add the base styling

Set the font family and a few layout properties so icons align consistently with nearby text:

```css
.material-symbols-outlined {
    display: inline-block;
    font-family: "Material Symbols Outlined";
    font-size: 1.5rem;
    font-style: normal;
    font-weight: normal;
    line-height: 1;
    white-space: nowrap;
    direction: ltr;
    -webkit-font-smoothing: antialiased;
    font-feature-settings: "liga";
}
```

The `font-feature-settings` declaration enables ligatures, which map icon names such as `home` to their corresponding glyphs.

## Set the size and color

Icons use normal text styling for color and size:

```css
.navigation-icon {
    color: #246b55;
    font-size: 1.75rem;
}
```

Use `currentColor` when an icon should follow the color of its parent:

```css
.navigation-link {
    color: #245b83;
}

.navigation-link .material-symbols-outlined {
    color: currentColor;
}
```

## Adjust variable font axes

Material Symbols includes variable axes such as fill, weight, grade, and optical size. Set them with `font-variation-settings`:

```css
.material-symbols-outlined {
    font-variation-settings:
        "FILL" 0,
        "wght" 400,
        "GRAD" 0,
        "opsz" 24;
}

.material-symbols-filled {
    font-variation-settings:
        "FILL" 1,
        "wght" 500,
        "GRAD" 0,
        "opsz" 24;
}
```

Use a fill value of `0` for an outlined appearance and `1` for a filled appearance. Keep axis values within the range supported by the selected font.

## Choose a visual family

The Outlined, Rounded, and Sharp families give symbols different shapes. Request the family you want in the Google Fonts URL and use its matching family name in CSS. For example, a rounded request uses `Material+Symbols+Rounded` in the URL and `"Material Symbols Rounded"` in `font-family`.

## Keep the icon accessible

Hide an icon when nearby visible text already explains its meaning:

```html
<a class="navigation-link" href="/account">
    <span class="material-symbols-outlined" aria-hidden="true">person</span>
    <span>Account</span>
</a>
```

An icon-only control needs an accessible name on the control itself:

```html
<button type="button" aria-label="Open search">
    <span class="material-symbols-outlined" aria-hidden="true">search</span>
</button>
```

Do not depend on the ligature word as the accessible name. If the font fails to load, the word may appear instead of the symbol.

## Practice exercises

1. Add the Material Symbols Outlined stylesheet to a page.
2. Add a `home` symbol to a navigation link.
3. Add `search`, `person`, and `settings` symbols to separate controls.
4. Write the base `.material-symbols-outlined` CSS rule.
5. Change an icon's size with `font-size`.
6. Change an icon's color using the `color` property.
7. Use `currentColor` so a symbol follows the link color.
8. Explain how a ligature converts an icon name into a glyph.
9. Add `font-feature-settings: "liga"` to the icon font rule.
10. Create a filled symbol using the `FILL` axis.
11. Compare the appearance of fill values `0` and `1`.
12. Set the weight and optical size axes.
13. Request the Rounded family and update its CSS font family.
14. Hide a decorative icon from assistive technology.
15. Add an accessible label to a button that contains only an icon.
16. Inspect the page when the font stylesheet is blocked.
17. Add a text label beside each icon in a navigation bar.
18. Align an icon and label with inline flex and a small gap.
19. Build a compact toolbar with home, notifications, and account actions.
20. Explain why a ligature word should not be the only accessible label.

## Coding challenges

### Challenge 1 - Primary navigation

Build a navigation bar with home, article, and account links. Place a Material Symbol beside each visible label and use CSS for consistent size, color, and spacing.

### Challenge 2 - Search control

Create a search button containing a search symbol. Give the button an accessible name, hide the decorative symbol, and show a visible keyboard focus style.

### Challenge 3 - Fill toggle styles

Use the same symbol in outlined and filled styles. Create two CSS classes that set the `FILL` axis to different values.

### Challenge 4 - Choose a symbol family

Build a small profile panel using one family of Material Symbols. Then request another family and compare how the shape changes while preserving the same layout.

### Challenge 5 - Network fallback check

Create an icon toolbar and test it with the font request blocked. Describe what a visitor sees and ensure every control still has a useful accessible name.

## Quick review

- Material Symbols can be loaded as a web font from Google Fonts.
- Ligature names inside the icon element select glyphs.
- CSS controls icon size, color, alignment, and variable font axes.
- Decorative icons should be hidden from assistive technology.
- Icon-only controls need an accessible name independent of the font glyph.

| [Previous: Add Bootstrap Icons to a Page](058-add-bootstrap-icons-to-a-page.md) | [Next: Style Links for Every State](060-style-links-for-every-state.md) |
| --- | ---: |
## References

- [Material Symbols guide](https://developers.google.com/fonts/docs/material_symbols)
