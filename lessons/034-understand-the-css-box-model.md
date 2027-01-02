| [Previous: Set Minimum and Maximum Element Sizes](033-set-minimum-and-maximum-element-sizes.md) | [Next: Build a Responsive Collection of Cards](035-build-a-responsive-collection-of-cards.md) |
| --- | ---: |

# 034 - Understand the CSS Box Model

**Course section:** CSS box model  
**Prerequisites:** Chapters 028 to 033 - Margins, padding, dimensions, and size constraints  
**Core idea:** Every CSS box has content, padding, border, and margin areas that work together to determine spacing and size.

---

## The four box areas

From the inside outward, an element's box contains:

1. **Content** - text, images, or child elements.
2. **Padding** - space between the content and border.
3. **Border** - the visible edge around content and padding.
4. **Margin** - transparent space outside the border.

```css
.box {
    width: 18rem;
    padding: 1rem;
    border: 2px solid #42634f;
    margin: 1.5rem;
}
```

With `content-box`, the content width is 18rem and the padding and border are added to the outer width. Margin adds space outside that border box.

## Calculate the outer size

For a content-box element, its horizontal border-box size is:

```text
content width + left and right padding + left and right border
```

For example, a 300px content width, 20px padding on each side, and a 2px border on each side gives an outer border-box width of 344px. Add margins to find the total space it occupies in a simple layout.

With `box-sizing: border-box`, the declared width already includes content, padding, and border. The content area shrinks to make room for the inner layers.

## Margin is outside the box

Margins do not receive the element's background. Adjacent vertical block margins may collapse in normal flow, so their visible gap may not equal their sum. Use flex or grid `gap` when spacing items in those layouts.

## Inspect the box in developer tools

Browser developer tools show the content, padding, border, and margin measurements around a selected element. Use the box model diagram to check whether an unexpected size comes from padding, border, margin, or the declared dimensions.

## Put the model to work

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}

.content-card {
    width: min(100%, 34rem);
    padding: 1.25rem;
    border: 1px solid #cad4ce;
    margin-inline: auto;
}
```

This common pattern makes width constraints easier to predict, puts breathing room inside the card, draws a border around it, and centers the card with auto inline margins.

## Practice exercises

1. Name the four box model areas from inside to outside.
2. Explain which areas receive the element's background.
3. Calculate the border-box width for 250px content, 12px horizontal padding, and 3px horizontal borders.
4. Calculate the total simple horizontal footprint when the previous box has 10px margins on both sides.
5. Explain how border-box changes the meaning of declared width.
6. Identify which area is transparent and outside the border.
7. Add a visible background to a padded card and note where it appears.
8. Use developer tools to inspect a selected element's box model.
9. Diagnose a card whose width exceeds its container because of content-box padding.
10. Apply the universal border-box sizing reset.
11. Identify the content area when a 300px border-box has 20px padding and 2px borders on both sides.
12. Explain why margins may not add together vertically.
13. Use flex `gap` to space items rather than relying on margins.
14. Label the box model layers on a diagram of a button.
15. Explain how a border affects the rendered dimensions.
16. Create a card with content, padding, border, and margin values.
17. Change its box-sizing and record the rendered outer size.
18. Identify whether a gap is caused by padding or margin.
19. Explain why `margin-inline: auto` centers a constrained block.
20. Inspect an element and list its content, padding, border, and margin measurements.

## Coding challenges

### Challenge 1 - Box model visualizer

Create a box with a distinct background, padding, border, and margin. Add labels that identify the four areas and make their boundaries easy to see.

### Challenge 2 - Width calculation card

Build a fixed-width card with known padding and border values. Calculate its expected size under content-box and border-box, then compare with developer tools.

### Challenge 3 - Fit a card row

Create three cards in a row. Use border-box sizing so the cards, padding, and borders fit inside the container without overflow.

### Challenge 4 - Find the unwanted gap

Create a page where spacing is larger than expected. Inspect margins and padding, identify the source, and revise the spacing without arbitrary offsets.

### Challenge 5 - Layout with a spacing system

Build a compact article layout using a consistent padding scale inside components and `gap` between layout items. Keep the box model easy to inspect.

## Quick review

- Content, padding, border, and margin form the box model from inside outward.
- Padding and border contribute to the outer size under content-box sizing.
- Border-box includes content, padding, and border in the declared dimensions.
- Margin sits outside and can collapse vertically in normal block flow.
- Developer tools can show which box area contributes to a sizing issue.

| [Previous: Set Minimum and Maximum Element Sizes](033-set-minimum-and-maximum-element-sizes.md) | [Next: Build a Responsive Collection of Cards](035-build-a-responsive-collection-of-cards.md) |
| --- | ---: |
## References

- [Introduction to the CSS box model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model/Introduction_to_the_CSS_box_model)
