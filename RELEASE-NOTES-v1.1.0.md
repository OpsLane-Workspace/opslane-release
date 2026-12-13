# OpsLane Desktop v1.1.0

**First public release.** The offline-first ops suite — tasks, docs, sheets, chat, mail, attendance, HR, payroll, reports, and AI — now runs as a native desktop app with its own embedded PostgreSQL. No browser tab required, no cloud account required to work.

[All releases](https://github.com/OpsLane-Workspace/opslane-release/releases) · [Changelog](https://opslane.pages.dev/changelog)

---

## Install

```bash
wget https://github.com/OpsLane-Workspace/opslane-release/releases/download/opslane-desktop-v1.1.0/opslane-desktop_1.1.0_amd64.deb
sudo apt install ./opslane-desktop_1.1.0_amd64.deb
```

**Requirements:** Linux x86_64 · ~500 MB disk (embedded database) · that's it — no runtime, no external DB, no dependencies to install.

**Upgrading from 1.0.0:** `apt install` over the top. Your data lives in `~/.opslane` and is untouched.

---

## What's new

### Offline-first, for real
- The entire workspace runs on-device against an embedded PostgreSQL instance bundled inside the app — create, edit, and organize with zero network.
- Sync to an OpsLane Server is optional and queued — the app works identically whether you're online, on LAN, or off the grid.

### Backups that can't be lost
- **Local snapshots** — scheduled `pg_dump` recovery points stored in `~/.opslane/backups`, with configurable interval and retention.
- **Google Drive sync** — connect your own Google account (Settings → Backups) and every backup auto-uploads to a private "OpsLane Backups" folder in *your* Drive. A dead disk can't take your data with it.
- One-click restore from both local snapshots and Drive copies.

### AI that signs in like a human
- **Puter AI account connect** — no more popup black holes. Click Connect, sign in on the hosted connect page in your normal browser, and the session relays back automatically.
- Settings → Security now shows live diagnostics: SDK state, auth token, desktop shell detection, and IPC health.

### Settings, rebuilt
- The settings page went from a 3,300-line monolith to a categorized shell — **Account / Workspace & Team / System & Sync** — with live search, a mobile tab bar, and deep-linkable `?tab=` URLs.
- Strict black & white theme applied app-wide.

---

## Fixes

- **Backups on fresh installs** — `pg_dump`/`pg_restore` weren't in the bundled payload; both are now shipped inside the app and located automatically.
- **Logout** — a race could resurrect your session after sign-out and strand you on the splash screen. Fixed.
- **External links** — `window.open`/OAuth popups were silently swallowed by the desktop webview; remote-origin IPC is now permitted for the local backend, so links and sign-in flows actually open.

---

## Known limitations

- **Linux only** (.deb, x86_64). Windows, macOS, and other distros (AppImage, rpm, ARM) will follow as time allows — join the waitlist on the site if you want a ping.
- Drive sync uses the bundled OAuth client for now; power users can override with their own `GOOGLE_DRIVE_CLIENT_ID`/`SECRET` env vars.
- Puter AI is free up to ~100 messages/day on your own account.

## Verify

```bash
sha256sum -c opslane-desktop_1.1.0_amd64.deb.sha256
```

---

*OpsLane — your data stays yours.*
