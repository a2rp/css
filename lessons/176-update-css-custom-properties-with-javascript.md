| [Previous: Override Custom Properties by Scope](175-override-custom-properties-by-scope.md) | [Next: Adapt Custom Properties at Breakpoints](177-adapt-custom-properties-at-breakpoints.md) |
| --- | ---: |

# 176 - Update CSS Custom Properties with JavaScript

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 175 - Override Custom Properties by Scope  
**Core idea:** JavaScript can set or remove custom properties, while CSS remains responsible for turning those values into presentation.

## Set a custom property

~~~css
.preview {
    --accent: #276b86;
    border-color: var(--accent);
    background: color-mix(in srgb, var(--accent) 12%, white);
}
~~~

~~~js
const preview = document.querySelector(".preview");

preview.style.setProperty("--accent", "#a3452c");
~~~

setProperty changes the inline custom property on that element. Descendants can inherit it. Prefer setting a token on the smallest sensible component rather than changing :root for a one-component control.

## Read a computed value

~~~js
const styles = getComputedStyle(preview);
const accent = styles.getPropertyValue("--accent").trim();

console.log(accent);
~~~

getComputedStyle returns resolved styles. A value can include whitespace, so trim it when comparing or displaying it.

## Remove an override

~~~js
preview.style.removeProperty("--accent");
~~~

After removing the inline declaration, the value may come from a stylesheet rule or an inherited ancestor token.

## Connect a user control safely

~~~html
<label for="accent-color">Preview accent</label>
<input id="accent-color" type="color" value="#276b86">
<div class="preview">Preview content</div>
~~~

~~~js
const colorInput = document.querySelector("#accent-color");
const previewCard = document.querySelector(".preview");

colorInput.addEventListener("input", (event) => {
    previewCard.style.setProperty("--accent", event.currentTarget.value);
});
~~~

Use a control that constrains the input to a valid color. Do not place arbitrary untrusted text into a CSS value.

## Exercises

1. Define a custom property in CSS and update it with setProperty.
2. Set a token on a card instead of the root element.
3. Read the token with getComputedStyle.
4. Trim the value before comparing it.
5. Remove the inline override and inspect the inherited result.
6. Connect a color input to a preview.
7. Use a range input to control a numeric spacing token.
8. Keep a visible label for every form control.
9. Limit values to a known type and range.
10. Test what happens when JavaScript is unavailable.
11. Inspect inline styles in developer tools.
12. Separate application state from visual CSS tokens.

## Coding challenges

### Challenge 1 - Accent picker

Build a labeled color input that updates the accent of one preview card. Keep the default color in CSS.

### Challenge 2 - Spacing dial

Use a range control to adjust a card's padding. Convert the numeric input into a CSS length with an explicit unit.

### Challenge 3 - Reset preview

Add a reset button that removes the inline token and restores the stylesheet default.

## Quick review

- setProperty updates a custom property on an element.
- getComputedStyle reads resolved values.
- removeProperty removes an inline override.
- Constrain user-controlled values and keep CSS presentation in CSS.

| [Previous: Override Custom Properties by Scope](175-override-custom-properties-by-scope.md) | [Next: Adapt Custom Properties at Breakpoints](177-adapt-custom-properties-at-breakpoints.md) |
| --- | ---: |
## References

- [CSSStyleDeclaration.setProperty()](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleDeclaration/setProperty)
