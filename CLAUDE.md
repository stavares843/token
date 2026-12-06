# CLAUDE.md

A UI exercise: a mock API token management card in one file, `token.html`. Plain HTML, CSS and JavaScript.

## Run it

Open `token.html` in a browser, or:

```
python3 -m http.server 8000
```

then open http://localhost:8000/token.html. There are no tests and no CI.

## Hosting

Served by GitHub Pages at https://stavares843.github.io/token/token.html.

## Rules

- No framework and no build step.
- All data is fake sample data in the page. Nothing is stored or sent anywhere.
- particles.js and Font Awesome load from a CDN.
- The particles background must stay static when `prefers-reduced-motion` is set.
