# ASTRO AI PWA (v8)

## Contents
- `index.html` — ASTRO AI app with PWA manifest & service worker registration
- `manifest.json` — PWA manifest
- `sw.js` — Service worker for offline caching
- `wrangler.toml` — Cloudflare Wrangler static assets configuration
- `worker.js` — Optional Cloudflare Worker entry script
- `icons/` — PWA icons generated from your uploaded Astro 'A' logo (`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.png`)

## Deploy to Cloudflare (Wrangler)
```bash
npx wrangler deploy
```

## Deploy to GitHub Pages
1. Push all files in this folder to a GitHub repository.
2. Enable **Settings > Pages** on `main` branch (`/ (root)`).
