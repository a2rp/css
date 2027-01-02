| [Previous: Serve Responsive Images for Different Screens](205-serve-responsive-images-for-different-screens.md) | [Next: Understand Responsive CSS Frameworks](207-understand-responsive-css-frameworks.md) |
| --- | ---: |

# 206 - Scale Videos and Embedded Media

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 205 - Serve Responsive Images for Different Screens  
**Core idea:** Use a stable aspect ratio and fluid width so video and embedded content fit their containers without distortion.

## Set an aspect ratio

~~~css
.video-frame {
    width: 100%;
    aspect-ratio: 16 / 9;
    border: 0;
}
~~~

~~~html
<iframe
    class="video-frame"
    src="https://video.example/embed/field-guide"
    title="Field guide overview"
    loading="lazy"
    allowfullscreen>
</iframe>
~~~

The aspect-ratio property reserves a proportional box. A descriptive title helps identify the iframe's contents. Only embed content from sources you trust.

## Keep media inside a flexible container

~~~css
.media-card {
    width: min(100%, 48rem);
}

.media-card video {
    display: block;
    width: 100%;
    height: auto;
}
~~~

For a video element, width: 100% and height: auto preserve its intrinsic ratio. If the design intentionally crops a preview, set a fixed aspect ratio and use object-fit: cover.

## Consider loading and playback

Use loading="lazy" for offscreen iframe content when appropriate. Include captions for video with speech, and do not autoplay with sound. Check the embed at narrow widths and ensure controls remain usable.

## Exercises

1. Make an iframe fill a responsive container.
2. Add a descriptive title attribute.
3. Set a 16:9 aspect ratio.
4. Make a video element fluid.
5. Compare height auto with object-fit cover.
6. Add controls to a video element.
7. Check the media at a narrow viewport.
8. Add captions to a video with speech.
9. Use lazy loading for an offscreen embed.
10. Avoid autoplay with sound.
11. Verify the iframe source is trusted.
12. Test keyboard interaction with media controls.

## Coding challenges

### Challenge 1 - Responsive lesson video

Create a video section with a heading, caption track, controls, and a fluid 16:9 layout.

### Challenge 2 - Embedded interview

Add an iframe for a trusted embed. Include a clear title and preserve its ratio at different widths.

### Challenge 3 - Cropped preview

Create a decorative video preview with an intentional crop. Keep the full playback version accessible with controls.

## Quick review

- aspect-ratio reserves a proportional media box.
- Fluid width and auto height preserve intrinsic ratio.
- Give iframes descriptive titles.
- Consider captions, loading, controls, and trusted sources.

| [Previous: Serve Responsive Images for Different Screens](205-serve-responsive-images-for-different-screens.md) | [Next: Understand Responsive CSS Frameworks](207-understand-responsive-css-frameworks.md) |
| --- | ---: |
## References

- [aspect-ratio](https://developer.mozilla.org/en-US/docs/Web/CSS/aspect-ratio)
