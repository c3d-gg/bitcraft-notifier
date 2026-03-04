# Bitcraft Notifier

Desktop app that monitors your Bitcraft characters' stamina, health, and satiation in real-time with Windows notifications.

## Features

- Real-time vitals tracking (stamina, health, satiation)
- Windows toast notifications for low stamina, health, or satiation
- Configurable per-character alert thresholds
- Stamina cap alerts
- Visual history charts

## Download

Grab the latest release from the [Releases](https://github.com/c3d-gg/bitcraft-notifier/releases) page.

## Setup

1. Download the latest `bitcraft-notifier-*-windows-amd64.zip` from [Releases](https://github.com/c3d-gg/bitcraft-notifier/releases)
2. Extract and run `bitcraft-notifier.exe`
3. Go to the **Settings** tab, enter your character's Entity ID, and click **Add**
4. The app connects and starts monitoring automatically

## Finding your Entity ID

1. Go to [bitjita.com](https://bitjita.com)
2. Search for your player and click to navigate to their profile
3. Extract the number from the URL: `https://bitjita.com/players/1297036692701915959/overview` → `1297036692701915959`

## Verify checksums

Linux / macOS:

```
sha256sum -c checksums.txt
```

Windows:

```
certutil -hashfile bitcraft-notifier-<version>-windows-amd64.zip SHA256
```

Compare the output with the hash in `checksums.txt`.

## Configuration

`config.json` is auto-created next to the exe on first run. Characters can be managed from the Settings tab in the app.
