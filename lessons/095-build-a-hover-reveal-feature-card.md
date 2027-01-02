| [Previous: Adjust Image Transparency and Overlays](094-adjust-image-transparency-and-overlays.md) | [Next: Build a Horizontal Navigation Bar](096-build-a-horizontal-navigation-bar.md) |
| --- | ---: |

# 095 - Build a Hover-Reveal Feature Card

**Course section:** CSS images and navigation  
**Prerequisites:** Chapter 094 - Adjust Image Transparency and Overlays  
**Core idea:** Build a small editorial gallery where a card adds detail on hover or keyboard focus, while the title and destination remain clear without the effect.

---

## Project: Field Notes Gallery

Create a gallery for three short field notes. Each card has a visual cover, a visible title, and details that appear when the pointer hovers or keyboard focus enters the card. Touch users should see the details without needing hover.

```html
<main class="gallery">
    <h1>Field Notes Gallery</h1>
    <div class="gallery__grid">
        <a class="note-card note-card--coast" href="coast.html">
            <span class="note-card__art" aria-hidden="true"></span>
            <span class="note-card__title">Tidepool Morning</span>
            <span class="note-card__details">A close look at small life between the waves.</span>
        </a>
        <a class="note-card note-card--forest" href="forest.html">
            <span class="note-card__art" aria-hidden="true"></span>
            <span class="note-card__title">After the Rain</span>
            <span class="note-card__details">Patterns of water, bark, and soft light.</span>
        </a>
        <a class="note-card note-card--desert" href="desert.html">
            <span class="note-card__art" aria-hidden="true"></span>
            <span class="note-card__title">Quiet Dunes</span>
            <span class="note-card__details">How wind redraws a landscape each day.</span>
        </a>
    </div>
</main>
```

The colored art is decorative, so it is hidden from assistive technology. Each anchor already has a visible title that explains its destination.

## Create the gallery layout

```css
.gallery {
    width: min(100% - 2rem, 68rem);
    margin-inline: auto;
    padding-block: 3rem;
}

.gallery__grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
    gap: 1rem;
}
```

The grid adapts to the available width. Each card can grow to fill a track while preserving a useful minimum size.

## Add a visual cover and title

```css
.note-card {
    position: relative;
    display: grid;
    min-height: 18rem;
    align-content: end;
    overflow: hidden;
    padding: 1.25rem;
    border-radius: 1rem;
    color: #fff;
    text-decoration: none;
    isolation: isolate;
}

.note-card__art {
    position: absolute;
    z-index: -1;
    inset: 0;
    background: linear-gradient(145deg, #1a7780, #092b40);
    transition: transform 220ms ease;
}

.note-card--forest .note-card__art {
    background: linear-gradient(145deg, #74945e, #193a31);
}

.note-card--desert .note-card__art {
    background: linear-gradient(145deg, #dda65e, #7a452e);
}
```

## Reveal detail on hover and focus

```css
.note-card__details {
    max-height: 0;
    overflow: hidden;
    opacity: 0;
    transform: translateY(0.5rem);
    transition:
        max-height 220ms ease,
        opacity 180ms ease,
        transform 220ms ease;
}

.note-card:hover .note-card__details,
.note-card:focus-visible .note-card__details {
    max-height: 5rem;
    opacity: 1;
    transform: translateY(0);
}

.note-card:hover .note-card__art,
.note-card:focus-visible .note-card__art {
    transform: scale(1.05);
}

.note-card:focus-visible {
    outline: 3px solid #fff;
    outline-offset: 4px;
}
```

For touch pointers, keep details visible because there may be no hover interaction. Respect reduced-motion preferences:

```css
@media (hover: none) {
    .note-card__details {
        max-height: 5rem;
        opacity: 1;
        transform: none;
    }
}

@media (prefers-reduced-motion: reduce) {
    .note-card__details,
    .note-card__art {
        transition: none;
    }
}
```

## Practice exercises

1. Create three note cards with visible titles and real destinations.
2. Build a responsive gallery with CSS grid.
3. Add a distinct visual cover to each card.
4. Reveal descriptive details on hover.
5. Reveal the same details when the anchor receives keyboard focus.
6. Add a visible focus ring that contrasts with every card cover.
7. Keep the title visible before and after interaction.
8. Make details visible for touch pointers.
9. Add a transform transition to the decorative cover.
10. Add a reduced-motion rule that removes the transition.
11. Explain why an invisible link should not have an unclear accessible name.
12. Test the gallery with keyboard-only navigation.
13. Test the gallery at a narrow viewport.
14. Check each text color against its card background.
15. Replace a generic title with a meaningful destination label.

## Coding challenges

### Challenge 1 - Add a fourth note

Add a new card with a different visual theme, title, destination, and reveal description. Keep the card styles reusable.

### Challenge 2 - Reveal alternative

Make a version where the detail is always visible and only the decorative cover changes on hover. Compare the discoverability of both designs.

### Challenge 3 - Keyboard and touch review

Test the gallery with a keyboard and a touch-sized viewport. Record whether the title, details, focus ring, and navigation destination are clear in both cases.

## Quick review

- The card title and destination remain understandable without hover.
- Use both hover and keyboard focus for reveal effects.
- Touch users need details without depending on hover.
- Keep decorative artwork separate from meaningful link text.
- Respect reduced-motion preferences and preserve visible focus.

| [Previous: Adjust Image Transparency and Overlays](094-adjust-image-transparency-and-overlays.md) | [Next: Build a Horizontal Navigation Bar](096-build-a-horizontal-navigation-bar.md) |
| --- | ---: |
## References

- [:hover pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/:hover)
