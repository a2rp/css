| [Previous: Control How Elements Join Layout](069-control-how-elements-join-layout.md) | [Next: Set a Comfortable Content Width](071-set-a-comfortable-content-width.md) |
| --- | ---: |

# 070 - Hide or Remove Content with CSS

**Course section:** CSS tables and display  
**Prerequisites:** Chapter 069 - Control How Elements Join Layout  
**Core idea:** Choose a hiding method based on whether the content should keep its layout space, remain available to assistive technology, or stay interactive.

---

## Remove an element from layout with `display: none`

`display: none` makes the element and its descendants take up no layout space:

```css
.announcement--closed {
    display: none;
}
```

Content hidden this way is generally also removed from the accessibility tree. Use it when the content should not be visible or available in the current state.

## Keep layout space with `visibility`

`visibility: hidden` hides the element while preserving its layout space:

```css
.reserved-slot {
    visibility: hidden;
}
```

Use this when later content should remain in the same position. Hidden content is not available for normal interaction. The `visibility` property also has a `collapse` value with special behavior for table rows and columns.

## Understand `opacity: 0`

Opacity makes content transparent but does not remove it from layout or automatically prevent interaction:

```css
.transparent-control {
    opacity: 0;
}
```

An invisible link or button that still receives focus or clicks can confuse people. If an element should be unavailable, use a hiding method and manage its state and focus correctly rather than relying on opacity alone.

## Use the HTML `hidden` attribute for hidden content

When content is not currently relevant, the HTML `hidden` attribute expresses that state directly:

```html
<p hidden>Details are currently unavailable.</p>
```

CSS can control how visible elements are presented, but the application still needs to add or remove the attribute when the content state changes. Do not style an element to look hidden while leaving it unintentionally interactive.

## Keep visually hidden text for assistive technology

Sometimes visible text is unnecessary but a control still needs a descriptive accessible name. A visually hidden utility keeps the text available to assistive technology while clipping it visually:

```css
.visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
}
```

```html
<button type="button">
    <span class="visually-hidden">Close notice</span>
    <span aria-hidden="true">×</span>
</button>
```

Do not use the visually hidden pattern to hide large content groups or information from sighted users. Its purpose is to provide accessible text that is not visually repeated.

## Practice exercises

1. Hide a paragraph with `display: none` and observe the surrounding layout.
2. Hide an element with `visibility: hidden` and observe its reserved space.
3. Set an element to `opacity: 0` and test whether it still receives focus.
4. Explain why a transparent link can still cause confusion.
5. Hide non-current information with the HTML `hidden` attribute.
6. Create a small visually hidden utility class.
7. Add accessible text to a button that displays only an icon.
8. Hide the decorative icon from assistive technology.
9. Compare `display: none` with `visibility: hidden`.
10. Explain how each method affects layout space.
11. Choose a hiding method for a collapsed panel and justify the choice.
12. Test whether hidden controls can still receive keyboard focus.
13. Remove focus from content before hiding a region containing the current focus.
14. Use `visibility: collapse` on a table row and observe the result.
15. Review a page for controls that are invisible but still interactive.

## Coding challenges

### Challenge 1 - Notice state

Create a dismissible notice layout with visible and hidden states. Use an appropriate hidden state for the closed notice and keep keyboard focus from being stranded inside it.

### Challenge 2 - Icon-only control label

Build an icon-only close button with a visually hidden text label. Keep the icon decorative and verify the button has a clear accessible name.

### Challenge 3 - Compare hiding methods

Create three sample boxes and hide them with `display: none`, `visibility: hidden`, and `opacity: 0`. Compare layout, focus behavior, and whether the method fits hidden content.

## Quick review

- `display: none` removes layout space and generally hides content from assistive technology.
- `visibility: hidden` keeps layout space while hiding the element.
- `opacity: 0` makes content transparent but may leave it interactive.
- Use the HTML `hidden` attribute when content is unavailable in the current state.
- Visually hidden text can supply an accessible name without repeating visible text.

| [Previous: Control How Elements Join Layout](069-control-how-elements-join-layout.md) | [Next: Set a Comfortable Content Width](071-set-a-comfortable-content-width.md) |
| --- | ---: |
## References

- [visibility](https://developer.mozilla.org/en-US/docs/Web/CSS/visibility)
