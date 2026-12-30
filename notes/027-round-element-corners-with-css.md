| [Previous: Combine Border Settings with Shorthand](026-combine-border-settings-with-shorthand.md) | [Next: Create Space Around Elements with Margins](028-create-space-around-elements-with-margins.md) |
| --- | ---: |

# 027 - Round Element Corners with CSS

**Course section:** CSS borders  
**Prerequisites:** Chapters 022 to 026 - CSS border properties and shorthand  
**Core idea:** `border-radius` rounds an element's corners and can create soft cards, pills, and circles.

---

## Set the same radius on every corner

Use `border-radius` with a length or percentage:

```css
.card {
    border: 1px solid #ccd5cf;
    border-radius: 1rem;
}
```

The value changes the curve of all four corners. A zero radius gives square corners. A larger radius creates a rounder shape.

## Use percentages

Percentage values are calculated relative to the element's dimensions:

```css
.pill {
    border-radius: 999px;
}

.round-image {
    width: 10rem;
    aspect-ratio: 1;
    border-radius: 50%;
    object-fit: cover;
}
```

A very large radius is a practical way to create pill ends on a long button. A 50% radius on a square creates a circle. On a rectangle, it can create an oval.

## Set corners separately

The four-value shorthand follows top-left, top-right, bottom-right, bottom-left order:

```css
.ticket {
    border-radius: 1rem 1rem 0.25rem 0.25rem;
}
```

One value sets all corners. Two values alternate top-left and bottom-right, then top-right and bottom-left. Three values set top-left, top-right and bottom-left, then bottom-right. Four values map clockwise from top-left.

Individual longhands can make a special shape easier to understand:

```css
.folded-note {
    border-top-left-radius: 1.5rem;
    border-top-right-radius: 0.25rem;
    border-bottom-right-radius: 1.5rem;
    border-bottom-left-radius: 0.25rem;
}
```

## Horizontal and vertical radii

Use a slash to specify separate horizontal and vertical radii:

```css
.soft-oval {
    border-radius: 2rem / 1rem;
}
```

This can create elliptical curves. Use the slash form only when the shape needs different horizontal and vertical rounding; simple components are easier to understand with one value.

## Rounded corners and backgrounds

Backgrounds are clipped to the rounded border edge. The element's content is not automatically clipped in every case, so overflowing child content may need `overflow: hidden` when the design requires it. Use overflow carefully because it can also clip focus outlines and other content.

## Practice exercises

1. Round all corners of a card by `1rem`.
2. Make a button look like a pill.
3. Explain why `border-radius: 50%` makes a square into a circle.
4. Use four different corner values on a sample box.
5. Label the clockwise order of four radius values.
6. Create a card with only its top corners rounded.
7. Create an oval using separate horizontal and vertical radii.
8. Compare a 4px radius with a 24px radius.
9. Add `aspect-ratio: 1` to a square avatar and round it fully.
10. Use `object-fit: cover` with a circular image.
11. Make one corner square while the other three are rounded.
12. Explain the two-value corner mapping.
13. Correct a declaration that sets radius values in the wrong corner order.
14. Add a background color to a rounded card and observe its clipped edge.
15. Use `overflow: hidden` to clip a child image to a rounded card.
16. Explain one reason `overflow: hidden` may be unsuitable around focusable content.
17. Create a label with rounded left and right ends.
18. Compare a circle and an oval using the same percentage radius.
19. Use individual corner properties for an asymmetric note panel.
20. Choose a radius scale for cards, buttons, and badges and apply it consistently.

## Coding challenges

### Challenge 1 - Avatar and badge

Create a square portrait that crops into a circle and a small status badge with fully rounded ends. Keep the portrait's alternative text useful.

### Challenge 2 - Asymmetric story card

Build a story card with large top-left and bottom-right curves and smaller remaining corners. Use readable individual properties or four-value shorthand.

### Challenge 3 - Ticket panel

Create a ticket-like panel with selectively rounded corners and a visible border. Keep the title, details, and action button clear.

### Challenge 4 - Radius scale

Define a small set of radius custom properties and apply them to a card, button, and chip. Keep the shapes coherent without making every component identical.

### Challenge 5 - Clip safely

Place an image inside a rounded card and clip the image to the card shape. Add a focusable link and verify its focus indicator remains visible.

## Quick review

- `border-radius` rounds all corners or selected corners.
- One to four values map clockwise from the top-left.
- Percentages can create circles and ovals when paired with appropriate dimensions.
- A slash separates horizontal and vertical radii.
- `overflow: hidden` can clip children, but may also hide focus outlines.

| [Previous: Combine Border Settings with Shorthand](026-combine-border-settings-with-shorthand.md) | [Next: Create Space Around Elements with Margins](028-create-space-around-elements-with-margins.md) |
| --- | ---: |
## References

- [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius)
