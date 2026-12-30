| [Previous: Load a Google Font for a Page](053-load-a-google-font-for-a-page.md) | [Next: Set Several Font Properties with Shorthand](055-set-several-font-properties-with-shorthand.md) |
| --- | ---: |

# 054 - Pair Fonts with a Clear Visual Purpose

**Course section:** CSS text and typography  
**Prerequisites:** Chapters 048 to 053 - Font families, fallbacks, and hosted fonts  
**Core idea:** A font pairing combines typefaces that create a useful hierarchy while keeping the page readable and coherent.

---

## Give each family a role

A common approach is to use one family for headings and another for body copy:

```css
:root {
    --font-display: Georgia, "Times New Roman", serif;
    --font-body: Arial, Helvetica, sans-serif;
}

h1,
h2 {
    font-family: var(--font-display);
}

body {
    font-family: var(--font-body);
}
```

The contrast between serif and sans-serif can create hierarchy. Two families from different categories are not automatically a good pairing; compare their shapes, weight, proportions, and tone.

## Pair by contrast or similarity

Two fonts can work together because they contrast clearly, or because they share visual traits while serving distinct roles. A display face can be expressive while the body face stays neutral. Avoid choosing two fonts that compete equally for attention.

## Use size and weight as well as family

Hierarchy does not require many fonts. Size, weight, line-height, and spacing can distinguish titles and body copy while one family remains consistent:

```css
body { font-size: 1rem; line-height: 1.6; }
h1 { font-size: clamp(2rem, 5vw, 3.5rem); line-height: 1.05; }
h2 { font-size: 1.5rem; font-weight: 650; }
```

The browser can select a nearby weight if a family does not include the requested value. Check the actual available font faces and the rendered hierarchy.

## Keep fallback behavior consistent

Give each role its own fallback stack:

```css
:root {
    --font-display: "Palatino Linotype", Georgia, serif;
    --font-body: "Segoe UI", Arial, sans-serif;
}
```

If the preferred fonts fail, the fallback categories should still create a readable page. Test the page with a fallback active, since the relative sizes and line breaks may change.

## Practice exercises

1. Assign one family to headings and another to body text.
2. Create a serif and sans-serif pairing with fallbacks.
3. Explain what role each typeface serves in a pairing.
4. Compare two fonts that contrast strongly.
5. Compare two fonts that share similar proportions.
6. Use only one family and build hierarchy with size and weight.
7. Keep two families from competing for attention.
8. Add fallback stacks for display and body roles.
9. Test a pairing after disabling the preferred font.
10. Check body copy line length and line-height with the selected family.
11. Create a heading scale without adding another family.
12. Explain why two serif families may or may not pair well.
13. Use a monospace family only for code or data.
14. Remove an unnecessary third typeface from a design.
15. Compare the mood created by a serif heading with a sans-serif body.
16. Check whether the display font remains legible at small sizes.
17. Use font weight to reinforce hierarchy within one family.
18. Adjust a pairing that has similar weight and shape in every role.
19. Document the purpose of each family token in a stylesheet.
20. Test your pairing at desktop, mobile, and browser zoom settings.

## Coding challenges

### Challenge 1 - Editorial pairing

Create an editorial page with a distinctive display heading family and a highly readable body family. Add fallbacks and test the page if either preferred face is unavailable.

### Challenge 2 - One-family hierarchy

Build a page using one family only. Establish hierarchy with size, weight, line-height, and spacing, then compare it with a two-family version.

### Challenge 3 - Pairing specimen

Create three specimens, each with a heading and paragraph pairing. Label the role of each family and select the most coherent pair for your page.

### Challenge 4 - Fallback pairing

Temporarily disable each chosen font in turn. Adjust the fallback stack and layout so headings and paragraphs remain distinct and readable.

### Challenge 5 - Typography tokens

Define custom properties for display, body, and code families. Use no more families than necessary and apply each token consistently.

## Quick review

- Give each typeface a clear role.
- Font pairings can contrast or share visual traits, but should not compete.
- Size, weight, line-height, and spacing can create hierarchy without extra families.
- Add fallbacks for each role and check how the page looks when they are used.

| [Previous: Load a Google Font for a Page](053-load-a-google-font-for-a-page.md) | [Next: Set Several Font Properties with Shorthand](055-set-several-font-properties-with-shorthand.md) |
| --- | ---: |
## References

- [Web fonts](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling/Web_fonts)
