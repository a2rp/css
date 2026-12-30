| [Previous: Respond to Element States with Pseudo-Classes](088-respond-to-element-states-with-pseudo-classes.md) | [Next: Select Elements by Their Structure](090-select-elements-by-their-structure.md) |
| --- | ---: |

# 089 - Style Interactive States with Pseudo-Classes

**Course section:** CSS selectors and interaction  
**Prerequisites:** Chapter 088 - Respond to Element States with Pseudo-Classes  
**Core idea:** Use interaction pseudo-classes to show hover, focus, pressed, selected, and disabled states without hiding important feedback from keyboard users.

---

## Show pointer hover feedback

The `:hover` pseudo-class matches while a pointing device designates an element:

```css
.action:hover {
    background-color: #174f85;
    color: #fff;
}
```

Hover styles should add feedback, not reveal the only way to use a control. Touch devices may not have a persistent hover state.

## Keep keyboard focus visible

`:focus` matches an element with focus. `:focus-visible` asks the browser to show a focus style when it determines the cue is useful, commonly during keyboard navigation:

```css
.action:focus-visible {
    outline: 3px solid #b75a00;
    outline-offset: 3px;
}
```

Do not remove the browser's focus outline unless you replace it with another equally clear indicator.

## Highlight a parent with `:focus-within`

`:focus-within` matches a container when it or one of its descendants has focus:

```css
.search-box:focus-within {
    border-color: #1559a6;
    box-shadow: 0 0 0 2px #b9d2ed;
}
```

This can make it easier to see which group contains the current keyboard focus.

## Show pressed, checked, and disabled states

Use `:active` while a control is being activated, `:checked` for selected choice controls, and `:disabled` for unavailable form controls:

```css
button:active {
    transform: translateY(1px);
}

input:checked + label {
    font-weight: 700;
}

button:disabled {
    cursor: not-allowed;
    opacity: 0.55;
}
```

Disabled controls should remain recognizable as disabled and should not be the only way to access important information.

## Support hover and focus together

Give the same visible treatment to pointer hover and keyboard focus when they should have the same meaning:

```css
.menu-link:hover,
.menu-link:focus-visible {
    background-color: #e5edf7;
    text-decoration: underline;
}
```

Keep the selectors separate when you want keyboard focus to be more prominent than hover.

## Practice exercises

1. Add a hover style to a link button.
2. Navigate the page with Tab and locate the focus state.
3. Style `:focus-visible` without removing the outline cue.
4. Add `:focus-within` to a search field container.
5. Add a pressed state with `:active`.
6. Style a checkbox label when the input is checked.
7. Style a disabled button and explain why it is unavailable.
8. Make hover and focus styles match for a menu link.
9. Make focus more prominent than hover.
10. Test hover behavior with a touch device emulator.
11. Explain why hover cannot be the only interaction cue.
12. Check the visible focus ring against a dark and light background.
13. Add a selected radio state with `:checked`.
14. Test keyboard focus inside a grouped form control.
15. Create a state style that uses shape or underline in addition to color.

## Coding challenges

### Challenge 1 - Accessible action states

Build three action links and two buttons. Include hover, focus-visible, active, and disabled styles where appropriate, and test the controls with a keyboard.

### Challenge 2 - Focused search group

Create a search input inside a bordered group. Highlight the group with `:focus-within` and retain a clear focus indicator on the input.

### Challenge 3 - Choice selector

Create a set of radio or checkbox choices. Use `:checked` to highlight the selected label and ensure the selected state is understandable without color alone.

## Quick review

- `:hover` provides pointer feedback, while `:focus-visible` provides keyboard focus feedback.
- `:focus-within` can highlight a parent containing the focused control.
- `:active`, `:checked`, and `:disabled` reflect other interaction states.
- Keep keyboard focus visible and do not rely on hover alone.
- Add non-color cues when a state needs to be recognized clearly.

| [Previous: Respond to Element States with Pseudo-Classes](088-respond-to-element-states-with-pseudo-classes.md) | [Next: Select Elements by Their Structure](090-select-elements-by-their-structure.md) |
| --- | ---: |
## References

- [Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
