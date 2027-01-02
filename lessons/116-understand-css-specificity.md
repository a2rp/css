| [Previous: Control How CSS Values Are Inherited](115-control-how-css-values-are-inherited.md) | [Next: Compare CSS Specificity Rules](117-compare-css-specificity-rules.md) |
| --- | ---: |

# 116 - Understand CSS Specificity

**Course section:** CSS sizing and cascade  
**Prerequisites:** Chapter 115 - Control How CSS Values Are Inherited  
**Core idea:** Specificity is one part of the cascade that helps the browser choose between declarations that apply to the same element.

---

## How the browser chooses a value

When multiple declarations set the same property on one element, the browser considers cascade origin and importance, cascade layer, specificity, scoping proximity where relevant, and source order. Specificity is not the only factor, but it often explains why one selector wins.

## The three specificity columns

For common selector comparisons, think in three groups:

1. ID selectors, such as `#profile`.
2. Class selectors, attribute selectors, and pseudo-classes, such as `.card`, `[open]`, and `:hover`.
3. Type selectors and pseudo-elements, such as `article` and `::before`.

Compare the counts from left to right. A higher value in an earlier group beats any number of selectors in later groups. This is a comparison model, not a score to add across unrelated groups.

```css
#account .card p { color: #1d4ed8; }
.card p.notice { color: #b91c1c; }
```

The first selector has one ID, so it has higher specificity than the second selector, which has only class selectors and a type selector.

## Common selector weights

| Selector part | Specificity contribution |
| --- | --- |
| `#id` | ID column |
| `.class`, `[type="email"]`, `:focus` | class-like column |
| `h2`, `::after` | type-like column |
| `*`, `>`, `+`, `~` | no specificity by themselves |
| `:where(...)` | zero specificity for its arguments |

The arguments of `:is()`, `:not()`, and `:has()` contribute according to their most specific argument. The pseudo-class itself does not add a separate class-like point. Learn the exact rule before using complex selectors to resolve a conflict.

## Specificity does not count every character

Combinators and universal selectors do not add specificity. Repeating a class can increase specificity, but it usually makes styles harder to override and maintain.

```css
/* Easy to override */
.card-title {
    color: #172033;
}

/* Needlessly difficult to override */
.page .content .card .card-title {
    color: #172033;
}
```

Prefer clear component classes and a deliberate cascade over a long selector chain.

## Source order is a later tie-breaker

If two declarations have the same origin, layer, importance, and specificity, the one later in source order wins:

```css
.status {
    color: #475569;
}

.status {
    color: #166534;
}
```

The second rule wins for the same element because it appears later.

## Use developer tools

The Styles panel shows matching declarations and which one is crossed out. Inspect the winning declaration and its selector before changing a rule. A crossed-out value may lose because of specificity, importance, origin, or layer, not merely because it appears earlier.

## Exercises

1. Compare `p` and `.note` for a paragraph with class `note`.
2. Compare `#main p` and `.panel .note`.
3. Count the specificity groups for `[aria-expanded="true"]`.
4. Explain why `*` does not increase specificity.
5. Compare a selector with `:where(.card)` to one with `.card`.
6. Check a rule containing `:is(.a, #b)` and explain its specificity.
7. Add two equally specific rules and observe source order.
8. Replace a long selector with a single component class.
9. Inspect a real conflict in developer tools.
10. Explain why an inherited color loses to a declaration on the child.
11. Identify whether a conflict is about specificity or importance.
12. Avoid fixing a conflict by repeating a class selector.

## Coding challenges

### Challenge 1 - Specificity cards

Create examples with type, class, attribute, and ID selectors. Predict each winner before checking the browser.

### Challenge 2 - Refactor a selector

Given a stylesheet with deeply nested selectors, replace them with a small set of component classes while preserving the visual result.

### Challenge 3 - Debug cascade conflicts

Create three conflicting declarations. Use developer tools to identify the winning rule and state whether origin, layer, specificity, or source order decided it.

## Quick review

- Specificity is a structured comparison, not a single additive score.
- IDs outrank class-like selectors, which outrank type selectors.
- Cascade origin, importance, layers, and source order also matter.
- Prefer simple selectors that are easy to override.

| [Previous: Control How CSS Values Are Inherited](115-control-how-css-values-are-inherited.md) | [Next: Compare CSS Specificity Rules](117-compare-css-specificity-rules.md) |
| --- | ---: |
## References

- [Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)
