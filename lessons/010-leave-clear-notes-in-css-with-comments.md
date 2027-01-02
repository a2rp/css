| [Previous: Understand Which CSS Rule Takes Effect](009-understand-which-css-rule-takes-effect.md) | [Next: Find and Fix Common CSS Mistakes](011-find-and-fix-common-css-mistakes.md) |
| --- | ---: |

# 010 - Leave Clear Notes in CSS with Comments

**Course section:** CSS foundations  
**Prerequisites:** Chapter 002 - Read CSS Rules with Clear Syntax  
**Core idea:** CSS comments explain intent to people reading the stylesheet and are ignored by the browser when it applies styles.

---

## CSS comment syntax

Start a comment with `/*` and end it with `*/`:

```css
/* Set the shared text defaults for the page. */
body {
    color: #252c32;
    font-family: Arial, sans-serif;
}
```

The browser does not display the words in the comment as page content. Comments are notes inside the stylesheet source.

## Explain intent, not the obvious

A useful comment answers a question that the code alone may not answer. It might explain why an unusual value is needed, group a major section, or note a temporary decision.

```css
/* Keep the article readable on wide screens. */
.article {
    max-width: 68ch;
    margin-inline: auto;
}
```

A comment that only repeats the property name adds little:

```css
/* Set the color to green. */
.leaf { color: green; }
```

If the intent is obvious from the selector and declaration, leave the comment out.

## Organize a stylesheet

Comments can label meaningful sections:

```css
/* Page layout */
.page-shell {
    min-height: 100vh;
}

/* Article cards */
.article-card {
    padding: 1.25rem;
    border: 1px solid #d4dadd;
}
```

Choose section labels that help a reader scan the file. If every tiny rule has a heading comment, the comments become more noise than guidance.

## Temporarily disable a declaration

A comment can temporarily remove CSS from the browser's consideration:

```css
.banner {
    color: white;
    /* background-color: teal; */
    background-color: #184f45;
}
```

This can help during a short experiment. Delete obsolete code after the experiment instead of keeping a growing collection of commented-out alternatives.

## CSS comments do not nest

Do not put a complete CSS comment inside another comment. The first `*/` closes the comment:

```css
/* Outer note /* inner note */ this text is now CSS source */
```

That example is invalid and may cause confusing parsing. Use one comment block at a time. CSS comments also differ from HTML comments, which use `<!-- ... -->` in HTML markup.

## Practice exercises

1. Add a comment above a base typography rule.
2. Write a comment explaining why an article has a maximum line width.
3. Identify the opening and closing markers of a CSS comment.
4. Remove a comment that only repeats `color: navy` in words.
5. Add two section labels to a short stylesheet.
6. Temporarily comment out a background declaration, then restore it.
7. Explain why commented-out declarations do not affect the rendered page.
8. Correct an unclosed CSS comment.
9. Explain why nested CSS comments are unsafe.
10. Distinguish an HTML comment from a CSS comment.
11. Write a comment that records intent for an unusual negative margin.
12. Find a comment that is now outdated and update or remove it.
13. Add a brief temporary note and then delete it after testing.
14. Explain when a section comment improves readability.
15. Place a CSS comment between two declarations without breaking the rule.
16. Write a multiline CSS comment for a complex component decision.
17. Remove a commented-out obsolete selector from a sample stylesheet.
18. Add a comment to explain which group of rules styles navigation.
19. Predict what happens when a closing `*/` is missing.
20. Review a stylesheet and keep only comments that clarify intent or structure.

## Coding challenges

### Challenge 1 - Annotated layout

Build a page shell with a header, main region, and footer. Add short comments that explain the purpose of each CSS section, not every property.

### Challenge 2 - Explain a design decision

Create a narrow reading column and add a comment describing why its width is limited. Ask another learner to understand the choice from the note.

### Challenge 3 - Debug an unclosed note

Write a small CSS file with an unclosed comment that hides or disrupts later rules. Find the error and repair the comment boundary.

### Challenge 4 - Clean a messy stylesheet

Start with repeated comments, old declarations commented out, and unclear section labels. Remove stale notes and leave a concise, useful structure.

### Challenge 5 - Comment comparison

Write one helpful intent comment and one redundant comment for the same rule. Remove the redundant note and describe why the remaining comment helps a maintainer.

## Quick review

- CSS comments begin with `/*` and end with `*/`.
- Comments help explain intent, structure, or temporary experiments.
- The browser ignores comment text when applying styles.
- CSS comments do not nest; remove obsolete commented-out code.

| [Previous: Understand Which CSS Rule Takes Effect](009-understand-which-css-rule-takes-effect.md) | [Next: Find and Fix Common CSS Mistakes](011-find-and-fix-common-css-mistakes.md) |
| --- | ---: |
## References

- [CSS comments](https://developer.mozilla.org/en-US/docs/Web/CSS/Comments)
