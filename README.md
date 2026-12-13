# OpsLane Releases

> *"It compiles on my machine" — now with binaries.*

This repo is the public download hub for OpsLane. Source code lives elsewhere (shh); what lives here are the compiled artifacts you actually want to install.

## Naming convention

Everything follows a strict, self-describing scheme so scripts and humans can parse it:

| Piece | Format | Example |
|---|---|---|
| Release tag | `opslane-<product>-v<semver>` | `opslane-desktop-v1.1.0` |
| Asset | `opslane-<product>_<version>_<platform>.<ext>` | `opslane-desktop_1.1.0_amd64.deb` |

Products: `desktop`, `server`, `mobile` (added when they exist — we ship software, not promises).

> **Versioning note:** OpsLane Desktop versions independently from the legacy web-app changelog lineage (v8/v9). The desktop app's version is whatever `tauri.conf.json` says — currently 1.x.

## Products

### OpsLane Desktop

The local-first ops suite — tasks, docs, chat, sheets, and an embedded Postgres that never phones home unless you ask it to nicely.

| Version | Tag | Assets |
|---|---|---|
| 1.1.0 | `opslane-desktop-v1.1.0` | `opslane-desktop_1.1.0_amd64.deb` |
| 1.0.0 | `opslane-desktop-v1.0.0` | `opslane-desktop_1.0.0_amd64.deb` |

**Install (Debian/Ubuntu):**

```bash
wget https://github.com/OpsLane-Workspace/opslane-release/releases/download/opslane-desktop-v1.1.0/opslane-desktop_1.1.0_amd64.deb
sudo apt install ./opslane-desktop_1.1.0_amd64.deb
```

Requires: Linux x86_64, ~500 MB disk for the embedded database, and a functioning sense of adventure.

### OpsLane Server

*Coming soon* — the self-hosted control center. Watch this space; we don't announce dates because dates lie.

### OpsLane Mobile

*Coming eventually* — iOS/Android builds will land here when they stop crashing in emulators.

## Verifying downloads

Every release ships a `.sha256` checksum next to the binary:

```bash
sha256sum -c opslane-desktop_1.1.0_amd64.deb.sha256
```

If the checksum fails, the file is either corrupt or you're being attacked by raccoons. Both are bad.

## FAQ

**Q: Why is the repo public but the source isn't?**  
A: Binaries aren't secret sauce. The recipe stays in the vault.

**Q: Where are the release notes?**  
A: In each release, right here — click the tag, read the notes, install the thing.

**Q: macOS/Windows builds?**  
A: Linux first, because that's where the servers live. Other platforms when they earn it.

---

*Built with too much coffee and just enough TypeScript.*
