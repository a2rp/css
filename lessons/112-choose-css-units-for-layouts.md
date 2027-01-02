| [Previous: Number Nested Sections with CSS Counters](111-number-nested-sections-with-css-counters.md) | [Next: Size with Fixed CSS Units](113-size-with-fixed-css-units.md) |
| --- | ---: |

# 112 - Choose CSS Units for Layouts

**Course section:** CSS sizing and cascade  
**Prerequisites:** Chapter 111 - Number Nested Sections with CSS Counters  
**Core idea:** CSS units express sizes and distances; choosing a unit means choosing what that value should respond to.

---

## A value needs a unit

Many CSS properties accept a number followed by a unit. For example, `padding: 1rem` uses a length, while `opacity: 0.5` is unitless. A zero length can usually be written as `0`.

```css
.notice {
    width: 32rem;
    padding: 1.25rem;
    border: 1px solid #64748b;
    opacity: 1;
}
```

## The main unit families

| Family | Examples | Responds to |
| --- | --- | --- |
| Absolute lengths | `px`, `cm`, `mm`, `in`, `pt`, `pc` | Physical CSS reference units |
| Font-relative lengths | `em`, `rem`, `ch`, `ex`, `cap`, `ic` | Font metrics or font size |
| Viewport-relative lengths | `vw`, `vh`, `vi`, `vb`, `dvh`, `svh`, `lvh` | Viewport dimensions |
| Percentages | `%` | The containing context defined by the property |

## Pick units by intent

- Use `rem` for spacing and type sizes that should scale with the root font size.
- Use `%` when an element should be sized relative to its containing block.
- Use `ch` for approximate line lengths based on character width.
- Use viewport units for designs tied to the visible viewport, with care on mobile.
- Use `px` for fine details such as thin borders and small optical adjustments.

```css
.article {
    width: min(100% - 2rem, 68rem);
    margin-inline: auto;
    padding: clamp(1rem, 4vw, 3rem);
}

.article p {
    max-width: 68ch;
    font-size: 1rem;
    line-height: 1.6;
}
```

## Percentages depend on the property

`width: 50%` generally refers to half of the containing block's width. Percentage padding and margins have their own CSS sizing rules, so do not assume every percentage uses the same dimension. Check the relevant property's behavior when precision matters.

```css
.frame {
    width: min(100%, 50rem);
    margin-inline: auto;
}

.frame__media {
    width: 100%;
    aspect-ratio: 16 / 9;
}
```

## Fluid values with `clamp()`

`clamp(minimum, preferred, maximum)` constrains a value to a range. It is useful for type or spacing that grows gradually but must not become too small or too large.

```css
.page-title {
    font-size: clamp(1.8rem, 1.2rem + 3vw, 3.5rem);
}
```

The middle value is preferred, but the minimum and maximum provide guardrails. Test at narrow and wide viewports and at increased zoom.

## Avoid unitless nonzero lengths

Most length properties require a unit for nonzero values. `margin: 12` is invalid, while `margin: 12px` is valid. Some properties, such as `line-height`, intentionally accept a unitless number:

```css
.copy {
    font-size: 1rem;
    line-height: 1.5;
}
```

A unitless line-height multiplies the element's font size and is inherited as a ratio, which usually behaves better than a fixed length.

## Exercises

1. Set a card width using `rem` and compare it with a percentage width.
2. Limit a paragraph to about 65 characters using `ch`.
3. Use `clamp()` to make a heading scale between a minimum and maximum.
4. Set a border to one pixel and explain why this detail may use `px`.
5. Change the root font size and observe values expressed in `rem`.
6. Set a child font size in `em` and observe how nesting affects it.
7. Make a media frame fill its container while preserving a 16:9 ratio.
8. Test a `vw`-based font size at a narrow viewport.
9. Replace fixed padding with a responsive `clamp()` value.
10. Identify which CSS properties in a sample use unitless values.
11. Test a page at 200% browser zoom.
12. Explain why `width: 100vw` can sometimes cause horizontal overflow.

## Coding challenges

### Challenge 1 - Readable article width

Style an article with a centered maximum width, comfortable side padding, readable line length, and fluid heading size. Use at least three different unit families.

### Challenge 2 - Responsive card grid

Create cards that have a consistent gap and adapt to available space. Explain which values should be flexible and which should have a cap.

### Challenge 3 - Unit audit

Review a page stylesheet. Replace arbitrary fixed dimensions with units chosen by intent, then test on phone and desktop sizes.

## Quick review

- A unit should match the behavior you want from a value.
- `rem` follows the root font size; percentages follow a property's containing context.
- `ch` helps approximate text measure.
- `clamp()` provides fluid values with safe bounds.

| [Previous: Number Nested Sections with CSS Counters](111-number-nested-sections-with-css-counters.md) | [Next: Size with Fixed CSS Units](113-size-with-fixed-css-units.md) |
| --- | ---: |
## References

- [CSS values and units](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Values_and_units)
