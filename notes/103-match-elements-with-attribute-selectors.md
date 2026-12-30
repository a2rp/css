| [Previous: Build an Image Sprite Control](102-build-an-image-sprite-control.md) | [Next: Match Attribute Values with CSS](104-match-attribute-values-with-css.md) |
| --- | ---: |

# 103 - Match Elements with Attribute Selectors

**Course section:** CSS selectors and forms  
**Prerequisites:** Chapter 102 - Build an Image Sprite Control  
**Core idea:** Select elements by whether an HTML attribute exists or whether its value exactly matches a value you specify.

---

## Select an element with an attribute

Square brackets select elements that have a named attribute, regardless of its value:

```css
input[required] {
    border-inline-start: 0.25rem solid #a64d12;
}
```

This can select required inputs without adding a special class to each one.

## Match an exact value

Add an equals sign to match a particular attribute value:

```css
input[type="email"] {
    background-color: #f4f8fb;
}

button[type="submit"] {
    font-weight: 700;
}
```

Quote values that contain spaces or punctuation. Keep the selector scoped to a component when a broad attribute match could affect unrelated elements.

## Match one token in a space-separated value

The `~=` operator matches an exact token in a whitespace-separated attribute value:

```css
[class~="featured"] {
    outline: 2px solid #24724b;
}
```

This matches an element whose class list contains `featured`, even when it has other classes as well. For ordinary styling, a `.featured` class selector is clearer; this operator is useful for other token-list attributes.

## Match a value or language prefix

The `|=` operator matches an exact value or a value followed by a hyphen:

```css
[lang|="en"] {
    font-family: sans-serif;
}
```

This matches values such as `en` and `en-GB`. It does not mean "starts with any characters"; that pattern uses `^=`.

## Combine attribute and element selectors

Attribute selectors can be combined with an element, class, or state selector:

```css
nav a[aria-current="page"] {
    font-weight: 700;
}

input[required]:focus-visible {
    outline: 3px solid #1559a6;
}
```

Use attribute selectors to match markup state, but keep the HTML attributes accurate. A style does not make an element required, disabled, or selected by itself.

## Practice exercises

1. Select all elements with a `required` attribute.
2. Select email inputs with an exact `type` value.
3. Style submit buttons with an exact type match.
4. Select links with a `download` attribute.
5. Match a space-separated token with `~=`.
6. Use `|=` with a language value such as `en-GB`.
7. Explain the difference between attribute presence and exact value matching.
8. Combine an attribute selector with `:focus-visible`.
9. Style a link marked with `aria-current="page"`.
10. Add an attribute that causes a style to match and verify it in dev tools.
11. Remove the attribute and observe the selector stop matching.
12. Explain why CSS does not make a form field required by itself.
13. Compare an attribute selector for `class` with a class selector.
14. Scope an attribute selector to one component.
15. Choose attribute presence or exact matching for five examples.

## Coding challenges

### Challenge 1 - Form field states

Create a form with required text, email, and optional fields. Use attribute selectors to distinguish field types and required fields while retaining visible labels.

### Challenge 2 - Current navigation link

Build a navigation list and use `[aria-current="page"]` to style the current destination. Add focus styling for keyboard navigation.

### Challenge 3 - Language-aware text

Create short content in two language variants. Use the language attribute selector to apply distinct typography and explain which values it matches.

## Quick review

- `[attribute]` matches elements that have an attribute.
- `[attribute="value"]` matches an exact attribute value.
- `~=` matches a token in a whitespace-separated value.
- `|=` matches an exact value or a hyphenated prefix.
- Attribute styling does not replace the behavior of the HTML attribute.

| [Previous: Build an Image Sprite Control](102-build-an-image-sprite-control.md) | [Next: Match Attribute Values with CSS](104-match-attribute-values-with-css.md) |
| --- | ---: |
## References

- [Attribute selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors)
