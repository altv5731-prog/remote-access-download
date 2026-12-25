# Remote Access for Android

Consent-based Android remote support. Download the test build below; the phone user must approve each session.

<p align="center">
  <a href="https://github.com/altv5731-prog/remote-access-download/raw/refs/heads/main/site/downloads/remote-access-debug.apk"><img src="site/download-button.svg" alt="افتح وشاهد"></a>
</p>

**Version:** 1.1 · Debug build · 830 KB
**SHA-256:** `a310928396d13c41bfe20da1c53c24d3ea0be4c2c8f0b358a5eed2b792a70946`

## Before installing

- This is a test build, not a Play Store release. Install it only if you trust the source.
- The app needs a separately hosted support server configured with a secure `wss://` address. This page does not host the support server.
- Android requires separate system confirmations for Accessibility, screen capture, notifications, and location when location sharing is selected.
- Physical location is optional and shared only during an approved session. A visible notification provides a Stop action.
- After configuring the server URL, the app displays a fresh 16-digit phone code. Give it to the support person, then review and approve their request in the app.
- A powered-off phone cannot be reached. After restart, the user must open the app and approve a new session.
- This debug build is signed with a temporary build key. Android may require uninstalling an older test build before installing this version; uninstalling removes app data.

This public page and the APK are hosted separately from the private app-source repository.
