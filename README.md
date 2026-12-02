# nuanalytics-site

Public marketing site for [NuAnalytics](https://nuanalytics.app), the Overwolf desktop app for League of Legends and Marvel Rivals. League ships as a Tier List and champion pages in the desktop window. A champ-select overlay and a post-game summary are planned and are not in the app today. It holds the product page, privacy policy, terms of use, and the `riot.txt` placeholder Riot uses when reviewing API access.

## Hosting

The site is hosted on Cloudflare Pages (project `nuanalytics`) and serves [nuanalytics.app](https://nuanalytics.app) and www. Connect this repository to that Pages project so every merge to `main` deploys, and every pull request gets its own preview URL.

These are plain static files. There is no build step: set the Pages build command to none and the output directory to `/`.

## Editing the site

1. Branch from `main` and edit the files.
2. Open a pull request. Cloudflare will publish a preview URL for review.
3. Merge to `main` to deploy to production.

### Cache-busting CSS

Cloudflare caches `styles.css` for four hours. Whenever you change `styles.css`, bump the `?v=N` query on every `styles.css` link in the HTML files (`index.html`, `privacy.html`, `terms.html`, `404.html`). The current version is `v=3`.

### Do not add `_redirects`

A `_redirects` file caused a 308 redirect loop on Cloudflare Pages. Never add one back.

### Riot requirements

- Keep `riot.txt` at the site root. After Riot issues a Production verification code, replace the placeholder with that code.
- Keep the Riot legal boilerplate in the footer of every page.

