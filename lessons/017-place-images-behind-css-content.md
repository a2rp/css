| [Previous: Set CSS Background Colors and Layers](016-set-css-background-colors-and-layers.md) | [Next: Control How CSS Background Images Repeat](018-control-how-css-background-images-repeat.md) |
| --- | ---: |

# 017 - Place Images Behind CSS Content

**Course section:** Color and backgrounds  
**Prerequisites:** Chapter 016 - Set CSS Background Colors and Layers  
**Core idea:** `background-image` paints an image behind an element without changing the document's content structure.

---

## Add a background image

Use `url()` as the value for `background-image`:

```css
.trail-banner {
    background-image: url("../images/trail.jpg");
}
```

The image sits behind the element's text and child elements. The URL is resolved from the CSS file's location, not the HTML file. Keep the path and file name accurate.

## Include a fallback color

If the image is missing or cannot load, a background color can still give the element a usable surface:

```css
.trail-banner {
    color: white;
    background-color: #183d35;
    background-image: url("../images/trail.jpg");
}
```

The color is visible behind the image and can show if image loading fails. Background images do not have intrinsic semantic meaning to assistive technology. Use an `<img>` element with appropriate `alt` text when the image itself communicates content.

## Size and crop a background

Large images often need `background-size: cover` to fill a hero region. The browser scales the image until the region is covered, which may crop part of the image.

```css
.trail-banner {
    min-height: 24rem;
    background-image: url("../images/trail.jpg");
    background-size: cover;
    background-position: center;
}
```

Use `contain` when the complete image should remain visible, accepting that some unused space may remain:

```css
.badge-panel {
    background-image: url("../images/compass-mark.svg");
    background-repeat: no-repeat;
    background-size: contain;
    background-position: center;
}
```

## Add a readable overlay

Layer a gradient above the image when a heading needs a quieter surface:

```css
.trail-banner {
    background-color: #183d35;
    background-image:
        linear-gradient(90deg, rgb(0 0 0 / 65%), transparent),
        url("../images/trail.jpg");
    background-size: cover;
    background-position: center;
}
```

The gradient is listed first, so it is painted over the photo. Check the text at the lightest and busiest parts of the image.

## Choose a background or an image element

Use a CSS background for decoration, texture, or a visual surface that supports the page. Use `<img>` when the picture is content, needs alternative text, must preserve its intrinsic dimensions, or should appear in image search and document reading order.

## Practice exercises

1. Add a background image to a banner class.
2. Add a fallback color behind that image.
3. Explain why the background URL is relative to the CSS file.
4. Set a hero background to cover the full component.
5. Center a background image within a fixed-size panel.
6. Use `contain` for a simple logo decoration and prevent repetition.
7. Add a gradient before the photo in a layered background.
8. Explain which layer is painted closest to the viewer.
9. Decide whether a product photograph should be an image element or a background.
10. Add suitable `alt` text to a meaningful HTML image.
11. Create a hero that stays readable when its photo fails to load.
12. Describe how `cover` may crop a wide image on a narrow screen.
13. Use `background-position` to keep the subject near the top.
14. Correct a path that incorrectly starts from the website root.
15. Make a decorative texture background that does not obscure the text.
16. Explain why background images are not announced as content by screen readers.
17. Compare `cover` and `contain` on the same image.
18. Use a background image and background color on one component.
19. Check a hero at a narrow viewport and adjust its position.
20. Identify the image URL and all related properties in a background rule.

## Coding challenges

### Challenge 1 - Trail story hero

Create a hero banner with a background photograph, fallback color, centered crop, and readable heading. Adjust the position at a narrow screen size.

### Challenge 2 - Decorative emblem

Use a small SVG as a non-repeating background decoration inside a card. Keep the actual card text separate from the image.

### Challenge 3 - Compare content image and background

Create two versions of a page section, one where the image is meaningful content and one where it is decorative. Choose the correct HTML or CSS approach for each.

### Challenge 4 - Image path repair

Create an HTML and CSS folder structure with an image. Write an incorrect URL, inspect the failed asset, and correct the relative path.

### Challenge 5 - Layered heading contrast

Place a heading over a photo and test a solid overlay, gradient overlay, and no overlay. Keep the one that remains readable over different parts of the image.

## Quick review

- `background-image: url(...)` places an image behind element content.
- A background URL is resolved relative to the stylesheet.
- Add fallback color, size, and position as needed.
- Background images are decorative; meaningful images belong in HTML with alternative text.

| [Previous: Set CSS Background Colors and Layers](016-set-css-background-colors-and-layers.md) | [Next: Control How CSS Background Images Repeat](018-control-how-css-background-images-repeat.md) |
| --- | ---: |
## References

- [background-image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image)
