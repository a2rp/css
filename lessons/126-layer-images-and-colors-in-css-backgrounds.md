| [Previous: Decorate Frames with Border Images](125-decorate-frames-with-border-images.md) | [Next: Size CSS Background Images](127-size-css-background-images.md) |
| --- | ---: |

# 126 - Layer Images and Colors in CSS Backgrounds

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 125 - Decorate Frames with Border Images  
**Core idea:** An element can have multiple background layers, each with its own image, position, size, repeat, and origin settings.

---

## Multiple background layers

Separate background images with commas. The first listed image is painted closest to the user, above later images and the background color.

```css
.cover {
    background-image:
        linear-gradient(rgb(10 20 30 / 65%), rgb(10 20 30 / 10%)),
        url("/images/mountain-trail.jpg");
}
```

The gradient adds a dark overlay so text can remain readable. Keep text in HTML rather than embedding words in an image.

## Set properties per layer

Comma-separated values line up by layer. If fewer values are supplied than there are images, values are repeated according to the property's rules.

```css
.cover {
    background-image:
        linear-gradient(rgb(0 0 0 / 50%), transparent),
        url("/images/coast.jpg");
    background-position: center, center;
    background-size: cover, cover;
    background-repeat: no-repeat, no-repeat;
}
```

The `background` shorthand can set multiple layers too, but it resets other background longhands. Use longhands when teaching or when readability matters.

## Use a color underneath

`background-color` is painted below all background images. It can provide a fallback color while an image loads or if it is unavailable:

```css
.hero {
    background-color: #203c34;
    background-image:
        linear-gradient(90deg, rgb(15 28 23 / 78%), transparent),
        url("/images/forest-path.jpg");
    background-position: center, center;
    background-size: cover, cover;
}
```

## Decorative patterns

```css
.notice {
    background-color: #f5f0df;
    background-image:
        radial-gradient(circle, rgb(75 65 40 / 18%) 1px, transparent 1.5px),
        linear-gradient(135deg, rgb(255 255 255 / 40%), transparent);
    background-position: 0 0, center;
    background-size: 18px 18px, cover;
    background-repeat: repeat, no-repeat;
}
```

Keep decorative backgrounds subtle enough that foreground text remains readable.

## Background images are not content

CSS background images do not provide alternative text. Use an HTML `img` when the image conveys information. Use a CSS background for decoration or for visual layering behind real content.

## Exercises

1. Place a gradient above a photo using two background layers.
2. Reverse the layer order and compare the result.
3. Add a fallback background color.
4. Set different positions for two layers.
5. Use a repeated pattern above a non-repeating photo.
6. Set the size separately for each layer.
7. Add readable HTML text over a background image.
8. Replace a meaningful CSS background with an HTML image and alt text.
9. Make a decorative gradient without an image asset.
10. Compare a shorthand background declaration with longhands.
11. Check that the image overlay provides adequate text contrast.
12. Disable background images and confirm that important content remains.

## Coding challenges

### Challenge 1 - Story cover

Build a story cover with a photo, a gradient overlay, a fallback color, and an HTML heading that stays readable at different crop positions.

### Challenge 2 - Layered pattern card

Create a card with two CSS-generated background layers. Make one repeat and one cover the entire card.

### Challenge 3 - Background or image decision

Design a page with one informative image and one decorative image. Use HTML and CSS appropriately and explain the difference in accessibility.

## Quick review

- The first background image layer is painted on top.
- Layer values are comma-separated and associated by position.
- A background color sits below the image layers.
- Put informative images in HTML so they can have text alternatives.

| [Previous: Decorate Frames with Border Images](125-decorate-frames-with-border-images.md) | [Next: Size CSS Background Images](127-size-css-background-images.md) |
| --- | ---: |
## References

- [Multiple background layers](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_backgrounds_and_borders/Using_multiple_backgrounds)
