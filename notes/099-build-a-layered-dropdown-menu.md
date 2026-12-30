| [Previous: Arrange Navigation Links in a Row](098-arrange-navigation-links-in-a-row.md) | [Next: Style a Dropdown Panel and Items](100-style-a-dropdown-panel-and-items.md) |
| --- | ---: |

# 099 - Build a Layered Dropdown Menu

**Course section:** CSS images and navigation  
**Prerequisites:** Chapter 098 - Arrange Navigation Links in a Row  
**Core idea:** Position a submenu relative to its trigger and use a native disclosure element so the menu can open with a click or keyboard.

---

## Use a disclosure for the trigger

The `details` and `summary` elements provide a built-in open and closed state. The summary works as a disclosure control without JavaScript:

```html
<details class="resource-menu">
    <summary>Resources</summary>
    <ul class="resource-menu__panel">
        <li><a href="guides.html">Guides</a></li>
        <li><a href="examples.html">Examples</a></li>
        <li><a href="downloads.html">Downloads</a></li>
    </ul>
</details>
```

Keep the trigger text descriptive. The browser supplies disclosure behavior, including keyboard activation.

## Anchor the panel to its parent

Make the details element a positioning context and place the opened list underneath it:

```css
.resource-menu {
    position: relative;
    width: max-content;
}

.resource-menu__panel {
    position: absolute;
    z-index: 10;
    inset-block-start: calc(100% + 0.35rem);
    inset-inline-start: 0;
    min-width: 13rem;
    margin: 0;
    padding: 0.4rem;
    list-style: none;
    background-color: #fff;
    border: 1px solid #c5d0d9;
    box-shadow: 0 0.5rem 1rem rgb(15 35 50 / 18%);
}

.resource-menu:not([open]) .resource-menu__panel {
    display: none;
}
```

The panel is positioned relative to the trigger and does not change the surrounding layout when opened.

## Style the summary as a trigger

```css
.resource-menu summary {
    padding: 0.7rem 1rem;
    cursor: pointer;
    list-style: none;
}

.resource-menu summary::-webkit-details-marker {
    display: none;
}

.resource-menu summary:focus-visible {
    outline: 3px solid #a64d12;
    outline-offset: 2px;
}
```

If you remove the built-in marker, provide another clear visual cue that the summary opens a panel, such as a small CSS chevron.

## Keep menu links easy to use

```css
.resource-menu__panel a {
    display: block;
    padding: 0.65rem 0.8rem;
    color: #173d5a;
    text-decoration: none;
}

.resource-menu__panel a:hover,
.resource-menu__panel a:focus-visible {
    background-color: #e7eff5;
}
```

Check the panel near viewport edges. A dropdown that extends beyond the screen may need a different alignment or a responsive layout.

## Practice exercises

1. Build a dropdown using `details` and `summary`.
2. Put a list of destination links inside the details element.
3. Style the summary like a navigation trigger.
4. Add a focus-visible outline to the summary.
5. Position the panel relative to its details parent.
6. Hide the panel while its parent is closed.
7. Give the panel a border, background, and shadow.
8. Make each submenu anchor a full-width block.
9. Open and close the menu with a keyboard.
10. Explain which behavior the browser provides for `details`.
11. Check that the panel does not push nearby content down.
12. Position a panel at the inline end instead of inline start.
13. Check that the panel stays within the viewport near the page edge.
14. Keep the trigger label understandable without its visual marker.
15. Compare a native disclosure menu with a hover-only dropdown.

## Coding challenges

### Challenge 1 - Resource dropdown

Create a resource menu with four destinations. Use native disclosure behavior, clear focus styles, and a panel that overlays content without shifting the navigation bar.

### Challenge 2 - Edge-aware panel

Place a dropdown near the inline end of a navigation bar. Align its panel so it remains visible within the viewport and test a narrow screen.

### Challenge 3 - Keyboard operation

Build a dropdown, then test opening it, focusing each link, and closing it using only the keyboard. Adjust the panel and focus styles as needed.

## Quick review

- `details` and `summary` provide a native disclosure state.
- A positioned parent can anchor an absolutely positioned dropdown panel.
- The panel can overlay content without changing normal layout flow.
- Keep the trigger focus visible and submenu links easy to activate.
- Check panel placement near viewport edges and on narrow screens.

| [Previous: Arrange Navigation Links in a Row](098-arrange-navigation-links-in-a-row.md) | [Next: Style a Dropdown Panel and Items](100-style-a-dropdown-panel-and-items.md) |
| --- | ---: |
## References

- [CSS positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
