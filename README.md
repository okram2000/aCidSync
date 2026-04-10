# aCidSync

Sync your Obsidian vaults (or other folders) from Nextcloud (or any supported server) directly to your Android device. Bidirectional folder sync with conflict resolution, background scheduling, and a Material3 UI.

## Features

### Sync Protocols (7)

- **WebDAV / Nextcloud** — optimized for Nextcloud and ownCloud, any standard WebDAV endpoint
- **FTP** — standard File Transfer Protocol
- **FTPS** — FTP over implicit SSL/TLS
- **FTPES** — FTP over explicit SSL/TLS
- **SFTP** — SSH File Transfer Protocol with optional private key authentication
- **S3** — Amazon S3 and S3-compatible storage (MinIO, Wasabi, etc.)
- **SMB** — Windows network shares / CIFS with optional domain support

### Obsidian + Nextcloud

- Designed for syncing Obsidian vaults hosted on Nextcloud
- Complete vault structure sync (notes, attachments, config, plugins)
- No Obsidian Sync subscription needed — use your own server
- Three-way merge for text/markdown files (git-like conflict resolution)

### Sync Engine

- **Bidirectional sync** — changes on either side are detected and synced
- **Mirror from Server** — server is authoritative; local-only files are deleted
- **Initial Mirror → Bidirectional** — mirrors from server on first sync, then switches to bidirectional automatically (ideal for new device setup)
- **Upload-only / Download-only** — configurable sync direction per folder pair
- **Delta sync (RFC 6578)** — WebDAV sync-token incremental sync with automatic fallback
- **E-tag caching** — efficient server-side change detection
- **Three-way delete propagation** — stored baseline detects local vs. server deletes correctly; Mirror mode respects server as truth
- **Concurrent transfers** — configurable parallelism (1, 2, 3, 5, or 10)
- **Compression** — optional gzip for WebDAV downloads
- **Sync cancellation** — cancel active sync at any phase (scanning, comparing, transferring); remaining batch pairs marked cancelled
- **Stale entry cleanup** — orphaned database entries (file deleted from both sides) are cleaned automatically, never propagated as false deletes
- **Directory-safe deletions** — directories are never deleted based on missing SAF listings; only explicit server-side absence triggers deletion
- **SAF phantom file cleanup** — Android SAF invalid entries are automatically detected and removed during scan
- **Special character support** — files with %, #, spaces, umlauts and other special characters sync correctly via per-segment URL encoding

### Nextcloud Optimizations

- **Auto-detection** — server identified as Nextcloud via `/status.php`; result cached per folder pair
- **Activity API delta feed** — uses `/ocs/v2.php/apps/activity/api/v2/activity/files` for cursor-based change detection; only fetches files changed since last sync
- **Scan strategy cascade** — Activity API → WebDAV SEARCH → sync-collection (RFC 6578) → full PROPFIND; each falls through if unavailable
- **Chunked upload** — files >10 MB uploaded in 5 MB chunks via Nextcloud chunked upload endpoint with resume support
- **Bulk upload** — multiple small files batched into a single multipart request
- **Extended properties** — PROPFIND requests `oc:fileid`, `oc:permissions`, `oc:size`; `oc:fileid` provides stable file identity across renames
- **SEARCH with resourcetype** — WebDAV SEARCH requests include `<d:resourcetype/>` for proper file/directory distinction
- **Cursor persistence across modes** — activity cursor captured after full scans (including mirror), enabling delta sync on subsequent runs

### Conflict Resolution

- **Keep Local / Keep Remote / Keep Both** — per-file resolution
- **Three-way merge** — intelligent line-by-line merge with inline diff editor
- **Ignore / Exclude** — add to exclude patterns
- **Interactive conflict editor** — color-coded diff view, merge editor with conflict markers
- **Persistent conflict tracking** — unresolved conflicts survive app restarts
- **Bulk resolution** — Resolve All (keep server) or Dismiss All conflicts with one tap
- **Special character file support** — conflict resolution works with files containing special characters in names

### Background Sync

- **Periodic sync** — configurable intervals (5, 15, 30, 60, 120 min) per folder pair
- **File change detection** — local file monitoring triggers immediate sync
- **Foreground service** — real-time progress notification
- **Boot receiver** — sync schedule survives device reboots
- **WiFi-only mode** — restrict sync to WiFi connections
- **Battery-aware** — respects Android battery optimization

### Config Export / Import

- Export all connections, folder pairs, and preferences to a single JSON file
- Optional password inclusion (with explicit warning)
- Import with **merge** (add to existing) or **replace** (overwrite all) option
- Uses Android SAF file picker for save/load location

### UI / Design

- **Material Design 3** — Jetpack Compose with dynamic color (Material You)
- **Light & dark theme** — follows system preference
- **Expandable detail cards** — file statistics, sync status, last sync time
- **Filterable sync log** — activity log with level/action tags; chronological order with tail-mode auto-scroll
- **Connection tester** — detailed server capability feedback
- **Sync log export** — share full sync log as text file via system share sheet
- **Long-press to copy** — tap and hold any log entry to copy its content to clipboard
- **Sync actions tab** — dedicated overview of file transfers with upload/download/delete/error counters and per-pair filtering

### Security & Privacy

- SSL/TLS encryption for all supported protocols
- Self-signed certificate support (for home labs)
- SFTP private key authentication
- **No tracking, analytics, or telemetry**
- Direct device-to-server sync — no third-party intermediary

## Requirements

- Android 8.0+ (API 26)
- A server running one of: Nextcloud/WebDAV, FTP(S/ES), SFTP, S3, or SMB

## Download

Download the latest release via official Google Play Store.
