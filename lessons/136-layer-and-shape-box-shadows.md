| [Previous: Add Depth with CSS Shadows](135-add-depth-with-css-shadows.md) | [Next: Keep Long Text Readable](137-keep-long-text-readable.md) |
| --- | ---: |

# 136 - Layer and Shape Box Shadows

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 135 - Add Depth with CSS Shadows  
**Core idea:** Box shadows can be layered, inset, spread, and shaped to create useful depth cues without changing layout size.

---

## Read the box-shadow values

```css
.card {
    box-shadow: 0 10px 24px 2px rgb(15 23 42 / 14%);
}
```

The values describe horizontal offset, vertical offset, blur radius, spread radius, and color. The blur and spread lengths are optional. A positive spread expands the shadow; a negative spread contracts it. `inset` places it inside the box.

## Layer more than one shadow

Separate shadows with commas. The first listed shadow is painted above later shadows:

```css
.raised-card {
    box-shadow:
        0 2px 4px rgb(15 23 42 / 8%),
        0 16px 36px rgb(15 23 42 / 14%);
}
```

Layering can make a shadow look softer than one dark, wide blur. Keep the effect restrained and reuse tokens.

## Inset and spread examples

```css
.pressed-field {
    box-shadow: inset 0 2px 5px rgb(15 23 42 / 16%);
}

.halo {
    box-shadow: 0 0 0 4px rgb(14 116 144 / 18%);
}
```

A zero-blur shadow with spread creates a crisp ring. For keyboard focus, prefer the outline property or ensure a shadow-based indicator remains visible and is not removed in forced-colors mode.

## Shadow follows the box, not transparent image pixels

`box-shadow` follows the element's rectangular border box, including its corner shape. For an irregular transparent image silhouette, `filter: drop-shadow()` may follow the alpha shape more closely. These properties have different rendering behavior and costs.

```css
.cutout {
    filter: drop-shadow(0 8px 12px rgb(15 23 42 / 25%));
}
```

## Exercises

1. Create a shadow with a positive spread radius.
2. Use a negative spread to tighten a shadow.
3. Add two layered shadows with different blur sizes.
4. Create an inset shadow for a pressed input.
5. Make a crisp halo with zero blur and positive spread.
6. Compare a shadow on a square card and a rounded card.
7. Add a visible border to a low-contrast raised card.
8. Compare `box-shadow` and `drop-shadow()` on a transparent PNG.
9. Check shadow clipping inside an overflow-hidden parent.
10. Create shadow tokens for two elevations.
11. Check focus visibility when shadow is not rendered in forced colors.
12. Reduce excessive shadow layers in a sample component.

## Coding challenges

### Challenge 1 - Raised and pressed controls

Build a raised button and a pressed field using outer and inset shadows. Keep a separate visible keyboard focus treatment.

### Challenge 2 - Layered panel

Create a card with two subtle shadow layers and a border. Compare it on light and dark surfaces.

### Challenge 3 - Silhouette comparison

Place a transparent cutout image and a rectangular card side by side. Compare box shadow and drop shadow and explain the visible outline.

## Quick review

- Spread expands or contracts a box shadow.
- Inset shadows appear inside the element.
- Multiple shadows layer from first to last.
- Use outlines or another visible treatment for keyboard focus.

| [Previous: Add Depth with CSS Shadows](135-add-depth-with-css-shadows.md) | [Next: Keep Long Text Readable](137-keep-long-text-readable.md) |
| --- | ---: |
## References

- [box-shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow)
