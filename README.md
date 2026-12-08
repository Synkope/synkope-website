# Synkope

Website for Synkope AS, a Norwegian consulting company. Plain HTML, CSS and JavaScript, no framework and no build step beyond copying files.

🌐 **Live site**: [https://synkope.github.io/synkope-website/](https://synkope.github.io/synkope-website/)

## Services covered

- **IT infrastructure and cloud** – GitOps, infrastructure as code, DevOps
- **Project management** – Prince2® and SAFe certified project managers
- **Information security** – risk assessments and security measures
- **EMC testing** – electromagnetic compatibility for military equipment

## Project structure

```
synkope-website/
├── index.html              # Home page (single page with anchored sections)
├── personvern.html         # Privacy policy
├── tjenester/              # One page per service
├── css/
│   ├── fonts/              # Inter and Open Sans (woff2, latin subset, OFL)
│   ├── tokens.css          # Design tokens (colors, type, spacing, ...)
│   ├── components.css      # Shared .s-* components built from tokens
│   └── style.css           # @font-face rules, then page-level styles
├── js/
│   ├── script.js           # Navigation, smooth scroll, contact form
│   ├── content-loader.js   # Applies content/no.json to index.html
│   └── plausible.js        # Self-hosted Plausible analytics
├── content/no.json         # Norwegian copy used by the content loader
├── design-system/          # Design system documentation (not deployed)
├── images/
├── tests/                  # Playwright end-to-end tests
└── scripts/                # Image optimisation
```

Stylesheets must load in this order: `tokens.css`, `components.css`, `style.css`. Fonts are
self-hosted (`css/fonts/`, declared at the top of `style.css`); the site makes no requests to Google. See
[`design-system/DESIGN-SYSTEM.md`](design-system/DESIGN-SYSTEM.md) for tokens, components and conventions.

## Local development

Requires Node.js (CI uses Node 26).

```bash
npm ci --omit=optional   # install dev tools
npm run dev              # serve on http://localhost:8000
```

| Command                | What it does                                |
| ---------------------- | ------------------------------------------- |
| `npm run lint`         | ESLint (flat config in `eslint.config.mjs`) |
| `npm run format`       | Prettier, writes changes                    |
| `npm run format:check` | Prettier, check only (runs in CI)           |
| `npm test`             | Playwright tests (starts its own server)    |
| `npm run optimize`     | Compress images and generate WebP versions  |

A Husky pre-commit hook runs lint and format checks. The `Makefile` wraps the same commands (`make help`).

## Editing content

Service pages (`tjenester/*.html`) are plain HTML: edit them directly.

Home page text exists in two places: `index.html` and `content/no.json`. `js/content-loader.js` replaces
the HTML text with the JSON text after the page loads, so **edit both**, or the page will show one
version briefly and then switch to the other.

## Deployment

Pushes to `main` run CI (`.github/workflows/ci.yml`: lint, format check, Playwright in Chromium and
Firefox). When CI passes, `.github/workflows/deploy.yml` copies the site into `dist/` and publishes it to
GitHub Pages.

GitHub Pages cannot set custom HTTP headers. Security policy is therefore limited to what works in a
`<meta>` tag: `Content-Security-Policy` (without `frame-ancestors`) and `referrer`.

## Contact form

The form in `index.html` posts to Formspree. Set `CONFIG.formspreeEndpoint` in `js/script.js` to the real
form URL and allow `https://formspree.io` in the `connect-src` directive of the page's
Content-Security-Policy, otherwise submissions are blocked.

## Contact

post@synkope.io · Oslo, Norway

## License

Proprietary. All rights reserved, Synkope AS.
