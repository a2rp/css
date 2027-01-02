| [Previous: Read CSS Rules with Clear Syntax](002-read-css-rules-with-clear-syntax.md) | [Next: All chapters](../) |
| --- | ---: |

# 003 - Choose Elements with CSS Selectors

**Course section:** CSS foundations  
**Prerequisites:** Chapter 002 - Read CSS Rules with Clear Syntax  
**Core idea:** A selector matches the HTML elements that should receive a CSS rule.

---

## What you will learn

- Select elements by tag name, class, and id.
- Use the universal selector and combine selectors.
- Understand that class selectors can match many elements, while an id should identify one element on a page.
- Choose selectors that describe the intended target clearly.

## 1. Select by element name

An element selector uses the HTML tag name without angle brackets. Every matching element receives the rule.

```html
<h2>Our workshops</h2>
<p>Choose a session to explore.</p>
<p>New sessions appear every month.</p>
```

```css
p {
    color: #454545;
}
```

Both paragraphs match `p`. The heading does not. Element selectors work well when all instances of a semantic element should share a base style.

## 2. Select by class

Add a class attribute to the elements that share a role. A period begins a class selector in CSS.

```html
<p class="notice">Registration closes on Friday.</p>
<div class="notice">Bring your own laptop.</div>
<p>This paragraph has no notice class.</p>
```

```css
.notice {
    padding: 0.75rem;
    border-left: 4px solid #5478d4;
    background-color: #edf2ff;
}
```

Classes are reusable. The same element may also carry multiple classes, separated by spaces:

```html
<button class="button button-primary">Join a workshop</button>
```

`.button` matches the shared button style and `.button-primary` can add a specific variant.

## 3. Select by id

An id selector starts with `#`. It targets the element whose `id` attribute has the same value.

```html
<main id="main-content">
    <h1>Workshop calendar</h1>
</main>
```

```css
#main-content {
    max-width: 68rem;
    margin-inline: auto;
}
```

An id should be unique within one HTML document. Prefer classes for reusable visual patterns. Ids are also useful as link destinations and for scripting, so avoid giving the same id to several elements.

## 4. The universal selector

The asterisk matches every element in the selected scope.

```css
* {
    box-sizing: border-box;
}
```

This common rule makes an element's declared width include its padding and border. A universal selector is broad, so use it intentionally. It can also be scoped, such as `.card *`, which matches every descendant inside an element with class `card`.

## 5. Combine selectors

Separate selectors with commas to apply the same declarations to each group member:

```css
h1,
h2,
h3 {
    font-family: Arial, sans-serif;
}
```

Without commas, selectors describe a relationship. For example, `.menu a` selects links that are descendants of an element with class `menu`. The next chapter will focus on grouping and selector relationships.

## 6. Selector matching in one small page

```html
<header class="site-header">
    <a id="brand" href="/">Field Notes</a>
    <p class="tagline">Ideas from the outdoors</p>
</header>
<main>
    <h1>Latest entries</h1>
    <p class="tagline">Stories, maps, and observations.</p>
</main>
```

```css
* {
    box-sizing: border-box;
}

h1 {
    color: #193b35;
}

.tagline {
    color: #596761;
}

#brand {
    font-weight: 700;
}
```

The universal rule matches all elements. The element rule matches the one `h1`. The class rule matches two paragraphs. The id rule matches only the brand link.

## Practice exercises

1. Write an element selector that changes every `h2` to `#243b53`.
2. Add `class="caption"` to two image descriptions and write a matching selector.
3. Explain why `.caption` begins with a period but `caption` does not.
4. Create an HTML example with three elements sharing one class.
5. Give a `main` element the id `page-content` and select it in CSS.
6. Explain why two elements should not share the same id.
7. Write one rule that sets the same font family on `h1`, `h2`, and `h3`.
8. Use the universal selector to apply `box-sizing: border-box`.
9. Identify which selector matches `<button class="action wide">Save</button>`: `.action`, `.wide`, or `#action`.
10. Write a rule for links with the class `download`.
11. In a sample page, make all `li` elements use a muted text color.
12. Add two classes to one paragraph and state how the class values are separated.
13. Write a selector for an element with id `contact` and class `section`.
14. Explain when a class is more suitable than an id for styling.
15. Given `<p class="summary">Short text</p>`, identify whether `p`, `.summary`, and `#summary` match it.
16. Create a `.warning` class and use it on both a `p` and a `div`.
17. What does `header *` select? Describe the matched region in words.
18. Find a repeated visual role in a page and assign it a reusable class.
19. Fix this mismatch: HTML has `class="profile-card"`, but CSS selects `#profile-card`.
20. Make a selector plan for a page with a unique main region, reusable cards, and all `h2` headings.

## Coding challenges

### Challenge 1 - Reading list

Create a list with at least four entries. Use an element selector for every list item, a reusable class for highlighted entries, and a unique id for the list heading. Add distinct visible styles for each target.

### Challenge 2 - Workshop notice

Create a page with a header, two notice blocks of different HTML element types, and a footer. Use a class to style both notices and an element selector to style all paragraphs.

### Challenge 3 - Selector audit

Write a small profile page using one id and at least three classes. Add CSS for each. Check that the id appears once and that class names match exactly between HTML and CSS.

### Challenge 4 - Universal reset

Build a simple card with a heading, paragraph, and link. Apply `box-sizing: border-box` universally, then style the card with a class and its heading with an element selector.

### Challenge 5 - Explain the match

Create five HTML elements and four CSS selectors. Add a comment beside each selector explaining which element or elements it matches. Verify each explanation against the rendered page.

## Quick review

- Element selectors use tag names, class selectors begin with `.`, and id selectors begin with `#`.
- Classes can be reused; an id should be unique in a document.
- The universal selector `*` matches every element in its scope.
- Commas group selectors so they share declarations.
- A space between selectors describes a descendant relationship, not a group.

| [Previous: Read CSS Rules with Clear Syntax](002-read-css-rules-with-clear-syntax.md) | [Next: Group CSS Selectors for Shared Styles](004-group-css-selectors-for-shared-styles.md) |
| --- | ---: |
## References

- [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors)
