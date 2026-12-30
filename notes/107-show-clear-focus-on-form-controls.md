| [Previous: Style Text Fields and Input Types](106-style-text-fields-and-input-types.md) | [Next: Style Form Elements Consistently](108-style-form-elements-consistently.md) |
| --- | ---: |

# 107 - Show Clear Focus on Form Controls

**Course section:** CSS selectors and forms  
**Prerequisites:** Chapter 106 - Style Text Fields and Input Types  
**Core idea:** Make the currently focused control easy to locate with a visible outline and use `:focus-within` to highlight its containing field group.

---

## Style a focused control

`:focus-visible` selects a focused element when the browser determines a visible focus cue is appropriate:

```css
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
button:focus-visible {
    outline: 3px solid #1559a6;
    outline-offset: 2px;
}
```

The outline sits outside the border and does not change the control's layout size. Keep enough space around controls so the outline is not clipped.

## Change the border and background

The outline can be paired with border or background changes, but avoid relying on color alone:

```css
.form-field input:focus-visible {
    border-color: #1559a6;
    background-color: #f3f8fc;
}
```

The visible outline remains the focus cue. Do not set `outline: none` unless you replace it with an equally clear indicator.

## Highlight the whole field group

`:focus-within` matches a container when one of its descendants receives focus:

```css
.form-field:focus-within {
    padding-inline-start: 0.75rem;
    border-inline-start: 0.25rem solid #1559a6;
}
```

This can help identify a field group that includes a label, input, and hint. Avoid layout changes that move neighboring fields when focus enters.

## Keep focus visible in grouped controls

Use focus selectors with a fieldset or a control group:

```css
.choice-group:focus-within {
    border-color: #1559a6;
    box-shadow: 0 0 0 2px #c8def2;
}
```

Do not use `:focus-within` to imply that a group is selected or valid. It only indicates that focus is somewhere inside the group.

## Test keyboard and pointer input

Tab through each field and button, then interact with a pointer. Confirm that the focus cue remains visible when navigating by keyboard and does not obscure other content.

## Practice exercises

1. Add a visible focus-visible outline to text fields.
2. Add focus styling to select, textarea, and button controls.
3. Compare `outline` and `border` changes when a control receives focus.
4. Add `outline-offset` and adjust the spacing.
5. Use `:focus-within` to highlight a field group.
6. Use `:focus-within` on a fieldset with radio controls.
7. Explain what `:focus-within` indicates and what it does not indicate.
8. Remove an outline and identify whether another focus cue replaced it.
9. Test the form using only Tab, Shift+Tab, and Space or Enter.
10. Check whether focus outlines are clipped by a container.
11. Avoid shifting neighboring controls when a group receives focus.
12. Compare keyboard focus with pointer focus in a browser.
13. Add a focus state that uses border shape or thickness in addition to color.
14. Check focus visibility at increased browser zoom.
15. Identify every interactive element that needs a clear focus style.

## Coding challenges

### Challenge 1 - Keyboard-ready contact form

Create a contact form with text, select, and textarea controls. Add clear focus-visible styles and test every field with a keyboard.

### Challenge 2 - Focused choice group

Create a radio group with a fieldset and legend. Use `:focus-within` to highlight the group while preserving an individual focus indicator on the active radio control.

### Challenge 3 - Focus audit

Build a form with at least six interactive controls. Navigate through them by keyboard, record any missing or clipped focus indicator, and correct the CSS.

## Quick review

- `:focus-visible` styles keyboard-visible focus.
- An outline is a clear focus cue that does not take layout space.
- `:focus-within` highlights a parent containing the focused control.
- Do not confuse focus with selection or validation state.
- Test all controls with a keyboard and at increased zoom.

| [Previous: Style Text Fields and Input Types](106-style-text-fields-and-input-types.md) | [Next: Style Form Elements Consistently](108-style-form-elements-consistently.md) |
| --- | ---: |
## References

- [:focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible)
