| [Previous: Apply Visual Effects to Images](155-apply-visual-effects-to-images.md) | [Next: Show Images in a Responsive Dialog](157-show-images-in-a-responsive-dialog.md) |
| --- | ---: |

# 156 - Reveal Image Details on Hover and Focus

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 155 - Apply Visual Effects to Images  
**Core idea:** A hover overlay can reveal a caption over an image, but the same information must also appear on keyboard focus and remain usable on touch screens.

---

## Markup with a link and caption

```html
<a class="image-tile" href="/stories/river-path.html">
    <img src="/images/river-path.jpg" alt="A walking trail follows a river through a valley.">
    <span class="image-tile__caption">Read the river path story</span>
</a>
```

The link text describes its destination. The image alternative can describe the image, or use empty alt text if the caption already communicates the same purpose and the image is redundant in context.

## Position the overlay

```css
.image-tile {
    position: relative;
    display: block;
    overflow: hidden;
    border-radius: 1rem;
    color: #fff;
    background: #172033;
}

.image-tile img {
    display: block;
    width: 100%;
    aspect-ratio: 4 / 3;
    object-fit: cover;
    transition: transform 220ms ease, opacity 220ms ease;
}

.image-tile__caption {
    position: absolute;
    inset: auto 0 0;
    padding: 2rem 1rem 1rem;
    background: linear-gradient(transparent, rgb(0 0 0 / 82%));
    opacity: 0;
    transform: translateY(0.5rem);
    transition: opacity 180ms ease, transform 180ms ease;
}
```

## Reveal on pointer and keyboard

```css
.image-tile:hover img,
.image-tile:focus-visible img {
    transform: scale(1.04);
}

.image-tile:hover .image-tile__caption,
.image-tile:focus-visible .image-tile__caption {
    opacity: 1;
    transform: translateY(0);
}

.image-tile:focus-visible {
    outline: 3px solid #1d4ed8;
    outline-offset: 4px;
}
```

Hover is unavailable on many touch devices. Keep the caption visible by default on narrow screens or provide a separate visible caption below the image.

```css
@media (max-width: 42rem), (hover: none) {
    .image-tile__caption {
        opacity: 1;
        transform: none;
    }
}
```

## Exercises

1. Add an image and caption inside a link.
2. Position the caption over the bottom of the image.
3. Add a gradient behind the caption.
4. Reveal the caption on hover and focus.
5. Add a visible focus outline.
6. Keep captions visible on touch-oriented screens.
7. Check contrast over both bright and dark images.
8. Ensure the link has a meaningful accessible name.
9. Test the image tile using only a keyboard.
10. Remove the hover effect and verify the destination remains clear.
11. Add reduced-motion behavior.
12. Test a long caption at narrow viewport width.

## Coding challenges

### Challenge 1 - Story gallery

Create a responsive grid of linked images with captions. Make captions visible on hover, focus, and touch screens.

### Challenge 2 - Caption contrast

Test three photos with different brightness. Adjust overlay gradient and text styles so every caption remains readable.

### Challenge 3 - Image card access review

Test the gallery with keyboard and screen reader. Ensure each link has a useful name and no essential detail appears only on hover.

## Quick review

- Position the overlay within a relatively positioned image tile.
- Support both hover and keyboard focus.
- Keep information visible or discoverable on touch screens.
- Maintain contrast and useful link names.

| [Previous: Apply Visual Effects to Images](155-apply-visual-effects-to-images.md) | [Next: Show Images in a Responsive Dialog](157-show-images-in-a-responsive-dialog.md) |
| --- | ---: |
## References

- [:focus-within](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-within)
