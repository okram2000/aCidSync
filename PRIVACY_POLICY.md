# Privacy Policy — aCidSync

**Last updated:** April 10, 2026
**Developer:** acidworx (Marko Ritter)
**App:** aCidSync (de.acidworx.acidsync)

---

## Overview

aCidSync is a file synchronization app that connects your Android device directly to your own server (Nextcloud, WebDAV, FTP, SFTP, S3, or SMB). Your data stays between your device and your server — no third parties are involved.

## Data Collection

**aCidSync does not collect, store, transmit, or share any personal data.**

Specifically:

- **No analytics or tracking.** No Google Analytics, Firebase Analytics, Crashlytics, or any other analytics SDK is included.
- **No telemetry.** The app does not phone home, report usage statistics, or send crash reports automatically.
- **No advertising.** The app contains no ads and no advertising SDKs.
- **No user accounts.** The app does not require or create user accounts on any external service.
- **No third-party data sharing.** Your data is never sent to any server other than the one you configure yourself.

## Data Storage

All data is stored locally on your device:

- **Server credentials** (URL, username, password) are stored in the app's private Room database on-device. They are only used to connect to the server you configure.
- **Sync state** (file timestamps, checksums, sync tokens) is stored locally to enable incremental sync.
- **Sync logs** are stored locally and can be exported by the user at any time.
- **Base version cache** (optional, for three-way merge) stores copies of text files in the app's cache directory on-device.

No data is stored on external servers controlled by the developer.

## Data Transmission

- File data travels **exclusively** between your device and the server you configure.
- Connections use **TLS/SSL encryption** when available (HTTPS, FTPS, FTPES, SFTP).
- The app supports self-signed certificates for private/home servers.
- **No data passes through any intermediary server.** There is no relay, proxy, or cloud service operated by the developer.

## Permissions

The app requests the following Android permissions:

| Permission                                            | Purpose                                             |
| ----------------------------------------------------- | --------------------------------------------------- |
| `INTERNET`                                            | Connect to your configured server                   |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC` | Show progress notification during sync              |
| `RECEIVE_BOOT_COMPLETED`                              | Restart scheduled sync after device reboot          |
| `POST_NOTIFICATIONS`                                  | Display sync status and conflict notifications      |
| `WAKE_LOCK`                                           | Keep device awake during background sync            |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE`    | Access files on older Android versions (pre-API 29) |

All file access on Android 10+ uses the **Storage Access Framework (SAF)**, which requires explicit user consent for each folder.

## Children's Privacy

aCidSync is not directed at children under 13. The app does not knowingly collect any information from anyone, including children.

## Data Deletion

Since no personal data is collected or stored externally, there is nothing to delete on our side. To remove all local data, uninstall the app or clear its data via Android Settings.

## Config Export

The app offers a config export feature that saves connection details (optionally including passwords) to a JSON file on your device. This file stays on your device unless you choose to share it. The app warns you before including passwords in the export.

## Changes to This Policy

If this privacy policy is updated, the changes will be posted here with an updated date. Since the app collects no data, significant changes are unlikely.

## Contact

If you have questions about this privacy policy:

- **Email:** privacy@brolf.de
- **GitHub:** https://github.com/okram2000
