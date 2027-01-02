| [Previous: Improve Layout Performance with CSS](121-improve-layout-performance-with-css.md) | [Next: Compose a Complete Responsive Page Layout](123-compose-a-complete-responsive-page-layout.md) |
| --- | ---: |

# 122 - Build Accessible CSS Interfaces

**Course section:** CSS performance and accessibility  
**Prerequisites:** Chapter 121 - Improve Layout Performance with CSS  
**Core idea:** CSS affects whether content is readable, controls are discoverable, focus is visible, and interfaces adapt to user preferences.

---

## Make text readable

Use sufficient contrast between text and its background. Avoid relying on color alone to communicate a status. Keep line lengths, font sizes, and line spacing comfortable, and ensure text can resize without clipping.

```css
.error-message {
    color: #8b1e1e;
    border-inline-start: 0.25rem solid currentColor;
    padding-inline-start: 0.75rem;
}
```

The visible word or icon should also explain the error. Color and a border alone may not communicate it to everyone.

## Preserve keyboard focus

Never remove a focus indicator without providing a clear replacement. `:focus-visible` can show a strong outline when the browser determines a keyboard-focused indicator is useful:

```css
:where(a, button, input, select, textarea, [tabindex]):focus-visible {
    outline: 3px solid #2563eb;
    outline-offset: 3px;
}
```

Test the actual tab order and contrast of the outline on each background.

## Support reduced motion

```css
.carousel-track {
    transition: transform 300ms ease;
}

@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        scroll-behavior: auto !important;
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
    }
}
```

This broad pattern is a teaching example. In a real design, prefer to identify motion that can be removed or simplified and scope overrides when practical. Essential state changes still need to be visible.

## Respect user display preferences

Use media queries to adapt to user preferences, including color scheme, contrast, and reduced motion where supported. Verify that every theme preserves readable text, visible focus, and recognizable controls.

```css
@media (prefers-color-scheme: dark) {
    :root {
        color-scheme: dark;
        --surface: #151a22;
        --text: #f1f5f9;
    }
}

@media (forced-colors: active) {
    .custom-control {
        border: 1px solid ButtonText;
    }
}
```

Avoid hardcoding colors in a way that prevents system forced colors from being useful.

## Do not communicate only through CSS decoration

Pseudo-elements and background images are often decorative. Important meaning should be present in the document text or accessible name. A required-field indicator, error state, or icon-only control needs an accessible text equivalent, not just a visual marker.

## Test across input and display modes

- Navigate with a keyboard only.
- Zoom text and the whole page.
- Inspect contrast in every theme and state.
- Enable reduced motion and forced colors.
- Check small screens and reflow.
- Use a screen reader to verify the document's actual names and structure.

CSS supports accessibility but cannot replace semantic HTML, accessible names, or good interaction design.

## Exercises

1. Tab through a page and identify every missing focus indicator.
2. Add a visible `:focus-visible` outline.
3. Check text and control contrast in light and dark themes.
4. Make an error message understandable without color.
5. Enable reduced motion and check every animated component.
6. Inspect a page in forced-colors mode.
7. Zoom the page to 200% and check for clipped content.
8. Confirm that icons added by pseudo-elements are decorative only.
9. Check if an icon-only link has an accessible name in its markup.
10. Test a form without a mouse.
11. Verify status and selected states have more than color differences.
12. Check that responsive reflow does not change reading order.

## Coding challenges

### Challenge 1 - Accessible action card

Style a linked card with clear hover and keyboard-focus states, readable contrast, and reduced-motion behavior. Keep the link name meaningful.

### Challenge 2 - Preference-aware theme

Create light and dark themes plus a forced-colors fallback. Verify that focus indicators and form boundaries remain visible.

### Challenge 3 - Accessible form states

Style help, invalid, and success messages so each is understandable without relying on color or generated content alone.

## Quick review

- Maintain readable contrast and flexible text sizing.
- Keep a visible focus indicator for keyboard users.
- Respect reduced motion and display preferences.
- Keep important information in semantic content, not decoration alone.

| [Previous: Improve Layout Performance with CSS](121-improve-layout-performance-with-css.md) | [Next: Compose a Complete Responsive Page Layout](123-compose-a-complete-responsive-page-layout.md) |
| --- | ---: |
## References

- [Accessibility and CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/CSS_and_JavaScript)
