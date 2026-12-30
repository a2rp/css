| [Previous: Shape Interface Edges with CSS Borders](124-shape-interface-edges-with-css-borders.md) | [Next: Layer Images and Colors in CSS Backgrounds](126-layer-images-and-colors-in-css-backgrounds.md) |
| --- | ---: |

# 125 - Decorate Frames with Border Images

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 124 - Shape Interface Edges with CSS Borders  
**Core idea:** `border-image` slices an image into regions and stretches, repeats, or rounds those regions around an element's border.

---

## What a border image does

A border image is a decorative frame painted in place of the ordinary border image area. The source image is divided into nine regions: four corners, four edges, and a center. Slice values describe where the divisions occur.

## Basic syntax

```css
.frame {
    border: 18px solid transparent;
    border-image-source: url("/images/frame-texture.png");
    border-image-slice: 24;
    border-image-repeat: stretch;
}
```

The border width reserves the space where the border image is painted. A transparent border is a common setup so the image regions show while the normal border color does not cover them.

The shorthand combines source, slice, width, outset, and repeat:

```css
.frame {
    border: 18px solid transparent;
    border-image: url("/images/frame-texture.png") 24 / 18px / 0 stretch;
}
```

## Understand slices and fill

Slice values can use one, two, three, or four values, similar to other CSS shorthands. They are measured relative to the source image dimensions. Add the `fill` keyword if the center region should also paint the element's background area:

```css
.panel {
    border: 24px solid transparent;
    border-image: url("/images/paper-frame.png") 30 fill / 24px / 0 round;
}
```

The center image can cover or interact visually with the element's own background, so test it with the actual frame asset.

## Repeat modes

- `stretch` scales each edge region to fit.
- `repeat` repeats edge slices and may crop a partial repeat.
- `round` adjusts repetitions so they fit evenly.
- `space` distributes repeated slices with space between them where possible.

```css
.stitched-frame {
    border: 12px solid transparent;
    border-image: url("/images/stitch-strip.png") 16 / 12px / 0 round;
}
```

## Fallbacks and practical limits

Provide a normal border color and style first. If the image fails or a browser does not render the desired effect, the frame should still be understandable.

```css
.feature-frame {
    border: 1px solid #876b45;
    border-image: url("/images/ornamental-frame.png") 28 / 20px / 0 stretch;
}
```

Border images do not combine exactly like `border-radius` corners. If rounded corners are essential, test how the border image behaves and consider another framing technique.

## Exercises

1. Add a border image source and a visible border width.
2. Change the slice value and observe the corner regions.
3. Compare `stretch` and `repeat` with an edge texture.
4. Try `round` and `space` on a repeating stripe.
5. Add `fill` and compare the center with the element background.
6. Write the longhand properties before using the shorthand.
7. Add a normal border fallback.
8. Test the frame with content of different heights.
9. Check how the result changes when the border width changes.
10. Compare a border image with a regular gradient border.
11. Verify that meaningful text remains readable over the frame center.
12. Decide when an image frame is too decorative for the interface.

## Coding challenges

### Challenge 1 - Illustrated quote frame

Create a quote card with an ornamental border image, a readable center area, and a normal border fallback. Keep the quote itself in HTML.

### Challenge 2 - Repeating edge pattern

Use an edge image designed to tile. Compare `repeat`, `round`, and `stretch` at several card widths.

### Challenge 3 - Frame asset evaluation

Prepare a small source image for nine-slice use. Explain where the slice lines should fall and test the frame with short and long content.

## Quick review

- `border-image` divides a source image into corners, edges, and a center.
- Border width reserves the painted frame area.
- Slice values control the nine-slice divisions.
- Keep a useful border fallback and inspect the result with real content.

| [Previous: Shape Interface Edges with CSS Borders](124-shape-interface-edges-with-css-borders.md) | [Next: Layer Images and Colors in CSS Backgrounds](126-layer-images-and-colors-in-css-backgrounds.md) |
| --- | ---: |
## References

- [border-image](https://developer.mozilla.org/en-US/docs/Web/CSS/border-image)
