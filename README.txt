JS FOOD — installable web app package

Files:
- index.html: the app
- manifest.webmanifest: app name, icon, standalone display
- sw.js: offline cache
- icon-192.png / icon-512.png: Android home-screen icons

IMPORTANT:
This is a Progressive Web App (PWA), not a compiled Android APK.
Android Chrome can install it as an app after it is hosted on an HTTPS website.
Service workers and PWA installation do not work reliably from a local file:// URL.

Free hosting route:
1. Create a GitHub account and a new public repository named js-food.
2. Upload all files from this folder to the repository root.
3. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
4. Wait for the Pages URL to appear.
5. Open that HTTPS URL in Chrome on your Samsung.
6. Chrome menu (⋮) > Install app / Add to Home screen.

Your meals are stored locally in the browser on your phone. Export a backup from Settings occasionally.
