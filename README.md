# P2 Timeline — PWA

## How to publish for free on GitHub Pages

### Step 1 — Create a GitHub account
Go to https://github.com and sign up (free).

### Step 2 — Create a new repository
1. Click the "+" icon → "New repository"
2. Name it: `p2-timeline` (or anything you like)
3. Set it to **Public**
4. Click "Create repository"

### Step 3 — Upload the files
1. In your new repository click "uploading an existing file"
2. Upload ALL files in this folder:
   - index.html
   - manifest.json
   - sw.js
   - icons/icon-192.png
   - icons/icon-512.png
3. Click "Commit changes"

### Step 4 — Enable GitHub Pages
1. Go to your repository → Settings → Pages
2. Under "Source" select: **Deploy from a branch**
3. Branch: **main** / folder: **/ (root)**
4. Click Save

### Step 5 — Get your URL
After ~1 minute your app is live at:
`https://YOUR-USERNAME.github.io/p2-timeline/`

Share this URL with your team!

---

## Installing on a smartphone

### Android (Chrome)
1. Open the URL in Chrome
2. Tap the 3-dot menu → "Add to Home screen"
3. Or tap the "Install" banner that appears automatically

### iPhone (Safari)
1. Open the URL in Safari
2. Tap the Share button (box with arrow)
3. Scroll down → tap "Add to Home Screen"
4. Tap "Add"

The app will appear on your home screen like a native app.
It works offline once installed.

---

## Updating the app
Just re-upload index.html to GitHub. The service worker will update automatically within 24h,
or users can force-refresh by closing and reopening the app.
