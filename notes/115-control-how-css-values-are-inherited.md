| [Previous: Size with Relative CSS Units](114-size-with-relative-css-units.md) | [Next: Understand CSS Specificity](116-understand-css-specificity.md) |
| --- | ---: |

# 115 - Control How CSS Values Are Inherited

**Course section:** CSS sizing and cascade  
**Prerequisites:** Chapter 114 - Size with Relative CSS Units  
**Core idea:** Inheritance lets selected CSS properties flow from parent elements to their children, while other properties need direct rules.

---

## What inheritance does

When a property is inherited, a child uses the computed value from its parent unless another rule sets a value for the child. Text-related properties such as `color` and `font-family` commonly inherit. Box properties such as `margin`, `padding`, and `border` do not normally inherit.

```css
body {
    color: #202938;
    font-family: system-ui, sans-serif;
    line-height: 1.6;
}

button {
    font: inherit;
    color: inherit;
}
```

Controls often have browser defaults. `font: inherit` lets buttons and form fields use the page's typography.

## Inheritance is not the same as the cascade

Inheritance supplies a value when the element has no winning declaration for that property. A matching declaration on the child takes precedence over an inherited value, even if the inherited value came from a more specific rule on an ancestor.

```css
.page {
    color: navy;
}

.warning {
    color: firebrick;
}
```

An element with both classes uses the directly specified `.warning` color. Descendants inherit from the resulting computed color unless they set their own.

## CSS-wide keywords

- `inherit` uses the parent's computed value for a property.
- `initial` uses the property's initial value defined by CSS.
- `unset` acts like `inherit` for inherited properties and like `initial` for non-inherited properties.
- `revert` rolls back the current origin's value in the cascade.
- `revert-layer` rolls back the current cascade layer's value.

```css
.button--quiet {
    border-color: inherit;
}

.widget-reset {
    all: unset;
}
```

Use broad reset keywords carefully. `all: unset` can remove useful default behavior and accessibility cues. Reapply necessary display, focus, and interaction styles.

## Inherit typography consistently

```css
html {
    font-family: system-ui, sans-serif;
    color: #172033;
}

body {
    line-height: 1.55;
}

input,
select,
textarea,
button {
    font: inherit;
}
```

This centralizes typography while keeping component-specific sizes available when needed.

## Custom properties inherit by default

Custom properties declared with `--name` normally inherit through the element tree:

```css
:root {
    --accent: #075985;
}

.action {
    color: var(--accent);
}
```

A descendant can override a custom property to create a local theme:

```css
.notice--warm {
    --accent: #9a3412;
}
```

## Exercises

1. Set a text color on `body` and observe which descendants inherit it.
2. Add a local color rule to one child and compare the result.
3. Check whether `margin` inherits by default.
4. Make form controls inherit the page font.
5. Set a border color to `inherit` and inspect the computed style.
6. Compare `initial` and `unset` on `color`.
7. Add a custom property to `:root`, then override it inside one card.
8. Use `all: unset` on a button and identify the styles you must restore.
9. Inspect inherited and specified values in browser developer tools.
10. Explain why a child's direct declaration wins over an ancestor's inherited value.
11. Test a page with nested theme classes.
12. Preserve visible keyboard focus after resetting component styles.

## Coding challenges

### Challenge 1 - Consistent controls

Create a form whose controls inherit the same font and text color as the page, while keeping labels and focus indicators distinct.

### Challenge 2 - Local theme

Use one inherited custom property to theme default cards and override it for a highlighted card without duplicating every component rule.

### Challenge 3 - Reset repair

Apply a broad reset to a demo component, then restore its necessary semantics in CSS, including layout, pointer feedback, and keyboard focus visibility.

## Quick review

- Only some properties inherit by default.
- A child declaration takes precedence over an inherited value.
- `inherit`, `initial`, and `unset` have distinct behavior.
- Custom properties inherit by default and can be overridden locally.

| [Previous: Size with Relative CSS Units](114-size-with-relative-css-units.md) | [Next: Understand CSS Specificity](116-understand-css-specificity.md) |
| --- | ---: |
## References

- [Inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance)
