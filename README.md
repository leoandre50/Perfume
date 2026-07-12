# Tndoudessance — Landing Page

A single-file landing page for **Tndoudessance**, a fictional nocturnal perfume house.
Everything lives in [`index.html`](./index.html) — no build step, no dependencies.

## Design

- **Palette** — **gold and black**: a near-black ground, warm ivory text, and gold
  as the single luxe accent (deep antique gold through pale champagne highlight).
- **Type** — Bodoni Moda (Didone display, the vernacular of fragrance advertising),
  Jost (geometric caps for labels), EB Garamond (body). Loaded from Google Fonts.
- **Signature moment** — an animated *sillage* (scent trail) rising off the flacon,
  drawn on `<canvas>`, with the fragrance notes laid out as an illuminated
  top → heart → base trail. Honours `prefers-reduced-motion`.

## Viewing it

Just open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Publishing with GitHub Pages

1. Push this branch (or merge it to your default branch).
2. In the repository: **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
4. Choose the branch and the `/ (root)` folder, then **Save**.
5. Your site goes live at `https://leoandre50.github.io/Perfume/` within a minute.
