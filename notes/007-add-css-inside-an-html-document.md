| [Previous: Connect a Stylesheet to an HTML Page](006-connect-a-stylesheet-to-an-html-page.md) | [Next: Add a Style Directly to an Element](008-add-a-style-directly-to-an-element.md) |
| --- | ---: |

# 007 - Add CSS Inside an HTML Document

**Course section:** Applying CSS  
**Prerequisites:** Chapter 006 - Connect a Stylesheet to an HTML Page  
**Core idea:** An internal stylesheet places CSS rules in a `<style>` element inside the document head.

---

## The style element

An internal stylesheet is CSS written within the HTML file. Put a `<style>` element in `<head>` and write normal CSS rules between its tags.

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Trail journal</title>
    <style>
        body {
            max-width: 48rem;
            margin: 2rem auto;
            padding-inline: 1rem;
            font-family: Arial, sans-serif;
        }

        h1 {
            color: #245c48;
        }
    </style>
</head>
<body>
    <h1>Trail journal</h1>
    <p>Observations from the path.</p>
</body>
</html>
```

The browser reads the CSS in the style element and applies it to matching elements in the document. The rules still use selectors, declarations, and the same CSS syntax as an external file.

## When internal CSS is useful

Internal CSS can be useful for a one-file demonstration, a small standalone page, or a lesson where keeping the example together is helpful. It can also be used to test a small idea quickly. If multiple pages need the same design, an external stylesheet avoids copying the same block into every file.

## Keep HTML and CSS boundaries clear

The style element is HTML markup, but the text inside it is CSS. Do not place `<style>` inside the visible body just to make the code easy to find. Keep the document structure in the body and rules in the head.

```html
<head>
    <style>
        .callout {
            padding: 1rem;
            border: 1px solid #8ca99c;
        }
    </style>
</head>
<body>
    <p class="callout">Pack water before setting out.</p>
</body>
```

The class selector in the head can match an element that appears later in the body.

## Internal and external styles together

A document may load an external stylesheet and contain a style element. Both contribute CSS rules, and when more than one rule matches, the cascade determines the result. Keep the distinction clear: `<link>` loads a separate file; `<style>` contains rules directly in this HTML document.

```html
<head>
    <link rel="stylesheet" href="base.css">
    <style>
        .page-note {
            border-left: 3px solid #245c48;
        }
    </style>
</head>
```

Do not add internal rules simply to override a problem without understanding which other rule applies. The cascade is covered in a later chapter.

## Practice exercises

1. Add a `<style>` element to the head of a small HTML document.
2. Write an internal rule that sets the body font family.
3. Add a class rule for `.page-note` and use that class in the body.
4. Explain which parts are HTML and which parts are CSS in the example.
5. Move a paragraph border rule from an external file into a style element.
6. Create two internal rules, one for `h1` and one for `.summary`.
7. Place a style element in the wrong part of a document and correct its location.
8. Explain why internal CSS is convenient for a single-page demonstration.
9. Explain why repeating one style block across several pages can become difficult.
10. Add an external link and an internal style element to the same document.
11. Correct an example that puts HTML tags inside the style element's CSS rules.
12. Add a CSS comment inside an internal stylesheet.
13. Write a class selector that matches a body element declared after the style element.
14. Set a page max-width and centered margins using internal CSS.
15. Identify the role of the `<style>` opening and closing tags.
16. Describe how an internal style element differs from an external `<link>`.
17. Write an internal rule for `.card p` and add matching HTML.
18. Remove a duplicate internal rule by consolidating declarations.
19. Test a rule in the browser and describe the visible change.
20. Decide whether an internal or external stylesheet is more suitable for a five-page site and explain why.

## Coding challenges

### Challenge 1 - One-file event page

Build a small event page in one HTML file. Put all CSS in a style element in the head. Include a title, date, location, and registration callout.

### Challenge 2 - Internal component styles

Create a page with three cards and one notice. Use internal CSS to style shared cards with a class and the notice with a separate class.

### Challenge 3 - Move rules into the head

Start with an HTML page containing several inline styles. Replace them with class rules in one internal stylesheet and preserve the appearance.

### Challenge 4 - External plus internal

Create a page that links a base stylesheet and uses one internal rule for a page-specific message. Explain which rules belong in the shared file and why.

### Challenge 5 - Code reading

Write a complete one-file page containing at least four CSS rules. Add comments in the stylesheet to label each rule's purpose, then verify every selector matches an element.

## Quick review

- Internal CSS is written between `<style>` tags.
- Put the style element in the document head.
- Rules inside it use the same CSS syntax as rules in a `.css` file.
- Internal CSS is handy for a small standalone example; shared site rules usually belong in an external file.

| [Previous: Connect a Stylesheet to an HTML Page](006-connect-a-stylesheet-to-an-html-page.md) | [Next: Add a Style Directly to an Element](008-add-a-style-directly-to-an-element.md) |
| --- | ---: |
## References

- [HTML style element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/style)
