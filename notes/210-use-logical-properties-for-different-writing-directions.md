| [Previous: Adapt Components with Container Queries](209-adapt-components-with-container-queries.md) | [Next: Organize Styles with Cascade Layers](211-organize-styles-with-cascade-layers.md) |
| --- | ---: |

# 210 - Use Logical Properties for Different Writing Directions

**Course section:** Modern CSS and reusable layouts  
**Prerequisites:** Chapter 209 - Adapt Components with Container Queries  
**Core idea:** Logical properties describe layout relative to text flow, so spacing and sizing can adapt to left-to-right, right-to-left, and vertical writing modes.

## Replace physical directions with logical ones

Physical properties name fixed directions such as left, right, top, and bottom. Logical properties use inline and block directions.

~~~css
.card {
    margin-block: 1rem;
    padding-inline: 1.25rem;
    border-inline-start: 0.25rem solid #276b86;
}
~~~

In a common horizontal writing mode, inline runs left to right and block runs top to bottom. In right-to-left text, inline direction reverses. In vertical writing, the inline direction may run vertically.

## Map common physical and logical properties

- margin-left and margin-right map to margin-inline-start and margin-inline-end.
- padding-top and padding-bottom map to padding-block-start and padding-block-end.
- width and height can map to inline-size and block-size.
- top, right, bottom, and left can map to block and inline inset properties.
- text-align: start and text-align: end follow the inline direction.

~~~css
.panel {
    inline-size: min(100%, 42rem);
    min-block-size: 12rem;
    padding-block: 1.5rem;
    padding-inline: 2rem;
    inset-inline-start: 0;
}
~~~

Logical shorthands such as margin-inline and padding-block set both sides of that logical axis. The exact physical side depends on writing-mode and direction.

## Set direction in HTML

~~~html
<article class="notice" dir="rtl" lang="ar">
    <h2>عنوان تجريبي</h2>
    <p>Place suitable right-to-left text here.</p>
</article>
~~~

Set language and direction in the document markup when the content requires them. CSS can style the flow, but it should not be used to fake the reading direction.

## Understand writing modes

~~~css
.vertical-label {
    writing-mode: vertical-rl;
    text-orientation: mixed;
}
~~~

Writing modes change the block and inline axes. Use them for content that is actually intended to read vertically, not as a trick for rotating ordinary page labels.

## Exercises

1. Replace left and right padding with padding-inline.
2. Replace top and bottom margin with margin-block.
3. Use inline-size and block-size for a component.
4. Set border-inline-start for a directional accent.
5. Align text to start and end.
6. Compare a left-to-right and right-to-left example.
7. Set dir in HTML for directional content.
8. Try vertical-rl and identify the logical axes.
9. Compare inset-inline-start with left.
10. Check border radius behavior when direction changes.
11. Keep images and icons from implying the wrong direction.
12. Explain why logical properties help localization.

## Coding challenges

### Challenge 1 - Direction-aware card

Build a card with padding and a leading accent border. Switch its direction with the dir attribute and keep the accent at the inline start.

### Challenge 2 - Localized toolbar

Create a toolbar that uses start and end alignment. Test it with both left-to-right and right-to-left content.

### Challenge 3 - Vertical label

Create a narrow vertical label using writing-mode. Ensure the surrounding layout still uses logical sizing and spacing.

## Quick review

- Logical properties follow inline and block flow.
- Physical properties always refer to fixed directions.
- Use markup direction and language for directional text.
- Logical properties make layouts easier to localize.

| [Previous: Adapt Components with Container Queries](209-adapt-components-with-container-queries.md) | [Next: Organize Styles with Cascade Layers](211-organize-styles-with-cascade-layers.md) |
| --- | ---: |
## References

- [CSS logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values)
