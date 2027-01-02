| [Previous: Understand CSS Specificity](116-understand-css-specificity.md) | [Next: Use Important Declarations Carefully](118-use-important-declarations-carefully.md) |
| --- | ---: |

# 117 - Compare CSS Specificity Rules

**Course section:** CSS sizing and cascade  
**Prerequisites:** Chapter 116 - Understand CSS Specificity  
**Core idea:** Compare selectors by their specificity groups, then account for the rest of the cascade before deciding which declaration wins.

---

## Compare columns from left to right

For ordinary selectors, count IDs, class-like selectors, then type-like selectors. Compare the first column first. Only compare the next column if the earlier column is tied.

| Selector | ID | Class-like | Type-like |
| --- | ---: | ---: | ---: |
| `h2` | 0 | 0 | 1 |
| `.panel h2` | 0 | 1 | 1 |
| `.panel .title` | 0 | 2 | 0 |
| `#app .panel h2` | 1 | 1 | 1 |

Thus `.panel .title` outranks `.panel h2` because both have no IDs and the former has more class-like selectors.

## Selectors with pseudo-classes

Pseudo-classes such as `:hover`, `:focus-visible`, and `:checked` count in the class-like column. Pseudo-elements such as `::before` count in the type-like column.

```css
a:hover { text-decoration: underline; }
.navigation a { text-decoration: none; }
```

`.navigation a` has one class-like selector, while `a:hover` has one class-like selector and one type selector. The latter has greater specificity when both apply in the same cascade context.

## `:where()` keeps selectors easy to override

The `:where()` pseudo-class and its arguments contribute zero specificity:

```css
:where(.article, .profile) h2 {
    margin-block-start: 0;
}

.article h2 {
    margin-block-start: 1rem;
}
```

The component rule can override the low-specificity baseline. This can be useful for reset and theme styles.

## `:is()`, `:not()`, and `:has()`

These selector functions take the specificity of their most specific argument. This can surprise you when an ID appears in an argument list:

```css
:is(.card, #featured) p {
    color: #334155;
}
```

Here the `:is()` argument with `#featured` determines the specificity contribution of the function. Use the browser inspector or a specificity calculator when a complex selector is difficult to reason about.

## Cascade layers change the comparison order

Within author styles, normal declarations in later cascade layers have priority over normal declarations in earlier layers, before specificity is compared across those layers. Unlayered normal author styles are treated after layered normal styles. Important declarations reverse layer priority. This makes layers useful for defining predictable style groups.

```css
@layer reset, base, components, utilities;

@layer base {
    #app p { color: #334155; }
}

@layer components {
    p { color: #0f766e; }
}
```

The `components` layer comes later, so its normal declaration wins over the earlier `base` layer declaration despite having lower specificity. Compare layers before comparing selectors.

## A practical debugging order

1. Confirm both selectors match the element.
2. Check origin and whether either declaration is important.
3. Check cascade layer order.
4. Compare specificity.
5. Check scope proximity where applicable.
6. If still tied, compare source order.

## Exercises

1. Order `p`, `.copy`, and `#main` by specificity.
2. Compare `button.primary` and `.panel button`.
3. Count the class-like contribution from `:focus-visible`.
4. Compare `.x::before` and `#y`.
5. Test a selector using `:where()` and override it with a class.
6. Predict the specificity of `:is(.card, #top) p`.
7. Create two cascade layers and observe their normal declaration order.
8. Add an unlayered declaration and test it against layered rules.
9. Check how important declarations affect layer order.
10. Use developer tools to inspect a selector with `:has()`.
11. Identify when source order decides a tie.
12. Refactor one complex selector into a low-specificity baseline and component rule.

## Coding challenges

### Challenge 1 - Specificity tournament

Write at least six selectors that can match the same element. Make a table predicting the winner, then verify it in a browser.

### Challenge 2 - Layered design system

Create reset, base, component, and utility layers. Demonstrate a component override that wins without an ID or `!important`.

### Challenge 3 - Low-specificity defaults

Use `:where()` to create broad defaults for headings and lists. Add component rules that adjust those defaults with simple selectors.

## Quick review

- Compare specificity groups from left to right.
- Pseudo-classes count as class-like; pseudo-elements count as type-like.
- `:where()` has zero specificity; selector functions can inherit the strongest argument's specificity.
- Cascade layers are considered before specificity for declarations in different layers.

| [Previous: Understand CSS Specificity](116-understand-css-specificity.md) | [Next: Use Important Declarations Carefully](118-use-important-declarations-carefully.md) |
| --- | ---: |
## References

- [Specificity algorithm](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)
