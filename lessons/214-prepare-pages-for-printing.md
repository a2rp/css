| [Previous: Control Scrolling with CSS](213-control-scrolling-with-css.md) | [All chapters](./) |
| --- | ---: |

# 214 - Prepare Pages for Printing

**Course section:** Modern CSS and reusable layouts  
**Prerequisites:** Chapter 213 - Control Scrolling with CSS  
**Core idea:** Print styles adapt a page for paper or PDF by removing interface-only elements, improving text flow, and controlling page breaks.

## Add print-only rules

~~~css
@media print {
    body {
        color: #000;
        background: #fff;
        font: 12pt / 1.45 Georgia, serif;
    }

    .site-header,
    .site-footer,
    .screen-only,
    button {
        display: none;
    }

    main {
        width: auto;
        max-width: none;
        margin: 0;
    }

    a {
        color: inherit;
        text-decoration: underline;
    }
}
~~~

The print media query applies when the document is printed or rendered as a print preview. Keep the core content visible and readable. Hide controls that have no meaning on paper, but do not hide information just because it is interactive on screen.

## Set page dimensions and margins

~~~css
@page {
    size: A4;
    margin: 1.6cm;
}
~~~

The @page rule can set page size and margins. Printer settings may still affect the final output, so preview and test real document content.

## Manage page breaks

~~~css
.chapter-title {
    break-after: avoid;
}

figure,
.callout {
    break-inside: avoid;
}

.new-section {
    break-before: page;
}
~~~

Break properties guide where content moves between printed pages. They are best-effort when a block is taller than the printable page area.

## Make links and color useful on paper

Readers of a printed page cannot follow an ordinary hyperlink by clicking it. For important external links, a print-only rule can reveal the destination after the link text.

~~~css
@media print {
    a[href^="http"]::after {
        content: " (" attr(href) ")";
        overflow-wrap: anywhere;
        font-size: 0.85em;
    }
}
~~~

Avoid revealing long tracking URLs or private destinations. Background colors and images may not print, so ensure text, borders, and meaning do not depend on them. Use print-color-adjust only when preserving a specific color is essential, and remember printer settings can override it.

## Exercises

1. Add an @media print block.
2. Hide navigation that has no print purpose.
3. Set black text on a white background.
4. Remove fixed screen widths and shadows.
5. Add @page margins.
6. Keep a heading with the content that follows.
7. Prevent a short figure from splitting.
8. Start a major section on a new page.
9. Reveal useful external link destinations.
10. Check long URLs for overflow.
11. Preview in the browser print dialog.
12. Confirm important information does not rely on background color.

## Coding challenges

### Challenge 1 - Printable article

Create print styles for an article page. Hide the site navigation, keep the article, and use comfortable paper margins.

### Challenge 2 - Report page breaks

Style a report with chapters and figures. Keep headings near their content and avoid splitting short figures across pages.

### Challenge 3 - Screen and print comparison

Build a page with interactive controls and a printable summary. Decide which content should disappear, remain, or change for print.

## Quick review

- @media print applies styles to printed output.
- @page controls page size and margins.
- break properties guide page boundaries.
- Preview the result and keep essential content available without screen styling.

| [Previous: Control Scrolling with CSS](213-control-scrolling-with-css.md) | [All chapters](./) |
| --- | ---: |
## References

- [Printing](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Printing)
