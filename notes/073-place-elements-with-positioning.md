| [Previous: Center a Content Panel](072-center-a-content-panel.md) | [Next: Anchor Overlays to a Container](074-anchor-overlays-to-a-container.md) |
| --- | ---: |

# 073 - Place Elements with Positioning

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 072 - Center a Content Panel  
**Core idea:** Choose a positioning mode based on whether an element should remain in normal flow, move relative to itself, attach to a container, or stay tied to the viewport.

---

## Normal flow and `static`

Elements are `position: static` by default. They appear in normal document flow. Offset properties such as `top` and `left` do not move a static element:

```css
.article-section {
    position: static;
}
```

Use normal flow for most page content. It lets blocks follow one another and adapt when text wraps or grows.

## Nudge an element with `relative`

Relative positioning keeps the element's original space in the layout and offsets its painted position:

```css
.notice-label {
    position: relative;
    top: 0.25rem;
    left: 0.5rem;
}
```

Nearby content still behaves as if the element had not moved. Use small offsets for a visual adjustment or to establish a positioning context for a descendant.

## Remove an element from flow with `absolute`

An absolutely positioned element does not reserve its original space. It is positioned relative to its nearest ancestor that establishes a containing block, commonly a positioned ancestor:

```css
.photo-card {
    position: relative;
}

.photo-card__badge {
    position: absolute;
    inset-block-start: 0.75rem;
    inset-inline-end: 0.75rem;
}
```

The card provides the context. Without it, the badge may position itself relative to a more distant ancestor or the initial containing block.

## Attach an element to the viewport with `fixed`

Fixed elements are removed from normal flow and usually positioned relative to the viewport:

```css
.back-to-top {
    position: fixed;
    inset-inline-end: 1rem;
    inset-block-end: 1rem;
}
```

Fixed controls can cover content. Make sure they do not obscure text, controls, or keyboard focus when the page is zoomed or the viewport is short.

## Stick within a scrolling context

Sticky positioning behaves like normal flow until it reaches an offset threshold, then stays within its containing area while that area continues:

```css
.chapter-heading {
    position: sticky;
    top: 0;
    z-index: 1;
    background-color: #fff;
}
```

Sticky needs a non-auto inset such as `top`. An ancestor's overflow can create a scrolling mechanism and change which area the element sticks to.

## Practice exercises

1. Set a section to `position: static` and try adding `top`.
2. Nudge a label with `position: relative`.
3. Observe that a relative element keeps its original layout space.
4. Position a badge absolutely inside a relatively positioned card.
5. Remove the card's `position: relative` and observe the changed containing block.
6. Add a fixed control to a long page and test scrolling.
7. Check that the fixed control does not cover page content.
8. Make a heading sticky with `top: 0`.
9. Remove the sticky offset and observe the behavior.
10. Compare fixed and sticky elements while scrolling.
11. Identify which elements are removed from normal flow.
12. Replace physical offsets with logical inset properties.
13. Test a sticky element inside an ancestor with overflow.
14. Explain why most text should remain in normal flow.
15. Check positioned content at increased browser zoom.
16. Choose the positioning mode for four layout examples and explain why.

## Coding challenges

### Challenge 1 - Photo badge

Create a photo card with a badge placed in its upper corner. Keep the card in normal layout and use it as the badge's positioning context.

### Challenge 2 - Reading marker

Build a long chapter page with a sticky section heading. Make the heading stay readable over content and test what happens inside a scrolling ancestor.

### Challenge 3 - Floating utility control

Create a fixed back-to-top control for a long page. Place it away from important content and check the layout at short viewport heights and increased zoom.

## Quick review

- Static positioning is the default and follows normal flow.
- Relative positioning offsets an element but keeps its original layout space.
- Absolute positioning removes an element from flow and uses a containing block.
- Fixed positioning usually attaches an element to the viewport.
- Sticky positioning needs an offset threshold and remains within its containing area.

| [Previous: Center a Content Panel](072-center-a-content-panel.md) | [Next: Anchor Overlays to a Container](074-anchor-overlays-to-a-container.md) |
| --- | ---: |
## References

- [position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
