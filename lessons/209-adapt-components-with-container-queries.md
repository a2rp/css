| [Previous: Create a Responsive Field Guide Template](208-create-a-responsive-field-guide-template.md) | [Next: Use Logical Properties for Different Writing Directions](210-use-logical-properties-for-different-writing-directions.md) |
| --- | ---: |

# 209 - Adapt Components with Container Queries

**Course section:** Modern CSS and reusable layouts  
**Prerequisites:** Chapter 208 - Create a Responsive Field Guide Template  
**Core idea:** Container queries let a component respond to the size of its own container, so the same component can adapt in different parts of a page.

## Create a query container

Give an ancestor a containment context with container-type. The component's descendants can then query that container's size.

~~~css
.story-list {
    container-type: inline-size;
}

.story-card {
    display: grid;
    gap: 1rem;
}
~~~

inline-size queries the container's inline dimension. In common horizontal writing, this is its width. The container itself cannot use its own size query to style itself. Put the query on a descendant component.

## Add a named size query

~~~css
.story-list {
    container: stories / inline-size;
}

.story-card {
    display: grid;
    gap: 1rem;
}

@container stories (inline-size > 34rem) {
    .story-card {
        grid-template-columns: 10rem minmax(0, 1fr);
        align-items: center;
    }
}
~~~

The story card is a descendant of the named stories container, so it can switch layout when that container becomes wide enough. The same card can stack in a narrow sidebar and become horizontal in a wider main area.

## Use container query units

~~~css
.story-card__title {
    font-size: clamp(1.25rem, 5cqi, 2rem);
}
~~~

cqi is one percent of the query container's inline size. Other container query units include cqb for the block size, and cqmin and cqmax for the smaller and larger container dimensions. If no eligible query container exists, these units use the small viewport fallback for their corresponding axis, so define a sensible minimum and maximum.

## Choose a container query or media query

Use a media query when a change depends on the viewport or a user preference. Use a container query when a reusable component depends on the space provided by its parent. Keep a simple base layout so the component remains usable when the query condition is false.

## Exercises

1. Add container-type: inline-size to a card-list wrapper.
2. Query the wrapper width with @container.
3. Give a query container a name.
4. Switch a card from stacked to two-column layout.
5. Place the same card in both a narrow sidebar and a wide main region.
6. Add a title size using cqi with clamp().
7. Compare a container query with a viewport media query.
8. Keep the default card layout readable before the query applies.
9. Check that the queried component is a descendant of the container.
10. Resize the parent while leaving the viewport unchanged.
11. Try the layout with a long title and a narrow container.
12. Decide whether the component or the page should control a breakpoint.

## Coding challenges

### Challenge 1 - Reusable story card

Create a story card that stacks in a narrow container and places its image beside the text in a wider container.

### Challenge 2 - Sidebar reuse

Place the same component in a page sidebar and main content area. Use a named container query so each instance responds to its own available space.

### Challenge 3 - Container-aware heading

Use a container query unit to scale a card heading within a defined range. Check it in containers of several sizes.

## Quick review

- container-type establishes a query container.
- @container applies styles to descendants based on that container's size.
- Named containers clarify which ancestor a query uses.
- Choose container queries for component space and media queries for viewport conditions.

| [Previous: Create a Responsive Field Guide Template](208-create-a-responsive-field-guide-template.md) | [Next: Use Logical Properties for Different Writing Directions](210-use-logical-properties-for-different-writing-directions.md) |
| --- | ---: |
## References

- [Container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
