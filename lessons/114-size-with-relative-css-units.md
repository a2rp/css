| [Previous: Size with Fixed CSS Units](113-size-with-fixed-css-units.md) | [Next: Control How CSS Values Are Inherited](115-control-how-css-values-are-inherited.md) |
| --- | ---: |

# 114 - Size with Relative CSS Units

**Course section:** CSS sizing and cascade  
**Prerequisites:** Chapter 113 - Size with Fixed CSS Units  
**Core idea:** Relative CSS units size elements in relation to a font, container, or viewport so layouts can adapt to context.

---

## Font-relative units

`em` is relative to the font size of the element for many properties. When used for `font-size`, it is calculated from the inherited font size. Nested `em` values can therefore compound.

`rem` is relative to the root element's font size. It is often easier to reason about for consistent spacing and type scales.

```css
html {
    font-size: 100%;
}

.panel {
    padding: 1.5rem;
}

.panel__title {
    margin-block-end: 0.5em;
    font-size: 1.4em;
}
```

`ch` approximates the width of the `0` glyph in the current font. Use it for readable text measure, not as an exact character count. Other font-relative units include `ex`, `cap`, `ic`, and `lh`.

## Percentage sizes

Percentages depend on the property. A percentage width commonly uses the containing block's width. A percentage font size uses a font-size context. Check the property's definition rather than assuming one universal rule.

```css
.layout {
    width: min(100%, 70rem);
    margin-inline: auto;
}

.layout__column {
    width: 100%;
}
```

## Viewport units

Viewport units refer to the browser viewport. `vw` and `vh` use viewport width and height. Newer variants such as `svh`, `lvh`, and `dvh` account for changing mobile browser interface sizes in different ways.

```css
.hero {
    min-height: 60vh;
    min-height: 60svh;
    padding: 5vw;
}
```

For mobile full-height sections, `dvh` tracks the dynamic viewport, while `svh` uses the small viewport size. Choose based on whether content should react as browser controls appear or remain within the conservative available area. Provide sensible content-driven sizing too.

## Fluid sizing with constraints

```css
.reading-column {
    width: min(100% - 2rem, 68ch);
    margin-inline: auto;
}

.hero__title {
    font-size: clamp(2rem, 1.2rem + 4vw, 4.5rem);
}
```

`min()`, `max()`, and `clamp()` combine relative values with limits. This avoids a heading becoming tiny on a narrow screen or enormous on a wide display.

## Build an adaptable spacing scale

```css
:root {
    --space-small: clamp(0.75rem, 1vw, 1rem);
    --space-medium: clamp(1rem, 2vw, 1.75rem);
    --space-large: clamp(1.5rem, 4vw, 3rem);
}

.section {
    padding-block: var(--space-large);
    padding-inline: var(--space-medium);
}
```

The scale stays within a useful range while adjusting gradually. Test at multiple viewport sizes and with browser zoom.

## Common mistakes

- Nesting many `em` font sizes and causing unexpected compounding.
- Using viewport units for body text without minimum and maximum bounds.
- Assuming percentage values always reference the same dimension.
- Making a full-screen height that clips content when text wraps or zoom increases.
- Treating `ch` as a precise count of visible characters.

## Exercises

1. Make a paragraph measure about 65ch wide.
2. Compare `em` and `rem` padding in nested cards.
3. Set a responsive title size with `clamp()`.
4. Make a column fill its container but cap at a readable width.
5. Compare `vh`, `svh`, and `dvh` in a mobile-sized browser.
6. Build a spacing scale with three custom properties.
7. Check that a full-height section can grow when its content needs more room.
8. Change the root font size and inspect `rem` values.
9. Make a card width adapt without causing overflow.
10. Test the page at 320px and 1440px viewport widths.
11. Identify two percentage properties and describe their reference context.
12. Review the layout at 200% zoom.

## Coding challenges

### Challenge 1 - Reading page

Style a long-form article using a `ch` line length, a relative spacing scale, and a fluid heading. Ensure the layout remains readable on mobile.

### Challenge 2 - Responsive hero

Create a hero section with a flexible minimum height, responsive padding, and bounded title size. Confirm it can expand beyond the viewport when content wraps.

### Challenge 3 - Relative unit lab

Build three nested cards and demonstrate how `em`, `rem`, percentage, and viewport units respond to different contexts. Add notes describing the behavior.

## Quick review

- `em` follows local font context; `rem` follows the root font size.
- Percentages depend on the property and its containing context.
- Viewport units respond to browser viewport dimensions.
- Combine fluid values with limits and test zoom and small screens.

| [Previous: Size with Fixed CSS Units](113-size-with-fixed-css-units.md) | [Next: Control How CSS Values Are Inherited](115-control-how-css-values-are-inherited.md) |
| --- | ---: |
## References

- [Relative length units](https://developer.mozilla.org/en-US/docs/Web/CSS/length#relative_length_units)
