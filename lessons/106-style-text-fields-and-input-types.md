| [Previous: Style Forms as Clear Interface Groups](105-style-forms-as-clear-interface-groups.md) | [Next: Show Clear Focus on Form Controls](107-show-clear-focus-on-form-controls.md) |
| --- | ---: |

# 106 - Style Text Fields and Input Types

**Course section:** CSS selectors and forms  
**Prerequisites:** Chapter 105 - Style Forms as Clear Interface Groups  
**Core idea:** Apply consistent sizing and typography to text fields while preserving useful differences between text, choice, and action controls.

---

## Style text-like controls together

Attribute selectors can group text, email, password, search, and telephone inputs:

```css
input:is([type="text"], [type="email"], [type="password"], [type="search"], [type="tel"]),
textarea,
select {
    box-sizing: border-box;
    width: 100%;
    padding: 0.7rem 0.8rem;
    border: 1px solid #9eacb8;
    border-radius: 0.4rem;
    font: inherit;
}
```

The `:is()` pseudo-class makes the selector list shorter. It does not change the types or native behavior of the controls.

## Keep special controls at their natural size

Do not apply full-width text field rules to every `input`. Checkboxes, radio buttons, range controls, and submit controls need different sizing:

```css
input[type="checkbox"],
input[type="radio"] {
    width: 1.1rem;
    height: 1.1rem;
    accent-color: #17664e;
}
```

Scope shared styles to the control types they are designed for.

## Set a useful textarea size

Give a textarea enough initial height and allow vertical resizing when appropriate:

```css
textarea {
    min-height: 8rem;
    resize: vertical;
}
```

Use the HTML `rows` attribute to provide a meaningful default size as well. Avoid restricting resizing when a person may need more room to write.

## Preserve native affordances

Date, time, file, color, and range inputs can have browser-specific controls. Style the surrounding control carefully and test it in target browsers:

```css
input[type="file"]::file-selector-button {
    margin-inline-end: 0.75rem;
    padding: 0.5rem 0.75rem;
}
```

Avoid removing native appearance unless you also recreate the affordances and interaction states people expect.

## Make placeholder text secondary

Placeholder text should remain a short example or hint, while a visible label names the field:

```css
input::placeholder,
textarea::placeholder {
    color: #5a6b7b;
    opacity: 1;
}
```

Test placeholder contrast and ensure it does not look like entered text.

## Practice exercises

1. Style text, email, search, and telephone fields together.
2. Set `box-sizing: border-box` on controls.
3. Use `font: inherit` for consistent typography.
4. Add full-width padding to a select menu.
5. Give a textarea a minimum height and vertical resizing.
6. Keep checkbox and radio controls out of the full-width field rule.
7. Add `accent-color` to selected controls.
8. Style a file picker button with `::file-selector-button`.
9. Add a visible label to an input that has a placeholder.
10. Adjust placeholder contrast and compare it with typed text.
11. Check date and time inputs in a browser.
12. Explain why input type-specific styles are safer than styling every input alike.
13. Add a `select` and `textarea` to a consistent form layout.
14. Test controls at a narrow viewport and browser zoom.
15. Preserve native behavior for a range or date control.

## Coding challenges

### Challenge 1 - Account form fields

Build a sign-in form with email and password controls. Style both consistently, retain visible labels, and ensure the fields fit their container.

### Challenge 2 - Feedback form

Create text, select, checkbox, radio, file, and textarea controls. Apply appropriate styles to each type without forcing them all to the same size.

### Challenge 3 - Input type style sheet

Write a grouped control rule for text-like inputs and separate rules for choice controls and file selection. Test every control in the browser.

## Quick review

- Group only controls that should share dimensions and appearance.
- Text fields can use full width, padding, border-box sizing, and inherited fonts.
- Checkboxes and radio buttons need their own sizing rules.
- Preserve useful native controls and test browser-specific inputs.
- Placeholder text is a hint and does not replace a visible label.

| [Previous: Style Forms as Clear Interface Groups](105-style-forms-as-clear-interface-groups.md) | [Next: Show Clear Focus on Form Controls](107-show-clear-focus-on-form-controls.md) |
| --- | ---: |
## References

- [Input element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input)
