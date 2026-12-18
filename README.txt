# Expenseo – private installable expense tracker

This is your Expenseo app package. The existing teal design with red and yellow accents and the selected logo are preserved.

## Included
- `index.html` – the expense tracker
- `manifest.webmanifest` – app name and install settings
- `sw.js` – offline app-shell support
- `icons/` – the app icons

## Before installing on Android
The package must be placed on an HTTPS website. The app files are ready, but they have not been published to a website yet. A free static host can be used; the hosting account must be created and authorized by you.

## Install
1. Open the hosted Expenseo address in Chrome on your Android phone.
2. Open Chrome's menu.
3. Tap **Install app** or **Add to Home screen**.
4. Open Expenseo using its new home-screen icon.

## Your data and privacy
- Entries are stored on this phone in the browser's local database for the hosted website address.
- The app does not automatically send your transactions to a cloud account or sync them to another phone.
- In Settings, use **Create private backup** to create an encrypted `.pexpense` backup. Choose a password you can safely keep.
- On another phone, open Expenseo at the same hosted address, choose **Restore private backup**, select the `.pexpense` file, and enter the same password.
- If you lose the password, the encrypted backup cannot be opened. Keep both the backup file and password safe.
- Also keep a backup before clearing browser data or changing the app's website address.

## Important
This is an installable PWA package, not a compiled Android APK. The package is prepared; HTTPS hosting and installation on your phone are the remaining steps.
