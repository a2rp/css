| [Previous: Design Responsive Button States](167-design-responsive-button-states.md) | [Next: Navigate Multi-page Results](169-navigate-multi-page-results.md) |
| --- | ---: |

# 168 - Group Related Buttons

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 167 - Design Responsive Button States  
**Core idea:** A group of controls needs both a meaningful semantic relationship and a layout that remains usable when space is limited.

## Group controls with a label

Use fieldset and legend when related controls form part of a form. For a general set of actions, a labeled group can identify their relationship.

~~~html
<fieldset class="view-options">
    <legend>Choose a view</legend>
    <button type="button">List</button>
    <button type="button">Map</button>
    <button type="button">Calendar</button>
</fieldset>

<div class="actions" role="group" aria-label="Article actions">
    <button type="button">Save</button>
    <button type="button">Share</button>
    <button type="button">Print</button>
</div>
~~~

Use role="group" only when a concise accessible label helps explain the group. A toolbar has special keyboard expectations, so do not apply role="toolbar" unless you also implement its keyboard interaction pattern.

## Arrange the group with Flexbox

~~~css
.actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.65rem;
}

.view-options {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.5rem;
}

.view-options legend {
    margin-bottom: 0.75rem;
}
~~~

A gap gives each control space without relying on adjacent sibling margins. Wrapping allows the group to fit a narrow screen.

## Create a joined segmented control

A joined appearance is decorative. Keep each button independently focusable and keep a visible focus outline.

~~~css
.segmented {
    display: inline-flex;
    max-width: 100%;
    border: 1px solid #687783;
    border-radius: 0.6rem;
    overflow: hidden;
}

.segmented button {
    min-height: 2.75rem;
    padding: 0.55rem 0.9rem;
    border: 0;
    border-right: 1px solid #687783;
    background: #fff;
    font: inherit;
}

.segmented button:last-child {
    border-right: 0;
}

.segmented button:focus-visible {
    position: relative;
    z-index: 1;
    outline: 3px solid #1264a3;
    outline-offset: -3px;
}
~~~

If the group cannot fit, allow wrapping or switch to a stacked layout. Do not shrink buttons until their labels become unreadable.

## Exercises

1. Group three related form choices in a fieldset with a legend.
2. Create an action group with an accessible label.
3. Add spacing with gap.
4. Make a group wrap on narrow screens.
5. Style a segmented control without removing focus.
6. Test every control with Tab, Enter, and Space.
7. Decide whether the controls are choices, actions, or navigation links.
8. Use links for destinations and buttons for actions.
9. Check a long label at small widths.
10. Remove role="toolbar" if its keyboard behavior is not implemented.
11. Add disabled state to one relevant button.
12. Verify the group label is useful when read by assistive technology.

## Coding challenges

### Challenge 1 - Media view selector

Build a labeled group for switching between grid and list views. Keep each action native and make the controls wrap neatly.

### Challenge 2 - Article actions

Create Save, Share, and Print buttons in a responsive group. Include hover and focus-visible states.

### Challenge 3 - Segmented settings

Make a compact three-option segmented control. Check that keyboard focus remains easy to see on every segment.

## Quick review

- Choose semantics before styling.
- Label a group when the relationship needs explanation.
- Use gap and wrapping for responsive spacing.
- Preserve each control's native behavior and visible focus.

| [Previous: Design Responsive Button States](167-design-responsive-button-states.md) | [Next: Navigate Multi-page Results](169-navigate-multi-page-results.md) |
| --- | ---: |
## References

- [ARIA toolbar role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/toolbar_role)
