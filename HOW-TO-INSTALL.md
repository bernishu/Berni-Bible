# Berni's Interlinear Bible — Android app (PWA)

This folder is a complete installable web app. On your phone it installs to the
home screen, opens full‑screen with no browser bar, and works offline after the
first load. Your bookmarks, gloss edits, and reading settings are saved on the
device.

Files: `index.html` (the app), `manifest.webmanifest`, `sw.js` (offline cache),
and three icons. Keep them together in one folder.

## Why it needs hosting
Android only offers "Install app" for pages served over **https** (a real web
address). Opening the file directly from storage will show the Bible but will
**not** offer installation or offline mode. So you first put this folder online
once, then install from that link.

## Easiest way — Netlify Drop (free, ~2 minutes, no account required)
1. On a computer, go to **https://app.netlify.com/drop**
2. Drag the whole **"Berni Bible App"** folder onto the page.
3. It uploads and gives you an https link like `https://something.netlify.app`.
4. On your Android phone, open that link in **Chrome**.
5. Tap the **⋮** menu → **Install app** (or **Add to Home screen**).
6. Open it from the new home‑screen icon. Done — it now works offline.

## Alternatives
- **GitHub Pages:** create a repo, upload these files, enable Pages, use the URL.
- **Any static host** (Vercel, Cloudflare Pages, your own web space) works the same way.

## Notes
- The app is one large file (~22 MB), so the first load may take a few seconds;
  after that the service worker caches it for instant, offline use.
- Data is stored per web address. If you later host it at a different URL, the
  bookmarks/edits from the old one won't carry over automatically.
- To publish an update, replace the files on your host and bump the cache name
  in `sw.js` (change `berni-bible-v1` to `-v2`) so phones fetch the new version.

## Want a real .apk instead?
A true installable APK (no hosting, sideloaded) can be built from this same
HTML with a Capacitor project in Android Studio. Ask and I'll prepare that
project for you.
