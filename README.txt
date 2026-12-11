# WAREEZ CHAT — Android and iPhone

## Files
- `index.html` — responsive chat website
- `manifest.webmanifest` — installable app metadata
- `service-worker.js` — caches the app shell
- `icons/` — app icons

## Publish on GitHub Pages
1. Upload **all** files and the `icons` folder to the same GitHub Pages repository location.
2. Keep the names and folder structure unchanged.
3. Enable GitHub Pages in repository Settings → Pages.
4. Open the published HTTPS website.

## Android
Open the HTTPS website in Chrome. Tap **Install** if offered, or Chrome menu → Install app / Add to Home screen.

## iPhone
Open the HTTPS website in Safari. Tap Share → Add to Home Screen → Add. Open WAREEZ CHAT from the new Home Screen icon.

## Firebase
The app uses the Firebase project configuration already supplied for WAREEZ CHAT. In Firebase Authentication, enable Email/Password and Anonymous if both sign-in methods are wanted. Publish the matching Realtime Database rules. The app needs an internet connection for Firebase login and live messaging; the service worker only caches the website shell.
