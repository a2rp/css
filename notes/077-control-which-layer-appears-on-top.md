| [Previous: Adjust Element Position with Offsets](076-adjust-element-position-with-offsets.md) | [Next: Handle Content That Overflows a Box](078-handle-content-that-overflows-a-box.md) |
| --- | ---: |

# 077 - Control Which Layer Appears on Top

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 076 - Adjust Element Position with Offsets  
**Core idea:** Use `z-index` to order overlapping elements, and understand that stacking contexts keep groups of layers separate.

---

## Create overlapping elements

Positioned elements can overlap. When their painting order needs to be explicit, `z-index` assigns an integer layer value:

```css
.card-badge {
    position: absolute;
    inset-block-start: 0.5rem;
    inset-inline-end: 0.5rem;
    z-index: 2;
}
```

In a comparable stacking context, a higher `z-index` appears in front of a lower one. The default `auto` leaves the element in the ordinary stacking order.

## Build a simple layer order

Use a small, documented scale instead of a collection of arbitrary huge values:

```css
:root {
    --layer-base: 0;
    --layer-card-badge: 1;
    --layer-sticky-nav: 10;
    --layer-dialog: 100;
}

.card-badge {
    position: absolute;
    z-index: var(--layer-card-badge);
}
```

The numbers only describe ordering within the relevant stacking context. A large value does not guarantee an element will appear over every other page element.

## Understand stacking contexts

A stacking context is an isolated group of layers. A child cannot escape its parent's context just by receiving a very high `z-index`. Common ways to create a stacking context include positioned elements with a non-auto `z-index`, fixed or sticky positioning, and properties such as `opacity` below `1` or `transform`.

```css
.card {
    position: relative;
    z-index: 1;
    transform: translateZ(0);
}

.card__tooltip {
    position: absolute;
    z-index: 9999;
}
```

The tooltip is still limited by the card's stacking context. If another sibling context is above the card, the tooltip cannot jump over it with a larger number.

## Keep related layers together

Use `isolation: isolate` to create a local stacking context for a component when its internal layers should remain grouped:

```css
.profile-card {
    position: relative;
    isolation: isolate;
}
```

Build a clear ordering within the component, then choose how the entire component sits relative to its siblings.

## Practice exercises

1. Overlap two positioned boxes.
2. Give one box a larger `z-index` and observe which appears on top.
3. Change `z-index` to `auto` and compare the result.
4. Create a small set of layer custom properties.
5. Place a badge above its card image.
6. Add a transform to a parent and inspect stacking behavior.
7. Give a child a very large `z-index` and observe the parent context limit.
8. Add `opacity: 0.9` to a parent and inspect its stacking context.
9. Compare a sticky header with a nearby positioned element.
10. Use `isolation: isolate` on a card component.
11. Explain why a huge `z-index` is not a universal fix.
12. Create two sibling stacking contexts and change their order.
13. Check whether a tooltip is clipped by overflow separately from stacking order.
14. Organize layer values for a badge, sticky navigation, and dialog.
15. Debug a layer issue by inspecting ancestors before changing numbers.

## Coding challenges

### Challenge 1 - Card badge and tooltip

Create a card with a badge and tooltip. Set a deliberate layer order and test whether the tooltip is limited by the card's stacking context.

### Challenge 2 - Layer system

Define custom properties for base content, sticky navigation, popover, and dialog layers. Use them in a small page and explain each ordering decision.

### Challenge 3 - Stacking bug report

Build two overlapping sections where a child has a large `z-index` but remains behind another section. Find the ancestor stacking context and correct the order at the right level.

## Quick review

- `z-index` controls order within a stacking context.
- A higher number does not escape its ancestor's stacking context.
- Positioning, transforms, opacity, and other properties can create stacking contexts.
- Use a small layer scale with meaningful names.
- Check overflow clipping separately from stacking order.

| [Previous: Adjust Element Position with Offsets](076-adjust-element-position-with-offsets.md) | [Next: Handle Content That Overflows a Box](078-handle-content-that-overflows-a-box.md) |
| --- | ---: |
## References

- [z-index](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index)
