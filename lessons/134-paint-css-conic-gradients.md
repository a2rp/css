| [Previous: Create Radial CSS Gradients](133-create-radial-css-gradients.md) | [Next: Add Depth with CSS Shadows](135-add-depth-with-css-shadows.md) |
| --- | ---: |

# 134 - Paint CSS Conic Gradients

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 133 - Create Radial CSS Gradients  
**Core idea:** A conic gradient sweeps color stops around a center point, making it useful for circular charts, color wheels, and decorative rings.

---

## A simple conic gradient

```css
.color-wheel {
    background-image: conic-gradient(
        #ef4444,
        #f59e0b,
        #22c55e,
        #3b82f6,
        #8b5cf6,
        #ef4444
    );
}
```

Colors sweep around the center. Add an angle to choose the starting rotation and `at` to move the center:

```css
.dial {
    background-image: conic-gradient(from 35deg at 50% 50%, #0f766e, #f0fdfa, #0f766e);
}
```

## Position stops and create segments

```css
.schedule-ring {
    background-image: conic-gradient(
        #0f766e 0deg 120deg,
        #f59e0b 120deg 210deg,
        #cbd5e1 210deg 360deg
    );
    border-radius: 50%;
}
```

Repeated stop positions create hard boundaries between segments. A conic gradient is only a visual image. Add labels or data in HTML so the values are understandable without the graphic.

## Repeating conic patterns

```css
.sunburst {
    background-image: repeating-conic-gradient(
        from 0deg,
        #e2e8f0 0deg 10deg,
        #64748b 10deg 20deg
    );
}
```

Use repeating patterns as decoration rather than as the only way to convey information.

## Create a donut appearance

```css
.donut {
    display: grid;
    place-items: center;
    aspect-ratio: 1;
    border-radius: 50%;
    background: conic-gradient(#0f766e 0 68%, #dbeafe 68% 100%);
}

.donut__center {
    display: grid;
    width: 62%;
    aspect-ratio: 1;
    place-items: center;
    border-radius: 50%;
    background: #fff;
}
```

The inner element covers the center to create a donut shape. Provide a text label or accessible data table for the represented value.

## Exercises

1. Create a conic gradient with three colors.
2. Rotate its starting point with `from`.
3. Move the gradient center with `at`.
4. Build three hard color segments with degrees.
5. Make a repeating conic pattern.
6. Create a circular progress ring from two color ranges.
7. Place a centered element over the ring to make a donut.
8. Add text that states the data represented by a chart.
9. Change the element's aspect ratio and inspect the result.
10. Check the display without the gradient.
11. Use CSS variables to set segment colors.
12. Make a decorative wheel that is not mistaken for data.

## Coding challenges

### Challenge 1 - Weekly activity ring

Create a ring with segments for a fictional weekly schedule. Include a textual legend and values alongside the visual.

### Challenge 2 - Color dial

Build a conic color dial with a centered label. Use hard stops and a subtle border so its edge is clear.

### Challenge 3 - Gradient pattern study

Create a radial, linear, and conic gradient panel. Label each technique and give one practical use for it.

## Quick review

- Conic gradients sweep color stops around a center.
- `from` rotates the starting angle and `at` positions the center.
- Degree stop positions can create chart-like segments.
- Visual charts need textual information as well.

| [Previous: Create Radial CSS Gradients](133-create-radial-css-gradients.md) | [Next: Add Depth with CSS Shadows](135-add-depth-with-css-shadows.md) |
| --- | ---: |
## References

- [conic-gradient()](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/conic-gradient)
