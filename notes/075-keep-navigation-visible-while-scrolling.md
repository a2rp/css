| [Previous: Anchor Overlays to a Container](074-anchor-overlays-to-a-container.md) | [Next: Adjust Element Position with Offsets](076-adjust-element-position-with-offsets.md) |
| --- | ---: |

# 075 - Keep Navigation Visible While Scrolling

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 074 - Anchor Overlays to a Container  
**Core idea:** Use sticky positioning to keep a useful element near a scroll edge while it remains constrained by its containing area.

---

## Give a sticky element a threshold

A sticky element behaves like a normally positioned element until it reaches an inset threshold. Set at least one inset on the axis where it should stick:

```css
.chapter-nav {
    position: sticky;
    inset-block-start: 0;
    z-index: 2;
    background-color: #fff;
}
```

Without an inset such as `top: 0` or `inset-block-start: 0`, the element has no point at which to stick on that axis.

## Keep the sticky item inside its section

Sticky positioning does not take the element out of flow. It stays within its containing block and stops sticking when that block ends:

```html
<section class="lesson">
    <nav class="lesson__nav" aria-label="Lesson sections">
        <a href="#examples">Examples</a>
        <a href="#practice">Practice</a>
    </nav>
    <div class="lesson__content">...</div>
</section>
```

If the section is short, the sticky state may be brief. Sticky is useful for a local contents menu or a header within a long panel.

## Check scrolling ancestors

Sticky positioning relates to the nearest ancestor that establishes a scrolling mechanism. An ancestor with `overflow: hidden`, `auto`, or `scroll` can affect where the sticky item sticks, even if another element appears to be the visibly scrolling area.

```css
.lesson__scroll-area {
    max-height: 30rem;
    overflow: auto;
}

.lesson__nav {
    position: sticky;
    top: 0;
}
```

Test the element in the real ancestor structure. A sticky element may seem broken if the wrong ancestor controls its scroll area or if there is not enough content to scroll.

## Make sticky content readable

Give a sticky header a background and a suitable layer so content does not show through it:

```css
.lesson__nav {
    position: sticky;
    top: 0;
    z-index: 2;
    padding: 0.75rem;
    background-color: #f6f8fa;
    border-bottom: 1px solid #c8d2dc;
}
```

Consider the height of a sticky site header when setting anchor scroll positions. Otherwise, in-page destinations can land behind the header.

## Practice exercises

1. Make a navigation bar sticky with `position: sticky`.
2. Set `top: 0` and observe the threshold.
3. Replace `top` with `inset-block-start`.
4. Remove the inset and explain why the element no longer sticks.
5. Put a sticky element inside a short section and observe where it stops.
6. Add `overflow: auto` to an ancestor and test the new scroll relationship.
7. Give a sticky header a background color and border.
8. Add a suitable `z-index` when content scrolls beneath the header.
9. Verify that the sticky element stays within its container.
10. Compare sticky and fixed behavior on a long page.
11. Make a local lesson navigation sticky inside a long lesson section.
12. Test a sticky element that has no scrollable content nearby.
13. Set `scroll-margin-top` on a section targeted by an anchor link.
14. Check that sticky content does not cover controls at increased zoom.
15. Identify which ancestor controls the sticky element's scroll position.

## Coding challenges

### Challenge 1 - Lesson contents bar

Create a long lesson with a local contents bar that sticks to the top of the lesson while scrolling and stops at the end of that lesson.

### Challenge 2 - Scroll panel

Build a fixed-height reading panel with its own scrollbar and a sticky title inside it. Ensure the title sticks to the panel's scroll area.

### Challenge 3 - Anchor destinations

Create a sticky page header and several in-page links. Use scroll positioning so each section heading remains visible after navigation.

## Quick review

- Sticky elements need a non-auto inset on the axis where they should stick.
- Sticky elements remain in normal flow and are constrained by their containing block.
- An ancestor's overflow can establish the sticky scrolling mechanism.
- Background and stacking styles keep sticky content readable.
- Check sticky behavior in the actual scroll container and with anchor links.

| [Previous: Anchor Overlays to a Container](074-anchor-overlays-to-a-container.md) | [Next: Adjust Element Position with Offsets](076-adjust-element-position-with-offsets.md) |
| --- | ---: |
## References

- [position: sticky](https://developer.mozilla.org/en-US/docs/Web/CSS/position#sticky_positioning)
