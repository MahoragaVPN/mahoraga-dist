# Mahoraga VPN — Releases

Automatically-built OTA release binaries for **Mahoraga VPN** (Android + Windows).

> This repository contains **only compiled binaries**, published automatically by CI on every build of the private source repository. There is no source code here.

## Download the latest version

**[⬇️ Latest release](../../releases/latest)**

| Platform | File |
| --- | --- |
| Android (most phones) | `MahoragaVPN-android-arm64-v8a.apk` |
| Android (older 32-bit) | `MahoragaVPN-android-armeabi-v7a.apk` |
| Android (emulator / x86) | `MahoragaVPN-android-x86_64.apk` |
| Android (all-in-one) | `MahoragaVPN-android-universal.apk` |
| Windows installer | `MahoragaVPN-windows-x64-setup.exe` |
| Windows portable | `MahoragaVPN-windows-x64-portable.zip` |

The app checks these releases for updates and can download & install them in-app (OTA).

Machine-readable feeds (consumed by the app):
- `releases/latest/download/releases.json`
- `releases/latest/download/appcast.xml`
