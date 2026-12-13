# OpsLane Desktop v1.1.0

*"Small version number, large personality change."*

## Highlights

- **Settings page, rebuilt from scratch** — categorized sidebar (Account / Workspace & Team / System & Sync), search filter, mobile tab bar, and every card restyled to strict black & white. The 3,300-line monolith is now a shell + six focused section modules.
- **Backups actually work now** — the bundled payload was missing `pg_dump`/`pg_restore`; both are now shipped inside the app and found automatically. Local backups + Google Drive sync are functional.
- **Google Drive cloud backups** — connect your own Drive account in Settings → Backups; every local dump auto-uploads so a disk failure doesn't take your data hostage.
- **Puter AI sign-in fixed** — new connect flow: click Connect, sign in on the hosted page in your real browser, token relays back automatically. No more popup black holes.
- **Logout fixed** — zombie sessions can no longer resurrect themselves mid-flight and strand you on the splash screen.
- **App-wide monochrome theme** — warm accents purged. It's black, white, and the beautiful grays in between.

## Install

```bash
wget https://github.com/OpsLane-Workspace/opslane-release/releases/download/opslane-desktop-v1.1.0/opslane-desktop_1.1.0_amd64.deb
sudo apt install ./opslane-desktop_1.1.0_amd64.deb
```

**Upgrade from 1.0.0:** just `apt install` over the top — your data lives in `~/.opslane`, untouched.

## Known quirks

- Scrolling is native and honest. We tried fancy smooth-scroll libraries; they lied to us. Reverted with feelings.
- Drive sync needs the backend env vars — desktop builds ship a minimal `desktop.env`; power users can override with real env vars.
- Puter gives you 100 AI messages/day for free. Math is math.

## Checksums

See `opslane-desktop_1.1.0_amd64.deb.sha256` in this release's assets.
