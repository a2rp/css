| [Previous: Separate Columns with Rules](172-separate-columns-with-rules.md) | [Next: Reuse Values with CSS Custom Properties](174-reuse-values-with-css-custom-properties.md) |
| --- | ---: |

# 173 - Resize and Outline Interface Elements

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 172 - Separate Columns with Rules  
**Core idea:** The resize property lets users adjust certain overflow areas, while outline draws an external line without changing an element's box dimensions.

## Let users resize a text area

~~~css
.notes-field {
    width: min(100%, 36rem);
    min-height: 8rem;
    overflow: auto;
    resize: vertical;
}
~~~

The resize property is meaningful on elements with overflow other than visible. Common values include none, both, horizontal, and vertical. The initial behavior is browser-controlled. Keep resizing available when users may need more space to edit content.

## Draw a focus outline

~~~css
.text-link:focus-visible {
    outline: 3px solid #135f88;
    outline-offset: 4px;
}
~~~

An outline does not occupy space or alter the box model like a border. The offset separates it from the edge. Do not remove focus outlines unless a clear replacement is provided.

## Distinguish border from outline

A border is part of an element's box and can affect its size unless box-sizing is accounted for. An outline is drawn outside the border edge and does not affect layout. Outlines are useful for focus indicators and decorative emphasis, but can be clipped by an ancestor with overflow hidden.

~~~css
.card {
    border: 1px solid #b7c5ce;
}

.card:focus-within {
    outline: 3px solid #29749a;
    outline-offset: 3px;
}
~~~

## Exercises

1. Add vertical resizing to a text area.
2. Compare horizontal and both-direction resizing.
3. Verify that the text area has overflow behavior that supports resizing.
4. Add a focus-visible outline to a link.
5. Compare border and outline with the browser inspector.
6. Change outline-offset.
7. Check whether an ancestor clips the outline.
8. Keep keyboard focus visible in a form.
9. Choose whether a text area should be resizable.
10. Observe how resizing affects adjacent content.
11. Avoid using an outline as the only normal border.
12. Test with keyboard navigation.

## Coding challenges

### Challenge 1 - Flexible note editor

Create a note field that users can resize vertically. Set a useful minimum height and make it fit its container.

### Challenge 2 - Focus audit

Add focus-visible outlines to links, buttons, and form controls. Make sure none disappear behind clipped containers.

### Challenge 3 - Border and outline lab

Make two identical boxes, using a border on one and an outline on the other. Compare their measurements and nearby layout.

## Quick review

- Resize is useful for user-adjustable overflow areas.
- Outline does not change an element's layout size.
- Preserve clear keyboard focus indicators.
- Check for clipping and make resize behavior intentional.

| [Previous: Separate Columns with Rules](172-separate-columns-with-rules.md) | [Next: Reuse Values with CSS Custom Properties](174-reuse-values-with-css-custom-properties.md) |
| --- | ---: |
## References

- [resize](https://developer.mozilla.org/en-US/docs/Web/CSS/resize)
