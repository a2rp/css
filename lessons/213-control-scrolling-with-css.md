| [Previous: Nest Related CSS Rules](212-nest-related-css-rules.md) | [Next: Prepare Pages for Printing](214-prepare-pages-for-printing.md) |
| --- | ---: |

# 213 - Control Scrolling with CSS

**Course section:** Modern CSS and reusable layouts  
**Prerequisites:** Chapter 212 - Nest Related CSS Rules  
**Core idea:** CSS scrolling properties can add snap positions, control scroll chaining, and make anchor destinations easier to reach.

## Create a scroll-snap gallery

~~~css
.gallery {
    display: flex;
    gap: 1rem;
    overflow-x: auto;
    padding: 1rem;
    scroll-snap-type: x mandatory;
}

.gallery > article {
    flex: 0 0 min(82vw, 22rem);
    scroll-snap-align: start;
}
~~~

The container defines the snap axis and strictness. Each child defines the position that should align when scrolling settles. Use mandatory snapping only when every position remains reachable and the motion feels controlled. Proximity snapping is less strict.

## Keep anchor targets clear of sticky navigation

~~~css
html {
    scroll-behavior: smooth;
}

section[id] {
    scroll-margin-top: 5rem;
}
~~~

scroll-margin can keep a target from resting directly beneath a sticky header. Smooth scrolling is a preference, so disable it for users who request reduced motion.

~~~css
@media (prefers-reduced-motion: reduce) {
    html {
        scroll-behavior: auto;
    }
}
~~~

## Control scroll chaining

~~~css
.dialog-content {
    overflow: auto;
    overscroll-behavior: contain;
}
~~~

When a scroll area reaches its boundary, scroll chaining can pass the gesture to an ancestor. overscroll-behavior controls that behavior. Use containment only where it improves the interaction, since preventing scroll chaining can surprise users.

## Exercises

1. Create a horizontally scrollable card gallery.
2. Add scroll-snap-type to its container.
3. Set scroll-snap-align on each card.
4. Compare mandatory and proximity snapping.
5. Add scroll-margin to a section target.
6. Test anchor links beneath a sticky header.
7. Respect reduced-motion preference.
8. Add overscroll-behavior to a nested scroll area.
9. Test touch, trackpad, and keyboard scrolling.
10. Ensure every gallery item remains reachable.
11. Avoid trapping users in a nested scroller.
12. Check focus visibility while scrolling.

## Coding challenges

### Challenge 1 - Route carousel

Build a horizontally scrolling route card collection with snap points. Keep cards reachable with touch and keyboard.

### Challenge 2 - Section navigation

Create a sticky header with links to page sections. Use scroll-margin so the headings remain visible after navigation.

### Challenge 3 - Nested reading panel

Create a scrollable details panel and decide whether scroll chaining should continue to the page. Test both behaviors and explain the choice.

## Quick review

- Scroll snap aligns content at defined positions after scrolling.
- scroll-margin helps position anchor targets.
- Smooth scrolling should respect reduced-motion preference.
- Use overscroll-behavior carefully in nested scroll regions.

| [Previous: Nest Related CSS Rules](212-nest-related-css-rules.md) | [Next: Prepare Pages for Printing](214-prepare-pages-for-printing.md) |
| --- | ---: |
## References

- [CSS overflow and scrolling](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)
