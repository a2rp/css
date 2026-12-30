| [Previous: Control How CSS Background Images Repeat](018-control-how-css-background-images-repeat.md) | [Next: Combine Background Settings with Shorthand](020-combine-background-settings-with-shorthand.md) |
| --- | ---: |

# 019 - Control Background Scrolling

**Course section:** Color and backgrounds  
**Prerequisites:** Chapter 017 - Place Images Behind CSS Content  
**Core idea:** `background-attachment` controls how a background image relates to the viewport or its scrolling element.

---

## Scroll with the page

The default value is `scroll`. The background moves as the document scrolls:

```css
.story-section {
    background-image: url("../images/woodland.jpg");
    background-attachment: scroll;
}
```

Writing `scroll` explicitly can make an example easier to read, although it is already the default.

## Keep a background fixed to the viewport

With `fixed`, the background image is positioned relative to the viewport and does not move with the element's content as the page scrolls:

```css
.scenic-page {
    background-image: url("../images/ridge.jpg");
    background-attachment: fixed;
    background-size: cover;
}
```

This effect may behave differently across browsers and mobile devices. It can also cause performance or readability problems when used over a large page. Test on the devices your audience uses and provide a plain background color underneath.

## Attach to a scrolling element

The `local` value makes the background move with the element's contents when that element itself scrolls:

```css
.scrolling-panel {
    max-height: 16rem;
    overflow: auto;
    background-image: url("../images/paper-grain.png");
    background-attachment: local;
}
```

This differs from `scroll`, which is attached to the element's border box and does not follow its scrolling content in the same way.

## Attachment is separate from position

`background-attachment` does not choose the crop or size of an image. Use `background-position` and `background-size` for those jobs:

```css
.banner {
    background-image: url("../images/camp.jpg");
    background-attachment: scroll;
    background-size: cover;
    background-position: center 40%;
}
```

## Prefer calm, usable scrolling

Parallax-like effects can distract from content and may be uncomfortable for some visitors. Keep scrolling behavior simple unless a fixed background serves a clear visual purpose. Respect reduced-motion preferences if adding animated movement, and do not make essential information depend on an effect.

## Practice exercises

1. State the default value of `background-attachment`.
2. Set a section background to scroll with the page.
3. Set a decorative page background to fixed.
4. Explain what fixed attachment means relative to the viewport.
5. Explain the role of `local` on a scrollable element.
6. Create a scrollable panel and test `local` and `scroll` attachment.
7. Add `background-size: cover` to a fixed image and explain why it is a separate property.
8. Add a fallback background color to a fixed image section.
9. Explain why fixed backgrounds should be tested on mobile devices.
10. Choose an attachment mode for a repeating paper texture in a scrollable panel.
11. Change only attachment and keep image position the same.
12. Diagnose a background that moves with the page when fixed behavior was expected.
13. Describe one usability concern with a long fixed background effect.
14. Use developer tools to inspect an attachment declaration.
15. Write a section where the background scrolls normally.
16. Explain why image crop is controlled separately from attachment.
17. Compare fixed and local behavior in a tall scrollable panel.
18. Remove an unnecessary fixed attachment from a content page.
19. Add a solid color that remains visible if a background image fails.
20. Record which attachment mode you chose for a component and why.

## Coding challenges

### Challenge 1 - Attachment comparison

Create three panels using `scroll`, `fixed`, and `local`. Make at least one panel independently scrollable and label the observed behavior.

### Challenge 2 - Tested scenic page

Create a long page with a fixed scenic background and readable content panels. Test it on a narrow viewport and switch to a simpler scrolling background if the fixed behavior is awkward.

### Challenge 3 - Scrollable reading box

Build a fixed-height text panel with `overflow: auto`. Compare `local` and `scroll` background attachment while moving through the text.

### Challenge 4 - Accessible visual restraint

Make a page background that remains calm and does not distract from reading. Add a short explanation of why the effect does not carry essential information.

### Challenge 5 - Attachment debugging

Create a background where attachment, position, and size are all specified. Change each property separately and describe the specific effect it controls.

## Quick review

- `scroll` is the default attachment behavior.
- `fixed` positions the background relative to the viewport.
- `local` makes the background move with the contents of a scrolling element.
- Attachment, size, and position control different aspects of a background.
- Test fixed backgrounds across devices and keep content readable.

| [Previous: Control How CSS Background Images Repeat](018-control-how-css-background-images-repeat.md) | [Next: Combine Background Settings with Shorthand](020-combine-background-settings-with-shorthand.md) |
| --- | ---: |
## References

- [background-attachment](https://developer.mozilla.org/en-US/docs/Web/CSS/background-attachment)
