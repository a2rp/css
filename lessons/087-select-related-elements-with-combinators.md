| [Previous: Align Elements Vertically](086-align-elements-vertically.md) | [Next: Respond to Element States with Pseudo-Classes](088-respond-to-element-states-with-pseudo-classes.md) |
| --- | ---: |

# 087 - Select Related Elements with Combinators

**Course section:** CSS selectors and interaction  
**Prerequisites:** Chapter 086 - Align Elements Vertically  
**Core idea:** Combine selectors with relationship symbols to target descendants, direct children, or siblings in the document tree.

---

## Select a descendant with a space

A space between selectors matches the second element anywhere inside the first element:

```css
.article p {
    line-height: 1.7;
}
```

This selects every paragraph inside `.article`, including paragraphs inside nested sections. It does not require the paragraph to be a direct child.

## Select a direct child with `>`

The child combinator selects only elements one level below the first selector:

```css
.menu > li {
    padding-block: 0.5rem;
}
```

Nested list items are not direct children of `.menu`, so this rule does not select them.

## Select the next sibling with `+`

The next-sibling combinator matches an element immediately after another element when both share the same parent:

```css
h2 + p {
    margin-block-start: 0;
}
```

This selects a paragraph only when it directly follows an `h2` in the same parent.

## Select later siblings with `~`

The subsequent-sibling combinator matches all later siblings of the requested type after the first selector:

```css
h2 ~ p {
    color: #36495a;
}
```

This can match several paragraphs after an `h2`, but it does not select paragraphs before the heading or inside a different parent.

## Combine relationships carefully

Selectors can express more than one relationship. Read from left to right to understand the path:

```css
.lesson > h2 + p {
    font-size: 1.1rem;
}
```

This selects a paragraph that immediately follows an `h2` which is a direct child of `.lesson`. Keep relationship selectors focused so a later HTML structure change does not unexpectedly affect distant content.

## Practice exercises

1. Select all paragraphs inside an article with a descendant selector.
2. Change the selector to match only direct child paragraphs.
3. Add a nested section and compare the two results.
4. Select the paragraph immediately after an `h2` with `+`.
5. Insert a `div` between the heading and paragraph and observe the `+` rule.
6. Select all paragraph siblings after a heading with `~`.
7. Add a paragraph before the heading and check that it is not selected.
8. Use a child combinator to select direct list items only.
9. Combine a class selector, child combinator, and next-sibling combinator.
10. Draw a small HTML tree and mark which elements each selector matches.
11. Explain the difference between a descendant and a direct child.
12. Explain the difference between next and subsequent siblings.
13. Create two articles and scope a paragraph rule to only one class.
14. Simplify a selector that uses more relationships than it needs.
15. Predict which nodes match a selector before testing it in the browser.

## Coding challenges

### Challenge 1 - Article spacing

Build an article with a heading, lead paragraph, nested section, and later paragraphs. Use descendant, child, and sibling combinators to give each group distinct spacing.

### Challenge 2 - Nested menu rules

Create a nested navigation list. Style top-level items differently from nested items using a direct-child selector.

### Challenge 3 - Selector map

Create a short page and write four combinator selectors for it. Add comments that describe each element relationship and verify each rule in the browser.

## Quick review

- A space selects descendants at any depth.
- `>` selects direct children only.
- `+` selects the immediately following sibling.
- `~` selects later siblings that share the same parent.
- Read complex selectors as a path through the HTML structure.

| [Previous: Align Elements Vertically](086-align-elements-vertically.md) | [Next: Respond to Element States with Pseudo-Classes](088-respond-to-element-states-with-pseudo-classes.md) |
| --- | ---: |
## References

- [CSS combinators](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors/Selectors_and_combinators)
