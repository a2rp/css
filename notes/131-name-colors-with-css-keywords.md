| [Previous: Choose Colors for CSS Interfaces](130-choose-colors-for-css-interfaces.md) | [Next: Blend Colors with Linear Gradients](132-blend-colors-with-linear-gradients.md) |
| --- | ---: |

# 131 - Name Colors with CSS Keywords

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 130 - Choose Colors for CSS Interfaces  
**Core idea:** CSS color keywords provide readable names for common colors, inherited color, transparency, and system interface colors.

---

## Named colors

CSS includes named colors such as `tomato`, `slateblue`, `goldenrod`, `rebeccapurple`, and `darkslategray`.

```css
.tag {
    color: darkslategray;
    background-color: palegoldenrod;
}
```

Named colors are convenient for examples and simple decoration. For a coherent product palette, reusable custom properties with chosen color values are usually easier to maintain.

## `transparent` and `currentColor`

`transparent` represents a fully transparent color. `currentColor` uses the element's computed `color` value:

```css
.icon-button {
    color: #155e75;
    border: 1px solid currentColor;
}

.overlay {
    background-color: transparent;
}
```

`currentColor` helps keep borders, outlines, and SVG fills aligned with text color.

## System color keywords

System colors such as `Canvas`, `CanvasText`, `ButtonFace`, `ButtonText`, `LinkText`, and `Highlight` represent colors from the user's environment. They can be useful when supporting forced color modes or native-looking controls.

```css
@media (forced-colors: active) {
    .custom-option {
        color: CanvasText;
        background: Canvas;
        border: 1px solid ButtonText;
    }
}
```

Do not replace the whole design with assumed system colors. Test the forced-colors presentation and preserve recognizable boundaries and focus.

## Avoid color-name ambiguity

Some named colors may surprise you, such as `gray` and `green` having specific CSS values that do not necessarily match everyday expectations. When the exact shade matters, use an explicit color notation and a named token.

```css
:root {
    --text-muted: #53616a;
    --surface-highlight: #fff4cc;
}
```

## Exercises

1. Create a list of at least six named CSS colors.
2. Compare `gray` and `darkgray` visually.
3. Use `currentColor` for an icon border.
4. Set a fully transparent background.
5. Add a focus outline with `currentColor` and compare it to a separate outline color.
6. Use `Canvas` and `CanvasText` in forced-colors mode.
7. Check how a system color changes with the operating system theme.
8. Replace an ambiguous named color with an explicit token.
9. Build a swatch page with the keyword displayed inside each swatch.
10. Ensure text in every color swatch has readable contrast.
11. Compare a product palette token with an arbitrary named shade.
12. Use CSS color keywords to create a fallback for a custom widget.

## Coding challenges

### Challenge 1 - Color word gallery

Build a gallery of named colors with visible names and matching text contrast. Keep the names as real text.

### Challenge 2 - Inherited icon color

Create a button whose border and inline SVG use `currentColor`. Change the button's text color and observe both update.

### Challenge 3 - Forced-color component

Style a custom control for forced-colors mode with system color keywords. Test focus and checked states.

## Quick review

- Named colors are readable but may not match a brand shade precisely.
- `currentColor` reuses the element's text color.
- `transparent` is fully transparent.
- System color keywords can support user-selected display modes.

| [Previous: Choose Colors for CSS Interfaces](130-choose-colors-for-css-interfaces.md) | [Next: Blend Colors with Linear Gradients](132-blend-colors-with-linear-gradients.md) |
| --- | ---: |
## References

- [Named colors](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color)
