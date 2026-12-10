# Deploy Shade Commons to HTTPS with Render

1. Extract the ZIP on your computer.
2. Create a GitHub repository named `shade-commons-india`.
3. Upload the *contents* of the `shade-commons-india` folder to the repository root (keep `package.json`, `server.js`, `render.yaml`, and `public/` at the top level).
4. In Render, choose **New → Blueprint** and connect that GitHub repository. Render reads `render.yaml` and creates the Node web service. If using **New → Web Service** instead, use build command `npm install` and start command `npm start`.
5. Wait for deployment. Open the `https://...onrender.com` URL assigned by Render.
6. Check `https://YOUR-RENDER-HOST/api/health` and confirm `ok: true`.
7. Open the site on a phone. Allow location only when you want nearby shade and weather. Microphone/voice recognition requires browser permission and supported browser APIs.

Render supplies HTTPS automatically. Use the HTTPS address, not plain HTTP, for GPS and microphone access.

## Important prototype limits

- Weather is sourced from Open-Meteo and is a regional forecast, not a temperature reading under a particular tree.
- 3D buildings/terrain depend on public map tile coverage and internet access.
- Cycling routes use mapped bicycle network data where available; they are not a guarantee of a protected cycle lane or a safe road.
- Shade trails route through nearby mapped candidates. They are not yet physically modelled against sun angle, tree-canopy geometry or building shadows.
- Community contributions and tree reports are currently held in server memory. They are lost when the service restarts/redeploys. Add a persistent database and a moderated admin workflow before a public launch.
- A tree-loss report is a community observation awaiting human review, not automatic proof of tree cutting. It does not automatically remove a mapped candidate or notify authorities.
- School/private-campus filtering relies on OpenStreetMap access tags and mapped education boundaries; it cannot guarantee every restricted site is identified. Keep a manual moderation/report process.
- Account and partner forms in this prototype remain demo-only/local-browser functionality. Do not collect real passwords or payments until secure authentication, persistent storage, privacy terms and payment integrations are implemented.

## Later: Android / iOS packaging

The project is a web app/PWA foundation. After HTTPS deployment and testing, package it with Capacitor. Android builds require Android Studio. iOS builds require a Mac with Xcode and Apple Developer enrolment. See https://capacitorjs.com/docs/getting-started.


## Corrected separate-page build

After uploading this ZIP's `shade-commons-india` contents to GitHub and redeploying on Render, verify:

1. `https://YOUR-SERVICE.onrender.com/` opens the welcome page.
2. `https://YOUR-SERVICE.onrender.com/map` opens the map directly.
3. Sign-up creates a local demo profile and navigates to `/map`; sign-in uses that same browser profile.
4. The local partner form submits to `/api/partners` and shows a received confirmation.

If an old page remains open, close the old tab and reload the site. The updated service worker cache is `v3`.

Prototype limitations: demo sign-in is browser-local, not secure account authentication; partner enquiries and community submissions are in-memory and not durable across service restarts.
