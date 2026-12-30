| [Previous: Add Depth with CSS Perspective](143-add-depth-with-css-perspective.md) | [Next: Arrange Faces into a CSS Cube](145-arrange-faces-into-a-css-cube.md) |
| --- | ---: |

# 144 - Build an Interactive Flip Card

**Course section:** CSS visual surfaces and imagery  
**Prerequisites:** Chapter 143 - Add Depth with CSS Perspective  
**Core idea:** A flip card combines perspective, preserved 3D space, and backface visibility to show one of two faces.

---

## Markup with a native disclosure

Use a `details` element so the reveal can be operated without custom JavaScript:

```html
<details class="flip-card">
    <summary class="flip-card__trigger">Open field note</summary>
    <div class="flip-card__scene">
        <div class="flip-card__inner">
            <section class="flip-card__face flip-card__front">
                <h2>Trail marker</h2>
                <p>Select the disclosure to read the note.</p>
            </section>
            <section class="flip-card__face flip-card__back">
                <h2>Field note</h2>
                <p>A painted mark can help walkers follow a maintained route.</p>
            </section>
        </div>
    </div>
</details>
```

The summary is the visible control, and the disclosure state is exposed by native HTML. Both faces should contain understandable text. If the effect does not suit the content, use a regular disclosure instead.

## Position and rotate both faces

```css
.flip-card__scene {
    width: min(100%, 22rem);
    height: 16rem;
    perspective: 900px;
}

.flip-card__inner {
    position: relative;
    width: 100%;
    height: 100%;
    transform-style: preserve-3d;
    transition: transform 450ms ease;
}

.flip-card[open] .flip-card__inner {
    transform: rotateY(180deg);
}

.flip-card__face {
    position: absolute;
    inset: 0;
    display: grid;
    align-content: center;
    padding: 1.5rem;
    border: 1px solid #cbd5e1;
    border-radius: 1rem;
    backface-visibility: hidden;
}

.flip-card__front { background: #f0fdfa; }
.flip-card__back {
    background: #ecfeff;
    transform: rotateY(180deg);
}
```

## Style the trigger and motion preference

```css
.flip-card__trigger {
    width: fit-content;
    margin-block-end: 0.75rem;
    cursor: pointer;
}

.flip-card:focus-within .flip-card__trigger {
    outline: 3px solid #155eef;
    outline-offset: 3px;
}

@media (prefers-reduced-motion: reduce) {
    .flip-card__inner {
        transition: none;
    }
}
```

The disclosure still opens when animation is removed. Ensure the back face can be read and reached in the opened state.

## Exercises

1. Build the front and back faces with real headings and paragraphs.
2. Add a `details` and `summary` trigger.
3. Rotate the inner wrapper when the disclosure opens.
4. Hide the backface of each panel.
5. Try flipping around the X axis instead of Y.
6. Add a visible keyboard focus style to the summary.
7. Disable the transition for reduced motion.
8. Check the card at narrow width.
9. Confirm the back text remains selectable and readable.
10. Test the disclosure using only a keyboard.
11. Remove the transform and check that the information remains available.
12. Avoid placing interactive controls on both hidden faces without testing focus behavior.

## Coding challenges

### Challenge 1 - Fact card

Create a native disclosure card with a short fact on the reverse. Keep the content meaningful even when no flip animation runs.

### Challenge 2 - Horizontal flip

Change the card to rotate around the X axis. Adjust height and perspective until the effect remains clear.

### Challenge 3 - Motion-safe reveal

Add reduced-motion styles and verify that opening the disclosure still changes the visible content without relying on animation.

## Quick review

- A 3D flip needs a perspective scene and preserved transform space.
- Back and front faces are rotated in opposite directions.
- Native disclosure markup provides an operable toggle.
- Motion is decorative; the content must remain available without it.

| [Previous: Add Depth with CSS Perspective](143-add-depth-with-css-perspective.md) | [Next: Arrange Faces into a CSS Cube](145-arrange-faces-into-a-css-cube.md) |
| --- | ---: |
## References

- [backface-visibility](https://developer.mozilla.org/en-US/docs/Web/CSS/backface-visibility)
