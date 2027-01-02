| [Previous: Include Padding in the Declared Box Size](031-include-padding-in-the-declared-box-size.md) | [Next: Set Minimum and Maximum Element Sizes](033-set-minimum-and-maximum-element-sizes.md) |
| --- | ---: |

# 032 - Set Element Width and Height

**Course section:** CSS box model  
**Prerequisites:** Chapters 030 and 031 - Padding and box sizing  
**Core idea:** `width` and `height` set an element's content dimensions, subject to its display type and box-sizing model.

---

## Set a width and height

Use CSS lengths such as pixels, rems, or percentages:

```css
.poster {
    width: 20rem;
    height: 12rem;
    padding: 1rem;
    border: 1px solid #9ca9a1;
}
```

The way padding and border contribute depends on `box-sizing`. Under the common `border-box` reset, the declared dimensions include both. Under `content-box`, they add outside the content dimensions.

## Fixed and flexible dimensions

A fixed pixel or rem width can be useful for a small control, but a fixed width can overflow a narrow screen. Percentage widths adapt to the containing block:

```css
.article {
    width: 80%;
}
```

`width: auto` is the initial value. For a normal block, auto width generally uses the available inline space, accounting for margins, padding, and borders. Inline elements such as a plain `span` do not behave like block boxes for ordinary width and height declarations. Set an appropriate display value when a component needs explicit dimensions.

## Let content determine height

For text-heavy sections, leaving `height` as `auto` lets the content determine how tall the box needs to be:

```css
.article-card {
    width: min(100%, 42rem);
    height: auto;
    padding: 1.25rem;
}
```

Fixed heights can clip or overflow content when text wraps, user zoom changes, or localization adds more words. Prefer natural height unless the design truly needs a fixed shape.

## Viewport units

Viewport units relate a size to the browser viewport. For example, `min-height: 100vh` can create a section at least as tall as the viewport. Modern dynamic viewport units such as `dvh` account more closely for changing browser controls on mobile:

```css
.welcome {
    min-height: 100vh;
    min-height: 100dvh;
}
```

Use viewport dimensions deliberately. A fixed `height: 100vh` can still overflow when content needs more space, while `min-height` allows the section to grow.

## Percent heights need a sizing context

A percentage height depends on the containing block's height. If the containing block does not have a definite height, a percentage height may behave like `auto`. A percentage width is commonly easier because block containers typically have a definite available width.

## Practice exercises

1. Set a panel width with rems and a height with pixels.
2. Change a fixed width to a percentage and inspect it at two viewport sizes.
3. Explain the default role of `width: auto` on a block element.
4. Leave a text card's height automatic and add more content.
5. Describe why fixed height can be risky for paragraphs.
6. Add `min-height: 100dvh` to a welcome section.
7. Explain how `min-height` differs from a fixed `height`.
8. Set a width on a `span`, then change its display to `inline-block` and compare.
9. Use `box-sizing: border-box` and calculate a panel's outer width.
10. Set a percentage height and identify whether its parent has a definite height.
11. Make a hero width fill its containing block without overflowing it.
12. Compare `width: 100%` with `width: auto` on a block.
13. Explain what `100dvh` measures.
14. Replace an unnecessary fixed height with padding and natural content flow.
15. Add a border to a fixed-size box and compare content-box and border-box.
16. Use viewport units for a short intro panel.
17. Test a fixed-width card at a narrow screen and correct horizontal overflow.
18. Create a square element using equal width and height.
19. Explain why height percentage may need a definite parent height.
20. Choose fixed, fluid, or automatic sizing for an image, button, and article.

## Coding challenges

### Challenge 1 - Responsive article

Create an article with a readable maximum width and natural height. Center it and ensure it fits on a narrow screen.

### Challenge 2 - Viewport introduction

Build an intro section that fills at least the viewport height but grows when its text wraps or content is enlarged.

### Challenge 3 - Fixed control sizing

Create a small square icon button with equal width and height. Keep its accessible name and visible focus state.

### Challenge 4 - Diagnose percentage height

Make a child with percentage height inside a parent that has no explicit height. Add a definite parent height and compare the result.

### Challenge 5 - Box sizing comparison

Build two equal-width panels with padding and borders. Use different box-sizing values and explain why their rendered dimensions differ.

## Quick review

- Width and height apply according to an element's display behavior.
- `auto` lets the browser use available space or content size.
- Fixed dimensions can overflow or clip content; natural height is often safer for text.
- `min-height` lets a section grow beyond its initial target.
- Percentage height depends on a definite containing-block height.

| [Previous: Include Padding in the Declared Box Size](031-include-padding-in-the-declared-box-size.md) | [Next: Set Minimum and Maximum Element Sizes](033-set-minimum-and-maximum-element-sizes.md) |
| --- | ---: |
## References

- [CSS sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_sizing)
