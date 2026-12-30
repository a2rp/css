| [Previous: Add CSS Inside an HTML Document](007-add-css-inside-an-html-document.md) | [Next: Understand Which CSS Rule Takes Effect](009-understand-which-css-rule-takes-effect.md) |
| --- | ---: |

# 008 - Add a Style Directly to an Element

**Course section:** Applying CSS  
**Prerequisites:** Chapters 006 and 007 - External and internal stylesheets  
**Core idea:** An inline style attribute applies CSS declarations directly to one HTML element.

---

## The style attribute

Add the `style` attribute to an HTML start tag. Its value contains CSS declarations, but no selector or curly braces because the element is already selected.

```html
<p style="color: #315b49;">A note from the greenhouse.</p>
```

The declaration uses the same property-colon-value pattern and semicolon separator as other CSS. Multiple declarations can appear in the attribute:

```html
<p style="color: #315b49; font-weight: 700;">
    Water the seedlings gently.
</p>
```

## Inline CSS is attached to one element

The style affects only the element carrying that attribute. It does not automatically style other paragraphs:

```html
<p style="color: darkgreen;">This paragraph is green.</p>
<p>This paragraph uses other applicable styles.</p>
```

If the same appearance should be reused, put the declarations in a CSS rule and give each target a class:

```html
<p class="garden-note">This note can share a style.</p>
<p class="garden-note">This note can share it too.</p>
```

```css
.garden-note {
    color: darkgreen;
}
```

## When an inline style can help

An inline style can be useful for a tiny, temporary demonstration that needs to show a declaration on one element. In a maintainable page, CSS rules keep presentation out of the HTML structure, are easier to reuse, and can be changed in one place.

Avoid turning an element into a long list of inline declarations. For example, page layout, spacing systems, colors, and responsive rules belong in a stylesheet where related styles can be reviewed together.

## Inline style and other CSS rules

An inline style often takes precedence over ordinary author stylesheet declarations for the same property on the same element. This can make later changes confusing. Do not rely on inline CSS to resolve every conflict. Prefer a clear class and understand which rules match. The cascade will be explained in the next lesson.

```html
<p class="warning" style="color: darkred;">Check the label before use.</p>
```

```css
.warning {
    color: #975b00;
}
```

Both rules set `color`, so the inline value is the one normally displayed. Removing the inline declaration lets the class rule provide the color.

## Practice exercises

1. Add an inline color to one paragraph.
2. Add both `font-weight` and `color` to a single style attribute.
3. Explain why an inline style does not need a selector.
4. Identify the declarations in `style="margin-top: 1rem; color: navy;"`.
5. Add a background color to one button using an inline style.
6. Create two paragraphs where only one has inline styling.
7. Move the repeated inline color from two paragraphs into a `.note` class.
8. Correct an inline style that includes unnecessary curly braces.
9. Correct the property separator in `style="color=blue"`.
10. Add a semicolon between two declarations in a style attribute.
11. Explain why inline layout declarations become hard to maintain.
12. Given a style attribute with three declarations, identify each property and value.
13. Remove an inline color so a class rule can control it.
14. Add an inline border to a one-off demonstration box.
15. Decide whether an inline or class-based style suits six repeated callout boxes.
16. Explain why HTML structure and visual presentation are easier to maintain separately.
17. Write one inline style and then rewrite it as a class rule.
18. Identify which element is affected when only one tag has a style attribute.
19. Find an inline style in a sample and decide whether it should move to CSS.
20. Describe how an inline declaration can make a later stylesheet change less obvious.

## Coding challenges

### Challenge 1 - One-off label

Create a page with one short status label. Use an inline style for its text color and weight, then move the styling to a class and compare the markup.

### Challenge 2 - Refactor repeated styles

Write three paragraphs with the same inline color and padding. Replace the repeated declarations with one reusable class and apply it to all three.

### Challenge 3 - Find the competing value

Give one paragraph a class color and a different inline color. Observe the result, remove the inline declaration, and record what changed.

### Challenge 4 - Clean the markup

Create a small article containing several inline styles. Move every reusable visual rule into a stylesheet while keeping semantic HTML intact.

### Challenge 5 - Explain your choice

Make a page with one temporary inline demonstration and three class-based components. Add a short note explaining why each styling method was selected.

## Quick review

- Inline CSS uses the `style` attribute on one HTML element.
- Its value contains declarations only, without a selector or braces.
- Reusable styling belongs in a class rule in a stylesheet.
- Inline styling can make changes and cascade behavior harder to follow.

| [Previous: Add CSS Inside an HTML Document](007-add-css-inside-an-html-document.md) | [Next: Understand Which CSS Rule Takes Effect](009-understand-which-css-rule-takes-effect.md) |
| --- | ---: |
## References

- [HTML style global attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/style)
