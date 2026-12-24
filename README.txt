Katharine's Reef - installable web app
=======================================

A coral reef game made for Katharine by Gem. Plant corals, keep them safe
from starfish, plastic and heatwaves, and grow a reef worth 20 points to win.

Files (all at the top level, upload them all together):
  index.html               the game
  manifest.webmanifest     app name, colours and icons
  sw.js                    service worker: makes it work offline
  icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png
  four .woff2 font files   so it looks right offline

Hosting on GitHub Pages:
  1. New public repository (suggested name: katharines-reef).
  2. Add file > Upload files > select all these files > Commit changes.
  3. Settings > Pages > Deploy from a branch > main, /(root) > Save.
  4. After a minute or two it's live at
     https://YOUR-USERNAME.github.io/katharines-reef/

Installing:
  iPhone/iPad (Safari): Share > Add to Home Screen.
  Android (Chrome): tap Install on the banner, or menu > Install app.

Updating later:
  Upload the changed files (same names), then open sw.js and change
  VERSION (for example 'v1' to 'v2') so installed copies pick up the update.

Progress is saved on each device, in the browser.
