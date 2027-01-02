| [Previous: Choose CSS Units for Layouts](112-choose-css-units-for-layouts.md) | [Next: Size with Relative CSS Units](114-size-with-relative-css-units.md) |
| --- | ---: |

# 113 - Size with Fixed CSS Units

**Course section:** CSS sizing and cascade  
**Prerequisites:** Chapter 112 - Choose CSS Units for Layouts  
**Core idea:** Fixed CSS units represent absolute lengths in the CSS reference system and are useful when a detail should stay precisely sized.

---

## What fixed means in CSS

CSS absolute units include `px`, `cm`, `mm`, `in`, `pt`, and `pc`. They are related by defined conversion ratios. A CSS pixel is a reference unit, not necessarily one physical screen pixel on every display.

```css
.card {
    border: 1px solid #cbd5e1;
    border-radius: 12px;
    padding: 20px;
}
```

These fixed values are predictable within the CSS layout system. Their apparent physical size can differ across devices and zoom settings.

## Absolute unit relationships

| Unit | Meaning in CSS |
| --- | --- |
| `px` | CSS pixel reference unit |
| `in` | Inch, equal to 96 CSS pixels |
| `cm` | Centimeter, equal to 96/2.54 CSS pixels |
| `mm` | Millimeter, equal to 96/25.4 CSS pixels |
| `pt` | Point, equal to 1/72 inch |
| `pc` | Pica, equal to 12 points |

Print styles may use physical units where page dimensions matter. For screen layouts, `px` is usually the most practical absolute unit for fine details.

## Good uses and poor uses

Fixed units can work well for:

- A thin border or focus outline.
- A small icon's optical alignment.
- A print page dimension.
- A known-size decorative detail.

They can make a layout less adaptable when used for:

- Every page width and height.
- All text sizes.
- Large spacing values that should scale with user preferences.
- Containers that need to fit many screen sizes.

```css
.page-shell {
    width: min(100% - 2rem, 72rem);
    margin-inline: auto;
}

.divider {
    border-block-start: 1px solid #94a3b8;
}
```

This combines a flexible container with a fixed, fine border.

## CSS pixels and zoom

Browsers map CSS pixels to device pixels according to device density, zoom, and rendering. Do not assume `1px` means exactly one physical pixel. Users can zoom pages, and responsive design should continue to work when they do.

```css
body {
    font-size: 1rem;
}

.control {
    min-height: 2.75rem;
    border: 1px solid #475569;
}
```

For user-facing text, relative units often better respect browser and root font preferences than a fixed pixel size.

## Print example

```css
@media print {
    @page {
        size: A4;
        margin: 18mm;
    }

    .report {
        color: #000;
        background: #fff;
    }
}
```

Print layout uses physical page dimensions and margins. Always print-preview because printers can apply their own margins and scaling.

## Exercises

1. Create a one-pixel border around a card.
2. Make the card width fluid but cap its maximum width.
3. Set a print page margin in millimeters.
4. Convert a one-inch print margin to its CSS pixel equivalent.
5. Compare a `16px` font size with `1rem` when the root size changes.
6. Zoom a page to 200% and check for clipping.
7. Identify fixed values that describe tiny details versus major layout dimensions.
8. Replace fixed page width with a responsive maximum width.
9. Create a high-contrast focus outline using a two-pixel border or outline.
10. Preview a report in print mode.
11. Explain why device pixel density changes the meaning of a physical screen pixel.
12. Keep spacing and type adaptable while retaining fixed hairline borders.

## Coding challenges

### Challenge 1 - Print-ready handout

Create a simple report with print page margins in a physical unit, readable screen layout, and a print-only style. Verify the browser's print preview.

### Challenge 2 - Fixed detail, flexible layout

Build a responsive card using fixed units only for borders and icon detail. Use a flexible width and relative spacing for the main layout.

### Challenge 3 - Zoom review

Test a small interface at normal zoom and 200% zoom. Replace fixed text and container widths that cause clipping while keeping appropriate fine details.

## Quick review

- CSS absolute units are related by defined conversion ratios.
- `px` is a CSS reference unit, not a guaranteed physical screen pixel.
- Fixed lengths suit precise details and some print rules.
- Check zoom and viewport adaptability before relying on fixed dimensions.

| [Previous: Choose CSS Units for Layouts](112-choose-css-units-for-layouts.md) | [Next: Size with Relative CSS Units](114-size-with-relative-css-units.md) |
| --- | ---: |
## References

- [Absolute length units](https://developer.mozilla.org/en-US/docs/Web/CSS/length#absolute_length_units)
