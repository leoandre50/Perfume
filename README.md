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

Deployment is automated by [`.github/workflows/deploy-pages.yml`](./.github/workflows/deploy-pages.yml).
On every push to `main`, the workflow enables Pages (first run only) and deploys
the site — no manual Settings toggle required.

Once this branch is merged to `main`, the site goes live at:

**https://leoandre50.github.io/Perfume/**

To deploy without waiting for a push, run the **Deploy landing page to GitHub Pages**
workflow manually from the repository's **Actions** tab (`workflow_dispatch`).

> If the first run fails to enable Pages (org policy can block API enablement),
> enable it once under **Settings → Pages → Source → GitHub Actions**, then re-run.
