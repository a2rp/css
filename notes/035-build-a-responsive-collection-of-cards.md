| [Previous: Understand the CSS Box Model](034-understand-the-css-box-model.md) | [Next: Draw Outlines Without Changing Box Size](036-draw-outlines-without-changing-box-size.md) |
| --- | ---: |

# 035 - Build a Responsive Collection of Cards

**Course section:** CSS box model  
**Prerequisites:** Chapters 028 to 034 - Spacing, sizing, and the box model  
**Core idea:** A card collection combines consistent padding, borders, corner shapes, and responsive sizing into reusable components.

---

## Project brief

Create **Tiny Atlas**, a responsive collection of field-guide cards for places to explore. Each card should present a place name, a short description, a category, and a link. Use box-model properties to keep the content comfortable and the cards consistent. Use original text and design choices.

## Plan the markup

```html
<main class="page-shell">
    <header class="page-intro">
        <p class="eyebrow">Tiny Atlas / Weekend routes</p>
        <h1>Find a quiet path</h1>
        <p>Short walks selected for slow mornings.</p>
    </header>

    <section class="place-grid" aria-label="Places to explore">
        <article class="place-card">
            <p class="place-card__type">Riverside</p>
            <h2>Willow Bend</h2>
            <p>A gentle loop beside the water and old trees.</p>
            <a href="#willow-bend">Explore the route</a>
        </article>
    </section>
</main>
```

Add at least three original cards. Each should have a heading, useful summary, category, and link. Keep the HTML structure consistent so one card rule can style every item.

## Set a box-sizing baseline

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}

body {
    margin: 0;
    color: #23302a;
    background-color: #f3f2eb;
    font-family: Arial, sans-serif;
}
```

With border-box sizing, card width calculations include padding and borders. Resetting the body margin removes the browser's default outside space so the page shell can control its own spacing.

## Lay out the cards

```css
.page-shell {
    width: min(100% - 2rem, 72rem);
    margin-inline: auto;
    padding-block: clamp(2rem, 6vw, 5rem);
}

.place-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
    gap: 1rem;
}
```

The grid creates as many columns as fit, while `gap` adds consistent space between cards. The `min(100%, 16rem)` prevents the minimum track size from forcing overflow on a very narrow container.

## Style each card

```css
.place-card {
    display: flex;
    min-height: 17rem;
    flex-direction: column;
    align-items: flex-start;
    padding: 1.25rem;
    border: 1px solid #c8d1c9;
    border-radius: 1rem;
    background-color: #fffefa;
}

.place-card__type {
    margin: 0 0 0.75rem;
    padding: 0.35rem 0.65rem;
    border-radius: 999px;
    background-color: #e5eee7;
}

.place-card h2 {
    margin: 0 0 0.5rem;
}
```

Padding keeps content away from the card edge. The border defines the card shape, and the radius softens its corners. A minimum height gives cards a shared floor without clipping longer descriptions.

## Project checklist

- Three or more cards use the same reusable structure.
- Cards have clear padding, border, radius, and spacing.
- Grid columns adapt to the available width without horizontal overflow.
- Content stays readable when card descriptions wrap to extra lines.
- Links are visibly interactive and have meaningful labels.

## Practice exercises

1. Add a second card using the same class names.
2. Increase card padding and describe which box area changed.
3. Add a border and explain how border-box sizing affects card width.
4. Replace card margins with grid `gap` between cards.
5. Add a minimum height without fixing the card height.
6. Add a maximum width to the page shell.
7. Create a pill-shaped category label with border radius.
8. Give cards a background distinct from the page surface.
9. Use a different border color for a featured card.
10. Test the grid at a narrow width and prevent horizontal overflow.
11. Add a longer description and check whether the card grows naturally.
12. Explain why a fixed height can be worse than min-height for text.
13. Change the card radius and compare the visual tone.
14. Use `margin-inline: auto` to center the page shell.
15. Add a focus-visible style to each card link.
16. Label card category with text as well as a color treatment.
17. Inspect a card's margin, border, padding, and content using developer tools.
18. Use a consistent spacing scale for all card internals.
19. Make the category chip's spacing with padding, not margin alone.
20. Review the page at mobile, tablet, and desktop widths.

## Coding challenges

### Challenge 1 - Tiny Atlas collection

Build the complete card collection with at least four original destinations, responsive grid columns, consistent box sizing, and useful links.

### Challenge 2 - Featured destination

Give one card a featured treatment using a stronger border and a small accent label. Keep the structure reusable and maintain clear text contrast.

### Challenge 3 - Content length test

Write cards with short and long summaries. Use min-height or layout alignment so the card collection remains tidy without clipping content.

### Challenge 4 - Narrow screen repair

Test the cards at a 320px viewport. Fix any overflow by reviewing shell width, grid minimums, padding, and long words.

### Challenge 5 - Box model annotation

Create a diagram or written explanation for one card that identifies its content, padding, border, and outside layout gap.

## Quick review

- Reusable card classes keep repeated components consistent.
- Padding separates card content from its border; grid gap separates cards.
- Border-box sizing makes declared widths include padding and border.
- Min-height can align short cards while allowing longer content to grow.
- Responsive grid minimums should not force narrow screens to overflow.

| [Previous: Understand the CSS Box Model](034-understand-the-css-box-model.md) | [Next: Draw Outlines Without Changing Box Size](036-draw-outlines-without-changing-box-size.md) |
| --- | ---: |
## References

- [Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
