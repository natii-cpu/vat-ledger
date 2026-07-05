# VAT Purchase Ledger — installable web app

This folder turns the receipt-extractor tool into a small installable app
(a "PWA") using your existing GitHub account. No coding needed.

## 1. Put it on GitHub Pages (5 minutes)

1. Go to https://github.com/new and create a new repository — call it
   something like `vat-ledger`. Keep it Public (GitHub Pages on free
   accounts only works with public repos, or a private repo if you have
   GitHub Pro).
2. On the new repo's page, click **"uploading an existing file"** (or
   **Add file → Upload files**).
3. Drag in all 4 files/folders from this `vat-ledger-pwa` folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` (the whole folder, containing `icon-192.png` and `icon-512.png`)
4. Commit the files (the green "Commit changes" button).
5. Go to the repo's **Settings → Pages**.
6. Under "Build and deployment", set **Source: Deploy from a branch**,
   branch: `main`, folder: `/ (root)`. Save.
7. Wait ~1 minute, then GitHub will show you a URL like:
   `https://yourusername.github.io/vat-ledger/`

That URL is now your live app.

## 2. Install it on your Android phone

1. Open that URL in **Chrome** on your phone.
2. Tap the **⋮** menu (top right) → **"Add to Home screen"** (or you may
   see an automatic **"Install app"** banner).
3. Confirm — you'll get a home-screen icon that opens full-screen, no
   browser bars, like a normal app.

## 3. Install it on your PC

1. Open the same URL in **Chrome** or **Edge** on your computer.
2. Look for an **install icon (⊕ or a little monitor)** in the right side
   of the address bar, or open the **⋮** menu → **"Install VAT Purchase
   Ledger..."**.
3. It opens afterward in its own window, pinned to your taskbar/start
   menu like any other app.

## Notes

- The app talks to Claude's API directly from your browser to read the
  receipt photos — it needs an internet connection to do the extraction
  step. Everything else (reviewing/editing/exporting the CSV) works
  offline once the app is loaded.
- If you ever update the tool, just re-upload the changed `index.html`
  to the same GitHub repo and the installed app will pick up the new
  version next time it's opened online.
