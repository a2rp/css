| [Previous: Style Links for Every State](060-style-links-for-every-state.md) | [Next: Shape Readable Lists](062-shape-readable-lists.md) |
| --- | ---: |

# 061 - Build Clear Link Buttons

**Course section:** CSS links and lists  
**Prerequisites:** Chapter 060 - Style Links for Every State  
**Core idea:** Style a link to look like a button when it navigates somewhere, while keeping real buttons for actions that change the current page.

---

## Choose the right element

An anchor moves a person to a destination. A button performs an action such as submitting a form, opening a dialog, or changing a setting. CSS can make either look button-like, but visual styling does not change what the element means:

```html
<a class="action-link" href="pricing.html">View pricing</a>
<button class="action-button" type="button">Open preferences</button>
```

Do not use an anchor with `href="#"` as a substitute for a button. Give links real destinations and give buttons the correct type.

## Create a button-like link

An anchor is inline by default. `inline-flex` lets it keep text-sized width while aligning its contents:

```css
.action-link {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 2.75rem;
    padding: 0.65rem 1rem;
    border: 2px solid #1559a6;
    border-radius: 0.5rem;
    background-color: #1559a6;
    color: #fff;
    font-weight: 700;
    text-decoration: none;
}
```

Use padding to provide a generous pointer target. A minimum height can help make the control comfortable to tap without forcing every label to have the same width.

## Style interaction states

Provide hover feedback for pointer users and a clear focus ring for keyboard users:

```css
.action-link:hover {
    background-color: #103f78;
    border-color: #103f78;
}

.action-link:focus-visible {
    outline: 3px solid #e28b16;
    outline-offset: 3px;
}

.action-link:active {
    transform: translateY(1px);
}
```

Do not make hover the only way to discover what a control does. It will not appear on touch devices, and keyboard users need a focus state.

## Add a secondary appearance

Use a modifier class to create a second visual style while preserving the anchor behavior:

```html
<a class="action-link action-link--quiet" href="details.html">Read details</a>
```

```css
.action-link--quiet {
    background-color: transparent;
    color: #1559a6;
}

.action-link--quiet:hover {
    background-color: #e8f0fb;
    color: #103f78;
}
```

Keep the label specific. "Download the schedule" communicates more than "Continue" when several possible actions are nearby.

## Make a full-width link button

For a single primary action in a narrow panel, use `width: 100%`:

```css
.panel .action-link {
    width: 100%;
}
```

For a row of actions, let flexbox wrap instead of forcing the buttons off the screen:

```css
.actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
}
```

## Practice exercises

1. Create a link to a real page and style it as a button.
2. Create a button that performs an action and give it `type="button"`.
3. Explain why the anchor and button have different jobs.
4. Add padding and a minimum height to a link button.
5. Use `inline-flex` to center a label inside a link button.
6. Add a hover style that changes background and border color.
7. Add a visible `:focus-visible` outline.
8. Add a pressed appearance with `:active`.
9. Create a secondary button appearance with a modifier class.
10. Make one link button fill the width of a card.
11. Create a row of buttons that wraps on a narrow screen.
12. Add an icon and text label with a consistent gap.
13. Test each control with a keyboard.
14. Explain why hover cannot be the only interaction cue.
15. Replace a vague link label with text that names its destination.

## Coding challenges

### Challenge 1 - Resource actions

Create a card with one primary navigation link and one secondary navigation link. Style both as buttons with distinct focus and hover states.

### Challenge 2 - Responsive action row

Build a group of three link buttons. Let the row wrap naturally on narrow screens and keep every target large enough to tap comfortably.

### Challenge 3 - Links and actions

Build a small settings panel with one link to a details page and two buttons for actions. Explain why each element type matches its behavior.

## Quick review

- Use an anchor to navigate and a button to perform an action.
- CSS changes appearance but does not change an element's behavior or meaning.
- Provide clear hover and keyboard focus feedback.
- Padding and minimum height make link buttons easier to use.
- Use descriptive labels and let action groups wrap on small screens.

| [Previous: Style Links for Every State](060-style-links-for-every-state.md) | [Next: Shape Readable Lists](062-shape-readable-lists.md) |
| --- | ---: |
## References

- [CSS buttons](https://developer.mozilla.org/en-US/docs/Web/CSS/:hover)
