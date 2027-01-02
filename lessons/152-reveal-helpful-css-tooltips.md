| [Previous: Configure CSS Animation Properties](151-configure-css-animation-properties.md) | [Next: Add Directional Arrows to CSS Tooltips](153-add-directional-arrows-to-css-tooltips.md) |
| --- | ---: |

# 152 - Reveal Helpful CSS Tooltips

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 151 - Configure CSS Animation Properties  
**Core idea:** A tooltip can reveal a short description on hover or keyboard focus, but the information must also be available to touch and assistive technology users.

---

## Markup with an accessible name and description

```html
<button class="help-tip" type="button" aria-describedby="date-help">
    Date format
    <span class="help-tip__bubble" id="date-help" role="tooltip">
        Enter the date as day, month, then year.
    </span>
</button>
```

The tooltip is associated with its trigger using `aria-describedby`. A tooltip is supplementary description, not a replacement for a form label or critical instruction. Touch users need another way to reveal or read the text, so consider visible helper text or a disclosure control instead.

## Position the tooltip

```css
.help-tip {
    position: relative;
}

.help-tip__bubble {
    position: absolute;
    z-index: 10;
    inset-block-end: calc(100% + 0.5rem);
    inset-inline-start: 50%;
    width: max-content;
    max-width: min(18rem, calc(100vw - 2rem));
    padding: 0.65rem 0.8rem;
    border-radius: 0.5rem;
    color: #fff;
    background: #172033;
    opacity: 0;
    visibility: hidden;
    transform: translate(-50%, 0.25rem);
}

.help-tip:hover .help-tip__bubble,
.help-tip:focus-visible .help-tip__bubble {
    opacity: 1;
    visibility: visible;
    transform: translate(-50%, 0);
}
```

If the tooltip can be dismissed or remains open, ensure it can be closed with Escape and does not disappear before a pointer can move onto it. These behaviors may require interaction logic beyond CSS.

## Keep the text readable

```css
.help-tip__bubble {
    line-height: 1.4;
    overflow-wrap: anywhere;
    transition: opacity 120ms ease, transform 120ms ease;
}

@media (prefers-reduced-motion: reduce) {
    .help-tip__bubble { transition: none; }
}
```

Avoid long paragraphs inside tooltips. Use a visible help section or disclosure for longer explanations.

## Exercises

1. Create a button trigger with an associated short tooltip.
2. Reveal it on pointer hover and keyboard focus.
3. Keep the trigger's focus indicator visible.
4. Constrain the tooltip width on a small viewport.
5. Add wrapping for a long unbroken word.
6. Check whether the tooltip is clipped by an ancestor.
7. Test the content with a screen reader.
8. Check a touch-only interaction and provide another way to reveal the text.
9. Remove motion for reduced-motion preference.
10. Keep helper text out of the tooltip if it is essential to completing the form.
11. Test a tooltip near the left and right viewport edges.
12. Ensure pointer movement from trigger to tooltip does not make it disappear.

## Coding challenges

### Challenge 1 - Field help

Add a short supplemental description to a form field. Associate it with the control, reveal a visual tooltip on hover and focus, and keep a touch-accessible description path.

### Challenge 2 - Edge placement

Place help triggers near both edges of a card. Adjust placement so tooltips remain inside the viewport.

### Challenge 3 - Tooltip or disclosure

Design one short hint and one longer explanation. Use a tooltip for the short hint and a disclosure for the longer content.

## Quick review

- A tooltip supplements a control; it does not replace its label.
- Associate the description with the trigger.
- Support keyboard focus and consider touch access.
- Long, essential instructions should remain visible or use a disclosure.

| [Previous: Configure CSS Animation Properties](151-configure-css-animation-properties.md) | [Next: Add Directional Arrows to CSS Tooltips](153-add-directional-arrows-to-css-tooltips.md) |
| --- | ---: |
## References

- [:hover and :focus](https://developer.mozilla.org/en-US/docs/Web/CSS/:hover)
