| [Previous: Build a Typography-Focused Story Page](056-build-a-typography-focused-story-page.md) | [Next: Add Bootstrap Icons to a Page](058-add-bootstrap-icons-to-a-page.md) |
| --- | ---: |

# 057 - Add Icons to an Interface

**Course section:** CSS text and typography  
**Prerequisites:** Chapters 048 to 055 - Font families and text styling  
**Core idea:** Icons can be added as SVG images, inline SVG, icon fonts, or simple CSS shapes, then sized and colored with CSS.

---

## Choose an icon format

- **Inline SVG** gives control over the vector paths and can inherit CSS colors.
- **SVG or image file** keeps artwork separate from markup.
- **Icon font** maps icon shapes to font glyphs and is styled with font properties.
- **CSS shapes** can draw very simple decorations, but are not suitable for detailed artwork.

Choose a method that fits the project and keep icon assets consistent in stroke, fill, and visual weight.

## Size and color an SVG

```html
<svg class="action-icon" viewBox="0 0 24 24" aria-hidden="true">
    <path d="M5 12h14M13 6l6 6-6 6" />
</svg>
```

```css
.action-icon {
    width: 1.25em;
    height: 1.25em;
    fill: none;
    stroke: currentColor;
    stroke-width: 1.8;
    vertical-align: -0.2em;
}
```

`currentColor` lets the icon follow the surrounding text color. The SVG is marked decorative because the adjacent link text already names the action.

## Decorative and meaningful icons

Hide decorative icons from assistive technology with `aria-hidden="true"`. If an icon is the only visible content in a button, give the button an accessible name:

```html
<button type="button" aria-label="Open search">
    <svg aria-hidden="true" viewBox="0 0 24 24">
        <circle cx="10.5" cy="10.5" r="6.5" />
        <path d="m16 16 5 5" />
    </svg>
</button>
```

An icon should not be the only clue if its meaning is unfamiliar. Use visible text where it makes an action clearer.

## Use a CSS pseudo-element carefully

Pseudo-elements can add a decorative marker without extra HTML:

```css
.external-link::after {
    content: "↗";
    margin-inline-start: 0.35em;
}
```

Do not put essential words or instructions in generated content. Pseudo-element content may not be exposed consistently as meaningful text to assistive technology.

## Practice exercises

1. Add an inline SVG icon beside a text link.
2. Size the icon relative to the surrounding font with `em` units.
3. Use `currentColor` so the icon follows text color.
4. Mark a decorative icon as hidden from assistive technology.
5. Add an accessible label to an icon-only button.
6. Explain when an icon can be decorative.
7. Compare inline SVG and an external SVG image.
8. Use a CSS pseudo-element to add a decorative arrow.
9. Explain why essential instructions should not live only in generated content.
10. Align an inline icon with nearby text.
11. Change icon stroke width and compare visual weight.
12. Make an icon inherit the color of a button.
13. Add visible text to an action that uses an unfamiliar icon.
14. Choose between SVG, icon font, and a simple CSS shape for a use case.
15. Create a search control with a labeled icon-only button.
16. Check whether the icon receives keyboard focus separately from its button.
17. Add `aria-hidden="true"` to a decorative SVG inside a named link.
18. Make a simple CSS circle marker and mark it decorative.
19. Ensure an icon does not stretch or shrink unexpectedly beside a label.
20. Review icon size, alignment, contrast, and accessible naming.

## Coding challenges

### Challenge 1 - Action row

Create a row of links with inline SVG icons and visible text labels. Make the icons decorative and align them with the text.

### Challenge 2 - Icon-only control

Build an icon-only search button. Give the control an accessible name, hide the decorative SVG from the accessibility tree, and add a visible focus outline.

### Challenge 3 - Icon format comparison

Show the same simple arrow as inline SVG, image asset, and icon font or library glyph. Compare how each is styled and labeled.

### Challenge 4 - Consistent icon system

Create three icons with matching size, stroke, and color behavior. Use CSS custom properties or shared classes to keep their style consistent.

### Challenge 5 - Generated decoration audit

Add a decorative pseudo-element marker to a link. Verify that its meaning is not required to understand the action and keep the accessible link name clear.

## Quick review

- Icons can be inline SVG, image assets, icon fonts, or simple CSS decorations.
- CSS can control size, color, stroke, and alignment.
- Mark decorative icons as hidden from assistive technology.
- Give icon-only controls an accessible name.
- Do not put essential meaning only in generated content.

| [Previous: Build a Typography-Focused Story Page](056-build-a-typography-focused-story-page.md) | [Next: Add Bootstrap Icons to a Page](058-add-bootstrap-icons-to-a-page.md) |
| --- | ---: |
## References

- [CSS generated content and icons](https://developer.mozilla.org/en-US/docs/Web/CSS/::before)
