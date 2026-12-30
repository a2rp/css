| [Previous: Reveal Image Details on Hover and Focus](156-reveal-image-details-on-hover-and-focus.md) | [Next: Center Images within Their Containers](158-center-images-within-their-containers.md) |
| --- | ---: |

# 157 - Show Images in a Responsive Dialog

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 156 - Reveal Image Details on Hover and Focus  
**Core idea:** A modal image viewer needs dialog behavior from HTML and JavaScript, while CSS makes the dialog, image, controls, and backdrop fit the viewport.

---

## Use a native dialog

```html
<button class="image-open" type="button" aria-haspopup="dialog" aria-controls="photo-dialog">
    View the full image
</button>

<dialog class="photo-dialog" id="photo-dialog" aria-labelledby="photo-title">
    <form method="dialog">
        <button class="photo-dialog__close" aria-label="Close image viewer">Close</button>
    </form>
    <h2 id="photo-title">River path at dawn</h2>
    <img src="/images/river-path-large.jpg" alt="A trail curves beside a misty river at dawn.">
    <p>Morning light over the valley trail.</p>
</dialog>
```

The native dialog provides modal behavior when opened with `showModal()`, including a modal backdrop and browser-managed focus behavior. A real trigger needs JavaScript to call `showModal()` and should return focus to the trigger when the dialog closes.

```js
const trigger = document.querySelector(".image-open");
const dialog = document.querySelector("#photo-dialog");

trigger.addEventListener("click", () => dialog.showModal());
```

## Size the dialog for the viewport

```css
.photo-dialog {
    width: min(92vw, 64rem);
    max-width: none;
    max-height: 90dvh;
    overflow: auto;
    padding: clamp(1rem, 3vw, 2rem);
    border: 1px solid #cbd5e1;
    border-radius: 1rem;
    color: #172033;
    background: #fff;
}

.photo-dialog::backdrop {
    background: rgb(7 12 18 / 78%);
    backdrop-filter: blur(3px);
}

.photo-dialog img {
    display: block;
    max-width: 100%;
    max-height: 65dvh;
    margin-inline: auto;
    object-fit: contain;
}
```

The dialog can scroll when its content exceeds the viewport. The image uses `contain` so the full image remains visible.

## Style and focus the controls

```css
.photo-dialog__close {
    display: block;
    margin-inline-start: auto;
    min-height: 2.75rem;
    padding-inline: 1rem;
}

.photo-dialog :focus-visible {
    outline: 3px solid #1d4ed8;
    outline-offset: 3px;
}
```

Do not rely on clicking the backdrop as the only close mechanism. Provide an explicit close button and keep Escape behavior available for the native dialog.

## Exercises

1. Create a trigger button and native dialog.
2. Open the dialog with `showModal()` from a button event.
3. Add a close button using a dialog form.
4. Set a maximum dialog width and viewport-based height.
5. Keep the full image visible with `object-fit: contain`.
6. Add a dark backdrop.
7. Add a meaningful heading and caption.
8. Use alt text that explains the enlarged image.
9. Confirm focus returns to or near the trigger after closing.
10. Check a very tall and a very wide image.
11. Test dialog scrolling at 200% zoom.
12. Keep the small-screen dialog within viewport bounds.

## Coding challenges

### Challenge 1 - Image viewer

Build a responsive image dialog with a trigger, close button, heading, caption, useful alt text, and focus styling.

### Challenge 2 - Mixed image ratios

Test portrait, square, and panoramic images. Keep each image inside the dialog without stretching or hiding its subject.

### Challenge 3 - Complete dialog behavior

Connect open and close controls, verify Escape closes the native dialog, and return focus to the opener. Keep CSS responsible for layout and visual states.

## Quick review

- Use a native dialog for modal interaction semantics.
- JavaScript opens it with `showModal()`.
- CSS constrains the dialog and image to the viewport.
- Provide a close button, visible focus, and meaningful image text.

| [Previous: Reveal Image Details on Hover and Focus](156-reveal-image-details-on-hover-and-focus.md) | [Next: Center Images within Their Containers](158-center-images-within-their-containers.md) |
| --- | ---: |
## References

- [dialog element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog)
