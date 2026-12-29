# FITTRACK — Personal Trainer (PWA)

A lightweight, offline-first fitness tracker designed for Android phones, including the Samsung Galaxy S23 FE.

## Included
- Dark premium mobile dashboard
- 90-day programme calendar and daily workouts
- Running interval progression
- Exercise instructions and sets/reps
- Body measurements, run logs and photo checkpoints
- Daily nutrition habit checklist and affordable food guide
- Editable profile, programme start date and day selector
- Local browser storage
- JSON export/import backup

## Install on Android
This is an installable Progressive Web App (PWA), not a signed native APK. Android requires the app to be served from a secure HTTPS website (or localhost) for installation and offline service-worker support.

1. Upload the contents of this folder to a static HTTPS host such as GitHub Pages, Netlify, or Cloudflare Pages.
2. Open the published HTTPS URL in Chrome on your Samsung S23 FE.
3. Open Chrome menu (⋮) and choose **Install app** or **Add to Home screen**.
4. Launch FITTRACK from your app drawer. After the first successful load, the app shell works offline.

## Data and privacy
Fitness entries are stored in localStorage on that browser/device. They are not uploaded anywhere by this app. Use Settings → Export backup regularly. Import the JSON backup on another device to restore records. Automatic cloud sync is not implemented in this first version.

## Important
- This app is a self-tracking aid, not medical advice or a diagnostic device.
- The running progression is a gradual target; repeat a stage if it feels too difficult.
- Stop for sharp pain, dizziness, chest pain or unusual breathlessness and seek appropriate medical advice.
- No automatic weight-loss calorie target is included. Avoid aggressive dieting, especially while still growing.
