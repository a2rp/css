| [Previous: Leave Clear Notes in CSS with Comments](010-leave-clear-notes-in-css-with-comments.md) | [Next: Choose Clear CSS Colors](012-choose-clear-css-colors.md) |
| --- | ---: |

# 011 - Find and Fix Common CSS Mistakes

**Course section:** CSS foundations  
**Prerequisites:** Chapters 002 to 010 - CSS syntax, selectors, stylesheet placement, and the cascade  
**Core idea:** When a style does not appear, check the file, selector, syntax, property value, and cascade one step at a time.

---

## Start with a small diagnosis

CSS errors often look like a page simply ignored a rule. The browser may ignore an invalid declaration, fail to load a file, or apply another matching rule. Check one likely cause at a time instead of changing several things at once.

## Missing punctuation

Declarations need a colon between property and value. A semicolon separates declarations.

```css
/* Incorrect */
.card {
    color #263238
    padding 1rem
}

/* Correct */
.card {
    color: #263238;
    padding: 1rem;
}
```

The missing punctuation prevents the browser from reading the declarations correctly. A final semicolon is a good habit even when the final declaration could parse without one.

## Selector does not match

The selector has to correspond to the HTML. A class selector starts with a period; an id selector starts with a hash.

```html
<p class="summary">A short description.</p>
```

```css
/* Incorrect: this asks for an id. */
#summary { color: #445; }

/* Correct: this asks for the class. */
.summary { color: #445; }
```

Also check spelling, capitalization, and whether the selector describes the intended relationship. Class and id values are case-sensitive in CSS matching.

## Property or value is not valid

CSS property names and values must be recognized and valid for that property:

```css
.notice {
    text-colour: navy;
    padding: banana;
}
```

The intended property is `color`, and `banana` is not a valid padding length. Correct them:

```css
.notice {
    color: navy;
    padding: 1rem;
}
```

When one declaration is invalid, other valid declarations in the same rule can still apply.

## File path or filename is wrong

If an external stylesheet is not loaded, the browser cannot apply its rules. Check the `<link>` path, the exact filename, folder names, and letter case. A 404 response in developer tools often points to a bad path.

```html
<!-- File is next to index.html -->
<link rel="stylesheet" href="styles.css">
```

If the actual file is `css/styles.css`, update the path accordingly.

## Rule is overridden

The selector may match but lose to a more specific or later declaration. Inspect the element's matched rules in browser developer tools. Do not assume the last rule always wins; specificity and importance are considered before source order.

## A reliable check sequence

1. Confirm the expected HTML page is open.
2. Confirm the external file loaded, if used.
3. Inspect the element and verify the selector matches it.
4. Check the browser console or styles panel for invalid declarations.
5. Look for another declaration of the same property.
6. Change one thing, then check the result again.

## Practice exercises

1. Add the missing colon in `color blue;`.
2. Add the missing semicolon between `color` and `padding` declarations.
3. Fix a `.card` selector that was accidentally written as `#card` for a class.
4. Correct a class spelling mismatch between HTML and CSS.
5. Replace the invalid property `text-colour` with the standard property name.
6. Replace an invalid padding value with a valid length.
7. Diagnose why `href="style.css"` fails when the file is in a `css` folder.
8. Identify the missing closing brace in a rule with two declarations.
9. Find a CSS comment with no closing `*/` and repair it.
10. Explain why a valid declaration can still be crossed out in developer tools.
11. Fix a selector that uses an element name when HTML has a class.
12. Find and correct a typo in a CSS filename.
13. Diagnose a rule that matches the wrong elements because of a comma-versus-space mistake.
14. Explain what the browser may do with one invalid declaration in an otherwise valid rule.
15. Correct a hex color with an invalid character.
16. Inspect a page and list each rule that sets a particular property.
17. Write a six-step checklist for a stylesheet that appears not to load.
18. Fix a missing quote around an HTML class attribute value.
19. Explain why changing several unrelated declarations at once makes debugging harder.
20. Create one syntax error, locate it, and record the visible symptom and correction.

## Coding challenges

### Challenge 1 - Repair the card

Use a provided card page with at least five CSS mistakes: punctuation, selector mismatch, invalid value, missing brace, and filename path. Fix each one and confirm the card renders correctly.

### Challenge 2 - Stylesheet not found

Create a folder structure with an external stylesheet, intentionally use the wrong path, inspect the failed request, then update the link to the correct path.

### Challenge 3 - Trace the crossed-out rule

Write two matching declarations for one property. Use developer tools to identify why one loses, then change the selector or source order to reach the intended result.

### Challenge 4 - One-error-at-a-time debugging

Build a small page with three distinct CSS errors. Diagnose and fix one at a time, recording what evidence helped identify each problem.

### Challenge 5 - Debugging guide

Make a short example stylesheet with intentional mistakes and a separate answer key listing each error, symptom, and correction.

## Quick review

- Check punctuation, selectors, property names, and values.
- Confirm a linked stylesheet path and filename are correct.
- Use developer tools to inspect matches and overridden declarations.
- Change one thing at a time so the cause of a fix stays clear.

| [Previous: Leave Clear Notes in CSS with Comments](010-leave-clear-notes-in-css-with-comments.md) | [Next: Choose Clear CSS Colors](012-choose-clear-css-colors.md) |
| --- | ---: |
## References

- [CSS troubleshooting](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Debugging_CSS)
