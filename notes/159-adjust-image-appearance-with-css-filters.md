| [Previous: Center Images within Their Containers](158-center-images-within-their-containers.md) | [Next: Wrap Text around CSS Image Shapes](160-wrap-text-around-css-image-shapes.md) |
| --- | ---: |

# 159 - Adjust Image Appearance with CSS Filters

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 158 - Center Images within Their Containers  
**Core idea:** The `filter` property applies visual effects such as grayscale, blur, brightness, contrast, and sepia to a rendered element.

---

## Common filter functions

```css
.archival {
    filter: grayscale(100%) sepia(25%);
}
```

Useful functions include:

- `grayscale()` removes color.
- `sepia()` adds a warm brown tone.
- `blur()` softens detail.
- `brightness()` adjusts lightness.
- `contrast()` adjusts tonal difference.
- `saturate()` changes color intensity.
- `hue-rotate()` shifts hues around a color wheel.
- `invert()` reverses colors.
- `opacity()` changes transparency.
- `drop-shadow()` creates a shadow following visible pixels.

## Combine filters in order

```css
.softened-photo {
    filter: brightness(0.9) contrast(1.08) saturate(0.85);
}
```

Each function is applied in sequence. Reordering filters can change the result. Use one readable declaration and tune the values against the actual asset.

## Animate a filter carefully

```css
.thumbnail {
    filter: grayscale(70%);
    transition: filter 180ms ease;
}

.thumbnail:hover,
.thumbnail:focus-visible {
    filter: grayscale(0%);
}
```

Hover effects need keyboard and touch alternatives. Do not make color restoration the only clue that an item is interactive.

## Filters and layout

Filters do not change the element's intrinsic dimensions, but can affect painted bounds and rendering cost. `blur()` and large effects on many elements may be expensive. Test performance rather than applying filters everywhere.

## Preserve meaning and contrast

If image color communicates information, keep an unfiltered version or add a textual explanation. Check contrast of text over filtered backgrounds, since brightness and contrast changes can alter readability.

## Exercises

1. Apply full grayscale to an image.
2. Compare `sepia()` and `hue-rotate()`.
3. Change brightness and contrast separately.
4. Apply three filters in sequence.
5. Reorder the functions and compare results.
6. Add a hover effect that restores color.
7. Add an equivalent keyboard focus state.
8. Check touch behavior without hover.
9. Compare `drop-shadow()` with `box-shadow` on a transparent image.
10. Measure a large blur effect on several images.
11. Preserve a color cue that communicates meaning.
12. Test text contrast over a filtered photo.

## Coding challenges

### Challenge 1 - Photo treatment set

Build a small gallery with grayscale, warm, and high-contrast treatments. Label each effect and keep image descriptions meaningful.

### Challenge 2 - Accessible reveal

Create an interactive image that changes filter on hover and focus. Provide a visible text label explaining the action.

### Challenge 3 - Filter performance check

Apply a blur to a large number of images, record rendering behavior, and reduce the effect or its scope if it harms responsiveness.

## Quick review

- `filter` applies one or more visual functions to an element.
- Filter order affects the resulting pixels.
- Hover filters need keyboard and touch alternatives.
- Measure expensive effects and retain meaningful color information.

| [Previous: Center Images within Their Containers](158-center-images-within-their-containers.md) | [Next: Wrap Text around CSS Image Shapes](160-wrap-text-around-css-image-shapes.md) |
| --- | ---: |
## References

- [CSS filter effects](https://developer.mozilla.org/en-US/docs/Web/CSS/filter)
