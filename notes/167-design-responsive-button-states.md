| [Previous: Design Clear CSS Buttons](166-design-clear-css-buttons.md) | [Next: Group Related Buttons](168-group-related-buttons.md) |
| --- | ---: |

# 167 - Design Responsive Button States

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 166 - Design Clear CSS Buttons  
**Core idea:** Interactive styles should respond to pointer, keyboard, touch, and motion preferences without making any state the only way to understand or use a control.

## Build a clear state sequence

A control can have resting, hover, focus, pressed, and disabled appearances. Keep enough contrast between them, and do not remove the browser's keyboard focus indication without providing a visible replacement.

~~~css
.action {
    color: #fff;
    background: #174a65;
    border: 2px solid transparent;
    transition: background-color 160ms ease, transform 160ms ease;
}

.action:hover {
    background: #0b344a;
}

.action:focus-visible {
    outline: 3px solid #e6b94d;
    outline-offset: 3px;
}

.action:active {
    transform: translateY(1px);
}

.action:disabled {
    color: #555;
    background: #dedede;
    cursor: not-allowed;
}
~~~

The :active state appears while a control is being activated. The :focus-visible state helps keyboard users see where they are. A disabled button should use the actual disabled attribute.

## Limit hover effects to hover-capable pointers

Touch screens do not have a persistent hover state. A hover-only reveal can leave content unavailable or stuck. Keep essential information visible, and use a hover query only for optional visual feedback.

~~~css
@media (hover: hover) and (pointer: fine) {
    .action:hover {
        box-shadow: 0 0.4rem 1rem rgb(0 0 0 / 18%);
    }
}
~~~

## Respect reduced motion

~~~css
@media (prefers-reduced-motion: reduce) {
    .action {
        scroll-behavior: auto;
        transition-duration: 0.01ms;
    }
}
~~~

Use motion to reinforce an action, not to delay it. Avoid large movement on repeated controls.

## Exercises

1. Add resting, hover, focus-visible, and active styles to a button.
2. Keep a link's destination understandable without hover.
3. Use a hover media feature for a small optional shadow.
4. Verify controls on a touch device or touch emulation.
5. Add a reduced-motion override.
6. Compare a disabled button with an enabled button.
7. Test focus with the keyboard Tab key.
8. Make focus visible against both light and dark surfaces.
9. Ensure transition properties name only the changing properties.
10. Remove an effect that could cause layout shift.
11. Check that color is not the only state cue.
12. Confirm keyboard activation still works.

## Coding challenges

### Challenge 1 - State board

Build three buttons with clear hover, focus-visible, active, and disabled appearances. Keep the text and icon readable in every state.

### Challenge 2 - Touch-friendly control

Make a card action usable by mouse, keyboard, and touch. Show essential text at all times and make hover decoration optional.

### Challenge 3 - Motion preference

Add a short transition to a button, then reduce or remove it when the user prefers reduced motion.

## Quick review

- Include visible keyboard focus.
- Keep essential content available without hover.
- Use media features to tailor optional pointer and motion effects.
- Preserve native interaction and disabled behavior.

| [Previous: Design Clear CSS Buttons](166-design-clear-css-buttons.md) | [Next: Group Related Buttons](168-group-related-buttons.md) |
| --- | ---: |
## References

- [:active pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/:active)
