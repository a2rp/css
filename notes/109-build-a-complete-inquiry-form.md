| [Previous: Style Form Elements Consistently](108-style-form-elements-consistently.md) | [Next: Number Sections with CSS Counters](110-number-sections-with-css-counters.md) |
| --- | ---: |

# 109 - Build a Complete Inquiry Form

**Course section:** CSS forms and interface details  
**Prerequisites:** Chapter 108 - Style Form Elements Consistently  
**Core idea:** Build a responsive, accessible inquiry form with a clear visual hierarchy, helpful field grouping, and consistent control styles.

---

## Project: Fieldnote Contact Desk

Create an inquiry form for a small outdoor journal. A visitor can share a name, email, topic, contact preference, and message. The form is a front-end layout exercise; a real submission still needs a server or form service.

```html
<main class="contact-page">
    <section class="contact-card" aria-labelledby="contact-title">
        <p class="contact-card__eyebrow">Fieldnote Journal</p>
        <h1 id="contact-title">Send a field note</h1>
        <p id="form-intro">Share a question, correction, or observation from your own trail.</p>

        <form class="contact-form" aria-describedby="form-intro">
            <div class="form-field">
                <label for="full-name">Your name</label>
                <input id="full-name" name="name" autocomplete="name" required>
            </div>

            <div class="form-field">
                <label for="email-address">Email address</label>
                <input id="email-address" name="email" type="email" autocomplete="email" required>
            </div>

            <div class="form-field">
                <label for="message-topic">What is this about?</label>
                <select id="message-topic" name="topic" required>
                    <option value="" selected disabled>Choose a topic</option>
                    <option value="question">A question</option>
                    <option value="correction">A correction</option>
                    <option value="observation">A field observation</option>
                </select>
            </div>

            <fieldset class="contact-preference">
                <legend>Preferred reply</legend>
                <label><input type="radio" name="reply" value="email" checked> Email</label>
                <label><input type="radio" name="reply" value="no-reply"> No reply needed</label>
            </fieldset>

            <div class="form-field">
                <label for="message">Your note</label>
                <textarea id="message" name="message" rows="6" required></textarea>
            </div>

            <label class="consent-check">
                <input type="checkbox" name="permission" required>
                <span>I agree to be contacted about this note.</span>
            </label>

            <button class="submit-button" type="submit">Send note</button>
        </form>
    </section>
</main>
```

Every control has a visible label. The fieldset and legend name the reply preference group. The required checkbox and fields use native browser constraints.

## Create the page and card layout

```css
* {
    box-sizing: border-box;
}

.contact-page {
    min-height: 100vh;
    padding: clamp(1rem, 5vw, 4rem);
    background: linear-gradient(145deg, #e7efe9, #f8f5ec);
}

.contact-card {
    width: min(100%, 42rem);
    margin-inline: auto;
    padding: clamp(1.25rem, 4vw, 2.5rem);
    border: 1px solid #c6d2c9;
    border-radius: 1.25rem;
    background-color: #fff;
    box-shadow: 0 1rem 2.5rem rgb(34 58 44 / 10%);
}
```

The width stays flexible on small screens and stops growing beyond the card's maximum width.

## Style form fields and groups

```css
.contact-form {
    display: grid;
    gap: 1.25rem;
    margin-block-start: 2rem;
}

.form-field {
    display: grid;
    gap: 0.4rem;
}

.form-field input,
.form-field select,
.form-field textarea {
    width: 100%;
    padding: 0.75rem 0.85rem;
    border: 1px solid #94a69a;
    border-radius: 0.5rem;
    font: inherit;
}

.contact-preference {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem 1.25rem;
    padding: 1rem;
    border: 1px solid #c6d2c9;
    border-radius: 0.65rem;
}

.contact-preference label,
.consent-check {
    display: flex;
    align-items: flex-start;
    gap: 0.55rem;
}

.contact-form input[type="checkbox"],
.contact-form input[type="radio"] {
    accent-color: #17664e;
}
```

## Add focus and submission styles

```css
.contact-form input:focus-visible,
.contact-form select:focus-visible,
.contact-form textarea:focus-visible,
.submit-button:focus-visible {
    outline: 3px solid #17664e;
    outline-offset: 2px;
}

.submit-button {
    min-height: 2.9rem;
    padding: 0.7rem 1rem;
    border: 0;
    border-radius: 0.5rem;
    background-color: #17664e;
    color: #fff;
    font: inherit;
    font-weight: 700;
    cursor: pointer;
}

.submit-button:hover {
    background-color: #104c3a;
}
```

Native constraint validation can block submission when a required field is empty or an email value is malformed. A production form also needs a real endpoint and a clear success or error response.

## Practice exercises

1. Build the heading, introduction, and card shell.
2. Add name and email fields with visible labels.
3. Add a required select with a placeholder option.
4. Group reply choices with a fieldset and legend.
5. Add a labeled textarea with several visible rows.
6. Add a required consent checkbox.
7. Style the form with grid and consistent gaps.
8. Make the card shrink to fit a narrow viewport.
9. Add focus-visible styles to every interactive control.
10. Check that each label activates the correct input.
11. Submit an empty form and observe native validation.
12. Enter an invalid email and observe browser feedback.
13. Explain why CSS does not send or store the submitted message.
14. Check the form at increased zoom and on a narrow screen.
15. Add a visible success state mockup without claiming a message was actually sent.

## Coding challenges

### Challenge 1 - Add a location field

Add an optional location field with an example placeholder and a visible label. Keep the field aligned with the rest of the form.

### Challenge 2 - Validation summary

Create a visual area for form errors and success messages. Write the text in HTML, style each state, and ensure the status is not conveyed only by color.

### Challenge 3 - Small-screen review

Test the complete form at a narrow phone width and at increased browser zoom. Adjust padding, labels, and control sizing so the form remains usable without horizontal scrolling.

## Quick review

- Every control needs a visible label and a clear purpose.
- Fieldset and legend group related choices.
- Grid and consistent spacing create a clear form rhythm.
- Native validation helps with required and typed fields.
- A real form submission needs a server or service beyond CSS and HTML styling.

| [Previous: Style Form Elements Consistently](108-style-form-elements-consistently.md) | [Next: Number Sections with CSS Counters](110-number-sections-with-css-counters.md) |
| --- | ---: |
## References

- [HTML forms guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
