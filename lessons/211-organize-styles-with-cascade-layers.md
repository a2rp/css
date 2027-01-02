| [Previous: Use Logical Properties for Different Writing Directions](210-use-logical-properties-for-different-writing-directions.md) | [Next: Nest Related CSS Rules](212-nest-related-css-rules.md) |
| --- | ---: |

# 211 - Organize Styles with Cascade Layers

**Course section:** Modern CSS and reusable layouts  
**Prerequisites:** Chapter 210 - Use Logical Properties for Different Writing Directions  
**Core idea:** Cascade layers let a stylesheet set priority groups for rules, reducing the need to fight specificity when styles come from different parts of a project.

## Declare a layer order

~~~css
@layer reset, base, components, utilities;
~~~

This statement establishes the order before rules are added. For normal declarations, later layers have higher priority than earlier layers. Normal declarations outside all named layers have priority over normal declarations inside layers.

## Put styles in layers

~~~css
@layer reset {
    *,
    *::before,
    *::after {
        box-sizing: border-box;
    }
}

@layer base {
    body {
        margin: 0;
        color: #203039;
        font-family: system-ui, sans-serif;
    }
}

@layer components {
    .notice {
        padding: 1rem;
        border: 1px solid #9aabb4;
    }
}

@layer utilities {
    .text-center {
        text-align: center;
    }
}
~~~

The layer order controls priority between layers before selector specificity is compared. Specificity still decides between competing selectors in the same layer.

## Isolate third-party styles

~~~css
@import url("/styles/vendor.css") layer(vendor);

@layer reset, vendor, base, components, utilities;
~~~

A vendor layer can make library rules easier to override with later project layers. If importing a stylesheet into a layer, place the import before ordinary style rules, following CSS import syntax requirements.

## Understand important declarations

The priority order for important declarations reverses the layer order. Important declarations in earlier layers outrank important declarations in later layers. Unlayered important declarations have lower priority than important declarations inside layers. Avoid using !important as a routine layering strategy.

## Exercises

1. Declare reset, base, components, and utilities layers.
2. Put a heading rule in the base layer.
3. Override it from the components layer.
4. Compare specificity inside the same layer.
5. Add an unlayered normal declaration and inspect its priority.
6. Create a vendor layer for external styles.
7. Reverse the declared layer order and observe the result.
8. Compare normal and important layer order.
9. Keep layer names consistent across files.
10. Inspect competing declarations in developer tools.
11. Remove an unnecessary !important declaration.
12. Explain why layer precedence is considered before specificity.

## Coding challenges

### Challenge 1 - Small layer system

Organize a stylesheet into reset, base, layout, components, and utilities layers. Demonstrate one controlled override.

### Challenge 2 - Vendor integration

Place mock third-party button styles in a vendor layer and override their normal declarations in a project component layer.

### Challenge 3 - Cascade investigation

Create conflicting rules in two layers with different selector specificity. Predict the winner, then verify it in the browser.

## Quick review

- @layer creates priority groups for CSS rules.
- For normal declarations, later layers outrank earlier layers.
- Unlayered normal rules outrank layered normal rules.
- Layer order is considered before specificity, and important order reverses.

| [Previous: Use Logical Properties for Different Writing Directions](210-use-logical-properties-for-different-writing-directions.md) | [Next: Nest Related CSS Rules](212-nest-related-css-rules.md) |
| --- | ---: |
## References

- [Cascade layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer)
