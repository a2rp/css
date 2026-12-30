| [Previous: Paint CSS Conic Gradients](134-paint-css-conic-gradients.md) | [Next: Layer and Shape Box Shadows](136-layer-and-shape-box-shadows.md) |
| --- | ---: |

# 135 - Add Depth with CSS Shadows

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 134 - Paint CSS Conic Gradients  
**Core idea:** CSS shadows create visual depth around boxes and text, but they should support hierarchy rather than replace clear contrast and structure.

---

## Text shadows

`text-shadow` takes horizontal offset, vertical offset, blur radius, and color. The blur radius is optional.

```css
.poster-title {
    text-shadow: 0 2px 8px rgb(0 0 0 / 45%);
}
```

Multiple text shadows can be comma-separated:

```css
.outlined-title {
    color: #fff;
    text-shadow: 0 2px 3px #111, 0 0 12px rgb(0 0 0 / 55%);
}
```

Use shadows to help text separate from an image only after checking contrast across the whole text area.

## Box shadows

The `box-shadow` property applies a shadow to an element's border box. Its common order is horizontal offset, vertical offset, blur radius, spread radius, and color.

```css
.card {
    box-shadow: 0 0.5rem 1.5rem rgb(15 23 42 / 12%);
}
```

Inset shadows appear inside the box:

```css
.pressed-control {
    box-shadow: inset 0 2px 4px rgb(15 23 42 / 22%);
}
```

## Shadow is not a border

Shadows do not reserve layout space and can be clipped by ancestors with overflow clipping. Use a border when a stable edge or separation line is important. Consider focus outlines separately.

```css
.panel {
    border: 1px solid #d4dbe2;
    box-shadow: 0 1rem 2rem rgb(15 23 42 / 10%);
}
```

## Use a deliberate elevation scale

```css
:root {
    --shadow-low: 0 1px 3px rgb(15 23 42 / 10%);
    --shadow-raised: 0 8px 24px rgb(15 23 42 / 14%);
}

.menu { box-shadow: var(--shadow-raised); }
.chip { box-shadow: var(--shadow-low); }
```

Consistent tokens prevent every card from having a different arbitrary shadow. Reduce large decorative shadows when they make the page visually noisy.

## Exercises

1. Add a simple text shadow to a heading.
2. Change the blur and offsets separately.
3. Add two shadows to one text element.
4. Create an outer box shadow for a card.
5. Create an inset shadow for a pressed surface.
6. Add a border and shadow together and compare their roles.
7. Check whether an ancestor clips the shadow.
8. Define low and raised shadow tokens.
9. Test text readability with and without its shadow.
10. Check focus indicators near a large box shadow.
11. Reduce a shadow in a dark theme.
12. Create a surface hierarchy with two shadow levels only.

## Coding challenges

### Challenge 1 - Surface elevation set

Design flat, raised, and inset surfaces with consistent shadow tokens and clear borders where needed.

### Challenge 2 - Poster headline

Place a headline over an image. Use a text shadow as a supporting effect and ensure the text is still readable across the image crop.

### Challenge 3 - Shadow audit

Review a page with multiple shadows. Remove unnecessary effects, preserve important edges, and create a small reusable elevation scale.

## Quick review

- `text-shadow` adds shadows to glyphs; `box-shadow` adds them around a box.
- Shadows do not take up layout space.
- Inset and multiple shadows can create different surface effects.
- Contrast and focus indicators still need independent attention.

| [Previous: Paint CSS Conic Gradients](134-paint-css-conic-gradients.md) | [Next: Layer and Shape Box Shadows](136-layer-and-shape-box-shadows.md) |
| --- | ---: |
## References

- [CSS box and text shadows](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_backgrounds_and_borders/Box-shadow)
