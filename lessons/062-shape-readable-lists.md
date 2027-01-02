| [Previous: Build Clear Link Buttons](061-build-clear-link-buttons.md) | [Next: Build a Responsive Navigation Menu](063-build-a-responsive-navigation-menu.md) |
| --- | ---: |

# 062 - Shape Readable Lists

**Course section:** CSS links and lists  
**Prerequisites:** Chapter 061 - Build Clear Link Buttons  
**Core idea:** Use list styles to make ordered, unordered, and nested information easier to scan without changing its HTML meaning.

---

## Choose a list for the information

Use an unordered list when item order does not matter and an ordered list when the sequence matters. CSS changes how markers look, not what the elements mean:

```html
<ul class="supplies">
    <li>Notebook</li>
    <li>Pen</li>
    <li>Reusable bottle</li>
</ul>

<ol class="steps">
    <li>Open the editor</li>
    <li>Write the markup</li>
    <li>Preview the page</li>
</ol>
```

## Change marker shapes

The `list-style-type` property selects a marker style. Common unordered values include `disc`, `circle`, and `square`. Ordered lists can use `decimal`, `lower-alpha`, `upper-alpha`, `lower-roman`, or `upper-roman`:

```css
.supplies {
    list-style-type: square;
}

.steps {
    list-style-type: upper-roman;
}
```

Choose markers that remain easy to identify. A decorative marker should not make the list harder to read.

## Place markers inside or outside

The `list-style-position` property controls whether a marker sits outside the text block or lines up inside it:

```css
.outside-list {
    list-style-position: outside;
}

.inside-list {
    list-style-position: inside;
}
```

With `inside`, wrapped lines start under the marker area. With `outside`, wrapped lines align with the text of the first line. Compare both with long list items before choosing.

## Style the marker itself

The `::marker` pseudo-element can style the marker's text properties and color:

```css
.steps li::marker {
    color: #146b55;
    font-weight: 700;
}
```

Use the parent list to adjust indentation with padding:

```css
.steps {
    padding-inline-start: 2rem;
}
```

Avoid removing markers from lists that carry list meaning unless the layout clearly identifies every item as part of a list.

## Style nested lists

Each nested list can have its own marker type and spacing:

```html
<ul class="topics">
    <li>Structure
        <ul>
            <li>Headings</li>
            <li>Paragraphs</li>
        </ul>
    </li>
    <li>Presentation</li>
</ul>
```

```css
.topics {
    list-style-type: square;
}

.topics ul {
    margin-block: 0.5rem;
    list-style-type: circle;
}
```

Keep the nesting shallow enough to scan. If the items are not truly subordinate, make separate lists with headings instead.

## Use an image marker carefully

CSS can specify an image marker, but it needs a text fallback and may not suit every item:

```css
.featured-list {
    list-style-type: square;
    list-style-image: url("/images/check-mark.svg");
}
```

For a custom icon that needs careful sizing or meaningful accessible text, put the icon in the HTML and keep the actual item as an `li`. A small decorative marker should not replace the item content.

## Practice exercises

1. Write an unordered list of four supplies.
2. Write an ordered list of steps that must happen in sequence.
3. Change an unordered marker to `square`.
4. Change an ordered marker to `lower-alpha`.
5. Compare `inside` and `outside` marker positions with a wrapped line.
6. Change list indentation with `padding-inline-start`.
7. Color list markers with `::marker`.
8. Make ordered markers bold while leaving item text regular.
9. Create a nested list with a different child marker.
10. Explain why CSS marker styles do not change list meaning.
11. Create a long list item and compare how wrapped lines align.
12. Add spacing between items without changing marker position.
13. Review a list with no visible markers and decide whether its structure is clear.
14. Try a custom list marker image and provide a fallback marker type.
15. Build a checklist with clear text labels and consistent spacing.

## Coding challenges

### Challenge 1 - Learning path

Create an ordered learning path with at least five steps. Style the numbers, set readable indentation, and make wrapped steps easy to follow.

### Challenge 2 - Topic outline

Build a nested unordered outline with three main topics and two subtopics for each. Use different marker styles and spacing at each level.

### Challenge 3 - Supply checklist

Create a list of supplies for a small project. Style the markers and item spacing while keeping every item as a meaningful list item in HTML.

## Quick review

- Use `ul` when order is not important and `ol` when it is.
- `list-style-type` changes the marker style.
- `list-style-position` changes how markers align with wrapped text.
- `::marker` styles the marker without replacing the list item.
- Preserve list semantics when removing or replacing visual markers.

| [Previous: Build Clear Link Buttons](061-build-clear-link-buttons.md) | [Next: Build a Responsive Navigation Menu](063-build-a-responsive-navigation-menu.md) |
| --- | ---: |
## References

- [list-style](https://developer.mozilla.org/en-US/docs/Web/CSS/list-style)
