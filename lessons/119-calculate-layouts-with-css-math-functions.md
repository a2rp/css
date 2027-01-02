| [Previous: Use Important Declarations Carefully](118-use-important-declarations-carefully.md) | [Next: Keep CSS Rendering Efficient](120-keep-css-rendering-efficient.md) |
| --- | ---: |

# 119 - Calculate Layouts with CSS Math Functions

**Course section:** CSS sizing and cascade  
**Prerequisites:** Chapter 118 - Use Important Declarations Carefully  
**Core idea:** CSS math functions combine lengths, percentages, and custom properties to create flexible values with clear bounds.

---

## `calc()` for a calculation

`calc()` evaluates a mathematical expression where CSS accepts a compatible value. Operators `+` and `-` need whitespace around them.

```css
.content {
    width: calc(100% - 2rem);
    margin-inline: auto;
}
```

You can combine compatible units, such as a percentage with a length. The browser resolves the percentage in its layout context.

## `min()` and `max()` for limits

`min()` chooses the smallest of its values, while `max()` chooses the largest:

```css
.page-shell {
    width: min(100% - 2rem, 72rem);
    margin-inline: auto;
}

.floating-control {
    inset-block-end: max(1rem, env(safe-area-inset-bottom));
}
```

The first rule leaves side space on a small viewport and caps the width on a large one. The second uses at least one rem while allowing for a device safe area.

## `clamp()` for a bounded fluid value

`clamp(minimum, preferred, maximum)` keeps a value inside a range:

```css
.headline {
    font-size: clamp(2rem, 1.25rem + 3vw, 4rem);
}
```

The preferred expression can grow with viewport width, but the minimum and maximum keep it controlled.

## Reuse calculations with custom properties

```css
:root {
    --page-gutter: clamp(1rem, 4vw, 3rem);
    --content-max: 74rem;
}

.layout {
    width: min(calc(100% - 2 * var(--page-gutter)), var(--content-max));
    margin-inline: auto;
}
```

Custom properties make repeated values easier to maintain. Check that substituted values produce valid CSS for the property using them.

## Grid sizing with math functions

```css
.cards {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(min(100%, 16rem), 1fr)
    );
    gap: clamp(0.75rem, 2vw, 1.5rem);
}
```

This lets cards fill available columns while avoiding a minimum width that would overflow a very narrow container.

## Keep expressions readable

Math functions help express intent, but deeply nested calculations are hard to debug. Prefer named custom properties for shared design values and break complicated layouts into container, grid, and item rules.

## Exercises

1. Make a container fill its parent with a one-rem gutter.
2. Add a maximum width using `min()`.
3. Set a minimum control height using `max()`.
4. Make a heading grow fluidly with `clamp()`.
5. Change the minimum and maximum and compare the result.
6. Create one custom property for page gutters.
7. Use `calc()` to subtract a fixed sidebar from a flexible area.
8. Build a grid with a minimum card width that cannot exceed the container width.
9. Add a safe-area inset to a bottom-fixed control.
10. Inspect a calculation that becomes invalid after a custom property substitution.
11. Simplify a long nested expression by naming its parts.
12. Test each layout at narrow width, wide width, and 200% zoom.

## Coding challenges

### Challenge 1 - Adaptive article shell

Create a centered content shell with bounded width and fluid gutters. Use at least one custom property and one math function.

### Challenge 2 - Flexible card grid

Build a responsive card grid with `repeat()`, `auto-fit`, and `minmax()`. Ensure one card can fill a narrow viewport without horizontal scrolling.

### Challenge 3 - Fluid type scale

Create three heading sizes with `clamp()`. Give each a sensible minimum and maximum, then check intermediate viewport sizes.

## Quick review

- `calc()` combines compatible CSS values.
- `min()` and `max()` choose bounds from their arguments.
- `clamp()` sets minimum, preferred, and maximum values.
- Named custom properties make repeated calculations easier to maintain.

| [Previous: Use Important Declarations Carefully](118-use-important-declarations-carefully.md) | [Next: Keep CSS Rendering Efficient](120-keep-css-rendering-efficient.md) |
| --- | ---: |
## References

- [CSS math functions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_values_and_units#functions)
