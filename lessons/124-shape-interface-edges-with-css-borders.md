| [Previous: Compose a Complete Responsive Page Layout](123-compose-a-complete-responsive-page-layout.md) | [Next: Decorate Frames with Border Images](125-decorate-frames-with-border-images.md) |
| --- | ---: |

# 124 - Shape Interface Edges with CSS Borders

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 123 - Compose a Complete Responsive Page Layout  
**Core idea:** Border properties define an element's edge, while radius and outline create distinct shapes and emphasis.

---

## The border shorthand

A border has a width, style, and color. The style is essential: without a visible border style such as `solid`, the border does not render.

```css
.panel {
    border: 2px solid #64748b;
}
```

The longhands can be set independently:

```css
.panel {
    border-width: 2px;
    border-style: solid;
    border-color: #64748b;
}
```

## Set individual sides

```css
.notice {
    border-block-start: 4px solid #0f766e;
    border-inline-start: 1px solid #cbd5e1;
}
```

Logical properties adapt to writing direction. `border-block-start` means the beginning edge of the block direction, and `border-inline-start` means the beginning edge of the inline direction. Physical properties such as `border-left` can still be useful when a design intentionally targets a physical edge.

## Border styles

Common styles include `solid`, `dashed`, `dotted`, `double`, `groove`, `ridge`, `inset`, and `outset`. `none` removes the border. Choose styles that remain clear at the widths used.

```css
.divider {
    border-block-end: 1px dashed #94a3b8;
}

.badge {
    border: 3px double currentColor;
}
```

`currentColor` reuses the element's computed text color.

## Rounded corners

`border-radius` rounds the corners of the border box:

```css
.card {
    border: 1px solid #d7ded8;
    border-radius: 1rem;
}

.avatar {
    width: 4rem;
    aspect-ratio: 1;
    border-radius: 50%;
}
```

Different corners can have different radii:

```css
.ticket {
    border-radius: 1rem 1rem 1rem 0.25rem;
}
```

Elliptical radii can use a slash to separate horizontal and vertical radius values:

```css
.soft-shape {
    border-radius: 50% 50% 20% 20% / 35% 35% 65% 65%;
}
```

## Border, outline, and box sizing

Borders occupy space within the element's box sizing model. An outline is drawn outside the border and does not take up layout space. Outlines are useful for focus indicators, but should not replace a needed component border.

```css
a:focus-visible {
    outline: 3px solid #1d4ed8;
    outline-offset: 3px;
}
```

## Exercises

1. Add a solid border to a card using the shorthand.
2. Change one edge without changing the other three.
3. Compare a dashed border with a dotted border.
4. Use `currentColor` for a badge border.
5. Round all four corners with one value.
6. Give one corner a different radius.
7. Create a circular avatar with `aspect-ratio` and `border-radius`.
8. Use logical border properties and test right-to-left direction.
9. Compare a border with an outline in a flex row.
10. Add a visible keyboard focus outline.
11. Make a decorative ticket corner with elliptical radii.
12. Check whether every border has enough contrast against its surface.

## Coding challenges

### Challenge 1 - Status cards

Create success, warning, and information cards that use a side border, readable text, and a label that communicates each status without relying only on color.

### Challenge 2 - Avatar set

Build square, rounded, and circular avatar frames. Keep image dimensions consistent and provide alternative text in the markup.

### Challenge 3 - Focus system

Create focus styles for links, buttons, and form fields. Keep the outline visible on light and dark surfaces without shifting layout.

## Quick review

- A visible border needs a style.
- Side-specific and logical properties control which edge is drawn.
- `border-radius` shapes corners without changing the element's content.
- Outlines do not participate in layout and can highlight keyboard focus.

| [Previous: Compose a Complete Responsive Page Layout](123-compose-a-complete-responsive-page-layout.md) | [Next: Decorate Frames with Border Images](125-decorate-frames-with-border-images.md) |
| --- | ---: |
## References

- [CSS borders](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_borders_and_box_decorations)
