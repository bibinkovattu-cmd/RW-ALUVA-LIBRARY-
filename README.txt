R/W Aluva Library – Installable PWA v1.8

Files:
- index.html: Library app
- manifest.json: Installable app metadata
- sw.js: Offline app-shell cache
- icons/: App icons

INSTALL / HOSTING:
1. Upload the complete contents of this folder to an HTTPS static web host, keeping the folder structure.
2. Open the hosted HTTPS address in Chrome on Android.
3. Use the in-app “Install App” button if it appears, or Chrome menu > Install app / Add to Home screen.
4. On iPhone/iPad Safari: Share > Add to Home Screen.

IMPORTANT:
- This is still a local prototype. The app stores its records in browser LocalStorage on that device/browser.
- Installing it does not create cloud sync, OTP login, multi-user accounts, or server backups.
- Keep a backup of the existing data before changing app versions or clearing browser data.
- PWA installation requires HTTPS (or localhost for development); opening index.html as a file will not enable service workers or PWA installation.
