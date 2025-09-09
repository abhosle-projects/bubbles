# Contrast card roulette (single-file app)

This zip contains the latest version of the app, ready to deploy anywhere that serves static files.

## Files
- `index.html` — the whole app (patterns, gestures, sound, PWA manifest, inline service worker, wake lock)
- `README.md` — deployment & usage tips

## Quick Deploy
**Netlify Drop (fastest)**
1. Open https://app.netlify.com/drop
2. Drag in `index.html` (not the zip) or upload a folder containing it
3. Done — you get an instant HTTPS URL

**GitHub Pages**
1. Create a repo and add `index.html` at the repo root
2. Settings → Pages → Source: `main` / root
3. Visit `https://<user>.github.io/<repo>`

**Vercel / Cloudflare Pages / DigitalOcean App Platform**
- Create a static site from a repo containing `index.html` at the repo root and deploy

## Use on phone
- iOS: Safari → Share → **Add to Home Screen** (turn ringer on for audio)
- Android: Chrome ⋮ → **Add to Home screen**
- Offline cache is best on HTTPS origins (service worker requirement).

## Gestures & Controls
- **Swipe →** / tap / **→ key**: next card
- **Swipe ←** / **← key**: previous card
- **Long‑press** anywhere: autoplay (every 2s)
- **Three‑finger tap**: reshuffle deck (keeps current card)
- First tap enables sound due to mobile audio policies.

## Notes
- Wake Lock keeps the screen awake where supported.
- The inline Service Worker pre-caches the page after first load; it’s intentionally minimal.
