| [Previous: Control Background Scrolling](019-control-background-scrolling.md) | [Next: Build a Color Study Page](021-build-a-color-study-page.md) |
| --- | ---: |

# 020 - Combine Background Settings with Shorthand

**Course section:** Color and backgrounds  
**Prerequisites:** Chapters 016 to 019 - Background color, image, repeat, and attachment  
**Core idea:** The `background` shorthand can set several background longhand properties in one declaration.

---

## A basic background shorthand

The shorthand can include a color, image, repeat mode, attachment, and position:

```css
.hero {
    background: #183d35 url("../images/trail.jpg") no-repeat center;
}
```

The browser applies each recognized part to the corresponding background setting. Not every value needs to appear. The shorthand is compact, but separate properties can be clearer while learning or when only one detail changes.

## Include size with a slash

When using position and size together, separate them with a slash:

```css
.hero {
    background: #183d35 url("../images/trail.jpg") no-repeat center / cover;
}
```

Here `center` is the position and `cover` is the size. A size value without the slash is not read as background size in this shorthand pattern.

## Multiple background layers

Separate layers with commas. Each layer can have its own image and settings. The background color is specified once, after the final layer:

```css
.hero {
    background:
        linear-gradient(rgb(0 0 0 / 55%), transparent),
        url("../images/trail.jpg") center / cover no-repeat,
        #183d35;
}
```

The gradient is listed first, so it appears above the photograph. The color serves as a fallback underneath the layers.

## Shorthand resets omitted values

Setting a shorthand also resets related longhand properties that are not included to their initial values. This can unintentionally remove a repeat or position setting written earlier:

```css
.tile {
    background-repeat: no-repeat;
    background: url("tile.png");
}
```

The second declaration resets the repeat setting because repeat was omitted from the shorthand. Prefer one clear shorthand declaration or write the longhand properties together, rather than mixing declarations without checking their order.

## Choose shorthand or longhand

Use shorthand when the settings form one complete, easy-to-read background. Use longhand when separate layers need different settings or when clarity is more important than compactness. In both cases, keep a fallback color and test the result at the component's actual size.

## Practice exercises

1. Write a background shorthand with a color and no image.
2. Add a non-repeating image and centered position to a shorthand.
3. Add `cover` after a slash in a shorthand declaration.
4. Explain what the slash separates in a position and size value.
5. Add a fallback color to a photo background shorthand.
6. Put a gradient layer above a photo using comma-separated layers.
7. Explain why the first listed image layer appears on top.
8. Identify which shorthand value sets repeat behavior.
9. Correct a shorthand that tries to set `cover` without the position-size slash.
10. Explain why a shorthand can reset a previously set longhand.
11. Fix a rule where `background: url(...)` undoes `background-repeat: no-repeat`.
12. Write a shorthand with a fixed attachment and a centered image.
13. Decide whether shorthand or longhand better expresses two differently sized layers.
14. Add a solid background color as a fallback beneath an image.
15. Separate one long shorthand into clear longhand declarations.
16. Combine image, repeat, position, size, and color in one rule.
17. Identify the position and size in `center / cover`.
18. Remove duplicate background declarations from a component rule.
19. Explain why related background settings should be reviewed together.
20. Test a shorthand on a small and wide component and record cropping behavior.

## Coding challenges

### Challenge 1 - Hero shorthand

Create a hero with a background image, fallback color, no-repeat behavior, centered position, and cover sizing. Write it as one readable shorthand declaration.

### Challenge 2 - Layered cover

Create a gradient-over-photo background using multiple layers. Include a fallback color and make the heading readable.

### Challenge 3 - Find the reset

Write a rule with a longhand repeat value followed by a shorthand that resets it. Diagnose the behavior and rewrite the rule so the intended repeat mode is explicit.

### Challenge 4 - Shorthand versus longhand

Build the same banner twice, once with shorthand and once with longhands. Compare clarity and verify the rendered result is equivalent.

### Challenge 5 - Background review

Review a page with several background declarations. Remove duplicate or conflicting settings and add comments only where a multi-layer value needs explanation.

## Quick review

- `background` combines multiple related properties.
- Use a slash between position and size in shorthand.
- Commas separate image layers; the first layer is closest to the viewer.
- The background color is placed after the image layers.
- A shorthand resets omitted background longhands, so avoid accidental overrides.

| [Previous: Control Background Scrolling](019-control-background-scrolling.md) | [Next: Build a Color Study Page](021-build-a-color-study-page.md) |
| --- | ---: |
## References

- [background shorthand](https://developer.mozilla.org/en-US/docs/Web/CSS/background)
