| [Previous: Keep Long Text Readable](137-keep-long-text-readable.md) | [Next: Move and Rotate Elements in Two Dimensions](139-move-and-rotate-elements-in-two-dimensions.md) |
| --- | ---: |

# 138 - Load Custom Fonts Responsibly

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 137 - Keep Long Text Readable  
**Core idea:** `@font-face` lets a page use a font file, while fallbacks and loading choices keep text usable as the font becomes available.

---

## Define a font face

```css
@font-face {
    font-family: "Field Sans";
    src: url("/fonts/field-sans-regular.woff2") format("woff2");
    font-style: normal;
    font-weight: 400;
    font-display: swap;
}

body {
    font-family: "Field Sans", system-ui, sans-serif;
}
```

Use a fallback stack so content remains readable if the custom resource is delayed or unavailable. WOFF2 is widely used for web font delivery because it is compressed for the web.

## Add weight and style faces

Declare each available static weight and style accurately:

```css
@font-face {
    font-family: "Field Sans";
    src: url("/fonts/field-sans-semibold.woff2") format("woff2");
    font-style: normal;
    font-weight: 600;
    font-display: swap;
}

@font-face {
    font-family: "Field Sans";
    src: url("/fonts/field-sans-italic.woff2") format("woff2");
    font-style: italic;
    font-weight: 400;
    font-display: swap;
}
```

Do not label a regular file as bold. If the browser needs a missing weight, it may synthesize a style that does not match the intended design.

## Variable fonts

A variable font may support a range of weights in one file:

```css
@font-face {
    font-family: "Field Variable";
    src: url("/fonts/field-variable.woff2") format("woff2");
    font-style: normal;
    font-weight: 300 800;
    font-display: swap;
}
```

The range should match the font's actual axes. Standard properties such as `font-weight` let the browser choose values; `font-variation-settings` offers lower-level axis control when required.

## Choose font loading behavior

`font-display` controls how text is shown while a web font loads. `swap` displays fallback text quickly and swaps to the custom face when available. Other values such as `block`, `fallback`, and `optional` make different tradeoffs between temporary fallback display and waiting for the font.

Use a small set of font files and only load the scripts and weights needed by the page. Check that layout shifts from font metric differences remain acceptable.

## Exercises

1. Define a custom regular font with `@font-face`.
2. Add a system fallback stack.
3. Declare a semibold file with the matching weight.
4. Add an italic face.
5. Set `font-display: swap` and observe the fallback behavior.
6. Declare a variable font weight range.
7. Use `font-weight` values supported by the actual file.
8. Compare text wrapping before and after the custom font loads.
9. Remove an unused font weight and check network requests.
10. Test the page with font loading disabled.
11. Compare system fonts with a custom family for readability.
12. Check font licensing and hosting requirements before publishing a site.

## Coding challenges

### Challenge 1 - Type system

Create a small typography system with a custom body font, a fallback, and two accurate weight faces. Use consistent line-height and sizes.

### Challenge 2 - Variable font specimen

Build a specimen page that demonstrates several supported weights from one variable font. Keep labels in HTML.

### Challenge 3 - Font loading review

Measure the font files a page downloads. Remove unused faces, preserve a readable fallback, and compare layout shift during loading.

## Quick review

- `@font-face` maps a font family, file, style, and weight.
- Accurate metadata lets the browser select the intended face.
- A fallback stack keeps text available while a font loads.
- Load only the faces and scripts the page needs.

| [Previous: Keep Long Text Readable](137-keep-long-text-readable.md) | [Next: Move and Rotate Elements in Two Dimensions](139-move-and-rotate-elements-in-two-dimensions.md) |
| --- | ---: |
## References

- [@font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face)
