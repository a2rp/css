| [Previous: Size CSS Background Images](127-size-css-background-images.md) | [Next: Clip CSS Background Paint](129-clip-css-background-paint.md) |
| --- | ---: |

# 128 - Set the Background Painting Origin

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 127 - Size CSS Background Images  
**Core idea:** `background-origin` chooses the box used to position a background image: the padding box, border box, or content box.

---

## The three boxes

An element has a content box, padding box, and border box. `background-origin` determines which of these boxes defines the background positioning area.

- `padding-box` is the default. The image is positioned relative to the padding edge.
- `border-box` positions it relative to the outer border edge.
- `content-box` positions it relative to the content edge.

```css
.panel {
    border: 16px solid transparent;
    padding: 2rem;
    background-image: url("/images/paper-grain.png");
    background-origin: content-box;
    background-repeat: no-repeat;
}
```

The image positioning box and the area where the image is painted are related but separate settings. `background-clip` controls painting bounds and is covered in the next chapter.

## Compare origins visually

```css
.sample {
    border: 14px solid rgb(20 40 30 / 40%);
    padding: 2rem;
    background-image: linear-gradient(135deg, #fef3c7, #60a5fa);
    background-size: 100% 100%;
    background-repeat: no-repeat;
}

.sample--border { background-origin: border-box; }
.sample--padding { background-origin: padding-box; }
.sample--content { background-origin: content-box; }
```

Give the sample a visible border and padding so the positioning difference is easy to see.

## Multiple layers

Each origin value corresponds to a background layer:

```css
.layered-panel {
    background-image:
        url("/images/badge.svg"),
        url("/images/texture.png");
    background-position: right 1rem top 1rem, center;
    background-repeat: no-repeat, repeat;
    background-origin: content-box, border-box;
}
```

## Exercises

1. Set the origin to `padding-box` and note that it is the default.
2. Compare all three origin values on an element with a thick border.
3. Add padding and observe how the content box changes.
4. Set a background size to `100% 100%` to make the origin difference clear.
5. Assign different origins to two background layers.
6. Move the background position while keeping the origin fixed.
7. Add a border image and inspect the background positioning area.
8. Compare `background-origin` with `background-clip`.
9. Use `content-box` to keep an icon image within the content area.
10. Remove padding and explain which visual differences disappear.
11. Use developer tools to inspect the computed origin.
12. Create a side-by-side comparison card for each origin value.

## Coding challenges

### Challenge 1 - Framed panel

Create a panel with a decorative border and background image. Test each origin and select the one that aligns the image with the intended content.

### Challenge 2 - Layered label

Add a small image layer positioned relative to the content box and a texture layer positioned relative to the border box.

### Challenge 3 - Box model explainer

Build a diagram-like demo that labels the content, padding, and border areas and shows how the background origin changes its positioning reference.

## Quick review

- `background-origin` sets the background positioning box.
- Its values are `border-box`, `padding-box`, and `content-box`.
- Each comma-separated value applies to its corresponding layer.
- `background-clip` controls painting bounds, not positioning.

| [Previous: Size CSS Background Images](127-size-css-background-images.md) | [Next: Clip CSS Background Paint](129-clip-css-background-paint.md) |
| --- | ---: |
## References

- [background-origin](https://developer.mozilla.org/en-US/docs/Web/CSS/background-origin)
