| [Previous: Control Horizontal and Vertical Overflow](079-control-horizontal-and-vertical-overflow.md) | [Next: Stop Floats from Affecting Following Content](081-stop-floats-from-affecting-following-content.md) |
| --- | ---: |

# 080 - Wrap Text Around Elements with Float

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 079 - Control Horizontal and Vertical Overflow  
**Core idea:** Use float for the specific layout where text should wrap around an image or another floated object.

---

## Float an image to the inline start

The `float` property moves an element toward one side of its containing block and lets following inline content wrap around it:

```html
<article class="field-note">
    <img class="field-note__photo" src="garden.jpg" alt="A row of seedlings in a garden bed">
    <p>Young seedlings need consistent water and a little room for their leaves to spread.</p>
    <p>Check the soil each morning and water when its surface begins to dry.</p>
</article>
```

```css
.field-note__photo {
    float: inline-start;
    width: min(40%, 14rem);
    height: auto;
    margin-inline-end: 1rem;
    margin-block-end: 0.75rem;
}
```

`float: inline-start` follows writing direction. Physical values `left` and `right` are also common in older examples and always point to those physical sides.

## Float to the other side

Use `float: inline-end` when the text should wrap on the opposite side:

```css
.quote-portrait {
    float: inline-end;
    width: 8rem;
    margin-inline-start: 1rem;
    margin-block-end: 0.5rem;
}
```

The surrounding text flows beside the float and then uses the full available line width once it passes the floated element.

## Give the float sensible dimensions

An image with a large natural width can leave too little room for text. Set an appropriate width and use margins to separate the float from the text:

```css
.article-image {
    float: left;
    width: 12rem;
    max-width: 45%;
    height: auto;
    margin: 0 1rem 0.75rem 0;
}
```

If the text column becomes too narrow, reduce the float size or stop floating it at a small-screen breakpoint.

## Know when float is appropriate

Float is useful when text should flow around an image, pull quote, or small decorative object. Use flexbox or grid for general multi-column layouts, navigation bars, and card collections. Those layout systems give more direct control over item alignment and gaps.

## Practice exercises

1. Add an image to an article and float it to the left.
2. Add a margin between the image and nearby text.
3. Give the floated image a responsive width.
4. Change the float to `right` and compare the text flow.
5. Use `float: inline-start` with logical margins.
6. Use `float: inline-end` for a portrait next to a quote.
7. Add enough paragraphs to observe text wrapping beside and below the float.
8. Reduce the image width and observe how the text column changes.
9. Explain why float suits text wrapping but not a card grid.
10. Replace a float-based card row with flexbox.
11. Stop floating the image on a narrow viewport.
12. Compare physical `left` with logical `inline-start` in a right-to-left direction.
13. Check the image's alternative text and its relationship to the article.
14. Add block-end margin so the image does not touch the next paragraph.
15. Create a pull quote that text wraps around naturally.

## Coding challenges

### Challenge 1 - Garden field note

Create an article with a small garden image floated beside two or more paragraphs. Add responsive sizing and enough spacing to keep the text readable.

### Challenge 2 - Alternating editorial images

Create two short article sections. Float one image to the inline start and one to the inline end, then confirm their text wraps independently.

### Challenge 3 - Float or flex decision

Create a text-wrapped illustration and a three-card row. Use float for the wrapping illustration and flexbox or grid for the cards. Explain the different layout goals.

## Quick review

- A float moves an element to one side and allows inline content to wrap around it.
- Set a sensible width and margins on a floated image.
- Logical float and margin properties can follow writing direction.
- Text can wrap beside a float and return to full width below it.
- Use flexbox or grid for general interface layouts instead of floats.

| [Previous: Control Horizontal and Vertical Overflow](079-control-horizontal-and-vertical-overflow.md) | [Next: Stop Floats from Affecting Following Content](081-stop-floats-from-affecting-following-content.md) |
| --- | ---: |
## References

- [float](https://developer.mozilla.org/en-US/docs/Web/CSS/float)
