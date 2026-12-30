| [Previous: Reuse Values with CSS Custom Properties](174-reuse-values-with-css-custom-properties.md) | [Next: Update CSS Custom Properties with JavaScript](176-update-css-custom-properties-with-javascript.md) |
| --- | ---: |

# 175 - Override Custom Properties by Scope

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 174 - Reuse Values with CSS Custom Properties  
**Core idea:** Custom properties inherit through the element tree, so a local definition can change a token for one component or section without changing the whole page.

## Override a token on a component

~~~css
:root {
    --panel-surface: #f2f6f7;
    --panel-ink: #18303b;
    --panel-accent: #24627d;
}

.panel {
    color: var(--panel-ink);
    background: var(--panel-surface);
    border-left: 0.25rem solid var(--panel-accent);
}

.panel--warning {
    --panel-surface: #fff3d5;
    --panel-ink: #503600;
    --panel-accent: #a76b00;
}
~~~

The variant overrides only the properties it defines. Other values continue to inherit from :root.

## Scope a theme to a subtree

~~~css
.theme-dark {
    --panel-surface: #1b252d;
    --panel-ink: #edf3f6;
    --panel-accent: #72c6e8;
}

.theme-dark .panel {
    color: var(--panel-ink);
    background: var(--panel-surface);
    border-left-color: var(--panel-accent);
}
~~~

Any descendant that reads these tokens receives the scoped values through inheritance. The selector and cascade still determine which declaration wins. A more specific rule or a later declaration can override the value.

## Provide safe component defaults

A component can supply a fallback for use outside the expected theme:

~~~css
.callout {
    color: var(--callout-ink, #24343d);
    background: var(--callout-surface, #edf2f4);
}
~~~

Avoid defining every token on every element. Place broad defaults on :root and local overrides at meaningful component or theme boundaries.

## Exercises

1. Define page-level surface and text tokens.
2. Override one token for a warning card.
3. Create a dark theme class that scopes token values to a section.
4. Leave one theme token inherited from :root.
5. Add a fallback to a reusable component.
6. Inspect which declaration wins in developer tools.
7. Move the theme class to another container.
8. Compare local and global changes.
9. Use a component-specific name to avoid accidental collisions.
10. Test nested themed sections.
11. Remove a duplicate literal value by using the shared token.
12. Explain inheritance separately from selector matching.

## Coding challenges

### Challenge 1 - Status panels

Create standard, success, and warning panels with shared structure and locally overridden tokens.

### Challenge 2 - Scoped reading mode

Add a dark theme class to one article section. Ensure nested cards and links inherit appropriate colors.

### Challenge 3 - Cascade investigation

Create two competing token declarations with different scopes. Use developer tools to identify which value applies and why.

## Quick review

- Custom properties inherit by default.
- A local declaration can override an inherited token for a subtree.
- The normal cascade decides which declaration wins.
- Use scoped overrides for variants and themes.

| [Previous: Reuse Values with CSS Custom Properties](174-reuse-values-with-css-custom-properties.md) | [Next: Update CSS Custom Properties with JavaScript](176-update-css-custom-properties-with-javascript.md) |
| --- | ---: |
## References

- [Custom property scoping](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties#inheritance_of_custom_properties)
