| [Previous: Blend Colors with Linear Gradients](132-blend-colors-with-linear-gradients.md) | [Next: Paint CSS Conic Gradients](134-paint-css-conic-gradients.md) |
| --- | ---: |

# 133 - Create Radial CSS Gradients

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 132 - Blend Colors with Linear Gradients  
**Core idea:** A radial gradient transitions colors outward from a center point, using an ellipse or circle as its shape.

---

## Basic radial gradient

```css
.glow {
    background-image: radial-gradient(#fef3c7, #f97316, #7c2d12);
}
```

The default shape is an ellipse sized to fit the element. Choose a circle explicitly when equal radius is important:

```css
.badge {
    background-image: radial-gradient(circle, #fff7ed, #fb923c 65%, #9a3412);
}
```

## Control shape, size, and position

```css
.spotlight {
    background-image: radial-gradient(
        ellipse 18rem 10rem at 20% 30%,
        rgb(250 204 21 / 55%),
        transparent 75%
    );
}
```

The shape can be `circle` or `ellipse`. Size keywords include `closest-side`, `farthest-side`, `closest-corner`, and `farthest-corner`. The `at` clause positions the gradient center.

```css
.corner-glow {
    background-image: radial-gradient(
        circle farthest-corner at top left,
        #a7f3d0,
        transparent 70%
    );
}
```

## Position color stops

```css
.target {
    background-image: radial-gradient(
        circle,
        #fff 0 12%,
        #0ea5e9 12% 24%,
        #082f49 24% 100%
    );
}
```

Matching stop positions create distinct rings. `repeating-radial-gradient()` repeats a radial pattern:

```css
.rings {
    background-image: repeating-radial-gradient(
        circle,
        #cbd5e1 0 4px,
        #475569 4px 8px
    );
}
```

## Use subtle light effects

A radial gradient can create a decorative glow behind a panel or heading. Keep it behind the content and subtle enough that it does not reduce text contrast.

```css
.hero {
    background-color: #101820;
    background-image: radial-gradient(ellipse at 15% 10%, rgb(45 110 95 / 45%), transparent 55%);
}
```

## Exercises

1. Make a default radial gradient and observe the ellipse shape.
2. Change it to a circle.
3. Position the center at the top right.
4. Use `closest-side` and `farthest-corner` and compare the extents.
5. Add a transparent color stop.
6. Create a hard ring with two positions on a stop.
7. Build a repeating radial pattern.
8. Layer a radial glow above a solid background.
9. Use a radial overlay above a photo.
10. Check text contrast where the glow overlaps a title.
11. Change the element's aspect ratio and inspect the gradient.
12. Use a custom property for one of the gradient colors.

## Coding challenges

### Challenge 1 - Focus spotlight

Create a decorative spotlight that starts off-center in a hero panel. Keep content and text readable over the full surface.

### Challenge 2 - Target illustration

Build a target-like set of rings using a radial gradient, then add an HTML caption with the target's meaning.

### Challenge 3 - Patterned surface

Create a subtle repeating radial texture for a card. Test it with body text and reduce the contrast if the pattern distracts.

## Quick review

- Radial gradients expand from a center point.
- Shape, size, and position can be specified.
- Color stop positions control the transition and can make rings.
- Check the result at different element dimensions and behind real text.

| [Previous: Blend Colors with Linear Gradients](132-blend-colors-with-linear-gradients.md) | [Next: Paint CSS Conic Gradients](134-paint-css-conic-gradients.md) |
| --- | ---: |
## References

- [radial-gradient()](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/radial-gradient)
