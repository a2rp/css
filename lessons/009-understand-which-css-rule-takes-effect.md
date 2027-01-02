| [Previous: Add a Style Directly to an Element](008-add-a-style-directly-to-an-element.md) | [Next: Leave Clear Notes in CSS with Comments](010-leave-clear-notes-in-css-with-comments.md) |
| --- | ---: |

# 009 - Understand Which CSS Rule Takes Effect

**Course section:** Applying CSS  
**Prerequisites:** Chapters 006 to 008 - External, internal, and inline CSS  
**Core idea:** When several CSS declarations apply to the same element and property, the cascade uses origin, importance, specificity, and source order to determine the result.

---

## Why the cascade matters

A page can load more than one stylesheet, and multiple selectors can match the same element. Each declaration competes only with other declarations for the same property on that element. Declarations for different properties can all apply together.

```css
p {
    color: #263746;
    line-height: 1.6;
}

.summary {
    color: #17624c;
}
```

For `<p class="summary">A short introduction.</p>`, both rules match. The color from the class rule wins because a class selector is more specific than an element selector. The paragraph still gets `line-height` from the first rule because the second rule does not set it.

## Specificity in beginner terms

For ordinary author CSS, a useful beginner comparison is:

1. An id selector is more specific than a class selector.
2. A class selector is more specific than an element selector.
3. A universal selector adds no specificity.

This is a guide to compare simple selectors, not a reason to make selectors complicated. Prefer a clear reusable class over stacking ids and element names.

```css
p { color: #333333; }
.notice { color: #805000; }
#urgent-notice { color: #9a2020; }
```

For an element `<p class="notice" id="urgent-notice">`, the id rule supplies the color. The other matching rules may still supply properties the id rule does not mention.

## Source order breaks a tie

If selectors have equal specificity and both set the same property, the later declaration in source order wins:

```css
.badge { background-color: #e5edf3; }
.badge { background-color: #dcefe5; }
```

The second background color takes effect. If the declarations are in separate files, source order is the order in which the stylesheets are linked, assuming equal origin and importance and specificity.

```html
<link rel="stylesheet" href="base.css">
<link rel="stylesheet" href="page.css">
```

Rules in `page.css` appear later in the cascade than equal-specificity rules from `base.css`.

## Inline declarations and important declarations

An inline declaration usually beats ordinary stylesheet declarations for the same property. `!important` changes the normal priority and should be used sparingly because it can make later overrides difficult.

```css
.notice { color: #805000 !important; }
```

Avoid using `!important` as the first fix. Inspect which selector matches, then simplify or adjust the rule structure. Browser user styles and transitions have additional priority behavior that is beyond this beginner comparison.

## Inheritance is different from a conflict

Some properties, such as `color` and `font-family`, commonly inherit from a parent. A child can still set its own value. Layout properties such as `margin` are not inherited by default.

```css
body { color: #303030; font-family: Arial, sans-serif; }
.caption { color: #58636d; }
```

Most text gets the body color unless a more local rule sets another color. The caption rule provides a local value.

## A simple debugging routine

- Confirm the element and property you are inspecting.
- List each rule that matches that element and sets that property.
- Compare importance and specificity.
- If they tie, check which declaration comes later.
- Remove unnecessary overrides after finding the cause.

The browser's developer tools can show matched rules and crossed-out declarations. This makes cascade problems much easier to understand than guessing.

## Practice exercises

1. For a paragraph matched by `p` and `.lead`, say which color wins when both set color.
2. Add `line-height` only to `p` and explain why it still applies to a `.lead` paragraph.
3. Compare `#menu`, `.menu`, and `nav` by specificity.
4. Determine the winning background from two equal `.card` rules.
5. Reorder two equal-specificity rules and predict the visual change.
6. Explain why a universal selector does not usually beat an element selector on specificity.
7. Given `body { color: black; }`, explain why a child paragraph can inherit its color.
8. Explain why the same paragraph does not inherit the parent's margin.
9. Add a class rule that overrides a broad `p` rule for one highlighted paragraph.
10. Identify which declaration supplies each property when rules set different properties.
11. Explain how linking `page.css` after `base.css` can affect equal-specificity rules.
12. Diagnose a color conflict involving an inline style and a class.
13. Explain why adding `!important` to every rule is a poor maintenance strategy.
14. Use developer tools to identify the winning rule for one element.
15. Rewrite an id-based visual rule as a reusable class where appropriate.
16. Given three matching rules, list them from lower to higher specificity.
17. Fix a conflict by removing a duplicate declaration instead of adding another override.
18. Identify which declaration wins when one selector has a class and another has an id.
19. Explain why a later rule does not always win if it has lower specificity.
20. Create a short cascade example and annotate the winning declaration for two properties.

## Coding challenges

### Challenge 1 - Cascade lab

Create one paragraph that matches an element selector, two classes, and an id. Set the same color in each rule, inspect the result, then remove the id rule and compare.

### Challenge 2 - File order experiment

Create `base.css` and `page.css`, link them in that order, and use equal-specificity selectors to set one property. Reverse the link order and record the change.

### Challenge 3 - Inheritance check

Set a font and color on a parent section. Add a child paragraph with a local color and another without one. Compare inherited text properties with a non-inherited margin.

### Challenge 4 - Remove override clutter

Create a stylesheet with at least five conflicting declarations for a card color. Use developer tools to trace the winner, then simplify the CSS while preserving the desired appearance.

### Challenge 5 - Explain a screenshot

Build a button styled by a base element rule, a class rule, and a later equal-specificity modifier. Add a brief explanation of why each final property has its value.

## Quick review

- The cascade resolves competing declarations for the same property.
- For simple author rules, ids outrank classes, classes outrank elements, and the universal selector adds no specificity.
- Equal-specificity declarations are resolved by source order.
- Inline styles and `!important` affect priority; use them deliberately.
- Inherited properties pass from parent to child unless a local declaration changes them.

| [Previous: Add a Style Directly to an Element](008-add-a-style-directly-to-an-element.md) | [Next: Leave Clear Notes in CSS with Comments](010-leave-clear-notes-in-css-with-comments.md) |
| --- | ---: |
## References

- [CSS cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)
