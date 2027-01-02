| [Previous: Group Related Buttons](168-group-related-buttons.md) | [Next: Style Current and Nearby Pages](170-style-current-and-nearby-pages.md) |
| --- | ---: |

# 169 - Navigate Multi-page Results

**Course section:** CSS controls and layout systems  
**Prerequisites:** Chapter 168 - Group Related Buttons  
**Core idea:** Pagination is navigation among distinct pages of results. Mark the current page and give the navigation region an understandable label.

## Use links for destinations

~~~html
<nav class="pagination" aria-label="Search result pages">
    <a href="/search?q=maps&page=2">Previous</a>
    <a href="/search?q=maps&page=1">1</a>
    <a href="/search?q=maps&page=2">2</a>
    <a href="/search?q=maps&page=3" aria-current="page">3</a>
    <a href="/search?q=maps&page=4">4</a>
    <a href="/search?q=maps&page=4">Next</a>
</nav>
~~~

Each link should lead to its actual page. The aria-current="page" attribute identifies the current destination. Do not use a button for a normal page link.

## Lay out the links

~~~css
.pagination {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.4rem;
}

.pagination a {
    display: inline-grid;
    min-width: 2.75rem;
    min-height: 2.75rem;
    place-items: center;
    padding-inline: 0.65rem;
    border: 1px solid #b7c2c8;
    border-radius: 0.35rem;
    color: #174a65;
    text-decoration: none;
}

.pagination a:hover {
    background: #eaf3f6;
}

.pagination a:focus-visible {
    outline: 3px solid #1264a3;
    outline-offset: 2px;
}

.pagination [aria-current="page"] {
    color: #fff;
    background: #174a65;
    border-color: #174a65;
    font-weight: 700;
}
~~~

On a very long result set, show a useful nearby range and an ellipsis rather than dozens of links. If the ellipsis is only visual, keep it out of the keyboard order and do not present it as a fake link.

## Handle unavailable destinations

When there is no previous page, render plain text or a disabled-looking non-link label rather than a link that points nowhere. Keep the current page visible in the text alternative, not only in its color.

## Exercises

1. Create a labeled navigation region with Previous, page numbers, and Next.
2. Mark exactly one current page with aria-current.
3. Use real links with distinct destinations.
4. Add visible hover and keyboard focus styles.
5. Give each link a comfortable target size.
6. Test the row at a narrow viewport.
7. Show an abbreviated range for a large result set.
8. Remove the Previous link on the first page.
9. Check that current state is not communicated by color alone.
10. Use a different navigation label if the page has several nav regions.
11. Make long localized labels wrap or fit without clipping.
12. Inspect the reading order in the browser.

## Coding challenges

### Challenge 1 - Search results

Build pagination for a search with 12 pages. Show a short range around page 6 and mark page 6 current.

### Challenge 2 - First and last page

Create states for the first, middle, and final result page. Ensure unavailable navigation is not a dead link.

### Challenge 3 - Compact pagination

Make pagination wrap on small screens while keeping the current page and Previous/Next destinations understandable.

## Quick review

- Pagination is a navigation landmark with links.
- Mark the current destination using aria-current.
- Keep the actual destination in each href.
- Make focus, current state, and target size clear.

| [Previous: Group Related Buttons](168-group-related-buttons.md) | [Next: Style Current and Nearby Pages](170-style-current-and-nearby-pages.md) |
| --- | ---: |
## References

- [Pagination design pattern](https://www.w3.org/WAI/ARIA/apg/patterns/)
