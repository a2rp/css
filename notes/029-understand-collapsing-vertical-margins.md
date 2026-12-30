| [Previous: Create Space Around Elements with Margins](028-create-space-around-elements-with-margins.md) | [Next: Add Space Inside Elements with Padding](030-add-space-inside-elements-with-padding.md) |
| --- | ---: |

# 029 - Understand Collapsing Vertical Margins

**Course section:** CSS box model  
**Prerequisites:** Chapter 028 - Create Space Around Elements with Margins  
**Core idea:** In normal block flow, certain adjoining vertical margins combine into one margin instead of adding together.

---

## Two neighboring margins

When two normal-flow block elements stack vertically, the bottom margin of the first and the top margin of the second may collapse:

```css
.first-block { margin-bottom: 24px; }
.second-block { margin-top: 16px; }
```

The gap is 24px, the larger positive margin, rather than 40px. This rule applies to adjoining vertical margins in normal block flow. Horizontal margins do not collapse.

## Positive and negative margins

When both adjoining margins are positive, the larger one determines the collapsed margin. When both are negative, the more negative value determines it. When one is positive and one negative, their values combine by addition.

```css
.upper { margin-bottom: 20px; }
.lower { margin-top: -6px; }
```

The resulting gap is reduced by the negative margin. Negative margins can be difficult to reason about, so use them only when the overlap or pull is deliberate.

## Parent and child margins

A child's top or bottom margin can collapse through a parent when their edges touch and no border, padding, inline content, clearance, or new block formatting context separates them. This can make it seem as if a child's margin moved the parent.

```css
.panel {
    background-color: #edf2ef;
}

.panel h2 {
    margin-top: 2rem;
}
```

If the panel has no top border or padding, the heading's top margin may collapse through the panel. Add suitable padding or a border when the desired space belongs inside the panel.

## Cases where margins do not collapse

Margins between flex items and grid items do not collapse. Margins of absolutely positioned elements and floats also do not collapse in the usual way. Creating a block formatting context can prevent some parent-child margin collapse. For predictable component spacing, modern layouts often use `gap` in flex and grid containers.

```css
.stack {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}
```

The `gap` creates space between flex or grid items without relying on margin collapse behavior.

## Empty blocks

An empty block can have its top and bottom margins collapse together when there is nothing separating those edges. Adding content, padding, border, or a suitable layout context changes the conditions. Inspect the box model in developer tools when the gap is unexpected.

## Practice exercises

1. Predict the gap when adjacent margins are 20px and 12px.
2. Explain why 20px and 12px do not create a 32px gap in normal block flow.
3. Predict the result of two adjoining negative vertical margins.
4. Calculate the combined result of one positive and one negative adjoining margin.
5. Explain why left and right margins do not collapse in this way.
6. Create two stacked blocks and inspect their actual gap.
7. Add padding to a parent and observe how it affects child margin collapse.
8. Add a border between parent and child edges and compare the result.
9. Create a flex column and use `gap` instead of adjacent vertical margins.
10. Compare a normal block stack with a flex stack using the same margins.
11. Explain how a child top margin can appear outside its parent.
12. Identify one condition that prevents parent-child margin collapse.
13. Predict whether margins between grid items collapse.
14. Use browser developer tools to inspect a collapsed margin.
15. Replace an unclear margin stack with a parent `gap` value.
16. Describe how negative margins can reduce a positive gap.
17. Test an empty block with top and bottom margins.
18. Add content to the empty block and observe any layout change.
19. Explain why a collapsed margin is not the same as padding.
20. Draw a simple box diagram showing the margins that collapse between two blocks.

## Coding challenges

### Challenge 1 - Margin gap lab

Create pairs of stacked blocks with positive margins, negative margins, and mixed signs. Label the computed visible gap for each pair.

### Challenge 2 - Parent-child spacing

Build a panel with a heading whose top margin collapses through the parent. Fix the intended internal spacing using padding or another clear layout choice.

### Challenge 3 - Flex gap cleanup

Create a vertical list using margins between items. Convert it to a flex column with `gap` and compare how the first and last items align with the container.

### Challenge 4 - Debug unexpected space

Make a page where vertical margins do not produce the sum you expected. Inspect it, explain the collapse, and rewrite the spacing to make the intent clear.

### Challenge 5 - Layout comparison

Create a set of cards once in normal block flow and once in grid or flex layout. Compare how the spacing behaves and document the chosen approach.

## Quick review

- Some adjoining vertical margins in normal block flow collapse instead of adding.
- Two positive margins collapse to the larger value; negative cases follow different rules.
- Parent-child margins can collapse when no separator or formatting context intervenes.
- Margins between flex and grid items do not collapse; `gap` can express their spacing clearly.

| [Previous: Create Space Around Elements with Margins](028-create-space-around-elements-with-margins.md) | [Next: Add Space Inside Elements with Padding](030-add-space-inside-elements-with-padding.md) |
| --- | ---: |
## References

- [Mastering margin collapsing](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model/Mastering_margin_collapsing)
