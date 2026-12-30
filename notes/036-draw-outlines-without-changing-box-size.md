| [Previous: Build a Responsive Collection of Cards](035-build-a-responsive-collection-of-cards.md) | [Next: Set the Thickness of an Outline](037-set-the-thickness-of-an-outline.md) |
| --- | ---: |

# 036 - Draw Outlines Without Changing Box Size

**Course section:** CSS outlines  
**Prerequisites:** Chapters 022 to 025 - Borders and individual sides  
**Core idea:** An outline draws outside an element's border without taking up layout space.

---

## Border and outline

A border is part of the box model and can have different styles on each side. An outline is drawn outside the border and does not change the element's measured size or move neighboring content.

```css
.selected-card {
    border: 1px solid #9aa79f;
    outline: 3px solid #245c9a;
}
```

The outline may overlap nearby content because it does not reserve space. Use it where the surrounding layout has enough room.

## Outline style

An outline needs a style to be visible. Common values include `solid`, `dashed`, `dotted`, and `double`:

```css
.focus-target:focus-visible {
    outline-style: solid;
}
```

If `outline-style` is `none`, the outline will not be drawn. Avoid removing browser focus outlines unless you replace them with a clear, visible keyboard focus design.

## Focus outlines

Keyboard users need to know which control is currently focused. A visible outline is one clear way to provide that feedback:

```css
a:focus-visible,
button:focus-visible,
input:focus-visible {
    outline: 3px solid #1b65a8;
    outline-offset: 3px;
}
```

Test focus styles by moving through the page with the keyboard. Check that the outline is visible against both the component and the surrounding surface.

## Outlines are not borders

Outlines do not have four independent side properties in the same way borders do. They also do not participate in the normal box sizing. If you need a line that affects a specific edge or reserves layout space, use a border instead.

## Practice exercises

1. Add an outline around a card and inspect whether its layout size changes.
2. Explain one difference between border and outline.
3. Set a solid outline on a focused button.
4. Create dotted and dashed outline examples.
5. Remove an outline and add a visible replacement for `:focus-visible`.
6. Test a link's focus state using only the keyboard.
7. Explain why an outline may overlap nearby content.
8. Compare the measured box size before and after adding a border.
9. Compare it again after adding an outline.
10. Set an outline style without setting a color and observe the default behavior.
11. Make an outline visible on a dark background.
12. Make an outline visible on a light background.
13. Explain why outlines are useful for keyboard focus.
14. Choose a border for a card edge and an outline for focus.
15. Correct a rule that sets outline width and color but no visible style.
16. Add an outline to an invalid field without changing its dimensions.
17. Compare outline overlap with a border's space usage.
18. Check whether a nearby container clips an outline.
19. Add keyboard focus styling to all links and buttons in a small page.
20. Explain why `outline: none` without a replacement creates an accessibility problem.

## Coding challenges

### Challenge 1 - Keyboard path

Create a page with links, buttons, and inputs. Use the keyboard to reach each control and ensure the focused element has a visible outline.

### Challenge 2 - Focus without movement

Create a row of buttons and add a focus outline. Confirm that focusing a button does not push neighboring buttons out of place.

### Challenge 3 - Dark and light surfaces

Use a focus outline that remains distinguishable around controls on both a light card and a dark panel.

### Challenge 4 - Compare edge tools

Build one sample with a border and one with an outline. Observe box size, neighboring layout, and overlap behavior.

### Challenge 5 - Repair hidden focus

Start with a page that removes outlines. Add an intentional `:focus-visible` style and test keyboard navigation from top to bottom.

## Quick review

- An outline is drawn outside the border and does not take up layout space.
- Outlines may overlap nearby content.
- A visible outline style is needed for an outline to appear.
- Keep clear focus indicators for keyboard users.

| [Previous: Build a Responsive Collection of Cards](035-build-a-responsive-collection-of-cards.md) | [Next: Set the Thickness of an Outline](037-set-the-thickness-of-an-outline.md) |
| --- | ---: |
## References

- [outline](https://developer.mozilla.org/en-US/docs/Web/CSS/outline)
