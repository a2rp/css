| [Previous: Style Images for Responsive Pages](154-style-images-for-responsive-pages.md) | [Next: Reveal Image Details on Hover and Focus](156-reveal-image-details-on-hover-and-focus.md) |
| --- | ---: |

# 155 - Apply Visual Effects to Images

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 154 - Style Images for Responsive Pages  
**Core idea:** Borders, shadows, opacity, and filters can change an image's appearance, but effects should not hide important visual information.

---

## Use borders and shadows

```css
.landscape-photo {
    display: block;
    width: 100%;
    border: 1px solid #d5ddd4;
    border-radius: 1rem;
    box-shadow: 0 0.75rem 1.5rem rgb(15 23 42 / 12%);
}
```

Borders define edges and shadows add depth. Keep effects consistent with the rest of the page.

## Adjust opacity carefully

```css
.preview-image {
    opacity: 0.82;
}
```

Opacity affects the entire rendered element, including its contents if it contains them. Do not lower opacity on an informative image if that makes important details hard to see. For a hover dimming effect, make the default image fully visible and test touch behavior too.

## Filters change visual appearance

```css
.archival-photo {
    filter: sepia(35%) contrast(1.05);
}
```

Filters such as `grayscale()`, `sepia()`, `brightness()`, `contrast()`, and `saturate()` are covered more fully in a later lesson. Keep an original color or unfiltered version available when color carries information.

## Apply effects to a dedicated image wrapper

```html
<figure class="photo-card">
    <img src="/images/shoreline.jpg" alt="Rock pools along a quiet shoreline.">
    <figcaption>Low tide reveals the rock pools.</figcaption>
</figure>
```

```css
.photo-card {
    overflow: hidden;
    border-radius: 1rem;
}

.photo-card img {
    display: block;
    width: 100%;
    transition: transform 220ms ease;
}

.photo-card:hover img {
    transform: scale(1.03);
}

@media (prefers-reduced-motion: reduce) {
    .photo-card img { transition: none; }
}
```

The caption remains outside the image transformation and readable. Provide keyboard focus treatment if the figure is interactive.

## Exercises

1. Add a one-pixel border and rounded corners.
2. Add a subtle shadow and compare the image on light and dark backgrounds.
3. Change opacity and observe how the image details fade.
4. Apply grayscale and sepia filters.
5. Compare a CSS filter with editing the original image file.
6. Add a hover scale inside an overflow-hidden frame.
7. Keep a caption stationary while the image changes.
8. Add reduced-motion behavior to the image transition.
9. Check touch devices where hover is absent.
10. Verify alt text still explains the image after a visual filter.
11. Use a wrapper to clip rounded image corners.
12. Avoid effects that obscure a meaningful color difference.

## Coding challenges

### Challenge 1 - Photo card set

Build three photo cards using a border, a shadow, and a subtle image transform. Keep captions and alt text clear.

### Challenge 2 - Before and after

Show an original and filtered version of an image side by side. Label the filter and preserve an understandable color reference.

### Challenge 3 - Motion-safe gallery

Create a small image gallery with a restrained hover effect, keyboard-accessible links, and a reduced-motion alternative.

## Quick review

- Borders and shadows frame images without changing their source content.
- Opacity fades the entire element and can reduce visibility.
- Filters alter visual appearance; avoid hiding meaningful color information.
- Keep captions, alternative text, and motion behavior in mind.

| [Previous: Style Images for Responsive Pages](154-style-images-for-responsive-pages.md) | [Next: Reveal Image Details on Hover and Focus](156-reveal-image-details-on-hover-and-focus.md) |
| --- | ---: |
## References

- [filter](https://developer.mozilla.org/en-US/docs/Web/CSS/filter)
