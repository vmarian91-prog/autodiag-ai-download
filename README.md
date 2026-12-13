# AutoDiag AI v1.2.0

[Download the APK](https://github.com/vmarian91-prog/autodiag-ai-download/raw/refs/heads/main/AutoDiagAI-v1.2.0-icon.apk)

## Online project source

[Download the Android/backend source project](https://github.com/vmarian91-prog/autodiag-ai-download/raw/refs/heads/main/AutoDiagAI-online-project-source.zip)

This is source code, not an installable APK. Online diagnosis requires Firebase,
a deployed HTTPS backend, PostgreSQL, TLS-enabled Redis, and a server-side AI
provider key. The current APK above is offline-only.

## Features

- Expanded offline catalog: 18,805 definitions and 12,128 unique P/B/C/U codes
- 33 manufacturer categories
- MIT-licensed data from Wal33D/dtc-database
- Launcher icon with a car and wrench/key
- Minimum Android: API 28 (Android 9)
- Target manifest: API 36
- No internet permission
- No file, camera or location access
- Backup and cleartext traffic disabled

## Limitations

This is an offline test build signed with a test key. It has not been tested on a physical Android device or emulator and is not ready for Play Store or Samsung Galaxy Store distribution.

## Verification

- Package: `ro.autodiag.ai.offline`
- Version: `1.2.0`, `versionCode 6`
- APK Signature Scheme v3
- Aligned and ZIP-validated
- SHA-256: `cb12c20cf2cd0759204ab186c715601be18eb4d63f8634400bb2dc163963b43a`
