# Nesting & Cascade Layers

## Description

This project demonstrates native CSS nesting, component scoping, and Cascade Layers using an Interactive Flight Booking Card.

The stylesheet uses three layers:

```css
@layer reset, base, components;
```

The global button uses styles from the `base` layer, while the booking card button receives scoped styles from the later `components` layer.

## How to Run

1. Download or clone the repository.
2. Keep `index.html` and `styles.css` in the same folder.
3. Open `index.html` in a modern web browser.

## AI Assistance

### AI Tool Used

ChatGPT

### AI Prompt Used

I need to write a modern CSS file for the provided HTML. At the very top, establish three cascade layers: `reset`, `base`, and `components` in that order. Place global styles, like heading sizes and a generic `.btn` button style, inside the `base` layer. Place all of the `.booking-card` flight element styles inside the `components` layer. Within the components layer, use native CSS Nesting to scope all sub-elements, like title, badge, and footer, directly inside the parent `.booking-card` selector. Ensure you use the parent selector `&` operator for hover and active pseudo-classes.
