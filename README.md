# MilSky

MilSky is an Android app that shows military aircraft on a world map. It uses open aircraft data from volunteer receivers, so you can see tankers, transports, patrol aircraft and fighters that are broadcasting their position, worldwide. A ring around you shows your alert area.

MilSky watches the aircraft near you in the background. When a military aircraft comes inside your alert area, the app posts a notification with the model, operator, registration, callsign, route, heading and altitude. It can also warn you before the aircraft arrives, using its speed and heading. The alert area is 20 km by default and you can set it from 5 to 100 km in settings.

Every aircraft that comes inside the area is saved in a logbook on the phone, with the closest distance, the last time it was seen and the number of passes. Military aircraft often fly with their position transmitter off, so a missing aircraft does not mean it is not there. MilSky is not a safety-critical or operational source.

## Features

- **Map** — military aircraft worldwide, with the alert ring around you.
- **Alerts** — a notification when an aircraft enters your alert area, and a warning before it arrives.
- **Alert filters** — choose which aircraft types can alert you.
- **Alerts stay on** — alerts keep running in the background and start again after a reboot.
- **Logbook** — every aircraft that came inside your area, saved on the phone.
- **App updates** — the **App updates** row in Settings shows your version, checks for a newer one, then downloads and installs it.

## Current version

**1.11** — Android 8.0 (API 26) and newer.

- The App updates row in Settings now gets updates from this same page.
- No other changes.

## Permissions

- **Location** — to find aircraft near you and to draw your alert area. Choose **Allow all the time** if you want alerts to start again after a reboot.
- **Notifications** — to post the aircraft alerts.
- **Background use** — MilSky asks Android to ignore battery optimization, so the phone does not stop the tracking service to save power.

## Install the APK

1. Open the **Releases** page of this repository and download `MilSky-1.11.apk`.
2. Open the file. If Android asks, allow your browser or file manager to install apps from this source.
3. Tap **Install**, then open MilSky and allow location and notification permissions.

The APK is signed. You can also update from the app: open **Settings**, find the **App updates** row and tap **Check for updates**.

A phone that has MilSky 1.8 or 1.9 installed must uninstall it once. From 1.10 every APK is signed with the same key, so each later version installs over the old one and keeps your data.

## Files in this repository

- `README.md` — this page.
- `latest.json` — the update information that the **App updates** row in Settings reads.
- `apk/MilSky-1.11.apk` — the newest signed APK. Older versions are on the Releases page.

This repository holds no source code.

## Developer

MilSky is made by Cabelotus.

## Support the developer

MilSky is free. If it is useful to you, you can buy me a coffee: https://buymeacoffee.com/cabelotus
