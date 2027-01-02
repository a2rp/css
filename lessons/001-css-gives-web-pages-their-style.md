| [Previous: All chapters](../) | [Next: Read CSS Rules with Clear Syntax](002-read-css-rules-with-clear-syntax.md) |
| --- | ---: |

# 001 - CSS Gives Web Pages Their Style

**Course section:** CSS foundations  
**Prerequisites:** Basic familiarity with HTML elements and attributes  
**Core idea:** CSS describes how HTML content looks and is arranged, while keeping page structure in HTML.

---

## What you will learn

After this chapter, you should be able to:

- Explain what CSS does and what its name means.
- Describe how HTML, CSS, and JavaScript have different jobs.
- Read a basic CSS rule and identify its selector, property, and value.
- Connect an external stylesheet to an HTML document.
- Recognize internal and inline CSS and choose a suitable approach.
- Apply simple styles to page backgrounds, text, links, and content groups.
- Find common mistakes in a small stylesheet.

---

## Give a page a visual design

HTML describes the parts of a page. It can identify a heading, paragraph, navigation area, image, or button. CSS, which means **Cascading Style Sheets**, describes how those parts should appear and fit together.

Think of a simple page with a heading and a paragraph:

```html
<h1>Morning at the greenhouse</h1>
<p>The first seedlings opened before sunrise.</p>
```

The HTML gives each piece meaning. CSS can choose the text color, size, typeface, spacing, borders, and layout:

```css
h1 {
    color: darkgreen;
    font-size: 2.5rem;
}

p {
    color: #374151;
    line-height: 1.7;
}
```

The browser combines the HTML and CSS to display the styled page. If the CSS is removed, the content is still there. It simply uses the browser's default appearance.

## Keep the jobs of web languages clear

HTML, CSS, and JavaScript often work together, but they have different responsibilities.

| Language | Main responsibility | Example task |
| --- | --- | --- |
| HTML | Describe page content and structure | Mark a sentence as a heading |
| CSS | Describe appearance and layout | Set the heading color and spacing |
| JavaScript | Add behavior and logic | Change a message after a button is pressed |

For example, a button is HTML, its color and shape come from CSS, and an action after clicking it can come from JavaScript.

## Read a CSS rule

A CSS rule has a selector and a declaration block. A declaration pairs a property with a value.

```css
h1 {
    color: darkgreen;
    text-align: center;
}
```

In this rule:

- `h1` is the **selector**. It chooses which HTML elements receive the styles.
- `{` and `}` surround the declaration block.
- `color` and `text-align` are **properties**.
- `darkgreen` and `center` are **values**.
- A colon separates each property from its value.
- A semicolon ends each declaration.

The browser applies both declarations to every matching `<h1>` element.

## Style several kinds of content

One stylesheet can contain rules for many element types. This small set of rules sets a page background, readable text, and a consistent heading style.

```css
body {
    background-color: #f4f1e8;
    color: #252a22;
    font-family: Arial, sans-serif;
}

h1 {
    color: #245c3a;
    font-size: 2.4rem;
}

p {
    font-size: 1rem;
    line-height: 1.6;
}
```

The `body` rule sets a page-wide background, text color, and font. The `h1` and `p` rules then add styles for those element types.

Another page could use a warmer, more editorial look:

```css
body {
    background-color: #fffaf3;
    color: #33251d;
    font-family: Georgia, serif;
}

h1 {
    color: #843f24;
    letter-spacing: 0.03em;
}

p {
    max-width: 65ch;
}
```

CSS properties describe different parts of the presentation. A color property changes a color, a font property changes text appearance, and a size property changes dimensions.

## Use a class to style selected elements

An element selector such as `p` styles every paragraph that matches it. A class lets you choose a smaller group of elements.

HTML:

```html
<p class="notice">The greenhouse closes at sunset.</p>
<p>Water the herbs before you leave.</p>
```

CSS:

```css
.notice {
    background-color: #e5f3e8;
    color: #17452a;
}
```

In CSS, a class selector starts with a period. The class name in the HTML attribute does not include that period. Both notice elements below will receive the same rule:

```html
<p class="notice">Bring a notebook.</p>
<aside class="notice">Use the west entrance today.</aside>
```

Use a class when a style may be reused on several elements. Choose class names that describe the content or purpose, such as `notice`, `card`, or `page-title`.

## Use an ID for one named element

An ID selector starts with `#` and selects the element with the matching `id` value.

HTML:

```html
<h1 id="page-title">The Greenhouse Journal</h1>
```

CSS:

```css
#page-title {
    color: #245c3a;
}
```

An ID should identify one unique element in a page. For styles that need to be reused, a class is usually more flexible.

## Connect an external stylesheet

An external stylesheet is a separate file that ends in `.css`. Link it from the document's `<head>` element with `<link>`.

Project files:

```text
greenhouse-journal/
|-- index.html
`-- styles.css
```

In `index.html`:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Greenhouse Journal</title>
        <link rel="stylesheet" href="styles.css">
    </head>
    <body>
        <main>
            <h1>The Greenhouse Journal</h1>
            <p class="notice">A place to record what is growing.</p>
            <p>Today's note: the basil has its first new leaves.</p>
        </main>
    </body>
</html>
```

In `styles.css`:

```css
body {
    margin: 2rem;
    background-color: #f4f1e8;
    color: #252a22;
    font-family: Arial, sans-serif;
}

main {
    max-width: 48rem;
    margin-inline: auto;
}

h1 {
    color: #245c3a;
}

.notice {
    padding: 1rem;
    border-left: 0.25rem solid #36774c;
    background-color: #e5f3e8;
}
```

The `href` value is a file path. Here both files sit next to each other, so `styles.css` points from `index.html` to the stylesheet. If the path or filename is wrong, the browser cannot load the CSS file.

An external file is a good default for a site with multiple pages. Several HTML documents can use the same stylesheet, so one change can give them a consistent appearance.

## Compare three ways to add CSS

CSS can be written in an external stylesheet, an internal `<style>` element, or an inline `style` attribute.

### External CSS

Put the rules in a `.css` file and link it from the page:

```html
<link rel="stylesheet" href="styles.css">
```

This keeps styles reusable and makes a larger stylesheet easier to maintain.

### Internal CSS

Put a `<style>` element in the document's `<head>`:

```html
<head>
    <style>
        body {
            background-color: #f4f1e8;
        }

        h1 {
            color: #245c3a;
        }
    </style>
</head>
```

Internal CSS can be useful for a small one-page demonstration, but it is not shared automatically with other HTML files.

### Inline CSS

Put a declaration directly in an element's `style` attribute:

```html
<p style="color: #245c3a;">The seedlings are ready.</p>
```

Inline CSS affects that element. It can be handy for a quick test, but using it for many elements scatters styling throughout the HTML and makes changes harder to manage.

For ordinary websites, start with an external stylesheet. It keeps content and design easier to understand and maintain.

## Try multiple designs with one HTML page

When styles are in a separate file, you can change the page's appearance without rewriting its content. Keep the HTML the same and adjust the CSS:

```css
body {
    background-color: #f2f0e9;
    color: #29342b;
    font-family: Arial, sans-serif;
}
```

Change the stylesheet to create a night-time version:

```css
body {
    background-color: #17211b;
    color: #f1f2e9;
    font-family: Arial, sans-serif;
}
```

The same heading, paragraphs, and links remain in the HTML. Only their presentation changes.

## Use CSS comments to explain decisions

CSS comments begin with `/*` and end with `*/`. The browser ignores the text inside a comment.

```css
/* Keep the reading column comfortable on wide screens. */
main {
    max-width: 48rem;
}
```

Comments are helpful when they explain why a rule exists. Avoid writing a comment for every obvious property.

## Notice the cascade

The word **cascading** refers to how CSS rules can combine and how the browser decides which declarations apply. For example, two rules may set a paragraph's color:

```css
p {
    color: #333333;
}

.notice {
    color: #17452a;
}
```

A paragraph with `class="notice"` matches both selectors. The class rule is more specific than the element rule, so its color wins. Later chapters will explore the cascade and selector priority in more detail.

## Common mistakes

- Writing `color = green` instead of `color: green;`.
- Leaving out the braces around a rule's declarations.
- Forgetting the semicolon between declarations.
- Writing `.notice` in the HTML class value instead of `notice`.
- Writing `#page-title` in the HTML ID value instead of `page-title`.
- Linking `style.css` when the actual file is named `styles.css`.
- Putting a `<link>` element inside the page body instead of the document head.
- Expecting CSS to create the heading or paragraph that is missing from the HTML.
- Using inline styles for every element when a reusable class would be easier to maintain.
- Assuming a stylesheet path is correct without checking the browser's result.

## Exercises

1. What does CSS stand for?
2. What is the main job of CSS on a web page?
3. Which language describes the page's content and structure?
4. Which language can respond to a click or calculate a value?
5. In `h1 { color: green; }`, what is the selector?
6. In `h1 { color: green; }`, what is the property?
7. In `h1 { color: green; }`, what is the value?
8. What punctuation surrounds a declaration block?
9. What punctuation separates a property from its value?
10. What punctuation usually ends a CSS declaration?
11. Which selector targets every paragraph element?
12. Which CSS selector targets `class="notice"`?
13. Which CSS selector targets `id="page-title"`?
14. Where does the `<link rel="stylesheet">` element belong in a typical HTML document?
15. What does the `href` attribute on a stylesheet link identify?
16. What is one benefit of putting styles in an external file?
17. What is one useful situation for internal CSS?
18. Why can many inline style attributes make a site harder to maintain?
19. What marks the beginning and end of a CSS comment?
20. Why can the `.notice` rule override a `p` rule for a paragraph with that class?

## Coding challenges

### Challenge 1 - Style a reading page

Create an HTML page with a heading, two paragraphs, and a short list. Link an external stylesheet. Give the page a background color, a readable text color, and a clear heading style.

### Challenge 2 - Build a set of garden notes

Write three HTML notes. Give one note a reusable class named `care-tip`, then style only that note with a background, text color, and padding. Keep the styling in a separate CSS file.

### Challenge 3 - Design a simple profile

Create a page with a name heading, a short introduction, and a link. Use an ID for the unique main heading and classes for any reusable styles. Add a background, a font family, and link color.

### Challenge 4 - Compare external, internal, and inline CSS

Create a tiny page that demonstrates each method in a separate example. Use the same text color in all three, then explain which method is easiest to reuse across multiple pages.

### Challenge 5 - Create two themes

Keep one HTML file and make two CSS versions for it. One should feel like a bright morning, and the other should feel like a quiet evening. Change only the stylesheet and describe which rules changed.

## Quick review

- CSS means Cascading Style Sheets and describes how HTML content is presented.
- A CSS rule has a selector and a declaration block.
- A declaration is a property and value separated by a colon and usually ended by a semicolon.
- External stylesheets keep design rules reusable and separate from HTML content.
- A class selector starts with `.` and an ID selector starts with `#`.
- Internal CSS goes in a `<style>` element, while inline CSS goes in a `style` attribute.
- HTML provides the content, CSS presents it, and JavaScript can add behavior.

| [Previous: All chapters](../) | [Next: Read CSS Rules with Clear Syntax](002-read-css-rules-with-clear-syntax.md) |
| --- | ---: |
## References

- [CSS basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
