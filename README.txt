LEVEL UP 2027 — Installable PWA

WHAT THIS IS
A phone-friendly web app with a home-screen icon. It is not an APK.
It needs to be published at an HTTPS address once. After the first load,
the service worker caches the app so it can open offline. Progress is stored
in the browser's local storage on that device.

PHONE-ONLY PUBLISHING (one practical route)
1. Create/sign in to a GitHub account in Chrome.
2. Create a new PUBLIC repository named level-up-2027.
3. In the repository, use Add file > Upload files.
4. Upload the contents of this folder (index.html, manifest.webmanifest,
   service-worker.js, and the icons folder). Commit the files.
5. Open repository Settings > Pages.
6. Under Build and deployment, choose Deploy from a branch, select main
   and /(root), then Save.
7. Wait for GitHub Pages to publish. Open the Pages URL shown in Settings.
8. In Chrome on Android, open the published HTTPS URL, tap ⋮, then
   "Add to Home screen" or "Install app".
9. Launch LEVEL UP from your home screen.

IMPORTANT
- Keep the repository public for the free GitHub Pages route.
- Do not clear Chrome site data or uninstall/clear the browser profile,
  or local progress may be lost.
- Use Progress > Export Backup regularly to save your progress JSON.
- This starter app stores progress on one browser/device; it does not sync.
