| [Previous: Select Related Elements with Combinators](087-select-related-elements-with-combinators.md) | [Next: Style Interactive States with Pseudo-Classes](089-style-interactive-states-with-pseudo-classes.md) |
| --- | ---: |

# 088 - Respond to Element States with Pseudo-Classes

**Course section:** CSS selectors and interaction  
**Prerequisites:** Chapter 087 - Select Related Elements with Combinators  
**Core idea:** Use pseudo-classes to select elements based on a state, position, or relationship without adding a class for every state.

---

## Add a pseudo-class to a selector

A pseudo-class begins with one colon and selects an element when a condition is true:

```css
button:hover {
    background-color: #174f85;
}
```

The selector still targets a real button. `:hover` describes its current interaction state.

## Select link states

Links can have different styles before and after a visit, while they are hovered, while they have focus, and while they are activated:

```css
a:link { color: #1559a6; }
a:visited { color: #70428f; }
a:hover { text-decoration-thickness: 0.16em; }
a:focus-visible { outline: 3px solid #b75a00; }
a:active { color: #9a3424; }
```

Keep link and focus states visible. A hover style does not help a keyboard or touch user by itself.

## Select based on document state

Some pseudo-classes depend on the page or element's current state:

```css
:target {
    scroll-margin-top: 5rem;
    outline: 2px solid #6a4c93;
}

input:checked + label {
    font-weight: 700;
}
```

`:target` matches the element identified by the URL fragment. `:checked` matches a selected checkbox, radio button, or option.

## Select valid and disabled controls

Form pseudo-classes can style a control according to its attributes and validation state:

```css
input:required {
    border-inline-start: 0.25rem solid #b75a00;
}

input:disabled {
    opacity: 0.6;
}

input:valid {
    border-color: #24724b;
}
```

Use more specific feedback when it helps the person understand what to do. Color alone should not be the only validation message.

## Combine pseudo-classes with other selectors

Pseudo-classes can appear after a class, element, or relationship selector:

```css
.menu a:hover,
.menu a:focus-visible {
    background-color: #e7eef5;
}

.card:nth-child(odd) {
    background-color: #f3f6f8;
}
```

Later chapters focus on interactive and structural pseudo-classes in more detail.

## Practice exercises

1. Add `:hover` to a button selector.
2. Add `:focus-visible` to a navigation link.
3. Style unvisited and visited links differently.
4. Create an active style for a button.
5. Navigate to an element with a URL fragment and style `:target`.
6. Style a label when its adjacent checkbox is checked.
7. Style a required input.
8. Style a disabled control without making its state unclear.
9. Add a visible text message for an invalid form control.
10. Combine a class selector and a pseudo-class.
11. Explain how a pseudo-class differs from a class attribute.
12. Explain how a pseudo-class differs from a pseudo-element.
13. Test hover and focus separately using a mouse and keyboard.
14. Use `:nth-child()` to style alternating cards.
15. Find a state that can be selected with a pseudo-class instead of JavaScript-added styling.

## Coding challenges

### Challenge 1 - Link state palette

Create a small set of links with distinct default, visited, hover, focus, and active styles. Preserve an obvious keyboard focus indicator.

### Challenge 2 - Form state preview

Build a form with required, disabled, checked, valid, and invalid controls. Style each state and include text instructions where color is not enough.

### Challenge 3 - Page target marker

Create a contents list that links to sections in the same page. Style the current `:target` section so it is easy to locate.

## Quick review

- A pseudo-class begins with `:` and selects an element in a particular state or relationship.
- Pseudo-classes do not require adding a special class to the HTML.
- Link, form, and target states can be styled directly.
- Preserve keyboard focus and explain form feedback in text.
- A pseudo-element targets a part or generated child, which is a different selector feature.

| [Previous: Select Related Elements with Combinators](087-select-related-elements-with-combinators.md) | [Next: Style Interactive States with Pseudo-Classes](089-style-interactive-states-with-pseudo-classes.md) |
| --- | ---: |
## References

- [Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
