GA SUSTAINABILITY ACTION HUB - install as a phone app (no Play Store)
======================================================================

Files in this folder (upload ALL of them, keep the names exactly):
  index.html, manifest.webmanifest, sw.js,
  icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png

1) PUT IT ONLINE (GitHub Pages, free) - about 3 minutes
   Do NOT use your product-passport repo: it already holds Threadmark.
   a. github.com > New repository > name it:  ga-hub   (Public) > Create.
   b. "Add file" > "Upload files" > drag in the 7 files > Commit changes.
   c. Settings > Pages > Source: "Deploy from a branch", Branch: main, folder: / (root) > Save.
   d. After about a minute your app is at:
        https://farhan228627.github.io/ga-hub/

2) INSTALL ON ANDROID
   Open that address in Chrome on the phone > menu (three dots) > "Install app"
   (or "Add to Home screen"). It then opens full-screen with its own icon
   and works offline.

3) MOVE YOUR DATA ACROSS (one time)
   The installed app keeps its own data. In the Claude version go to
   Reporting > Data & settings > Export & import > "Copy JSON backup",
   send that text to yourself, then in the installed app paste it into the
   box and press "Load pasted JSON".

4) GETTING UPDATES
   Whenever Claude gives you a new index.html: GitHub > ga-hub > open index.html
   > pencil/upload > replace it > Commit. Next time the app opens online it shows
   a blue "New version ready - Update" button. Tap it. Nothing else to do.
   (Only if sw.js changes do the cached files need a version bump; Claude will say so.)

Notes
 - Needs internet the first time; after that it opens offline.
 - Fonts load from Google when online; offline it uses the phone's own font.
 - iPhone: open in Safari > Share > Add to Home Screen.
