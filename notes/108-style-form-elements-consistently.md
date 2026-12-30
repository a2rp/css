| [Previous: Show Clear Focus on Form Controls](107-show-clear-focus-on-form-controls.md) | [Next: Build a Complete Inquiry Form](109-build-a-complete-inquiry-form.md) |
| --- | ---: |

# 108 - Style Form Elements Consistently

**Course section:** CSS selectors and forms  
**Prerequisites:** Chapter 107 - Show Clear Focus on Form Controls  
**Core idea:** Create a shared visual language for labels, text controls, choice controls, file pickers, and buttons while preserving their different behaviors.

---

## Share typography and color

Form controls do not always inherit text styles from the page. Set them intentionally:

```css
button,
input,
select,
textarea {
    color: inherit;
    font: inherit;
}
```

Set consistent control borders and radius for text-like fields, while keeping choice controls separate:

```css
input:not([type="checkbox"]):not([type="radio"]),
select,
textarea {
    border: 1px solid #9cabb8;
    border-radius: 0.45rem;
}
```

## Style checkboxes and radio buttons

`accent-color` changes the accent used by supported native controls:

```css
input[type="checkbox"],
input[type="radio"] {
    accent-color: #17664e;
}
```

Keep the native control visible and connected to its label. Test contrast and selected states in the target browser.

## Style selects and textareas

```css
select,
textarea {
    box-sizing: border-box;
    width: 100%;
    padding: 0.7rem;
}

textarea {
    min-height: 9rem;
    resize: vertical;
}
```

Avoid removing a select's native indicator unless you recreate a clear control cue and test its behavior across browsers.

## Style submit and action buttons

```css
.form-actions button {
    min-height: 2.75rem;
    padding: 0.65rem 1rem;
    border: 0;
    border-radius: 0.45rem;
    background-color: #175b49;
    color: #fff;
    font-weight: 700;
    cursor: pointer;
}

.form-actions button:hover {
    background-color: #104737;
}
```

Include a focus-visible state and a distinct disabled state. Do not make an inactive or disabled button visually identical to an available action.

## Add a file picker cue

The `::file-selector-button` pseudo-element styles the button part of a file input:

```css
input[type="file"]::file-selector-button {
    margin-inline-end: 0.75rem;
    padding: 0.5rem 0.75rem;
    border: 1px solid #9cabb8;
    border-radius: 0.35rem;
    background-color: #edf2f6;
    font: inherit;
}
```

The file input still needs a visible label and clear information about accepted files when restrictions matter.

## Practice exercises

1. Make form controls inherit the page font.
2. Create a shared border and radius for text-like inputs.
3. Keep checkboxes and radio buttons out of the full-width rule.
4. Apply an accent color to both choice control types.
5. Give select and textarea a consistent width and padding.
6. Let a textarea resize vertically.
7. Style a submit button with a distinct background and text color.
8. Add hover, focus-visible, and disabled button states.
9. Style a file selector button.
10. Add a label to a file input and a note about accepted types.
11. Check native select controls after styling them.
12. Test the form in a narrow viewport.
13. Explain why styling should not erase a control's native affordance.
14. Add consistent spacing between grouped fields.
15. Review every control for a visible label and focus state.

## Coding challenges

### Challenge 1 - Styled preference form

Build a form with text input, select, checkbox, radio buttons, textarea, and submit button. Use a shared palette while preserving type-specific sizing.

### Challenge 2 - File submission panel

Create a file upload section with a visible label, accepted file types, a styled file selector button, and a clear submit action.

### Challenge 3 - Control state board

Show enabled, disabled, focused, checked, and invalid control states. Use labels and text so each state is understandable without relying on color alone.

## Quick review

- Form controls can share typography and color while keeping type-specific sizing.
- `accent-color` styles native checkbox and radio accents.
- Preserve native control indicators and behaviors.
- Buttons need clear hover, focus, and disabled states.
- File inputs need a visible label and clear file requirements.

| [Previous: Show Clear Focus on Form Controls](107-show-clear-focus-on-form-controls.md) | [Next: Build a Complete Inquiry Form](109-build-a-complete-inquiry-form.md) |
| --- | ---: |
## References

- [Styling forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Styling_web_forms)
