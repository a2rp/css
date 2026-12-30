| [Previous: Design for Fluid Screens and Layouts](201-design-for-fluid-screens-and-layouts.md) | [Next: Build Responsive Grid Systems](203-build-responsive-grid-systems.md) |
| --- | ---: |

# 202 - Set the Responsive Viewport

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 201 - Design for Fluid Screens and Layouts  
**Core idea:** The viewport meta element tells mobile browsers how to map the page's layout viewport to the device width.

## Add the viewport declaration in HTML

The viewport declaration belongs in the document head. It is HTML metadata, not a CSS rule.

~~~html
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Fieldnotes</title>
</head>
~~~

width=device-width makes the layout viewport use the device's CSS-pixel width. initial-scale=1 starts the page at the expected scale.

## Keep zoom available

Do not use user-scalable=no or restrictive maximum-scale values to prevent zoom. Users need to enlarge content. A responsive layout should reflow instead of requiring horizontal scrolling.

## Use viewport units with care

~~~css
.hero {
    min-height: 60vh;
    min-height: 60svh;
}
~~~

Viewport units can size sections relative to the viewport. Dynamic browser controls can change the visible height on mobile devices. Use min-height rather than a rigid height when content may need more space.

## Exercises

1. Add a viewport meta element inside head.
2. Explain why it is HTML metadata rather than CSS.
3. Compare the layout with and without the declaration in device emulation.
4. Check that page content can zoom.
5. Remove restrictive zoom settings.
6. Use min-height instead of a fixed hero height.
7. Compare vh with svh on a mobile browser.
8. Test a long page at a narrow viewport.
9. Check for horizontal scrolling.
10. Inspect the document head.
11. Verify text remains readable when zoomed.
12. Identify an inappropriate fixed-width container.

## Coding challenges

### Challenge 1 - Mobile viewport setup

Create a minimal HTML document with charset, viewport, and title metadata, then add a flexible content layout.

### Challenge 2 - Full-height hero

Create a hero with a minimum viewport-based height that can expand when its content wraps.

### Challenge 3 - Zoom-friendly page

Audit a small page for zoom restrictions and horizontal overflow. Keep zoom available and make the layout reflow.

## Quick review

- The viewport declaration is an HTML meta element.
- width=device-width supports a layout sized to the device viewport.
- Do not disable user zoom.
- Viewport height can change with mobile browser controls.

| [Previous: Design for Fluid Screens and Layouts](201-design-for-fluid-screens-and-layouts.md) | [Next: Build Responsive Grid Systems](203-build-responsive-grid-systems.md) |
| --- | ---: |
## References

- [Viewport meta element](https://developer.mozilla.org/en-US/docs/Web/HTML/Viewport_meta_tag)
