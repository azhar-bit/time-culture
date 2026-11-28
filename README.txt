# TIME CULTURE — Android-ready offline app

This folder contains the original TIME CULTURE interface adapted as an installable Progressive Web App (PWA), plus the verified backup containing 44 watches and 44 photos.

## First launch and restore
- On a fresh install, the app automatically imports `time-culture-complete-backup.json`.
- Watch records are stored in localStorage and the 44 photos are restored into IndexedDB.
- Existing local app data is not overwritten. If the app already has data in its browser profile, the bundled backup is intentionally skipped.
- After the first successful load, the app can work offline (once hosted over HTTPS and opened once while online).

## Install on Android
1. Put all files in this folder at the root of a static HTTPS website (for example, a GitHub Pages site).
2. Open that HTTPS website in Chrome on the Android phone.
3. Wait for the page and images to finish loading once.
4. In Chrome, open the menu (⋮) and choose **Install app** or **Add to Home screen**.
5. Launch TIME CULTURE from the phone's home screen. Your restored records and photos remain on that phone.

## Important
- This is an installable PWA, not a signed APK. Android installation is through Chrome after the files are hosted on HTTPS.
- Browser storage belongs to that phone/browser installation. Do not clear the app's site data; keep regular backups.
- Keep the original HTML and backup JSON safe until you have verified all 44 watches and photos on the phone.
