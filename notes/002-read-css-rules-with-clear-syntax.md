| [Previous: CSS Gives Web Pages Their Style](001-css-gives-web-pages-their-style.md) | [Next: Choose Elements with CSS Selectors](003-choose-elements-with-css-selectors.md) |
| --- | ---: |

# 002 - Read CSS Rules with Clear Syntax

**Course section:** CSS foundations  
**Prerequisites:** Chapter 001 - CSS Gives Web Pages Their Style  
**Core idea:** A CSS rule uses a selector to choose elements, then declarations to set their styles.

---

## What you will learn

- Identify the selector and declaration block in a CSS rule.
- Read declarations as property and value pairs.
- Write rules for one element, several elements, and multiple properties.
- Format CSS so each part is easy to read.
- Spot common syntax errors.

---

## Start with one rule

A CSS rule has two main parts: a **selector** and a **declaration block**.

```css
h1 {
    color: #245c3a;
    text-align: center;
}
```

The selector is `h1`. It chooses all `<h1>` elements in the document. The declarations inside the curly braces tell the browser which styles to apply.

The browser reads this rule as: find every matching heading, then set its text color and alignment.

## Break a declaration into parts

Each declaration has a property, a colon, a value, and usually a semicolon.

```css
color: #245c3a;
```

- `color` is the property. It names the part of the appearance to change.
- `#245c3a` is the value. It tells the browser which color to use.
- The colon separates the property from its value.
- The semicolon ends the declaration.

Another declaration can set a font size:

```css
font-size: 2rem;
```

The property and value must be recognized by CSS and written in the correct form. `font-size: large;` and `font-size: 2rem;` are valid examples. `font-size: huge;` is not a standard value for this property.

## Write several declarations

Put each declaration in the rule's block. A line break after each semicolon makes the stylesheet easier to scan.

```css
body {
    background-color: #f4f1e8;
    color: #252a22;
    font-family: Arial, sans-serif;
    line-height: 1.6;
}
```

These properties control the background, text color, typeface, and line spacing of the page body. A declaration ends at its semicolon, so the browser can distinguish the rules.

## Style different selectors

A stylesheet can contain many rules. Each rule has its own selector and block.

```css
body {
    font-family: Arial, sans-serif;
}

h1 {
    color: #245c3a;
}

p {
    color: #38443a;
}
```

The `body` rule applies to the body element, the `h1` rule applies to headings, and the `p` rule applies to paragraphs. Separate rules make it clear which styles belong together.

## Put selectors on one line or several

Whitespace between CSS parts helps people read code. These two versions have the same meaning:

```css
h2 { color: #633c70; }
```

```css
h2 {
    color: #633c70;
}
```

For rules with several declarations, use one declaration per line:

```css
.event-card {
    background-color: white;
    border: 1px solid #d8d3cc;
    border-radius: 0.75rem;
    padding: 1.25rem;
}
```

Consistent indentation makes it easier to notice a missing brace or semicolon. Browsers do not require a particular indentation style, but clear formatting helps people maintain the stylesheet.

## Group more than one selector

Separate selectors with commas when they need the same declarations.

```css
h1,
h2,
h3 {
    color: #245c3a;
    font-family: Georgia, serif;
}
```

The commas mean that each selector is targeted separately. This rule styles all three heading levels.

Without commas, selector text can mean something different. For example, `main p` selects paragraphs inside a `<main>` element. The space means one element is inside another. It does not group two selectors.

## Understand selector and block boundaries

The opening brace starts a declaration block. The matching closing brace ends it. A later selector starts a new rule.

```css
nav a {
    color: #184d73;
    text-decoration: none;
}

nav a:hover {
    text-decoration: underline;
}
```

The first rule styles links inside `nav`. The second rule styles those links while they are hovered. Each rule has its own block.

## Use comments without changing a rule

CSS comments begin with `/*` and end with `*/`. They can explain a decision or temporarily hide a declaration while testing.

```css
/* Keep the reading column from becoming too wide. */
article {
    max-width: 68ch;
    margin-inline: auto;
}
```

You can comment out one declaration:

```css
article {
    /* background-color: lavender; */
    color: #252a22;
}
```

Do not leave an unclosed comment. Everything after `/*` is treated as comment text until the browser finds `*/`.

## Find syntax errors

CSS syntax errors often come from punctuation in the wrong place. Compare each incorrect line with its corrected form.

Incorrect:

```css
h1 {
    color = green;
}
```

Correct:

```css
h1 {
    color: green;
}
```

The property and value need a colon, not an equals sign. A missing opening or closing brace can also make nearby rules behave unexpectedly.

Incorrect:

```css
p {
    line-height: 1.6
    color: #333;
}
```

Correct:

```css
p {
    line-height: 1.6;
    color: #333;
}
```

The semicolon after `1.6` clearly separates the two declarations. Browsers may still parse a final declaration without a semicolon, but consistently including it helps avoid mistakes when adding another declaration.

## Remember what CSS does when a value is invalid

If a browser cannot understand one declaration, it usually ignores that declaration and continues with other valid declarations.

```css
p {
    color: #333333;
    font-size: very-large;
    line-height: 1.6;
}
```

Here, `font-size: very-large;` is invalid, so that declaration is ignored. The color and line height can still apply. Correct syntax does not guarantee that a design is useful, but it allows the browser to understand the rule.

## Common mistakes

- Forgetting the colon between a property and its value.
- Using `=` instead of `:` in a declaration.
- Forgetting a closing brace for a rule.
- Putting a selector inside the declaration block by mistake.
- Combining selectors with spaces when commas were intended.
- Leaving out a comma between grouped selectors.
- Misspelling a property name such as `backgound-color`.
- Using a value that does not belong to the chosen property.
- Forgetting a semicolon between two declarations.
- Leaving a CSS comment open.
- Indenting rules inconsistently so their boundaries are harder to see.

## Exercises

1. What are the two main parts of a CSS rule?
2. What does a selector identify?
3. What punctuation opens a declaration block?
4. What punctuation closes a declaration block?
5. In `color: navy;`, what is the property?
6. In `color: navy;`, what is the value?
7. Which punctuation separates a property and its value?
8. Which punctuation ends a declaration?
9. What does `h1, h2 { color: teal; }` select?
10. What does the space mean in `article p`?
11. Why is `font-size: 2rem;` easier to read on its own line?
12. Fix the punctuation in `color = tomato;`.
13. Fix the missing semicolon in a declaration followed by another declaration.
14. What happens to a declaration with a value the browser does not recognize?
15. Can a valid declaration appear after an invalid declaration in the same rule?
16. What characters start and end a CSS comment?
17. Why can a missing closing brace affect a later rule?
18. Does CSS require a specific number of spaces for indentation?
19. Why is a comma needed in a grouped selector?
20. Why is it useful to include a semicolon after the final declaration too?

## Coding challenges

### Challenge 1 - Format a reading page stylesheet

Write separate rules for `body`, `h1`, and `p`. Give each rule at least two declarations, format one declaration per line, and check every brace and semicolon.

### Challenge 2 - Repair a broken stylesheet

Start with a stylesheet containing an equals sign, a misspelled property, a missing brace, and a missing semicolon. Correct it and explain each repair.

### Challenge 3 - Group a shared heading style

Create HTML with `h1`, `h2`, and `h3` elements. Use one grouped CSS rule to give them a shared color and font family, then add a separate rule for only `h1`.

### Challenge 4 - Create a navigation rule pair

Style links inside a `nav`, then add a second rule for their hover state. Keep the two selectors in separate CSS rules and include a comment explaining the visual choice.

### Challenge 5 - Diagnose an invalid value

Write a rule with three declarations, one with an invalid value. Predict which styles will apply, then correct the invalid value and check the page in a browser.

## Quick review

- A selector chooses which elements a CSS rule targets.
- Curly braces surround the declarations for that selector.
- Each declaration pairs a property with a value using a colon.
- Semicolons separate declarations and make future edits safer.
- Commas group selectors, while spaces can describe a relationship between elements.
- CSS comments use `/*` and `*/`.
- A browser usually ignores an invalid declaration while keeping other valid declarations in the rule.

| [Previous: CSS Gives Web Pages Their Style](001-css-gives-web-pages-their-style.md) | [Next: Choose Elements with CSS Selectors](003-choose-elements-with-css-selectors.md) |
| --- | ---: |
## References

- [CSS syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/Syntax)
