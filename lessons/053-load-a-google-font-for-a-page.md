| [Previous: Choose Responsive Font Sizes](052-choose-responsive-font-sizes.md) | [Next: Pair Fonts with a Clear Visual Purpose](054-pair-fonts-with-a-clear-visual-purpose.md) |
| --- | ---: |

# 053 - Load a Google Font for a Page

**Course section:** CSS text and typography  
**Prerequisites:** Chapters 048 to 052 - Font families, fallbacks, styles, and sizes  
**Core idea:** A hosted font can be loaded with a stylesheet link, then used with a local fallback stack in CSS.

---

## Add a hosted font stylesheet

Place the font stylesheet link in the HTML document's `<head>`. This example requests Roboto weights 400, 500, and 700:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link
    href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap"
    rel="stylesheet"
>
```

The first two lines can help the browser establish connections to the font service. The stylesheet link requests the chosen family and weights. `display=swap` allows fallback text to display while the custom font loads.

## Use the family in CSS

```css
body {
    font-family: Roboto, Arial, sans-serif;
    font-weight: 400;
}

h1,
h2 {
    font-weight: 700;
}
```

Always keep fallback families. The remote stylesheet or font file may be blocked, unavailable, or delayed, and the page should remain usable.

## Request only the weights you use

Avoid requesting every style and weight when a page uses only a few. Smaller font requests can reduce the amount of data the browser needs. If the page uses regular and bold, request those weights and set matching CSS values.

```css
.body-copy { font-weight: 400; }
.section-title { font-weight: 700; }
```

## External font loading tradeoffs

Hosted fonts require a network request to another service. Consider privacy, reliability, licensing, performance, and the needs of your audience before choosing a remote font. A system font stack avoids that request. Follow the font provider's current terms and use only font files you are allowed to use.

## Test the fallback

Temporarily disable the network or the hosted font request. Confirm that the local fallback stack still renders legible text and that the layout does not depend on the remote font's exact metrics.

## Practice exercises

1. Add a hosted font stylesheet link inside the HTML head.
2. Add preconnect hints for the font stylesheet and font file origins.
3. Set a CSS font-family stack with a hosted family and local fallbacks.
4. Request only regular and bold font weights.
5. Explain what `display=swap` helps the browser do.
6. Disable the font request and verify fallback text remains readable.
7. Set body text to weight 400 and headings to weight 700.
8. Explain why a font link belongs in the document head.
9. Compare a remote font with a system-ui stack.
10. Remove an unused font weight from a request.
11. Check whether the custom font changes line wrapping.
12. Explain why remote font availability should not be assumed.
13. Keep an appropriate generic family as the final fallback.
14. Inspect the network panel to confirm the stylesheet and font files load.
15. Consider privacy implications of contacting an external font service.
16. Test a page with the browser offline.
17. Use one hosted font for body and heading text.
18. Replace a fixed-width control that clips after the font loads.
19. Explain how requesting multiple unnecessary styles affects the request.
20. Document which weights the design actually uses.

## Coding challenges

### Challenge 1 - Hosted type specimen

Load one hosted font and display it at regular, medium, and bold weights. Include a local fallback stack and verify the page with the font request disabled.

### Challenge 2 - Two-family page

Use one hosted family for headings and a local system stack for body text. Keep the number of requested font files small and the visual hierarchy clear.

### Challenge 3 - Network fallback test

Build a page that stays readable when the hosted font fails to load. Test the fallback and revise any fixed dimensions that break with different font metrics.

### Challenge 4 - Performance review

Inspect your requested font styles and remove weights and families that are not used by the page.

### Challenge 5 - Loading comparison

Compare a page using a hosted font with one using only system fonts. Note the visual benefit, network cost, and fallback behavior of each.

## Quick review

- A hosted font can be requested with a stylesheet link in the HTML head.
- Use the requested family in CSS and keep local fallbacks.
- Request only the families and weights the page uses.
- External font services create network requests and should be considered for privacy and reliability.
- Test the page when the custom font is unavailable.

| [Previous: Choose Responsive Font Sizes](052-choose-responsive-font-sizes.md) | [Next: Pair Fonts with a Clear Visual Purpose](054-pair-fonts-with-a-clear-visual-purpose.md) |
| --- | ---: |
## References

- [Google Fonts CSS API](https://developers.google.com/fonts/docs/css2)
