| [Previous: Control Which Layer Appears on Top](077-control-which-layer-appears-on-top.md) | [Next: Control Horizontal and Vertical Overflow](079-control-horizontal-and-vertical-overflow.md) |
| --- | ---: |

# 078 - Handle Content That Overflows a Box

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 077 - Control Which Layer Appears on Top  
**Core idea:** Choose whether overflowing content should remain visible, be clipped, or become scrollable instead of letting it unexpectedly cover nearby content.

---

## Understand visible overflow

The default `overflow` value is `visible`. Content can paint outside the element's box:

```css
.preview {
    width: 14rem;
    height: 7rem;
    overflow: visible;
}
```

This can be useful for shadows and decorative content, but long text or large children may overlap nearby elements.

## Clip content with `hidden`

`overflow: hidden` clips content at the padding box and does not show scrollbars, but the clipped content may still be reached programmatically or through focus navigation:

```css
.thumbnail {
    width: 14rem;
    height: 8rem;
    overflow: hidden;
}
```

Do not hide important content without providing another way to access it. `overflow: clip` clips content without creating a scroll container, but it has different behavior from `hidden`.

## Allow scrolling when needed

Use `auto` to show scrollbars only when content overflows. Use `scroll` when the scroll mechanism should always be present:

```css
.message-preview {
    max-height: 12rem;
    overflow: auto;
}

.code-sample {
    max-height: 18rem;
    overflow: scroll;
}
```

Make scroll areas large enough to operate and ensure keyboard users can reach their content. Avoid nested scroll regions unless they solve a specific layout problem.

## Add an ellipsis to a single line

`text-overflow: ellipsis` only signals clipped inline text; it does not create clipping by itself. Combine it with no wrapping and hidden overflow:

```css
.file-name {
    max-width: 18rem;
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}
```

Keep the full value available when it is important. For example, do not make a truncated file name the only way to identify or operate on the file.

## Let long words wrap

For long unbroken values that should wrap rather than overflow the box, use `overflow-wrap`:

```css
.user-comment {
    overflow-wrap: anywhere;
}
```

Use wrapping for URLs, identifiers, or user-provided text when breaking a long word is preferable to widening the page.

## Practice exercises

1. Set an overflowing box to `visible` and observe overlap.
2. Set the same box to `hidden` and observe clipping.
3. Add enough content to make an `overflow: auto` area scroll.
4. Compare `auto` and `scroll` when content fits.
5. Create a fixed-height code sample with scrolling.
6. Explain why `text-overflow: ellipsis` needs other declarations.
7. Create a one-line file name with an ellipsis.
8. Keep the full file name available in nearby text or an accessible label.
9. Use `overflow-wrap: anywhere` on a long URL.
10. Compare `overflow: hidden` and `overflow: clip`.
11. Test whether focused content inside a clipped box stays visible.
12. Make a scrollable region keyboard accessible and test its behavior.
13. Explain why essential information should not be silently clipped.
14. Fix an element that causes horizontal page scrolling.
15. Decide whether a preview should wrap, scroll, or truncate its content.

## Coding challenges

### Challenge 1 - Code preview

Create a code preview with a maximum height and scrollable overflow. Keep its content readable and test reaching the end using a keyboard.

### Challenge 2 - Long title card

Create a card with a long title. Compare wrapping with a single-line ellipsis and preserve a way to read the full title.

### Challenge 3 - Overflow choice board

Build four boxes demonstrating visible, hidden, auto, and clip behavior. Label each behavior and explain which content should use it.

## Quick review

- `visible` lets content paint beyond its box.
- `hidden` clips content; `auto` scrolls when needed; `scroll` always provides a scrolling mechanism.
- `clip` clips without creating a scroll container.
- Ellipsis requires hidden overflow and no wrapping for a single line.
- Use wrapping or scrolling when clipped content remains important.

| [Previous: Control Which Layer Appears on Top](077-control-which-layer-appears-on-top.md) | [Next: Control Horizontal and Vertical Overflow](079-control-horizontal-and-vertical-overflow.md) |
| --- | ---: |
## References

- [overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)
