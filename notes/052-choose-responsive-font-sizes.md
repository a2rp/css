| [Previous: Control Font Style, Weight, and Variant](051-control-font-style-weight-and-variant.md) | [Next: Load a Google Font for a Page](053-load-a-google-font-for-a-page.md) |
| --- | ---: |

# 052 - Choose Responsive Font Sizes

**Course section:** CSS text and typography  
**Prerequisites:** Chapters 048 to 051 - Font families, fallbacks, style, and weight  
**Core idea:** `font-size` sets text size, and relative units can help typography respond to user settings and layout changes.

---

## Set a font size

```css
body { font-size: 1rem; }
h1 { font-size: 2.5rem; }
.caption { font-size: 0.875rem; }
```

CSS also supports keywords such as `small`, `medium`, and `large`, but explicit relative values give a clearer, tunable type scale.

## Pixels, em, and rem

- `px` is an absolute CSS length and can be useful for fine details.
- `em` is relative to the font size of the element's context. On `font-size`, it is calculated from the inherited font size.
- `rem` is relative to the root element's font size and is a common choice for a consistent scale.

```css
html { font-size: 100%; }
.card-title { font-size: 1.25rem; }
.card-copy { font-size: 1em; }
```

Nested `em` values can compound as they inherit through nested elements. `rem` keeps the scale anchored to the root.

## Percentages and viewport units

Percentages are relative to the inherited font size. Viewport units relate text to the viewport and can grow too much or shrink too far if used alone:

```css
.fluid-title {
    font-size: clamp(2rem, 5vw, 4rem);
}
```

`clamp(minimum, preferred, maximum)` creates a fluid size with limits. Always check the text at narrow widths and high zoom.

## Respect user scaling

Do not prevent users from zooming. Avoid making important text so small that it is difficult to read. Relative sizing and a flexible layout help text remain usable when users enlarge the page or change browser defaults.

## Practice exercises

1. Set body text to `1rem`.
2. Set a heading size in rems.
3. Set a small caption size using a relative unit.
4. Explain how `em` and `rem` differ.
5. Calculate the apparent size of a nested element using inherited em sizes.
6. Replace nested em values with rem values and compare consistency.
7. Use `clamp()` for a responsive heading size.
8. Explain the minimum, preferred, and maximum values in `clamp()`.
9. Create a three-step heading scale.
10. Create a body and caption scale that stays readable.
11. Compare a pixel size with a rem size after changing the root font size.
12. Test a page at 200% browser zoom.
13. Check whether a fluid heading becomes too small on a narrow viewport.
14. Add a maximum font size to a large display heading.
15. Use a percentage font size and describe its inherited basis.
16. Explain why viewport units alone may produce extreme text sizes.
17. Keep a long button label readable when text size increases.
18. Create a flexible card that grows when text wraps at larger zoom.
19. Replace a fixed-height text panel with a content-driven height.
20. Audit a page for text that becomes clipped when enlarged.

## Coding challenges

### Challenge 1 - Type scale

Create a type scale for display heading, section heading, body text, and caption. Use relative sizing and keep comfortable line heights.

### Challenge 2 - Fluid headline

Use `clamp()` to scale a hero title between a minimum and maximum. Test the page at narrow and wide viewport sizes.

### Challenge 3 - Zoom-ready article

Build an article layout that remains usable at 200% zoom. Ensure text wraps and cards grow without clipping.

### Challenge 4 - em versus rem

Create nested components with em-based sizes, then convert them to rem. Explain how the two scales behave as nesting changes.

### Challenge 5 - Small text audit

Review your page's smallest text. Increase any content that is difficult to read and check it on a narrow screen without horizontal scrolling.

## Quick review

- `font-size` supports absolute, relative, and keyword values.
- `em` depends on the element's inherited context; `rem` depends on the root size.
- Nested em sizes can compound.
- `clamp()` can make a bounded fluid size.
- Keep text usable under zoom and changed browser defaults.

| [Previous: Control Font Style, Weight, and Variant](051-control-font-style-weight-and-variant.md) | [Next: Load a Google Font for a Page](053-load-a-google-font-for-a-page.md) |
| --- | ---: |
## References

- [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size)
