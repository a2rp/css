| [Previous: Use Google Material Symbols in CSS](059-use-google-material-symbols-in-css.md) | [Next: Build Clear Link Buttons](061-build-clear-link-buttons.md) |
| --- | ---: |

# 060 - Style Links for Every State

**Course section:** CSS links and lists  
**Prerequisites:** Chapter 059 - Use Google Material Symbols in CSS  
**Core idea:** Style links in their unvisited, visited, hover, focus, and active states while keeping them recognizable and keyboard-friendly.

---

## Begin with a real link

An anchor needs an `href` destination to behave as a link. The browser supplies useful default styling and keyboard behavior:

```html
<p>Read the <a href="guide.html">setup guide</a>.</p>
<p><a href="https://example.com/">Visit the example site</a></p>
<p><a href="#contact">Jump to contact details</a></p>
```

Links should look different from ordinary text. Underlines are a familiar signal, especially for links inside paragraphs. Color alone is not enough to identify a link for every reader.

## Style the link and its states

Pseudo-classes select an anchor based on its current state. A practical rule order is link, visited, focus, hover, active:

```css
a:link {
    color: #1757a6;
}

a:visited {
    color: #70428f;
}

a:focus-visible {
    outline: 3px solid #e28b16;
    outline-offset: 3px;
}

a:hover {
    color: #103b73;
    text-decoration-thickness: 0.15em;
}

a:active {
    color: #982d20;
}
```

The order matters when states set the same property. A hovered link can also be visited, and an active link can also be hovered. Later rules can take precedence when selector specificity is equal.

## Style every link consistently

The plain `a` selector can set shared properties, while state selectors change only what needs to vary:

```css
a {
    text-decoration-thickness: 0.08em;
    text-underline-offset: 0.18em;
}

a:link {
    color: #1559a6;
}

a:visited {
    color: #674080;
}

a:hover,
a:focus-visible {
    text-decoration-thickness: 0.16em;
}

a:active {
    color: #8e3024;
}
```

Using `:focus-visible` keeps a visible keyboard focus indicator while allowing browsers to avoid showing it after some pointer interactions. Never remove the focus outline unless another clear focus treatment replaces it.

## Keep visited styles modest

Browsers limit which CSS properties can differ for `:visited` links to protect browsing history. Use a visited color, but do not expect to change layout or expose visited state through scripts:

```css
article a:visited {
    color: #6b3f82;
}
```

The `:link` and `:visited` states apply to anchors with destinations. A link without `href` is not a functioning navigation link.

## Make an external link clear

Opening a new tab can surprise people. Say when a link opens a new tab, and use a safe relationship value:

```html
<a href="https://example.com/" target="_blank" rel="noopener noreferrer">
    Open the example site in a new tab
</a>
```

Use a descriptive phrase instead of vague text such as "click here". If the new tab behavior is not needed, let the link open in the current tab.

## Practice exercises

1. Create an anchor to another page in the same folder.
2. Create an anchor to a section with a matching `id`.
3. Style an unvisited link with `:link`.
4. Give visited links a distinct color with `:visited`.
5. Add an underline offset to every text link.
6. Add a hover treatment that does not rely on color alone.
7. Add a visible `:focus-visible` outline.
8. Activate a link with the keyboard and observe its focus state.
9. Explain why the focus outline should not simply be removed.
10. Put link-state rules in a deliberate order and explain why.
11. Create two links, one internal and one external.
12. Add a `target="_blank"` link and explain its behavior.
13. Add a short note to tell readers that a link opens a new tab.
14. Replace the text "click here" with a descriptive link label.
15. Compare a link with an `href` value and an anchor without one.
16. Test how your `:active` style appears while activating a link.
17. Choose colors that remain distinguishable against the page background.
18. Check that links within a paragraph are recognizable without color.
19. Explain why browsers restrict styling for visited links.
20. Build a small resource list with distinct link states.

## Coding challenges

### Challenge 1 - Resource directory

Create a page with six useful resource links. Add default, visited, hover, keyboard focus, and active styles. Keep links recognizable inside paragraphs and lists.

### Challenge 2 - Keyboard link audit

Build a page with a navigation row, several article links, and a footer link. Use only the keyboard to move through each link and adjust the focus style until every focused item is easy to find.

### Challenge 3 - External destination notice

Create a list of external resources. Make each destination clear from its label, announce links that open a new tab, and style every interaction state without hiding the focus indicator.

## Quick review

- Anchors need `href` to provide a navigation destination.
- Link, visited, hover, focus, and active states can be selected with pseudo-classes.
- Keep links visually recognizable and preserve a strong keyboard focus style.
- Browser privacy limits the styles that can differ for visited links.
- Descriptive link text explains the destination before a person activates it.

| [Previous: Use Google Material Symbols in CSS](059-use-google-material-symbols-in-css.md) | [Next: Build Clear Link Buttons](061-build-clear-link-buttons.md) |
| --- | ---: |
## References

- [:link and :visited pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/:link)
