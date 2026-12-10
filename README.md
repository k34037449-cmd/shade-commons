# SHADE COMMONS — INDIA | Ideathon Finalist Build

**Find your shade. Find your way.** A mobile-friendly shade discovery and local-commerce prototype.

## What's included

- Editorial landing page introducing the mission, use cases and local-partner concept; scroll-led storytelling and responsive design.
- Full-screen discovery experience built on MapLibre GL with a pitched 3D perspective and building extrusions where the selected map style supplies building geometry.
- OpenStreetMap/Overpass discovery of mapped trees, parks, gardens, green areas, public shelters, bus shelters and covered walkways.
- Browser GPS, one-time location, live location tracking, nearby candidate ranking and filters.
- Pedestrian route estimates and maneuver instructions through the existing Valhalla-backed server endpoint.
- Voice read-aloud for route guidance and optional speech commands in browsers that support the Web Speech API (Chrome/Edge recommended).
- Search for places across India.
- Local-partner expression-of-interest form and clearly marked sponsored-placement concept.
- Installable PWA shell (manifest + service worker) for supported browsers.
- Two-stage journey: welcome/story page first, then the map as page two; sign-up/sign-in routes to the map and greets the profile by first name. Guest users can open the map directly.
- Raised, category-specific map pins (🌳 trees, 🚏 bus shelters, 🏛️ public shelters, 🌿 parks, etc.) for easier identification.
- Demo account profile stored locally in the current browser.

## Run on Windows

1. Install Node.js 20 or newer.
2. Extract this ZIP and open the `shade-commons-india` folder in VS Code.
3. Open Terminal in that folder and run:

```bash
npm start
```

4. Open `http://localhost:3000`.
5. Click **Explore the shade map**, then **My location** and allow browser location permission.
6. Zoom into a neighbourhood and use **Scan this area**. Select a candidate and choose walking directions.

For local development with automatic server restart: `npm run dev`.

## 3D map and voice notes

- The map uses the OpenFreeMap Liberty style through MapLibre GL. The 3D button tilts the camera; building extrusions are added when the style exposes compatible building geometry. It is a 3D-style perspective map, not a photorealistic digital twin or guaranteed terrain model.
- Voice read-aloud uses the browser's speech synthesis. Speech command input depends on browser support for `SpeechRecognition`/`webkitSpeechRecognition`; Chrome or Edge is recommended. Voice recognition, GPS and PWA installation generally require HTTPS in a deployed environment (localhost is treated as secure for development).
- Third-party map tiles, geocoding, Overpass and Valhalla are public services and may rate-limit, change, or be unavailable. For a public launch, arrange appropriate service hosting/keys, caching, attribution and usage limits.

## Important prototype boundaries — do not present these as production-complete

- **Accounts are demo-only.** The current sign-in/create-account flow stores a profile in browser local storage. It is not secure authentication, does not sync across devices and must not be used for passwords or sensitive data.
- **Partner leads are demo-only.** Partner enquiries are saved in the current browser's local storage. No email, CRM, payment or commission settlement is connected.
- **No real commission is charged.** The sponsored placement is a product concept; all paid placements must be labelled, and a real commission model needs partner contracts, invoicing/payment integration, refunds and tax/compliance review.
- **Shade is not guaranteed.** OSM objects are displayed as mapped candidates, not confirmed shade. Tree canopy, time-of-day shade, shelter access, opening hours and accessibility need field verification/community evidence before making claims.
- **Navigation is an estimate.** Routing depends on mapped pedestrian paths and a public routing service. It is not turn-by-turn safety assurance. Users should follow local signs and conditions.

## Suggested next build before a real launch

1. Replace demo local storage accounts with a secure authentication provider (e.g. Supabase Auth or Firebase Auth), server-side sessions and account recovery.
2. Store partner profiles, shade reports, verification photos/consent, user feedback and audit history in a managed database with access rules.
3. Add a moderator workflow: community report → evidence review → field verification → status and timestamp. Do not auto-label unverified places as verified.
4. Add a partner portal with map-based catchment selection, campaign budgets, sponsored listing labels, impressions/clicks, opt-in offers and transparent billing.
5. Integrate a compliant payment provider only after legal, tax, privacy and commercial review. Start with a clearly priced monthly listing or qualified-lead fee before considering commission on transactions.
6. Use a dedicated map/routing provider or self-hosted services with monitoring, caching, quotas, attribution and fallback behaviour.
7. Run accessibility, security, privacy, device and field tests across Chennai neighbourhoods before public release.

## Data and attribution

Map and mapped-object data are based on OpenStreetMap contributors (ODbL). Map style/tiles are provided by OpenFreeMap. Geocoding uses Photon with Nominatim fallback. Shade discovery uses Overpass. Walking routes use Valhalla. These services are independent; availability is not guaranteed.

## Make it an app

The included PWA is the fastest first step: deploy the site over HTTPS, open it in Chrome on Android, choose **Install app** / **Add to Home screen** from the browser menu. On iPhone, open in Safari and use **Share → Add to Home Screen**. This creates an installable web app, not a native App Store binary. For Play Store/App Store distribution later, wrap the tested PWA with Capacitor or build a dedicated React Native/Flutter client, after replacing demo auth and lead storage.


## Shade Commons finalist expansion (December 2026)

This build adds:
- MapLibre 3D perspective by default, 3D building extrusions where the map style exposes building-height data, and an optional terrain DEM layer. Terrain/building coverage depends on the tile provider and zoom level.
- Walking and bicycle route profiles through Valhalla. Routes use mapped pedestrian/cycle network data where available; they are not guaranteed to be traffic-safe or shade-optimised.
- Regional current weather context from Open-Meteo (temperature, feels-like, humidity, wind, precipitation and UV index when available). Weather is not a measurement under a particular tree canopy.
- Community shade submissions with pending-review status.
- Tree-loss / damage reporting endpoints that create review tickets. Reports do not automatically prove tree cutting, remove markers, or contact authorities.
- Community milestones based on submissions received by this running prototype.
- Local-value concept panel describing possible partner discovery, without inventing revenue, footfall or economic-impact numbers.

### New API endpoints
- `GET /api/weather?lat=...&lon=...`
- `GET /api/community`
- `GET /api/contributions`
- `POST /api/contributions`
- `POST /api/tree-report`
- `POST /api/route` accepts `mode: "pedestrian"` or `mode: "bicycle"`.

### Important production work still required
This is an ideathon prototype, not yet a production civic reporting platform. Community contributions and tree reports are stored in server memory and will be lost when the server restarts or sleeps. Before public launch, connect a persistent database, implement moderation/admin authentication, abuse prevention, photo evidence storage with consent, user account security, privacy policy, and an escalation process with relevant local authorities. Never present an unverified community report as a confirmed tree-felling event. OSM candidate data may be incomplete or out of date; campus/private-access filtering is best-effort based on mapped access tags and education polygons.

### HTTPS deployment
Deploy this Node service as a Render Web Service using `npm install` and `npm start`. Render provides HTTPS on its `onrender.com` hostname. GPS and microphone permissions require a secure context (HTTPS or localhost). See `README.md` deployment section and the Render docs at https://render.com/docs/web-services.


## Separate pages
- Home / welcome page: `/`
- Full-screen interactive shade map: `/map` (served from `public/map.html`)
- The Explore buttons and successful local demo sign-in/sign-up navigate to `/map`. The map page Home controls return to `/`.


## Separate-page navigation and working prototype flows

- `/` is the standalone welcome/landing page.
- `/map` is the standalone full-screen map page.
- Landing-page sign-in/sign-up uses a local demo profile in the current browser and redirects to `/map`. It is not secure production authentication.
- The local-partner form submits to `POST /api/partners` and receives a server acknowledgement. Partner enquiries are currently held in server memory and are lost on restart/redeploy; add a persistent database and protected admin workflow before accepting real partner data.
- The service worker cache is versioned (`v3`) so the corrected separate-page build replaces the previous cached shell.
