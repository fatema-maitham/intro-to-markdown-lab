# The Anatomy of a CSS Flexbox


Flexbox is a CSS layout model that makes it easy to align, space, and distribute items inside a container — even when their size is unknown or dynamic. Here's a brief tutorial on the basic syntax of Flexbox.

## 1. Basic syntax

```css
.container {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
}
```

- **display: flex**: Turns an element into a flex container, making its direct children flex items.
- **flex-direction**: Sets the direction items are placed in — `row`, `row-reverse`, `column`, or `column-reverse`.
- **justify-content**: Aligns items along the main axis (e.g., `center`, `flex-start`, `space-between`).
- **align-items**: Aligns items along the cross axis (e.g., `center`, `stretch`, `flex-end`).

*Example:*

```css
.nav-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

> Tip: Think of `justify-content` as controlling horizontal spacing in a row layout, and `align-items` as controlling vertical spacing — but both flip if you switch `flex-direction` to `column`.

## 2. Sizing flex items

Individual items inside a flex container can *grow*, *shrink*, or *stay fixed* using the `flex` shorthand property.

*Example:*

```css
.item {
  flex: 1;
}
```

## 3. Wrapping items

By default, flex items try to fit on a single line. Use the *flex-wrap* property to let items move to the next line when they don't fit.

*Example:*

```css
.container {
  display: flex;
  flex-wrap: wrap;
}
```

For more information on Flexbox and how it's used in CSS, check out the [MDN docs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox).