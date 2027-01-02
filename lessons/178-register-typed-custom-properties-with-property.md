| [Previous: Adapt Custom Properties at Breakpoints](177-adapt-custom-properties-at-breakpoints.md) | [Next: Calculate Element Dimensions with Box Sizing](179-calculate-element-dimensions-with-box-sizing.md) |
| --- | ---: |

# 178 - Register Typed Custom Properties with @property

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 177 - Adapt Custom Properties at Breakpoints  
**Core idea:** The @property rule can register a custom property with a syntax, inheritance behavior, and initial value.

## Register a custom property

~~~css
@property --turn-angle {
    syntax: "<angle>";
    inherits: false;
    initial-value: 0deg;
}

.spinner {
    --turn-angle: 18deg;
    transform: rotate(var(--turn-angle));
}
~~~

The syntax descriptor tells the browser which kind of value the property accepts. The inherits descriptor controls whether it passes from parent to child. The initial-value descriptor supplies a valid default.

## Animate a registered value

Because the browser knows the registered value type, it can interpolate values of that type in supported implementations.

~~~css
@keyframes turn {
    from { --turn-angle: 0deg; }
    to { --turn-angle: 1turn; }
}

.spinner {
    animation: turn 4s linear infinite;
    transform: rotate(var(--turn-angle));
}
~~~

A regular unregistered custom property is generally treated as an untyped token sequence, so the browser cannot interpolate its internal value in the same way.

## Keep a fallback plan

Use a sensible declaration that still works if a feature is unavailable. Do not make essential content depend on an animation or registered token.

~~~css
.spinner {
    transform: rotate(0deg);
    transform: rotate(var(--turn-angle, 0deg));
}
~~~

The second declaration is ignored if its value cannot be parsed. Check target browser support before relying on @property for a required effect.

## Exercises

1. Register an angle custom property.
2. Set inherits to false and compare a child element.
3. Add a valid initial value.
4. Try an invalid angle and inspect what happens.
5. Animate between two angles.
6. Compare with an unregistered custom property.
7. Add a fallback to var().
8. Keep the non-animated state meaningful.
9. Register a length token for a simple effect.
10. Read each descriptor and explain its purpose.
11. Check support for the browsers you target.
12. Avoid registering a property when ordinary tokens are sufficient.

## Coding challenges

### Challenge 1 - Rotating marker

Register an angle token and animate a marker smoothly through a full turn. Keep the animation decorative.

### Challenge 2 - Expanding underline

Register a percentage or length token and animate an underline from zero to full width. Add a static fallback.

### Challenge 3 - Inheritance experiment

Create a parent and child with the same custom property. Compare the rendered result with inherits set to true and false.

## Quick review

- @property registers a custom property with a declared syntax.
- Its descriptors control syntax, inheritance, and initial value.
- Typed custom properties can support interpolation.
- Provide a useful fallback and verify browser support.

| [Previous: Adapt Custom Properties at Breakpoints](177-adapt-custom-properties-at-breakpoints.md) | [Next: Calculate Element Dimensions with Box Sizing](179-calculate-element-dimensions-with-box-sizing.md) |
| --- | ---: |
## References

- [@property](https://developer.mozilla.org/en-US/docs/Web/CSS/@property)
