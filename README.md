# Daily Work Report: website / installable web app

```
daily-work-report-web/
├─ index.html              ← the whole tracker (UI + logic)
├─ manifest.webmanifest    ← app name, icons, colours (makes it installable)
├─ sw.js                   ← service worker: works offline
├─ privacy-policy.html     ← needed for the Play Store (add your email)
├─ icons/                  ← app icons
├─ screenshots/            ← used by the install screen
└─ .vscode/                ← recommends the Live Server extension
```

## Step 1: Run it locally in VS Code

1. Unzip, then in VS Code use **File › Open Folder…** and pick `daily-work-report-web`.
2. VS Code will suggest the **Live Server** extension (bottom-right pop-up). Click **Install**.
   (Or open Extensions with `Ctrl+Shift+X`, search "Live Server" by Ritwick Dey, and install it.)
3. Right-click `index.html` › **Open with Live Server**, or click **Go Live** in the blue status bar.
   The browser opens at `http://127.0.0.1:5500/index.html`.

> Use Live Server, not double-clicking the file. Offline mode and "Install app" only work over `http://`.

### Test checklist
- [ ] Add, edit, complete and delete tasks; refresh the page, and the tasks are still there
- [ ] Reports & Export: Download PDF, Excel and CSV, Print, Copy as text
- [ ] Backup: Export JSON, then Import it back
- [ ] Phone layout: press `F12` › device toolbar icon (or `Ctrl+Shift+M`) › pick a phone
- [ ] Offline: F12 › **Application** › Service workers shows *activated*; tick **Offline** and refresh, and the app still loads
- [ ] Install: in Chrome/Edge, an **⤓ Install app** button appears in the header (also an icon in the address bar)

### Test on your phone (same Wi-Fi)
Find your PC's IP (`ipconfig` on Windows), then open `http://<your-ip>:5500/index.html` on the phone.
(Install and offline mode need HTTPS on a phone; they will work after Step 2.)

### After you change index.html
Change `const CACHE = 'dwr-v1'` in `sw.js` to `dwr-v2`, `dwr-v3`… so browsers pick up the new version.

## Step 2: Put it online (coming next)
Free HTTPS hosting, e.g. GitHub Pages or Netlify, gives you a link like `https://yourname.github.io/daily-work-report/`.

## Step 3: Play Store (after Step 2)
Turn the live website into a Play Store app (.aab) with **PWABuilder** (pwabuilder.com). No Android Studio needed.
