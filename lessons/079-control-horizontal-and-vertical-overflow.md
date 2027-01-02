| [Previous: Handle Content That Overflows a Box](078-handle-content-that-overflows-a-box.md) | [Next: Wrap Text Around Elements with Float](080-wrap-text-around-elements-with-float.md) |
| --- | ---: |

# 079 - Control Horizontal and Vertical Overflow

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 078 - Handle Content That Overflows a Box  
**Core idea:** Control horizontal and vertical overflow independently when a box needs a specific scrolling direction.

---

## Scroll a wide code sample horizontally

Code lines often need to stay on one line so their indentation remains meaningful. Put the code in a horizontally scrollable container:

```css
.code-frame {
    max-width: 100%;
    overflow-x: auto;
    border: 1px solid #c5d0d9;
}

.code-frame pre {
    width: max-content;
    min-width: 100%;
    margin: 0;
    padding: 1rem;
}
```

The `pre` element preserves whitespace. `width: max-content` lets a long line keep its natural width so the wrapper can scroll horizontally.

## Scroll a tall panel vertically

Set a maximum height and make only the content area scroll vertically:

```css
.activity-list {
    max-height: 20rem;
    overflow-y: auto;
}
```

The panel grows until it reaches the maximum height, then its content can be scrolled. Keep important headings outside the scrolling area when they need to remain visible.

## Control both axes together

`overflow` is shorthand for horizontal and vertical overflow behavior:

```css
.scroll-panel {
    max-width: 100%;
    max-height: 24rem;
    overflow: auto;
}
```

For separate behavior, use `overflow-x` and `overflow-y` explicitly:

```css
.media-strip {
    overflow-x: auto;
    overflow-y: hidden;
    white-space: nowrap;
}
```

Check that a constrained axis does not cut off focus rings, labels, or interactive controls.

## Keep scroll gestures inside a region

At the edge of a nested scroller, browsers may pass a scroll gesture to an ancestor. `overscroll-behavior` can control this chaining:

```css
.chat-history {
    max-height: 22rem;
    overflow-y: auto;
    overscroll-behavior-y: contain;
}
```

Use containment only when it improves the interaction. Preventing scroll chaining can surprise a reader who expects the whole page to continue scrolling.

## Practice exercises

1. Create a long code line and keep it on one line inside a wrapper.
2. Add horizontal scrolling to the code wrapper.
3. Create a tall activity list with vertical scrolling.
4. Compare `overflow: auto` with separate axis properties.
5. Make a horizontal media strip that does not wrap.
6. Add a maximum width to every scroll wrapper.
7. Explain which axis is scrollable in each example.
8. Test scroll interaction with a mouse, touch, and keyboard.
9. Check that focus outlines are not clipped by the wrapper.
10. Add `overscroll-behavior-y: contain` to a nested chat history.
11. Remove overscroll containment and compare the page scroll at the panel edge.
12. Keep a panel heading outside its vertically scrolling content.
13. Create a panel with both horizontal and vertical overflow.
14. Find which axis causes an accidental scrollbar in a sample layout.
15. Choose whether a gallery, log, or code sample needs horizontal or vertical scrolling.

## Coding challenges

### Challenge 1 - Code viewer

Build a code viewer with a long unwrapped line. Keep it inside the page width and add a horizontal scrollbar only when needed.

### Challenge 2 - Activity feed

Create a fixed-height activity feed that scrolls vertically. Keep its title visible and test keyboard access to the content.

### Challenge 3 - Nested reading panel

Build a page with a nested scroll panel. Decide whether scroll chaining should continue into the page and use `overscroll-behavior` only if it improves the expected interaction.

## Quick review

- `overflow-x` controls horizontal overflow and `overflow-y` controls vertical overflow.
- Use a horizontally scrollable wrapper for long unwrapped code.
- Use a maximum height with vertical auto overflow for long lists.
- Test focus visibility and keyboard access inside scroll regions.
- `overscroll-behavior` can control scroll chaining at the edge of a nested area.

| [Previous: Handle Content That Overflows a Box](078-handle-content-that-overflows-a-box.md) | [Next: Wrap Text Around Elements with Float](080-wrap-text-around-elements-with-float.md) |
| --- | ---: |
## References

- [overflow-x and overflow-y](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)
