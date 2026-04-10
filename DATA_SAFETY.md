# Google Play Data Safety Declaration — aCidSync

Use this document when filling out the **Data Safety** section in Google Play Console.

---

## Does your app collect or share any of the required user data types?

**No.**

## Is all of the user data collected by your app encrypted in transit?

**Not applicable** — no user data is collected.

## Do you provide a way for users to request that their data is deleted?

**Not applicable** — no user data is collected or stored externally. Users can clear all local data by uninstalling the app or clearing app data via Android Settings.

---

## Data Types — Declare "Not collected" for all:

| Category | Data Type | Collected | Shared |
|----------|-----------|-----------|--------|
| Location | Approximate/Precise location | No | No |
| Personal info | Name, Email, Address, Phone, etc. | No | No |
| Financial info | Payment info, Purchase history | No | No |
| Health and fitness | Health/Fitness data | No | No |
| Messages | Emails, SMS, Other messages | No | No |
| Photos and videos | Photos, Videos | No | No |
| Audio files | Voice/sound recordings, Music | No | No |
| Files and docs | Files and docs | No | No |
| Calendar | Calendar events | No | No |
| Contacts | Contacts | No | No |
| App activity | App interactions, Search history, Installed apps | No | No |
| Web browsing | Web browsing history | No | No |
| App info and performance | Crash logs, Diagnostics, Performance data | No | No |
| Device or other IDs | Device or other IDs | No | No |

## Security Practices

- All data in transit between the app and user-configured servers is encrypted via TLS/SSL (when the server supports it)
- The app supports self-signed certificates for private servers
- No data is transmitted to the developer or any third party
- Users can request deletion of all local data by clearing app storage

---

## Notes for Play Console Form

When prompted:

1. **"Does your app collect any of the listed data types?"** → Select **No**
2. **"Does your app share any of the listed data types?"** → Select **No**
3. **"Is all data encrypted in transit?"** → Select **Yes** (server connections use TLS)
4. **"Do you provide a way for users to request data deletion?"** → Select **Yes** (clear app data / uninstall)
5. **"Has your app been independently security reviewed?"** → Select **No** (unless you do one)
