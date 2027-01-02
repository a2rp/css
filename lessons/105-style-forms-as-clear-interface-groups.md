| [Previous: Match Attribute Values with CSS](104-match-attribute-values-with-css.md) | [Next: Style Text Fields and Input Types](106-style-text-fields-and-input-types.md) |
| --- | ---: |

# 105 - Style Forms as Clear Interface Groups

**Course section:** CSS selectors and forms  
**Prerequisites:** Chapter 104 - Match Attribute Values with CSS  
**Core idea:** Use CSS to create consistent form spacing and visual groups while keeping labels, fieldsets, and controls clear and usable.

---

## Start with labeled controls

Every field needs a visible label. Connect the label to its control with matching `for` and `id` values:

```html
<form class="contact-form">
    <div class="form-field">
        <label for="visitor-name">Your name</label>
        <input id="visitor-name" name="visitorName" autocomplete="name">
    </div>

    <div class="form-field">
        <label for="visitor-email">Email address</label>
        <input id="visitor-email" name="email" type="email" autocomplete="email">
    </div>

    <button type="submit">Send message</button>
</form>
```

CSS improves the visual layout, but it does not replace the label or the native behavior of a form control.

## Set a readable form width and spacing

```css
.contact-form {
    display: grid;
    gap: 1.25rem;
    width: min(100%, 38rem);
    margin-inline: auto;
}

.form-field {
    display: grid;
    gap: 0.4rem;
}
```

Grid gives each field a consistent label-to-control gap. The form can shrink on small screens and stops growing beyond its maximum width.

## Group related choices

Use `fieldset` and `legend` when several controls belong to one question:

```html
<fieldset class="choice-group">
    <legend>How should we contact you?</legend>
    <label><input type="radio" name="contactMethod" value="email"> Email</label>
    <label><input type="radio" name="contactMethod" value="phone"> Phone</label>
</fieldset>
```

```css
.choice-group {
    display: grid;
    gap: 0.75rem;
    padding: 1rem;
    border: 1px solid #b9c6d1;
    border-radius: 0.5rem;
}
```

The legend provides a group label. Do not use a visual heading alone when a control group needs an accessible name.

## Distinguish required and optional fields

Use visible text to explain field requirements. An attribute selector can add a visual cue, but the cue should not replace instructions:

```css
.contact-form [required] {
    border-inline-start: 0.2rem solid #a64d12;
}
```

For a form with optional fields, say so in the label or nearby text instead of assuming that every person will infer a symbol's meaning.

## Practice exercises

1. Build a form with labels connected by `for` and `id`.
2. Use a grid or flex layout to space form fields.
3. Limit the form width and center it.
4. Add consistent spacing between labels and controls.
5. Group related radio buttons in a fieldset.
6. Add a meaningful legend to the fieldset.
7. Add helper text next to a field and associate it with `aria-describedby`.
8. Use an attribute selector to style required controls.
9. Add visible text explaining the required-field indicator.
10. Check the layout at a narrow viewport.
11. Add a submit button and set its type explicitly.
12. Compare a grouped choice with separate ungrouped controls.
13. Test whether every label activates its control.
14. Explain why CSS cannot replace form semantics.
15. Create a clear separation between contact details and preferences.

## Coding challenges

### Challenge 1 - Contact form layout

Create a contact form with name, email, topic, message, and submit controls. Use visible labels, a centered maximum width, and consistent field spacing.

### Challenge 2 - Preference group

Build radio and checkbox groups with fieldsets and legends. Style the groups distinctly and test labels with pointer and keyboard input.

### Challenge 3 - Required and optional states

Create a form with both required and optional fields. Add readable text explaining each state, then use CSS to reinforce the distinction without relying on color alone.

## Quick review

- Connect visible labels to their form controls.
- Use consistent layout and spacing for fields.
- Group related choices with fieldset and legend.
- Use CSS to reinforce, not replace, semantic labels and instructions.
- Keep form widths and spacing comfortable on small screens.

| [Previous: Match Attribute Values with CSS](104-match-attribute-values-with-css.md) | [Next: Style Text Fields and Input Types](106-style-text-fields-and-input-types.md) |
| --- | ---: |
## References

- [Styling web forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Styling_web_forms)
