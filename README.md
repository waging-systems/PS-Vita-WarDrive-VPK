# Vita Survey 0.5.1

**Author: Waging Mayven — with assistance from AI.**

A native PS Vita field recorder with a cinematic interface showing real GPS, Wi-Fi, Bluetooth Classic, recording, and upload data.

This release contains the installer and setup instructions. It includes no personal API keys, recordings, GPS tracks, or user logs.

## Install

Tested target: PS Vita PCH-1100 on firmware 3.65, with homebrew and VitaShell already working. Other models and firmware have not been verified.

1. Copy `VitaSurvey-0.5.1.vpk` to the Vita using VitaShell FTP or USB. Any installer folder is fine, for example `ux0:data/VPKs/`.
2. Select the VPK in VitaShell and install it. An existing Vita Survey installation is updated.
3. Enable Wi-Fi and Bluetooth in the Vita's Settings, then launch **Vita Survey Recorder**. Give GPS a clear view of the sky; its first fix can take several minutes.

## Record and save

- **X on Survey:** start recording GPS, Wi-Fi, and Bluetooth Classic.
- **Circle:** save and stop the recording. Wait for the saved status.
- **L/R or D-pad Left/Right:** switch between all five pages.
- **Square:** show Wi-Fi results; when idle, request a Wi-Fi scan.
- **X on Wi-Fi:** read cached Wi-Fi results when idle.
- **Select:** show Bluetooth results; when idle, request a Classic inquiry.
- **Up/Down:** scroll radio results.
- **Triangle:** flush current recordings and save a diagnostic snapshot.
- **X on Transfers:** reload upload settings and retry eligible pending work.
- **Start:** save and exit. Stay in the app if you want uploads to finish.

Wi-Fi scan windows alternate with 15-second Bluetooth Classic inquiries. Bluetooth discovers devices that respond to Classic inquiry; this is not a BLE scanner. Unknown measurements remain unknown.

Recordings are saved locally, including offline, under `ux0:data/VitaSurvey/sessions/`. Wi-Fi data receives progressive recovery checkpoints. Reopening the app after an interruption can recover data through the latest valid checkpoint; an unfinished tail may be lost. Bluetooth writes are progressively synchronized to `PS_Vita_Survey_bluetooth.jsonl`; earlier complete lines are retained, but a torn last line may require repair.

## Add your own API keys

Uploads are optional. You can record without keys. Create plain-text files on your computer, then copy them into **`ux0:data/VitaSurvey/`** using VitaShell. Create that directory if it does not exist. Do not put the keys in the VPK or installer folder.

### WiGLE

Sign in at [WiGLE Account](https://wigle.net/account) and obtain your **API Name** and **API Token**. These are the API credentials, not your normal login password.

Create **`wigle_key.txt`** with exactly two lines:

```text
YOUR_API_NAME
YOUR_API_TOKEN
```

Replace both placeholders. API Name goes first; API Token goes second.

### WDGWars

Sign in at [WDGWars](https://wdgwars.pl/) and generate an API key in your profile. The [official integration instructions](https://www.wdgwars.pl/press) describe this key.

Create **`wdgwars_key.txt`** with your **64-character hexadecimal API key on one line**. Use the key itself, without quotes, labels, or spaces.

If this file is absent, Vita Survey can use an existing Signal Fighter key at `ux0:data/SignalFighter/apikey.txt`. A dedicated Vita Survey key file takes priority.

### Settings and upload

The `config-examples/` directory contains placeholder key files. Make private copies, replace the placeholders, and remove `.example` from their names before transferring them to the Vita. Do not upload the filled-in files to GitHub.

For automatic uploads to both services, put this optional **`uploads.txt`** beside the keys:

```text
auto_upload=on
wdgwars=on
wigle=on
auto_cleanup=off
```

Set `wdgwars=off` or `wigle=off` if you do not use that service. Set `auto_upload=off` to disable automatic uploads.

Restart the app, or press **X on Transfers**, after changing files. Check that the chosen services report loaded credentials. Record, save/stop, connect to Wi-Fi, and leave the app open and idle. Eligible Wi-Fi CSVs upload automatically; offline files remain local for a later connected run. Recordings without sufficiently fresh, accurate GPS data may have no uploadable Wi-Fi rows.

CSV filenames begin with **`PS_Vita_Survey`**. Bluetooth recordings remain local in 0.5.1; Bluetooth upload is not enabled.

## Optional cleanup

The supplied settings keep local files. Changing `auto_cleanup=off` to `auto_cleanup=all` allows deletion of the Wi-Fi CSV, raw Wi-Fi recording, and GPS track only after **both WDGWars and WiGLE** confirm completed processing and local verification passes. Upload acceptance alone is not enough. Receipts, recovery metadata, and the separate Bluetooth file remain. Leave cleanup off if you want the originals or use only one service.

## Sharing this release

Share the provided VPK and documentation. Keep your filled-in key files, diagnostic logs, recordings, tracks, and upload receipts private. The included `.gitignore` helps exclude these from a repository, but it cannot remove files already tracked by Git.

Third-party license notices are bundled inside the VPK under `licenses/`. `SHA256SUMS.txt` lists checksums for the release files.

Version 0.5.1 fixes R-trigger navigation stopping on the Wi-Fi page. R now always advances pages; the idle cache check has moved to X on Wi-Fi.
