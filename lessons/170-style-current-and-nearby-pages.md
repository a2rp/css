| [Previous: Navigate Multi-page Results](169-navigate-multi-page-results.md) | [Next: Flow Content into Multiple Columns](171-flow-content-into-multiple-columns.md) |
| --- | ---: |

# 170 - Style Current and Nearby Pages

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 169 - Navigate Multi-page Results  
**Core idea:** Pagination styles can highlight the active destination, but every page link should still be recognizable and operable without relying on color alone.

## Create a clear active state

~~~css
.page-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem;
}

.page-links a {
    display: inline-flex;
    min-width: 2.75rem;
    min-height: 2.75rem;
    align-items: center;
    justify-content: center;
    padding: 0.5rem 0.75rem;
    border: 1px solid #b9c4ca;
    border-radius: 999px;
    color: #174a65;
    font-weight: 650;
    text-decoration: none;
}

.page-links a[aria-current="page"] {
    color: #fff;
    background: #174a65;
    border-color: #174a65;
    box-shadow: 0 0 0 2px #fff inset;
}

.page-links a:hover {
    background: #e6f0f4;
}

.page-links a:focus-visible {
    outline: 3px solid #c04d21;
    outline-offset: 3px;
}
~~~

The aria-current attribute is the semantic state. The border, shape, weight, or text can reinforce that state in addition to color.

## Support compact layouts

~~~css
.page-links .wide-label {
    padding-inline: 1rem;
}

@media (max-width: 30rem) {
    .page-links {
        gap: 0.25rem;
    }

    .page-links a {
        min-width: 2.5rem;
        padding-inline: 0.5rem;
    }
}
~~~

On small screens, keep Previous and Next accessible. A compact design can show fewer nearby page numbers, but should not hide the current location.

## Exercises

1. Style the current page with more than a color change.
2. Add a hover style that remains distinct from the current state.
3. Add a clear focus-visible outline.
4. Compare square, pill, and underline page-link styles.
5. Make the controls wrap at a narrow width.
6. Preserve a useful target size.
7. Keep Previous and Next labels understandable.
8. Test the active style in grayscale.
9. Use aria-current on only the current page.
10. Check contrast for borders and text.
11. Ensure a long label does not overflow.
12. Keep visual order consistent with link order.

## Coding challenges

### Challenge 1 - Three style variants

Create three pagination styles: underline, bordered, and pill. Keep the same semantic markup and keyboard access.

### Challenge 2 - Responsive page range

Show a broad page range on desktop and a shorter range on a phone. Keep the current page visible at both sizes.

### Challenge 3 - State contrast review

Create a current, hovered, focused, and resting link. Make every state distinguishable in color and shape.

## Quick review

- Style the semantic current state with aria-current.
- Use shape, weight, or border as a visual cue too.
- Preserve focus and sufficient target size.
- Keep the current location visible on narrow screens.

| [Previous: Navigate Multi-page Results](169-navigate-multi-page-results.md) | [Next: Flow Content into Multiple Columns](171-flow-content-into-multiple-columns.md) |
| --- | ---: |
## References

- [aria-current attribute](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-current)
