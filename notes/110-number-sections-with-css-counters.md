| [Previous: Build a Complete Inquiry Form](109-build-a-complete-inquiry-form.md) | [Next: Number Nested Sections with CSS Counters](111-number-nested-sections-with-css-counters.md) |
| --- | ---: |

# 110 - Number Sections with CSS Counters

**Course section:** CSS details and page structure  
**Prerequisites:** Chapter 109 - Build a Complete Inquiry Form  
**Core idea:** CSS counters keep generated numbers in sync with repeated elements without typing each number into the content.

---

## Why use counters?

When a page contains a sequence of similarly structured sections, manually typed numbers become stale when items are moved or inserted. A CSS counter tracks matching elements and can display its value with `counter()`.

Counters affect presentation. Keep meaningful headings and text in HTML so the document remains understandable when generated decoration is unavailable.

## The counter workflow

Use three properties for a basic sequence:

1. `counter-reset` starts or restarts a named counter.
2. `counter-increment` changes the counter on selected elements.
3. `content: counter(name)` displays the current value in a pseudo-element.

```css
.lesson-list {
    counter-reset: lesson;
}

.lesson {
    counter-increment: lesson;
}

.lesson__title::before {
    content: "Lesson " counter(lesson) ". ";
    font-weight: 700;
}
```

## Markup for repeated sections

```html
<main class="lesson-list">
    <article class="lesson">
        <h2 class="lesson__title">Prepare the workspace</h2>
        <p>Gather the tools before starting the activity.</p>
    </article>
    <article class="lesson">
        <h2 class="lesson__title">Test one small change</h2>
        <p>Make a focused edit and check the result.</p>
    </article>
</main>
```

The counter is reset on the list, incremented for each article, and printed before each title. Adding another article updates the visible numbering automatically.

## Choose a starting value and format

`counter-reset: lesson 4` starts the counter at four. Incrementing a counter increments it by one by default. A custom amount can be supplied:

```css
.lesson-list {
    counter-reset: lesson 0;
}

.lesson {
    counter-increment: lesson 2;
}

.lesson__title::before {
    content: counter(lesson, decimal-leading-zero) " - ";
}
```

Counter styles can use familiar list styles such as `decimal`, `lower-roman`, `upper-roman`, `lower-alpha`, and `upper-alpha`.

## Reset counters at the right scope

Reset a counter on the container that owns the sequence. If each independent list should begin again, each list needs its own reset. Avoid putting the reset on every item, because that restarts the value repeatedly.

```css
.chapter-list {
    counter-reset: chapter;
}

.chapter-list__item {
    counter-increment: chapter;
}

.chapter-list__item h2::before {
    content: counter(chapter) ". ";
}
```

## Example: numbered process cards

```html
<ol class="process">
    <li class="process__step"><h2>Collect the details</h2><p>Write down what the task needs.</p></li>
    <li class="process__step"><h2>Make a draft</h2><p>Arrange the information in a useful order.</p></li>
    <li class="process__step"><h2>Review the result</h2><p>Check that each part is clear.</p></li>
</ol>
```

```css
.process {
    display: grid;
    gap: 1rem;
    counter-reset: process-step;
    list-style: none;
    padding: 0;
}

.process__step {
    counter-increment: process-step;
    padding: 1rem;
    border: 1px solid #cbd5e1;
    border-radius: 0.75rem;
}

.process__step h2::before {
    content: "Step " counter(process-step, decimal-leading-zero) ": ";
    color: #075985;
}
```

An ordered list already has its own list numbering semantics. In a real page, choose either native list markers or CSS-generated numbering so that users do not hear duplicate numbers. This example uses a custom visual marker for teaching the counter properties; adjust the markup and marker behavior for production.

## Common mistakes

- Resetting the counter on each repeated item instead of the parent.
- Incrementing a different counter name from the one displayed.
- Expecting a counter to create meaningful HTML content.
- Applying generated numbering to elements that appear in unrelated sequences.
- Forgetting that nested sequences need a separate reset strategy.

## Exercises

1. Create three article cards and number their headings with a counter.
2. Insert a fourth card between the first and second. Confirm the following numbers shift automatically.
3. Start a counter at five and explain the first displayed value.
4. Format a sequence with leading zeroes.
5. Change the counter style to lower Roman numerals.
6. Make a counter increment by two and inspect the sequence.
7. Move `counter-reset` from the container to each card and describe the result.
8. Create two separate lists that each begin at one.
9. Add a decorative separator after each number with `content`.
10. Compare CSS numbering with the default marker on an ordered list.
11. Use a class to limit numbering to a selected group of headings.
12. Check the page with generated content disabled in developer tools.

## Coding challenges

### Challenge 1 - Workshop agenda

Build an agenda with at least five timed sections. Use a counter to generate each section number and write the section titles in HTML.

### Challenge 2 - Numbered resource cards

Create a responsive grid of resource cards. Add a counter label before each card title and make a second resource group restart at one.

### Challenge 3 - Counter style sampler

Show four short lists using decimal, decimal-leading-zero, lower-alpha, and upper-Roman formats. Give each list a separate counter name.

## Quick review

- Reset a counter on the container that owns a sequence.
- Increment it on each item to be numbered.
- Display it with `counter()` inside generated content.
- Keep meaningful page content in HTML.

| [Previous: Build a Complete Inquiry Form](109-build-a-complete-inquiry-form.md) | [Next: Number Nested Sections with CSS Counters](111-number-nested-sections-with-css-counters.md) |
| --- | ---: |
## References

- [CSS counters](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_counter_styles/Using_CSS_counters)
