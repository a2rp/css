| [Previous: Choose Elements with CSS Selectors](003-choose-elements-with-css-selectors.md) | [Next: Practice Choosing CSS Selectors](005-practice-choosing-css-selectors.md) |
| --- | ---: |

# 004 - Group CSS Selectors for Shared Styles

**Course section:** CSS foundations  
**Prerequisites:** Chapter 003 - Choose Elements with CSS Selectors  
**Core idea:** A comma-separated selector list lets several targets share one rule, while spaces and other combinators describe relationships.

---

## What you will learn

- Group selectors that need the same declarations.
- Tell a selector list from a descendant selector.
- Combine element, class, and id selectors.
- Keep selector lists readable and avoid accidental broad matches.

## One rule for several targets

Suppose page titles and section titles use the same font. A comma separates independent selectors:

```css
h1,
h2 {
    font-family: Georgia, serif;
    color: #263b36;
}
```

Both selectors receive both declarations. This is equivalent to writing two separate rules with the same declarations, but grouping avoids duplicated CSS.

```css
h1 { color: #263b36; }
h2 { color: #263b36; }
```

The grouped form is easier to update if the shared color changes.

## Group different kinds of selectors

Selectors in a list do not need to have the same type:

```css
.page-title,
#welcome-title,
article h2 {
    letter-spacing: 0.02em;
}
```

This rule matches elements with class `page-title`, the one element with id `welcome-title`, and `h2` elements inside `article`. Each selector is evaluated independently.

## Commas versus spaces

The comma means “this target, or that target.” A space means “a matching descendant.”

```css
h1,
h2 {
    color: #183b45;
}
```

This selects every `h1` and every `h2` on the page.

```css
.sidebar a {
    color: #125e8a;
}
```

This selects links inside an element with class `sidebar`. It does not select all sidebar elements and all links separately.

## Grouping with shared component styles

Imagine a page that has an introductory panel and several article cards:

```html
<section class="intro-panel">
    <h1>Small garden journal</h1>
</section>
<article class="entry-card">
    <h2>First seedlings</h2>
    <p>Notes from the first week.</p>
</article>
```

```css
.intro-panel,
.entry-card {
    border: 1px solid #ccd8d2;
    border-radius: 0.75rem;
    padding: 1.25rem;
}

.intro-panel h1,
.entry-card h2 {
    margin-top: 0;
}
```

The first list shares the panel border and spacing. The second list targets headings within each component. These two uses of commas and spaces are different, so read each selector from left to right.

## Formatting and maintenance

Put long selector lists on separate lines. It is easier to scan, add a target, or remove one without changing the declarations. Avoid adding unrelated selectors only to save a few lines. A grouped rule should express a real shared style.

```css
.button-primary,
.button-secondary,
.button-quiet {
    min-height: 2.75rem;
    padding-inline: 1rem;
}
```

If one button later needs a unique background, put that difference in its own rule:

```css
.button-primary {
    background-color: #205d4b;
    color: white;
}
```

## Practice exercises

1. Group `h1`, `h2`, and `h3` to use the same font family.
2. Group `.notice` and `.hint` to share a border color.
3. Explain what the comma means in `p, li`.
4. Explain how `nav a` differs from `nav, a`.
5. Group `header h1` and `main h1` in a single rule.
6. Make `.primary-link` and `.secondary-link` share padding and underline offset.
7. Write a selector list with one class selector and one id selector.
8. Given `.card h2, .card p`, identify which elements are matched.
9. Correct a rule intended for all paragraphs and links: `p a { color: navy; }`.
10. Group `button`, `input`, and `select` to inherit the page font.
11. Describe why a newline after each comma can improve a long selector list.
12. Write one shared rule for `.profile-card` and `.article-card` borders.
13. Write a descendant selector for links inside `.footer`.
14. Rewrite two repeated heading rules as one grouped rule.
15. Which is a selector list: `.menu a` or `.menu, a`? Explain the difference.
16. Group `blockquote` and `.quotation` for a left border.
17. Add a separate `.quotation` rule to set its background without repeating the shared border.
18. Identify an overly broad selector list on a sample page and narrow it.
19. Create a selector list with three independent descendant selectors.
20. Review a stylesheet and mark each comma as “shared targets” and each space as “descendant relationship.”

## Coding challenges

### Challenge 1 - Shared heading system

Create a page with a site title, article title, and sidebar title. Use one grouped selector for a shared typeface and color, then add a narrower rule for one title.

### Challenge 2 - Panel family

Build an intro panel, a profile card, and a note card. Group the classes for a shared border, radius, and padding. Give each card a distinct heading style.

### Challenge 3 - Navigation targets

Write CSS for links inside a header, footer, and sidebar using a grouped selector list. Add a second rule for only links inside the footer. Describe the difference.

### Challenge 4 - Remove duplication

Start with three rules that give `h1`, `h2`, and `h3` the same color and font. Refactor them into a clear selector list without changing their appearance.

### Challenge 5 - Selector reading guide

Create six selector examples using commas and descendant spaces. Beside each rule, add an HTML snippet and a short comment describing exactly which elements match.

## Quick review

- Commas create a selector list and let independent targets share declarations.
- A space selects a descendant relationship.
- Group related targets when the declarations represent a meaningful shared style.
- Give unique differences their own focused rules.

| [Previous: Choose Elements with CSS Selectors](003-choose-elements-with-css-selectors.md) | [Next: Practice Choosing CSS Selectors](005-practice-choosing-css-selectors.md) |
| --- | ---: |
## References

- [Selector list](https://developer.mozilla.org/en-US/docs/Web/CSS/Selector_list)
