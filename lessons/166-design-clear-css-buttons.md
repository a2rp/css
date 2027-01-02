| [Previous: Shape Masks with SVG](165-shape-masks-with-svg.md) | [Next: Design Responsive Button States](167-design-responsive-button-states.md) |
| --- | ---: |

# 166 - Design Clear CSS Buttons

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 165 - Shape Masks with SVG  
**Core idea:** A button's visual style should support its real action, preserve native semantics, and keep hover, focus, active, and disabled states clear.

---

## Choose the right element

Use a `<button>` to perform an action and an `<a>` to navigate to a destination. Do not make a generic `div` behave like a button if a native button fits.

```html
<button class="button button--primary" type="button">Save draft</button>
<a class="button button--quiet" href="/stories/">Browse stories</a>
```

## Build a reusable base style

```css
.button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    min-height: 2.75rem;
    padding: 0.65rem 1rem;
    border: 1px solid transparent;
    border-radius: 0.65rem;
    font: inherit;
    font-weight: 650;
    line-height: 1.2;
    text-decoration: none;
    cursor: pointer;
}

.button--primary {
    color: #fff;
    background: #155e75;
}

.button--quiet {
    color: #155e75;
    background: #ecfeff;
    border-color: #a5d9df;
}
```

## Preserve focus and disabled states

```css
.button:focus-visible {
    outline: 3px solid #1d4ed8;
    outline-offset: 3px;
}

.button:disabled {
    opacity: 0.55;
    cursor: not-allowed;
}
```

The `disabled` attribute works on buttons and form controls, not ordinary links. A disabled button should still be understandable and should not rely on opacity alone to communicate its state.

## Use tokens for variants

```css
.button {
    --button-bg: #155e75;
    --button-fg: #fff;
    color: var(--button-fg);
    background: var(--button-bg);
}

.button--danger {
    --button-bg: #9f2424;
}
```

## Exercises

1. Create a native action button and a navigation link styled as buttons.
2. Add an inline icon with a text label.
3. Set a minimum height and comfortable padding.
4. Add a visible focus outline.
5. Style a disabled button using the `disabled` attribute.
6. Compare primary and quiet button variants.
7. Check contrast in all variants.
8. Make the button wrap safely with a long translated label.
9. Use custom properties to define a color variant.
10. Test keyboard activation with Enter and Space.
11. Avoid using a link without a destination as a button.
12. Check that an icon-only control has an accessible name.

## Coding challenges

### Challenge 1 - Action set

Create primary, secondary, and destructive action buttons. Use distinct labels and states without relying only on color.

### Challenge 2 - Link and button pair

Build one button that saves a draft and one link that navigates to a draft list. Style them consistently while preserving their different behavior.

### Challenge 3 - Button audit

Review a page's controls. Replace non-semantic clickable elements with native controls and add visible focus styling.

## Quick review

- Use buttons for actions and links for navigation.
- Native elements provide keyboard and interaction behavior.
- Style focus, disabled, and variant states clearly.
- Keep labels readable and controls easy to operate.

| [Previous: Shape Masks with SVG](165-shape-masks-with-svg.md) | [Next: Design Responsive Button States](167-design-responsive-button-states.md) |
| --- | ---: |
## References

- [button element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button)
