# Shade Commons — Cloudflare Workers deployment variant

This folder preserves the original `public/` frontend and adds `worker.js` plus `wrangler.toml` for Cloudflare Workers static assets and API routing. The original `server.js` remains for local development.

## Cloudflare dashboard settings
- Repository root directory: `shade-commons-india` if your GitHub repository has this folder at its top level; otherwise leave it blank if the files are at repository root.
- Build command: leave blank.
- Deploy command: `npx wrangler deploy`
- Preview command: leave blank / disable preview builds for the first deployment.

Cloudflare will use `wrangler.toml` and the `public/` directory as static assets. Routes `/` and `/map` are mapped to `index.html` and `map.html`; `/api/*` is handled by `worker.js`.

## Important prototype limitations
- Demo sign-in remains browser-local only, not secure authentication.
- Community submissions, tree reports, partner enquiries, rate limits and short-lived cache are held in Worker isolate memory. They can disappear between isolate restarts and are not shared reliably across instances. Do not collect real partner/customer personal data until a persistent database and privacy controls are added.
- The public Overpass, Valhalla, Photon, Nominatim and Open-Meteo services can rate-limit or fail.
- Shade candidates are mapped OSM objects, not verified shade; routes are not sun-shadow optimized.

## Local test
The original Node server remains available: `npm install` then `npm start`. The Worker deployment requires a separate smoke test after deployment. Check `/api/health`, `/`, `/map`, weather, shade scanning, route requests and partner enquiry flow before sharing the URL.
