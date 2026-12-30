| [Previous: Add Space Inside Elements with Padding](030-add-space-inside-elements-with-padding.md) | [Next: Set Element Width and Height](032-set-element-width-and-height.md) |
| --- | ---: |

# 031 - Include Padding in the Declared Box Size

**Course section:** CSS box model  
**Prerequisites:** Chapter 030 - Add Space Inside Elements with Padding  
**Core idea:** `box-sizing` controls whether declared width and height describe the content alone or include padding and border.

---

## The default content-box model

With `box-sizing: content-box`, a declared width applies to the content area. Padding and border are added outside it:

```css
.content-box {
    box-sizing: content-box;
    width: 240px;
    padding: 20px;
    border: 4px solid #42634f;
}
```

The rendered outer width is `240 + 20 + 20 + 4 + 4`, or 288px. Margins are outside that border and add further space around the box.

## Use border-box sizing

With `box-sizing: border-box`, declared width and height include content, padding, and border:

```css
.border-box {
    box-sizing: border-box;
    width: 240px;
    padding: 20px;
    border: 4px solid #42634f;
}
```

The outer width stays 240px. The browser reduces the content area to make room for padding and border inside the declared width.

## A common sizing baseline

Many projects use this reset so component widths are easier to predict:

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```

Including pseudo-elements makes their box sizing consistent with ordinary elements. The property is not inherited, so setting it on every element is a common pattern.

## Width and height under each model

The same principle applies to declared height. Under content-box, vertical padding and borders add to the specified height. Under border-box, they fit inside it. If content needs more space than a fixed border-box height allows, it may overflow, so avoid fixed heights for text-heavy components unless overflow is handled intentionally.

## Practice exercises

1. Calculate the outer width of a 200px content-box with 10px padding and 2px borders.
2. Calculate the outer width of a 200px border-box with the same padding and borders.
3. Explain what part of the element `content-box` measures.
4. Explain what parts are included in `border-box`.
5. Add `box-sizing: border-box` to one card.
6. Apply the universal box-sizing reset to an HTML page.
7. Include `::before` and `::after` in the reset.
8. Explain why box-sizing is not automatically inherited by children.
9. Compare two cards with identical width but different box-sizing values.
10. Calculate the content width inside a 300px border-box with 20px padding and 5px borders.
11. Explain how margin affects the space outside the declared box.
12. Identify why a fixed-height box clips or overflows its text.
13. Change a content-box control to border-box and compare its outer dimensions.
14. Write a reset rule that uses the universal selector and pseudo-elements.
15. Set the same declared width for two cards and make their border-box outer widths match.
16. Explain why adding padding can cause a content-box row to overflow.
17. Use developer tools to inspect the content, padding, border, and margin sizes.
18. Replace a fixed height with padding and natural content sizing.
19. Create a simple width calculation using actual values from your own component.
20. Decide which sizing model makes a percentage-width input easier to fit inside its parent.

## Coding challenges

### Challenge 1 - Width calculator

Create two boxes with the same declared width, padding, and border. Use one content-box and one border-box. Display the calculated and measured outer widths.

### Challenge 2 - Responsive card row

Build three cards in a row with consistent border-box sizing. Add padding and borders without making the row exceed its container.

### Challenge 3 - Form control alignment

Create an input and button with the same declared height and border-box sizing. Align their outer edges and keep their content readable.

### Challenge 4 - Fixed height investigation

Put short and long text in a fixed-height border-box card. Observe overflow and revise the design so text remains available without clipping.

### Challenge 5 - Sizing reset review

Apply the universal box-sizing reset to a small page. Inspect a normal element and a pseudo-element and confirm their sizing behavior.

## Quick review

- `content-box` applies declared width and height to content only.
- `border-box` includes content, padding, and border in declared dimensions.
- Margins remain outside the border box in both models.
- A universal box-sizing reset makes layout calculations easier to predict.
- Fixed heights can overflow when content grows.

| [Previous: Add Space Inside Elements with Padding](030-add-space-inside-elements-with-padding.md) | [Next: Set Element Width and Height](032-set-element-width-and-height.md) |
| --- | ---: |
## References

- [box-sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing)
