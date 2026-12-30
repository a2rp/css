| [Previous: Practice Choosing CSS Selectors](005-practice-choosing-css-selectors.md) | [Next: Add CSS Inside an HTML Document](007-add-css-inside-an-html-document.md) |
| --- | ---: |

# 006 - Connect a Stylesheet to an HTML Page

**Course section:** Applying CSS  
**Prerequisites:** Chapters 001 to 005 - CSS rules and selectors  
**Core idea:** An external stylesheet keeps presentation in a `.css` file and is connected from the HTML document's head.

---

## Three places CSS can be written

CSS can be supplied by an external stylesheet, an internal `<style>` element, or an inline `style` attribute. Each form can make a page look similar, but they differ in reuse and maintenance. This lesson starts with an external file, which is the usual choice for a site with more than one style rule.

## Make an external stylesheet

Create two files in the same folder:

```text
garden-journal/
|-- index.html
|-- styles.css
```

Put the HTML structure in `index.html` and CSS rules in `styles.css`:

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Garden journal</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Garden journal</h1>
    <p>Notes from a small city garden.</p>
</body>
</html>
```

```css
body {
    max-width: 42rem;
    margin: 3rem auto;
    padding: 0 1rem;
    color: #243b35;
    font-family: Arial, sans-serif;
}

h1 {
    color: #17624c;
}
```

The `<link>` element belongs in `<head>`. `rel="stylesheet"` describes the relationship, while `href` points to the CSS file. Because both files are siblings, `styles.css` is the correct relative path.

## Connect a file in a folder

If the stylesheet is inside a folder, include that folder in `href`:

```text
garden-journal/
|-- index.html
|-- css/
    |-- site.css
```

```html
<link rel="stylesheet" href="css/site.css">
```

The path is resolved from the location of the HTML file. If the HTML file moves, its relative path may need to change.

## One stylesheet shared by several pages

```text
garden-journal/
|-- index.html
|-- about.html
|-- css/
    |-- site.css
```

Both pages can use the same link:

```html
<link rel="stylesheet" href="css/site.css">
```

Shared rules such as page typography and navigation can then stay consistent. A page-specific class can represent a small difference without duplicating the whole stylesheet.

## How to check a missing stylesheet

If styles do not appear, check these items in order:

1. The `<link>` element is inside `<head>`.
2. The file name and letter case match the actual file.
3. The path is relative to the HTML file.
4. The stylesheet contains a valid rule and matching selector.
5. The browser is showing the expected HTML page.

For example, if `styles.css` is next to `index.html`, then `href="css/styles.css"` points to a different location and will not find it.

## Practice exercises

1. Create sibling files `index.html` and `styles.css` and connect them.
2. Write the correct link for a stylesheet at `assets/css/main.css`.
3. Explain why the stylesheet link belongs in the document head.
4. Move a CSS rule from a style attribute into `styles.css`.
5. Connect one external stylesheet from two HTML pages.
6. Diagnose a path that says `style.css` when the file is named `styles.css`.
7. Given `pages/home.html` and `css/site.css`, write the relative path from the HTML file to CSS.
8. Explain the roles of `rel` and `href` on the link element.
9. Add a title and viewport declaration without moving the stylesheet link into the body.
10. Write a small CSS rule and verify it affects the matching heading.
11. Describe how a case mismatch in a filename can cause a missing style file.
12. Sketch a folder tree for two pages that share one CSS file.
13. Given `index.html` and `styles/main.css`, write the link path.
14. Identify whether the CSS belongs in the HTML or external file for a site with multiple pages.
15. Add a class-specific rule to the shared stylesheet for one page's callout.
16. Explain what happens if the stylesheet file is renamed but the link is not updated.
17. Find and correct an incorrect relative path in a provided folder tree.
18. Add a second rule to the external stylesheet and confirm both rules load.
19. Explain why separating HTML and CSS can make a multi-page site easier to maintain.
20. Write a short checklist for checking a stylesheet that appears not to load.

## Coding challenges

### Challenge 1 - A two-file profile

Create `index.html` and `styles.css` for a simple profile page. Use an external stylesheet for page width, font, heading color, and spacing.

### Challenge 2 - Shared site styles

Create a home page and an about page that share one external stylesheet. Give both the same base typography and navigation style.

### Challenge 3 - Correct the path

Arrange files in `pages/` and `assets/css/`. Connect the page to the stylesheet using a correct relative path. Explain how you counted folders from the HTML file location.

### Challenge 4 - Find the loading bug

Write a deliberately incorrect stylesheet path, use browser developer tools or the network panel to observe the failed request, then correct the path.

### Challenge 5 - Structure and presentation

Build a short article page with semantic HTML in one file and all visual rules in a separate CSS file. Keep the HTML free of inline styles.

## Quick review

- An external stylesheet is a separate `.css` file.
- Connect it with `<link rel="stylesheet" href="path">` in the document head.
- The `href` path is resolved from the HTML file's location.
- One external stylesheet can be shared by several pages.
- Check spelling, path, selector, and file location when styles are missing.

| [Previous: Practice Choosing CSS Selectors](005-practice-choosing-css-selectors.md) | [Next: Add CSS Inside an HTML Document](007-add-css-inside-an-html-document.md) |
| --- | ---: |
## References

- [External stylesheets](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Getting_started#adding_css_to_our_document)
