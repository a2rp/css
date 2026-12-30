| [Previous: Respond to Device and Viewport Conditions](181-respond-to-device-and-viewport-conditions.md) | [Next: Arrange Content with Flexbox](183-arrange-content-with-flexbox.md) |
| --- | ---: |

# 182 - Build Layout Variations with Media Queries

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 181 - Respond to Device and Viewport Conditions  
**Core idea:** Media queries let a layout add columns, spacing, or navigation affordances when the available space can support them.

## Start with the narrow layout

~~~css
.story-layout {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 1.5rem;
}

.story-layout__aside {
    border-top: 1px solid #9cabb3;
    padding-top: 1rem;
}
~~~

Begin with a simple layout that works in a narrow viewport. It should not depend on a media query to make its content usable.

## Add space when it is available

~~~css
@media (min-width: 50rem) {
    .story-layout {
        grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr);
        gap: 2.5rem;
    }

    .story-layout__aside {
        border-top: 0;
        border-left: 1px solid #9cabb3;
        padding: 0 0 0 1.5rem;
    }
}
~~~

The minmax(0, 1fr) pattern prevents long content from forcing a track wider than its share. Test around the breakpoint and at intermediate widths.

## Add another layout step only if needed

A wider viewport may support a larger title or additional navigation spacing. Do not add breakpoints just to target named phones or tablets. Zoom, side panels, translated text, and resized windows can all change effective space.

## Exercises

1. Create a single-column base layout.
2. Add a sidebar at a content-driven breakpoint.
3. Test just below and just above the breakpoint.
4. Set a minimum width for the sidebar.
5. Use minmax(0, 1fr) for flexible content.
6. Check long headings and URLs.
7. Keep the source order meaningful.
8. Try a narrower browser window on a large monitor.
9. Add a second breakpoint only for a clear need.
10. Verify zoom does not cause overlap.
11. Use a max-width for the overall content.
12. Explain how the layout behaves when no query matches.

## Coding challenges

### Challenge 1 - Article with sidebar

Build an article with related links below the article on a phone and in a side column on a wider screen.

### Challenge 2 - Card gallery

Show one column on small screens, two on medium widths, and three only when cards retain a useful minimum width.

### Challenge 3 - Breakpoint audit

Inspect a page at several widths, then remove any breakpoint that does not solve a real content problem.

## Quick review

- Start with a usable base layout.
- Add layout changes when available space supports them.
- Test widths around each breakpoint.
- Preserve meaningful source order and prevent overflow.

| [Previous: Respond to Device and Viewport Conditions](181-respond-to-device-and-viewport-conditions.md) | [Next: Arrange Content with Flexbox](183-arrange-content-with-flexbox.md) |
| --- | ---: |
## References

- [@media](https://developer.mozilla.org/en-US/docs/Web/CSS/@media)
