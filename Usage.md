# Usage

Two parts comprise this page.

## Menu

Bakery offerings appear within a simple `<ul>` beneath the Menu title in `index.html`. Modify the corresponding `<li>` element to update prices or product names. Insert additional entries using this format:

```html
<li>Sourdough loaf - $6</li>
```

## Today's hours

A function located in `script.js` executes when the "Show today's hours" button is clicked. Based on the current day, it displays either "Open today, 7am to 3pm" or a closure notice for Monday and Sunday. If the store's timing shifts, adjust the values within `script.js`:

```js
if (day === 0 || day === 1) { ... }
```

JavaScript standard numbering applies: Sunday equals 0, Monday equals 1, continuing through Saturday at 6.

## Styling

`style.css` defines fonts and colors at its start. The `body` uses a cream backdrop, while `button`, `h2`, and `header` utilize brown shades.

Next: [[Contributing]]
Back to: [[Home]] | Previous: [[Installation]]