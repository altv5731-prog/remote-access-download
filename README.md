# Remote Access download page

Public, mobile-friendly download page for the consent-based Remote Access Android test build. This repository contains only the static page and the APK; the app source and support server remain in the private project repository.

The site is deployed from `site/` to GitHub Pages. Update `site/downloads/remote-access-debug.apk` when publishing a newer app build.

The app requires a separately hosted secure `wss://` support server. Screen sharing, remote gestures, and optional physical location require the phone user's consent and Android permissions. It cannot access a powered-off phone or resume a session automatically after a restart.
