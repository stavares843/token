# Token Management Card

A UI exercise: a mock "fine-grained API token" management card, built with plain HTML, CSS and JavaScript. No framework, no build step. All data is fake sample data that lives in the page.

**Live demo:** https://stavares843.github.io/token/token.html

https://github.com/stavares843/token/assets/29093946/4295c5b5-bdf6-47cc-8608-adda5945a662

## Features

- Token status badge computed from the expiry date: Valid, Expires soon (7 days or less) or Expired
- Sample dates are relative to today, so the demo always shows a mix of states
- Per-repository permission panels (accordion) with an expand/collapse all button
- Revoke a repository's access, with an in-page confirmation (Escape cancels)
- Regenerate a repository's token ID (random UUID) and reset its issue and expiry dates
- Status messages announced to screen readers through an `aria-live` region
- Keyboard friendly: real buttons, `aria-expanded` / `aria-controls`, visible focus styles
- Responsive card that fits small phone screens
- particles.js background that turns static when `prefers-reduced-motion` is set

Nothing is stored or sent anywhere. Reloading the page resets the demo.

## Run it

Open `token.html` in a browser. Or serve the folder locally:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/token.html
```

## Built with

- HTML, CSS and JavaScript
- [particles.js](https://github.com/VincentGarreau/particles.js) and [Font Awesome](https://fontawesome.com/) from a CDN
- GitHub Pages for hosting

## License

[MIT](LICENSE)
