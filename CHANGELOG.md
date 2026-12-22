# Changelog

## 1.1.0 (2026-12-22)

First release of this fork of [PierreBultez/antigravity-v2-linux-autoinstaller](https://github.com/PierreBultez/antigravity-v2-linux-autoinstaller).

- Fixed "antigravity not found in the archive": Google renamed the program to `antigravity-app` (seen in 2.42.0). Both names work, and so does a single other `antigravity*` program.
- The launcher now uses the desktop file name the app declares (`antigravity-app.desktop`), so sign-in links and the taskbar icon match.
- An update removes launchers left under an old name.
- The tests no longer touch a real system install on the same machine.
- The live check now runs weekly and uses the installer's own detection.

## 1.0.0 (2026-11-26)

First release.

- Install Antigravity 2.0, Antigravity IDE and the Antigravity CLI from Google's official Linux archives.
- System (`/opt`) and per-user (`~/.local`, no sudo) installs.
- Reads the current static download page, with a fallback to the desktop app's release feed.
- Accepts HTTPS downloads from Google hosts only; checks archives before unpacking.
- Swaps versions atomically: a failed update keeps the working app.
- Registers the `antigravity://` and `antigravity-ide://` sign-in links.
- AppArmor profile for the Chromium sandbox on Ubuntu 23.10+.
- `update`, `status`, `check`, `uninstall [--purge]`, `auto-update on|off` (systemd timer), `fix-sandbox`, `self-update`.
- Compatibility checks for conflicting files and the old 1.x APT package.
- Doesn't use `apt`, so it works on any distribution with bash, curl and tar.
