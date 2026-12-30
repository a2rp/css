| [Previous: Set the Thickness of an Outline](037-set-the-thickness-of-an-outline.md) | [Next: Combine Outline Settings with Shorthand](039-combine-outline-settings-with-shorthand.md) |
| --- | ---: |

# 038 - Choose a Color for an Outline

**Course section:** CSS outlines  
**Prerequisites:** Chapters 036 and 037 - Outline basics and width  
**Core idea:** `outline-color` sets the outline's color without affecting the size or color of the element's border.

---

## Set an outline color

Use any valid CSS color value:

```css
.action:focus-visible {
    outline-style: solid;
    outline-width: 3px;
    outline-color: #1b65a8;
}
```

This sets the outline independently of the element's text, background, and border colors. The outline also needs a visible style and width.

## Use color formats

```css
.hex-outline { outline-color: #28624d; }
.rgb-outline { outline-color: rgb(35 95 160); }
.hsl-outline { outline-color: hsl(205, 68%, 42%); }
.named-outline { outline-color: darkslateblue; }
```

Pick a color that contrasts with both the focused element and the surface around it. A focus indicator should remain visible in every state where it appears.

## Reuse the current text color

`currentColor` uses the element's computed `color` value:

```css
.outlined-label {
    color: #28624d;
    outline: 2px solid currentColor;
}
```

This is useful when the outline should follow a text or component color. If the text color is too close to the surrounding surface, the outline may also lack contrast.

## Focus color is functional

For keyboard focus, choose color for visibility rather than decoration alone. Test it on light and dark surfaces and check that it does not rely on a subtle hue difference. Keep a strong outline and enough offset where the outline would otherwise blend into a border.

## Practice exercises

1. Set a blue outline color on a focused button.
2. Write the same color as hex and RGB.
3. Use HSL for a focus outline.
4. Explain the purpose of `currentColor`.
5. Change an element's text color and observe its currentColor outline.
6. Create a focus ring visible on a pale surface.
7. Test the same focus color against a dark card.
8. Explain why outline color does not change border color.
9. Correct a rule that sets color but leaves outline style as none.
10. Choose an outline color that contrasts with both a button and its surrounding page.
11. Create a custom property for a shared focus color.
12. Add the focus color to links, buttons, and fields.
13. Compare an outline color using a named value and a numeric value.
14. Use `currentColor` on a label with a known text color.
15. Explain why a subtle color difference may not be enough for keyboard focus.
16. Inspect focus styling in a dark theme and a light theme.
17. Add an outline color and width without changing the element's layout size.
18. Make a selected component's focus ring distinguishable from its border.
19. Check a color choice in a grayscale view and describe its visibility.
20. Document the role of your focus color token in a small stylesheet.

## Coding challenges

### Challenge 1 - Dual-surface focus ring

Create buttons on both light and dark panels. Choose outline colors that remain visible around each button when reached by keyboard.

### Challenge 2 - Theme-aware focus color

Define a focus color custom property for a light theme and another for a dark theme. Use it consistently for `:focus-visible` outlines.

### Challenge 3 - CurrentColor demonstration

Create three labels with different text colors and set their outline color to `currentColor`. Check whether each outline is visible against its background.

### Challenge 4 - Focus color audit

Add focus styling to every interactive element on a sample page. Test keyboard navigation and adjust any outline that blends into the control or surface.

### Challenge 5 - Accessible state comparison

Show default, hover, and focused states for a button. Make focus visible through an outline and ensure the state is distinguishable without relying only on color.

## Quick review

- `outline-color` changes the outline without changing the border.
- Use valid CSS colors such as hex, RGB, HSL, names, or `currentColor`.
- An outline needs visible width and style as well as color.
- Focus colors should be tested against both the component and surrounding surface.

| [Previous: Set the Thickness of an Outline](037-set-the-thickness-of-an-outline.md) | [Next: Combine Outline Settings with Shorthand](039-combine-outline-settings-with-shorthand.md) |
| --- | ---: |
## References

- [outline-color](https://developer.mozilla.org/en-US/docs/Web/CSS/outline-color)
