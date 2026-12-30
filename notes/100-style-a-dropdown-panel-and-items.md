| [Previous: Build a Layered Dropdown Menu](099-build-a-layered-dropdown-menu.md) | [Next: Build a Responsive Image Gallery](101-build-a-responsive-image-gallery.md) |
| --- | ---: |

# 100 - Style a Dropdown Panel and Items

**Course section:** CSS images and navigation  
**Prerequisites:** Chapter 099 - Build a Layered Dropdown Menu  
**Core idea:** Refine dropdown placement, nested panels, focus treatment, and viewport behavior while keeping the disclosure usable without a mouse.

---

## Build a nested disclosure menu

Use nested `details` elements when a submenu needs its own open and closed state:

```html
<nav aria-label="Resource navigation">
    <details class="dropdown">
        <summary>Resources</summary>
        <ul class="dropdown__panel">
            <li><a href="guides.html">Guides</a></li>
            <li>
                <details class="dropdown dropdown--nested">
                    <summary>Examples</summary>
                    <ul class="dropdown__panel">
                        <li><a href="layout.html">Layout</a></li>
                        <li><a href="forms.html">Forms</a></li>
                    </ul>
                </details>
            </li>
        </ul>
    </details>
</nav>
```

Each summary controls only its own details element. Keep nesting shallow so people can understand the menu structure.

## Position a nested panel

Use a separate positioning context for each level. The nested panel opens beside its parent item:

```css
.dropdown,
.dropdown--nested {
    position: relative;
}

.dropdown__panel {
    position: absolute;
    z-index: 20;
    inset-block-start: calc(100% + 0.25rem);
    inset-inline-start: 0;
    min-width: 14rem;
    margin: 0;
    padding: 0.4rem;
    list-style: none;
    background: #fff;
    border: 1px solid #c2ced8;
    box-shadow: 0 0.5rem 1rem rgb(20 40 60 / 20%);
}

.dropdown--nested > .dropdown__panel {
    inset-block-start: 0;
    inset-inline-start: 100%;
}
```

Check nested panels at the edge of the viewport. CSS-only positioning does not automatically flip the panel when there is not enough room.

## Align a panel to the other side

For a dropdown near the inline end of the bar, align its panel to that edge:

```css
.dropdown--end > .dropdown__panel {
    inset-inline-start: auto;
    inset-inline-end: 0;
}
```

Logical inset properties make the alignment adapt to writing direction.

## Add pointer and keyboard feedback

```css
.dropdown summary {
    padding: 0.7rem 0.9rem;
    cursor: pointer;
}

.dropdown summary:hover,
.dropdown summary:focus-visible,
.dropdown a:hover,
.dropdown a:focus-visible {
    background-color: #e5edf4;
}

.dropdown summary:focus-visible,
.dropdown a:focus-visible {
    outline: 2px solid #a64d12;
    outline-offset: 2px;
}
```

The panel should be available by activating its summary, not only by hovering. This supports keyboard and touch users.

## Prevent clipping

An ancestor with `overflow: hidden` or `overflow: clip` can cut off an absolutely positioned panel. Check the ancestors of the dropdown and avoid clipping the panel's area. If the design requires a clipping container, restructure the menu or choose a different interaction pattern.

## Practice exercises

1. Add a nested `details` menu to a dropdown.
2. Give each nested level its own positioned parent.
3. Position a child panel beside its parent item.
4. Align an outer panel to the inline end.
5. Use logical inset properties for both levels.
6. Add hover styling to summaries and links.
7. Add keyboard focus styles to every summary and link.
8. Open the menu with keyboard activation and navigate its items.
9. Explain why the menu must not depend on hover alone.
10. Add an ancestor with overflow hidden and observe clipping.
11. Remove or restructure the clipping ancestor to restore the panel.
12. Test the nested panel near the viewport edge.
13. Keep nested menus to a shallow depth.
14. Give every destination a descriptive link label.
15. Compare nested disclosures with a flat list of links.

## Coding challenges

### Challenge 1 - Learning resources

Create a resource dropdown with one nested category. Use native disclosure controls, clear focus feedback, and separate positioning contexts for each panel.

### Challenge 2 - End-aligned account menu

Build an account menu positioned at the inline end of a navigation bar. Check that the panel stays within the viewport at common widths.

### Challenge 3 - Dropdown clipping audit

Create a dropdown inside a card and test it with overflow clipping on the card. Identify the clipping ancestor and adjust the component structure so every menu item can be reached.

## Quick review

- Nested `details` elements provide independent disclosure controls.
- Each dropdown level needs its own positioning context.
- Logical inset properties help align panels in different writing directions.
- A panel can be clipped by an ancestor's overflow.
- Open the menu by an interaction that works with mouse, keyboard, and touch.

| [Previous: Build a Layered Dropdown Menu](099-build-a-layered-dropdown-menu.md) | [Next: Build a Responsive Image Gallery](101-build-a-responsive-image-gallery.md) |
| --- | ---: |
## References

- [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors)
