| [Previous: Wrap Text Around Elements with Float](080-wrap-text-around-elements-with-float.md) | [Next: Create Classic Float-Based Layouts](082-create-classic-float-based-layouts.md) |
| --- | ---: |

# 081 - Stop Floats from Affecting Following Content

**Course section:** CSS positioning and overflow  
**Prerequisites:** Chapter 080 - Wrap Text Around Elements with Float  
**Core idea:** Use `clear` to move later content below a float and use `flow-root` when a parent should contain its floated children.

---

## Clear a following element

Floated content can affect later elements in the same flow. The `clear` property makes an element move below floats on the specified side:

```css
.section-end {
    clear: both;
}
```

The available values are `left`, `right`, `both`, and `none`. `both` clears floats on either side.

```html
<img class="article-photo" src="workbench.jpg" alt="Tools arranged on a workbench">
<p>Text wraps beside the image.</p>
<p class="section-end">This paragraph begins below the float.</p>
```

Use this when a specific following element should start after a floated object.

## Contain floats with `flow-root`

A parent with `display: flow-root` establishes a new block formatting context and contains its floated children:

```css
.article-section {
    display: flow-root;
    padding: 1rem;
    border: 1px solid #c4cdd6;
}
```

This is a straightforward modern way to make the parent include the height of its floats. It does not make later siblings clear a float beyond the parent.

## Understand the clearfix pattern

Older stylesheets often use a pseudo-element clearfix to contain floats:

```css
.clearfix::after {
    display: table;
    clear: both;
    content: "";
}
```

The generated pseudo-element is placed after the content and cleared below the floats. For new code, `flow-root` is usually simpler when the goal is just to contain floats.

## Know which problem you are solving

Use `clear` on a later block when that block must begin below the floated object. Use `flow-root` on the parent when the parent's background, border, or following content should account for all the floated children. These are related but different layout needs.

## Practice exercises

1. Float an image and place a paragraph beside it.
2. Add `clear: both` to a later heading.
3. Compare `clear: left` and `clear: right` with a float on each side.
4. Set a parent to `display: flow-root` and observe its height.
5. Remove `flow-root` and compare the parent's border around a float.
6. Explain the difference between clearing an element and containing a float.
7. Use `flow-root` on an article section with a floated image.
8. Add a following sibling and see whether it overlaps the float.
9. Add `clear: both` to the sibling and compare.
10. Recreate the old clearfix pseudo-element pattern.
11. Replace a clearfix with `flow-root` and compare the code.
12. Explain when `clear` should be placed on a footer or heading.
13. Add two floats on opposite sides and clear both.
14. Check that the parent background encloses its floated children.
15. Choose between `clear` and `flow-root` for three sample situations.

## Coding challenges

### Challenge 1 - Article with footer

Create an article with a floated image and text. Make the article contain the float, then add a footer that starts below the floated content.

### Challenge 2 - Two floated notes

Place one small image on each side of a text block. Add a section heading after the text and ensure it begins below both floats.

### Challenge 3 - Legacy cleanup

Build a component using a clearfix pseudo-element, then replace it with `flow-root`. Explain what problem both solutions address.

## Quick review

- `clear` moves a later block below floats on selected sides.
- `display: flow-root` contains floats within the parent.
- Clearing a sibling and containing a parent's floats solve different problems.
- A clearfix pseudo-element is a common older containment technique.
- Prefer `flow-root` for new code when the parent should enclose floated children.

| [Previous: Wrap Text Around Elements with Float](080-wrap-text-around-elements-with-float.md) | [Next: Create Classic Float-Based Layouts](082-create-classic-float-based-layouts.md) |
| --- | ---: |
## References

- [clear](https://developer.mozilla.org/en-US/docs/Web/CSS/clear)
