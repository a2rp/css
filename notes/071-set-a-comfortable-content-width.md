| [Previous: Hide or Remove Content with CSS](070-hide-or-remove-content-with-css.md) | [Next: Center a Content Panel](072-center-a-content-panel.md) |
| --- | ---: |

# 071 - Set a Comfortable Content Width

**Course section:** CSS tables and display  
**Prerequisites:** Chapter 070 - Hide or Remove Content with CSS  
**Core idea:** Combine a flexible width with a maximum width so content can use small screens without stretching too far on large ones.

---

## Give content room to shrink

A fixed width can cause horizontal scrolling when the viewport is narrower than the chosen value. A percentage width can adapt to the parent:

```css
.content-panel {
    width: 100%;
}
```

Account for padding and borders with `box-sizing: border-box`:

```css
.content-panel {
    box-sizing: border-box;
    width: 100%;
    padding: 1.25rem;
    border: 1px solid #c7d0d8;
}
```

If `box-sizing` is `content-box`, padding and border are added outside the declared width. A shared border-box reset makes width calculations easier to reason about.

## Add a maximum width

`max-width` limits how wide an element can grow while `width: 100%` lets it shrink:

```css
.reading-column {
    width: 100%;
    max-width: 44rem;
    margin-inline: auto;
}
```

The auto inline margins center a block when there is extra space. The maximum width helps keep long text lines manageable.

## Set a minimum width carefully

`min-width` can protect a compact component from becoming too narrow, but it can also create horizontal overflow:

```css
.number-field {
    min-width: 6rem;
}
```

Do not set a minimum width larger than the available screen for a page-level container. Test how the component behaves when its parent gets narrow.

## Prevent grid and flex children from forcing overflow

Grid and flex items can have an automatic minimum size based on their content. Long unbroken text may push a column wider than expected. Use `min-width: 0` on the item that needs to shrink:

```css
.content-layout {
    display: grid;
    grid-template-columns: 14rem minmax(0, 1fr);
    gap: 1rem;
}

.content-layout__main {
    min-width: 0;
    overflow-wrap: anywhere;
}
```

Use `minmax(0, 1fr)` when the flexible grid track should be allowed to shrink below its contents' intrinsic width.

## Let images follow their container

Responsive images should not exceed the width of the containing block:

```css
img {
    display: block;
    max-width: 100%;
    height: auto;
}
```

The image keeps its aspect ratio while shrinking to fit. A `max-width` does not enlarge a small source image beyond its natural size.

## Practice exercises

1. Create a panel with `width: 100%`.
2. Add border and padding with border-box sizing.
3. Give a reading column a `max-width` and center it.
4. Resize the viewport and observe how the column shrinks.
5. Add a `min-width` to a small input and test it in a narrow panel.
6. Explain how content-box and border-box calculate width.
7. Create a two-column grid using `minmax(0, 1fr)`.
8. Add a long unbroken string to a grid item and inspect overflow.
9. Add `min-width: 0` to the grid item that needs to shrink.
10. Make an image responsive with `max-width: 100%` and `height: auto`.
11. Explain the difference between `width` and `max-width`.
12. Check for horizontal scrolling at a phone viewport size.
13. Set a maximum width for a card collection and center it.
14. Use a minimum width only on a control that needs it.
15. Find and fix one element that makes a page wider than its viewport.

## Coding challenges

### Challenge 1 - Reading page

Create a long-form reading page with a centered column that fills narrow screens and stops growing beyond a comfortable maximum width.

### Challenge 2 - Two-column profile

Build a profile layout with a side panel and main content. Use `minmax(0, 1fr)` and `min-width: 0` so a long biography cannot force horizontal scrolling.

### Challenge 3 - Responsive image card

Create a card with a source image, heading, and description. Keep the image inside the card and ensure the content fits small and large screens.

## Quick review

- `width: 100%` lets an element fit its parent.
- `max-width` limits growth while still allowing shrinkage.
- `min-width` can preserve a component's minimum size but may cause overflow.
- Use `min-width: 0` and `minmax(0, 1fr)` when flexible children need to shrink.
- Responsive images use `max-width: 100%` and `height: auto`.

| [Previous: Hide or Remove Content with CSS](070-hide-or-remove-content-with-css.md) | [Next: Center a Content Panel](072-center-a-content-panel.md) |
| --- | ---: |
## References

- [max-width](https://developer.mozilla.org/en-US/docs/Web/CSS/max-width)
