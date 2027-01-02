| [Previous: Place Elements with Positioning](073-place-elements-with-positioning.md) | [Next: Keep Navigation Visible While Scrolling](075-keep-navigation-visible-while-scrolling.md) |
| --- | ---: |

# 074 - Anchor Overlays to a Container

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 073 - Place Elements with Positioning  
**Core idea:** Establish a containing block for absolute children and use inset offsets to place badges, labels, and overlays without shifting surrounding content.

---

## Establish the positioning context

Set a container to `position: relative` when an absolute child should be placed in relation to that container:

```html
<article class="event-card">
    <h2>Open studio</h2>
    <p>Saturday, 10:00 to 16:00</p>
    <span class="event-card__badge">Free entry</span>
</article>
```

```css
.event-card {
    position: relative;
    padding: 1.5rem;
    border: 1px solid #c7d1da;
}

.event-card__badge {
    position: absolute;
    inset-block-start: 0.75rem;
    inset-inline-end: 0.75rem;
}
```

The relatively positioned card remains in normal flow. Only the badge is removed from flow.

## Use inset properties

`top`, `right`, `bottom`, and `left` set physical offsets. Logical inset properties such as `inset-block-start` and `inset-inline-end` follow the writing direction. The `inset` shorthand sets multiple physical offsets:

```css
.corner-note {
    position: absolute;
    inset: 1rem 1.25rem auto auto;
}
```

When both opposing offsets are set, the element may stretch along that axis if its size is `auto`:

```css
.cover-label {
    position: absolute;
    inset-inline: 0;
    inset-block-end: 0;
}
```

This places a full-width label along the lower edge of its positioned container.

## Center a fixed-size overlay

For an overlay with a known width, set equal opposing offsets and automatic margins:

```css
.play-control {
    position: absolute;
    inset: 0;
    width: 3.5rem;
    height: 3.5rem;
    margin: auto;
}
```

The container needs a defined size, such as the dimensions of an image card. Avoid this pattern for content that may need more height than the container provides.

## Use fixed positioning for viewport overlays

An element with `position: fixed` is commonly positioned relative to the viewport:

```css
.help-chip {
    position: fixed;
    inset-inline-end: 1rem;
    inset-block-end: 1rem;
}
```

Some ancestors that establish containing blocks, for example with transforms, can affect fixed positioning. Test fixed elements in the actual page structure and keep them clear of content and focus targets.

## Layer an overlay without losing content

An overlay may cover part of an image or card. Keep essential text outside the covered region, and ensure controls have visible labels or accessible names:

```css
.event-card__badge {
    padding: 0.3rem 0.55rem;
    border-radius: 999px;
    background-color: #173f5d;
    color: #fff;
}
```

## Practice exercises

1. Make a card `position: relative`.
2. Place a small badge in its upper corner with `position: absolute`.
3. Remove the relative position and observe which containing block is used.
4. Move an overlay with `inset-block-start` and `inset-inline-end`.
5. Compare logical inset properties with `top` and `right`.
6. Use `inset-inline: 0` to stretch an overlay across a card.
7. Place a label along the bottom of an image card.
8. Center a fixed-size control with opposing insets and auto margins.
9. Explain why the absolute badge does not reserve layout space.
10. Create a fixed help chip in a viewport corner.
11. Test a fixed control inside an ancestor with a transform.
12. Check that an overlay does not obscure essential text.
13. Give an icon-only overlay control an accessible name.
14. Create two cards and verify each badge belongs to its own container.
15. Explain when an overlay should use a relative parent and when it should use fixed positioning.

## Coding challenges

### Challenge 1 - Event badge

Build three event cards with different corner badges. Place each badge relative to its own card and ensure the cards remain aligned in a responsive layout.

### Challenge 2 - Image caption strip

Create an image panel with a bottom caption strip. Make the strip span the panel width and preserve readable contrast over the image.

### Challenge 3 - Centered play control

Create an image preview with a centered play button. Keep the button keyboard accessible, visibly focused, and independent of the surrounding card layout.

## Quick review

- A positioned ancestor establishes the containing block for an absolute descendant.
- Relative containers remain in normal flow; absolute children do not reserve space.
- Inset properties place overlays along container edges.
- Logical inset properties follow writing direction.
- Check overlays for readability, keyboard access, and content obstruction.

| [Previous: Place Elements with Positioning](073-place-elements-with-positioning.md) | [Next: Keep Navigation Visible While Scrolling](075-keep-navigation-visible-while-scrolling.md) |
| --- | ---: |
## References

- [Containing block](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_display/Containing_block)
