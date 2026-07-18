# Install Unrestricted on your phone — free, no App Store 🌿

Unrestricted is a **PWA** (Progressive Web App). It installs straight from your
browser to your home screen — its own icon, full-screen, works offline. No Apple
account, no Google account, no cost.

Because phones only let you "install" a web app that's served over **https**, you
have two easy options:

---

## Option A — Put it online free, then install (recommended, ~3 min)
Hosting a folder of files for free is quick:

1. Go to **https://app.netlify.com/drop** (free, no account needed to start).
2. Drag the whole **Unrestricted-PWA** folder onto the page.
3. Netlify gives you a link like `https://unrestricted-xyz.netlify.app`.
4. Open that link on your **phone**:
   - **iPhone (Safari):** tap the **Share** button → **Add to Home Screen** → **Add**.
   - **Android (Chrome):** tap **⋮** menu → **Install app** (or the "Install" banner that pops up).
5. Done — tap the new **Unrestricted** icon on your home screen. It opens full-screen
   and works even with no internet.

(Other free hosts work the same way: Vercel, GitHub Pages, Cloudflare Pages.)

---

## Option B — Try it instantly on your computer
Double-click **index.html** to open it in any browser and use the full app right now.
(Installing to a phone home screen needs Option A's https link.)

---

## What you get once installed
- Its own **Unrestricted** app icon (the sprout mark) on your home screen
- Launches **full-screen**, no browser bars — looks and feels like a native app
- **Works offline** — the recipe library and the whole app are cached on first open
- Every recipe **adapts to your restrictions** (dairy-free, gluten-free, etc.) so no
  allergy ever leaves a meal empty

## Files in this folder (don't rename them)
```
index.html              the app
manifest.webmanifest    makes it installable (name, icon, colors)
sw.js                   service worker — enables offline
icons/                  app icons (180/192/512)
```
