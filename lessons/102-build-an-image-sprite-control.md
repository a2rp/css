| [Previous: Build a Responsive Image Gallery](101-build-a-responsive-image-gallery.md) | [Next: Match Elements with Attribute Selectors](103-match-elements-with-attribute-selectors.md) |
| --- | ---: |

# 102 - Build an Image Sprite Control

**Course section:** CSS images and navigation  
**Prerequisites:** Chapter 101 - Build a Responsive Image Gallery  
**Core idea:** Use one sprite image as a background and shift its position to show a chosen icon inside a fixed-size element.

---

## Understand a sprite sheet

An image sprite is a single image containing multiple small graphics. CSS shows only a selected region by setting the element's size and shifting the background position:

```css
.sprite-icon {
    display: inline-block;
    width: 2rem;
    height: 2rem;
    background-image: url("/images/interface-sprite.png");
    background-repeat: no-repeat;
}
```

The element acts like a window onto the larger image. The full sprite image should be arranged in a known grid so each icon has predictable coordinates.

## Select a sprite cell

Suppose the sheet has 32 pixel square icons in one row. The first icon begins at `0 0`, the next at `-32px 0`, and the next at `-64px 0`:

```css
.sprite-icon--home {
    background-position: 0 0;
}

.sprite-icon--search {
    background-position: -32px 0;
}

.sprite-icon--account {
    background-position: -64px 0;
}
```

Negative offsets move the image behind the fixed-size window. Adjust both coordinates for sprites arranged in multiple rows.

## Keep the icon accessible

If the icon decorates visible link text, mark the sprite span as hidden from assistive technology:

```html
<a href="account.html">
    <span class="sprite-icon sprite-icon--account" aria-hidden="true"></span>
    <span>Account</span>
</a>
```

If an icon is the only visible content, give the link or button an accessible name in HTML. The background image itself is not a reliable text alternative.

## Create a high-resolution sprite

For a sprite image drawn at twice the rendered size, scale the background image to its intended display size:

```css
.sprite-icon--retina {
    background-image: url("/images/interface-sprite@2x.png");
    background-size: 6rem 2rem;
}
```

The background size must reflect the whole sheet's display dimensions, while the element's width and height remain the size of one icon.

## Know when to use a sprite

Sprites are useful when maintaining an existing site or when a fixed set of small raster icons is already packaged as one image. For new interfaces, individual SVGs, CSS-drawn shapes, or an icon system may be easier to maintain and scale.

## Practice exercises

1. Create a sprite image with three icons in a row.
2. Set the icon window to the dimensions of one sprite cell.
3. Select the first icon with `background-position: 0 0`.
4. Shift the background to reveal a second icon.
5. Add a third class for an icon in another row.
6. Explain how negative background offsets move the sprite image.
7. Add a sprite icon beside visible link text.
8. Hide the decorative sprite span from assistive technology.
9. Add an accessible name to an icon-only button.
10. Use a 2x sprite and set `background-size`.
11. Check that the element window does not show part of the neighboring icon.
12. Add a background color temporarily to inspect the sprite window.
13. Explain when an SVG may be easier than a raster sprite.
14. Build a small toolbar with multiple sprite icons.
15. Change the sprite coordinates and identify the displayed cell.

## Coding challenges

### Challenge 1 - Sprite toolbar

Create a toolbar with home, search, and account sprites. Give each control visible text or an accessible name and keep the sprite decorative.

### Challenge 2 - Two-row sprite sheet

Build a sprite sheet with two rows and three columns. Write classes that reveal each cell and document the coordinates used.

### Challenge 3 - Sprite migration decision

Compare a sprite sheet with individual SVG icons for the same toolbar. Describe how dimensions, color changes, accessibility, and maintenance differ.

## Quick review

- A sprite sheet stores multiple images in one larger image.
- Element dimensions create a window that reveals one icon.
- `background-position` shifts the sprite to the selected cell.
- Background icons do not provide accessible text alternatives.
- Choose sprites when they fit the asset and maintenance needs of the project.

| [Previous: Build a Responsive Image Gallery](101-build-a-responsive-image-gallery.md) | [Next: Match Elements with Attribute Selectors](103-match-elements-with-attribute-selectors.md) |
| --- | ---: |
## References

- [background-position](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position)
