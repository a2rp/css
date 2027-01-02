| [Previous: Compare CSS Specificity Rules](117-compare-css-specificity-rules.md) | [Next: Calculate Layouts with CSS Math Functions](119-calculate-layouts-with-css-math-functions.md) |
| --- | ---: |

# 118 - Use Important Declarations Carefully

**Course section:** CSS sizing and cascade  
**Prerequisites:** Chapter 117 - Compare CSS Specificity Rules  
**Core idea:** `!important` changes cascade priority and should be reserved for deliberate exceptions rather than used as a routine override tool.

---

## What `!important` does

Add `!important` after a declaration value to mark that declaration important:

```css
.notice {
    color: #7f1d1d !important;
}
```

The browser compares important declarations separately from normal declarations. For author styles, important declarations generally outrank normal author declarations, regardless of selector specificity. Other origins, user preferences, animations, transitions, and cascade layers affect the full ordering, so do not treat this as a simple override switch.

## Why repeated use becomes a problem

When many declarations are important, later changes require even more important declarations or carefully placed overrides. The stylesheet becomes difficult to reason about and components become hard to reuse.

```css
/* Fragile approach */
.button { background: #0f766e !important; }
.dialog .button { background: #1d4ed8 !important; }
```

Prefer to remove the original conflict, use a clear component class, or organize rules with layers.

## A better debugging process

1. Confirm which rules match the element.
2. Inspect the winning declaration in developer tools.
3. Check if the declaration is from an inline style, a layer, or a third-party stylesheet.
4. Fix the source rule or adjust the cascade structure.
5. Use `!important` only when the value must intentionally outrank normal author styles and there is no appropriate structural fix.

## Legitimate exceptions

An important declaration may be useful in a small utility that must enforce a specific behavior, such as a user-controlled high-contrast override. User-origin important styles can also allow users to express preferences that take priority over author styles.

```css
@media (prefers-reduced-motion: reduce) {
    .motion-sensitive {
        scroll-behavior: auto !important;
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
    }
}
```

This pattern can be appropriate in a carefully scoped override, but test it against the site's components. Avoid using it as a substitute for designing reduced-motion behavior into components.

## Important declarations and layers

The order of cascade layer priority reverses for important declarations. Important rules in earlier layers can outrank important rules in later layers. This behavior makes `!important` inside layers especially powerful and should be planned, not accidental.

```css
@layer important-overrides, base, components;

@layer important-overrides {
    .legacy-widget { display: none !important; }
}
```

Use a clearly named layer for a deliberate exception, and document why it exists.

## Exercises

1. Add `!important` to a color rule and observe which declarations it overrides.
2. Remove the important flag and simplify the conflicting selectors instead.
3. Inspect an important rule in browser developer tools.
4. Compare normal declarations across two cascade layers.
5. Compare important declarations across those layers.
6. Make a component style overridable without using IDs or important flags.
7. Find an example where a user preference should be honored.
8. Create a reduced-motion override and test it with the system preference enabled.
9. Explain why two important rules can still conflict.
10. Refactor a stylesheet that contains repeated `!important` declarations.
11. Scope an exceptional override to one legacy component.
12. Write a brief comment explaining why one important declaration is needed.

## Coding challenges

### Challenge 1 - Remove override debt

Given a stylesheet with several important declarations, identify each conflict and rewrite the rules so components can be changed with normal declarations.

### Challenge 2 - Preference override

Build a reduced-motion style for animated cards. Keep the rule scoped, explain its purpose, and test both motion settings.

### Challenge 3 - Layer priority demo

Create two layers with conflicting normal and important declarations. Predict and then verify the winning color in each case.

## Quick review

- `!important` changes cascade priority; it does not make a rule universally unbeatable.
- Understand the origin and layer before changing a conflict.
- Prefer clear selectors and cascade organization for normal component styling.
- Keep exceptions scoped and documented.

| [Previous: Compare CSS Specificity Rules](117-compare-css-specificity-rules.md) | [Next: Calculate Layouts with CSS Math Functions](119-calculate-layouts-with-css-math-functions.md) |
| --- | ---: |
## References

- [Cascade and !important](https://developer.mozilla.org/en-US/docs/Web/CSS/important)
