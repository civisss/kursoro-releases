# Kursoro — downloads

**One mouse, one keyboard, one clipboard for every computer on your desk.**
Windows, macOS and Linux, peer-to-peer over your local network, end-to-end encrypted, no account, no cloud.

This repository only hosts the **official installers** and the **auto-update feed** of Kursoro. The source code is not here.

## Download

Always the latest version:

| System | File |
|---|---|
| **Windows 10 / 11** (64-bit) | [Kursoro-Windows-x64-setup.exe](https://github.com/civisss/kursoro-releases/releases/latest/download/Kursoro-Windows-x64-setup.exe) |
| **macOS 11 or later** (Apple Silicon and Intel) | [Kursoro-macOS-universal.dmg](https://github.com/civisss/kursoro-releases/releases/latest/download/Kursoro-macOS-universal.dmg) |
| **Linux** (x86_64, beta) | [AppImage](https://github.com/civisss/kursoro-releases/releases/latest/download/Kursoro-Linux-x86_64.AppImage) · [.deb](https://github.com/civisss/kursoro-releases/releases/latest/download/Kursoro-Linux-amd64.deb) · [.rpm](https://github.com/civisss/kursoro-releases/releases/latest/download/Kursoro-Linux-x86_64.rpm) |

Older versions and release notes: [all releases](https://github.com/civisss/kursoro-releases/releases).

## Install

- **Windows**: run the installer. It sets up the firewall rules and offers to install the virtual display driver (needed to use another computer as an extra screen).
- **macOS**: open the `.dmg` and drag Kursoro to Applications. On first launch, allow Kursoro in *System Settings → Privacy & Security* under **Accessibility**, **Input Monitoring** and **Local Network**.
- **Linux**: install the `.deb` / `.rpm`, or make the AppImage executable and run it. On Wayland, accept the "remote interaction" / input capture prompts.

Install Kursoro on every computer you want to connect, keep them on the same network, then pair them from the app (the same 6-digit code appears on both screens).

## Updates

Kursoro updates itself: it checks this repository's latest release (`latest.json`), and every update is signed — the app installs only updates signed with Kursoro's key.

## Integrity

Every release lists its files with their sizes. Windows and macOS builds are code-signed when the signing certificates are configured; the update packages are always signed for the auto-updater.
