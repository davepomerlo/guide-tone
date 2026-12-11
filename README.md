# Guide Tone: Harmony & Ear Lab (installable app)

This folder is a complete Progressive Web App (PWA). Host it once on GitHub Pages and anyone can
open the link and install it like a normal app on Android, Windows, Mac, Chromebook or iPhone.
It works offline, and every time you update the files on GitHub, everyone's installed copy
updates itself the next time they open it while online.

## 1. Put it on GitHub Pages (one time, about 10 minutes)

1. Sign in to github.com and click **New repository**. Name it `guide-tone`, set it to **Public**, and create it.
2. On the new repo page, click **Add file → Upload files**. Drag in everything in this folder:
   `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the `icons` folder. Click **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**,
   branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the app is live at:
   `https://davepomerlo.github.io/guide-tone/`

Share that link. That's the download link.

## 2. How people install it

- **Android (Chrome):** open the link, tap the menu, then **Install app** (or **Add to Home screen**).
- **Windows / Mac / ChromeOS (Chrome or Edge):** open the link and click the install icon at the right of the address bar.
- **iPhone / iPad (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

The app then opens in its own window with its own icon, and works without a connection.

## 3. How updates work

1. Replace `index.html` in the repo with the new version (**Add file → Upload files**, same name, commit).
2. GitHub Pages republishes in about a minute.
3. Installed copies load the new page the next time they open online, because the service worker
   (`sw.js`) always asks the network for the page first. Offline, they use the last copy they saw.

If you change icons, also change the `CACHE` name at the top of `sw.js` (for example to today's date)
so old cached icons are cleared.

## 4. Optional: app stores

- Go to **pwabuilder.com**, paste your GitHub Pages link, and it packages the app for the
  **Google Play Store** (needs a Google Play developer account, which has a one-time fee) and the
  **Microsoft Store**. Store versions load your GitHub Pages site, so they also update automatically,
  with no need to resubmit to the store for content changes.

## Sound credits

The instrument sounds are recorded samples: the Salamander Grand Piano (CC BY 3.0, Alexander Holm) and the Musyng Kite soundfont (CC BY-SA 3.0). Details are in `SOUND-CREDITS.md`. The `sounds/` folder must be uploaded along with `index.html`.
