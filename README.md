<div align="center">
  <img src="favicon.svg" alt="The Adventures of Anna and Max logo" width="96" />
  <h1>🏔️ The Adventures of Anna and Max</h1>
  <p><strong>A visual journey through nature's wonders: mountains, forests, and coastlines.</strong></p>
  <p>
    <a href="https://theadventuresofannaandmax.com/"><img src="https://img.shields.io/badge/live-theadventuresofannaandmax.com-5b8dfc" alt="Live site" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="License: MIT" /></a>
  </p>
  <p>
    <a href="#features">Features</a> &middot;
    <a href="#development">Development</a> &middot;
    <a href="#project-structure">Project structure</a> &middot;
    <a href="#testing-and-ci">Testing and CI</a> &middot;
    <a href="#license">License</a>
  </p>
  <img src="docs/screenshot.png" alt="A polaroid of redwoods from the journal" width="800" />
</div>

A small static photo journal: three polaroid-style photos (mountains, forest, coast) with handwritten captions, a full-screen lightbox, and a floating particle backdrop. It is plain HTML, CSS, and JavaScript deployed to Azure Static Web Apps.

## Features

- **Three-photo journal**: responsive `srcset` images (800w / 1200w) with lazy loading below the hero, descriptive captions, and a handwritten `Shadows Into Light` typeface.
- **Accessible lightbox**: click any photo to open an overlay with previous/next navigation, Escape/overlay/close-button dismissal, arrow-key navigation, focus restoration, and `aria-modal` labelling.
- **Ambient particle canvas**: soft floating particles behind the page that pause when the tab is hidden and disable themselves for `prefers-reduced-motion` (watched live).
- **Parallax title**: the hero title shifts subtly on scroll, disabled when reduced motion is preferred.
- **Installable metadata**: web manifest, favicon, theme colors for light/dark schemes, Open Graph/Twitter tags, JSON-LD website schema, sitemap, robots.txt, and a custom 404 page.
- **Privacy-friendly analytics**: loads the self-hosted Rybbit script from `analytics.manaiakalani.info`.
- **Hardened caching**: `staticwebapp.config.json` sets CSP and other security headers, long-lived immutable caching for images, and one-day caching for `styles.css` and `script.js`. HTML references carry content-hash `?v=` stamps so cached assets are busted on every change.

## Stack

- **Hosting:** [Azure Static Web Apps](https://azure.microsoft.com/en-us/products/app-service/static)
- **CI/CD:** GitHub Actions (auto-deploy on push to `main`; lint and Playwright test workflows)
- **Fonts:** [Google Fonts](https://fonts.google.com/) (Shadows Into Light)
- **Images:** Hosted in-repo (originally [Unsplash](https://unsplash.com/))
- **Analytics:** Self-hosted, cookie-free tracking

## Development

Static site - edit HTML/CSS/JS and push. Changes deploy automatically.

`styles.css` and `script.js` are cached for a day, so after changing either run `npm run stamp` and commit the updated HTML. CI fails the deploy if the hashes are stale.

```bash
npm install
npx playwright install chromium
npm start          # local server on http://127.0.0.1:4280
npm test           # Playwright against the local tree
npm run lint       # checks asset cache-busting stamps (same as npm run lint:assets)
npm run stamp      # version CSS/JS/image URLs after an asset change
```

Node 22 is expected (`.nvmrc`). `npm start` runs the zero-dependency `scripts/static-server.mjs`, which mirrors the Azure Static Web Apps headers, CSP, and 404 rewrite from `staticwebapp.config.json`. Tests can target a deployed site instead of the local tree by setting `BASE_URL`; `PORT` changes the default `4280`.

## Project structure

```
├── index.html                  # Journal markup, metadata, analytics snippet
├── styles.css                  # Layout, polaroid styling, lightbox, responsive rules
├── script.js                   # Parallax, particle canvas, lightbox, reduced-motion handling
├── 404.html                    # Custom not-found page
├── manifest.json               # Web app manifest
├── staticwebapp.config.json    # SWA headers, cache rules, 404 rewrite
├── scripts/
│   ├── static-server.mjs       # Local server matching SWA config
│   ├── stamp-assets.mjs        # Adds/checks ?v=<hash> asset stamps
│   └── asset-patterns.mjs      # Shared definition of stampable assets
├── tests/site.spec.ts          # Playwright + axe accessibility checks
├── images/                     # Photo variants and OG image
├── docs/screenshot.png         # README screenshot
└── .github/workflows/          # deploy.yml, lint.yml, test.yml
```

## Testing and CI

- **`test.yml`** runs on pushes and pull requests to `main`: `npm ci`, installs Chromium, runs `npx playwright test`, and uploads the HTML report for 14 days. `tests/site.spec.ts` covers the title/header, image loading, captions, lightbox open/close/prev/next/keyboard behavior, footer and skip links, asset hash stamps, the 404 page, and a critical accessibility scan with `@axe-core/playwright`.
- **`lint.yml`** runs `node scripts/stamp-assets.mjs --check` to fail if CSS/JS/image hashes are stale.
- **`deploy.yml`** re-checks stamps, then deploys to Azure Static Web Apps on pushes to `main` (and opens/updates PR environments). A missing `AZURE_STATIC_WEB_APPS_API_TOKEN_MANGO_FLOWER_0BF10A11E` secret fails push deploys, while Dependabot PRs skip the secret-dependent deploy.

Run the checks locally with `npm test` and `npm run lint`.

## Troubleshooting and limitations

- **A deploy or lint job says hashes are stale**: run `npm run stamp` and commit the updated `index.html`/`manifest.json` changes.
- **Tests need browsers**: if Playwright complains about a missing browser, run `npx playwright install chromium`.
- **Images do not appear offline**: the font, analytics script, and third-party requests are external; the photos themselves are local.
- **Analytics is production-side**: the page loads the Rybbit script from `analytics.manaiakalani.info`; remove the snippet if you fork the site and do not want that request.
- **Static host assumptions**: headers, CSP, and 404 rewriting are configured for Azure Static Web Apps in `staticwebapp.config.json`; another host will ignore them unless configured equivalently.

## Contributing

Issues and pull requests are welcome — open an issue at
[Manaiakalani/TheAdventuresOfAnnaAndMax/issues](https://github.com/Manaiakalani/TheAdventuresOfAnnaAndMax/issues).
Before opening a PR, run `npm run lint` and `npm test` (see
[Testing and CI](#testing-and-ci)); if you change CSS, JS, or images, run
`npm run stamp` and commit the updated HTML.

**Keywords:** nature photography, photo journal, photo gallery, mountains,
forests, coastlines, accessible lightbox, static site, Azure Static Web Apps,
Playwright, progressive web app.

## License

[MIT](LICENSE)
