# Reda Ghafla — Portfolio

A static, single-page portfolio: plain HTML, CSS and a small JavaScript file. It needs no build step and has no dependencies, and all fonts are self-hosted, so it makes no third-party requests.

Live site: https://ghaflareda-ds.github.io

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Update your links

Edit `js/config.js`:

```js
window.PORTFOLIO_CONFIG = {
  email: "ghaflareda@gmail",
  linkedin: "https://www.linkedin.com/in/reda-ghafla-49a59a309/",
  cvUrl: "assets/cv/Reda-Ghafla-CV.pdf"
};
```

Any value left as `""` shows a clearly labelled "coming soon" or "on request" state, never a broken link. For the CV, put the PDF in `assets/cv/` first.

## Structure

```
ghaflareda-ds.github.io/
├── index.html              all content (SEO-friendly, readable without JS)
├── css/styles.css          design system + responsive layout
├── js/config.js            email / LinkedIn / CV settings
├── js/main.js              nav, galleries, lightbox, reveal animations
└── assets/
    ├── fonts/              Inter, Instrument Serif, JetBrains Mono (woff2)
    ├── img/projects/       charts exported from the project notebooks
    ├── img/og-image.png    social share preview
    └── cv/                 place your CV PDF here (create the folder)
```

## Content sources

All project text, numbers and charts come from these notebooks:

- [Maxwell-Boltzman-Distribution](https://github.com/ghaflareda-ds/Maxwell-Boltzman-Distribution): `Maxwell Boltzman Distribution.ipynb`
- [gold_forecast_yahoo_finance](https://github.com/ghaflareda-ds/gold_forecast_yahoo_finance): `Gold Forecast.ipynb`, `README.md`
- [Energy-data](https://github.com/ghaflareda-ds/Energy-data): `Energy_data.ipynb`

When a project changes, update its card in `index.html` and re-export the charts to `assets/img/projects/` as `.webp`.

## Deploy

Hosted on GitHub Pages from the root of the `main` branch of `ghaflareda-ds/ghaflareda-ds.github.io`. Push to `main` and the site updates within a minute or two.
