# MilSky

MilSky is an Android app that shows military aircraft on a world map. It uses open aircraft data from volunteer receivers, so you can see tankers, transports, patrol aircraft and fighters that are broadcasting their position, worldwide. A ring around you shows your alert area.

MilSky watches the aircraft near you in the background. When a military aircraft comes inside your alert area, the app posts a notification with the model, operator, registration, callsign, route, heading and altitude. It can also warn you before the aircraft arrives, using its speed and heading. The alert area is 20 km by default and you can set it from 5 to 100 km in settings.

Every aircraft that comes inside the area is saved in a logbook on the phone, with the closest distance, the last time it was seen and the number of passes. Military aircraft often fly with their position transmitter off, so a missing aircraft does not mean it is not there. MilSky is not a safety-critical or operational source.

## Current version

**1.10** — Android 8.0 (API 26) and newer.

## Permissions

- **Location** — to find aircraft near you and to draw your alert area. Choose **Allow all the time** if you want alerts to start again after a reboot.
- **Notifications** — to post the aircraft alerts.
- **Background use** — MilSky asks Android to ignore battery optimization, so the phone does not stop the tracking service to save power.

## Install the APK

1. Open the **Releases** page of this repository and download `MilSky-1.10.apk`.
2. Open the file. If Android asks, allow your browser or file manager to install apps from this source.
3. Tap **Install**, then open MilSky and allow location and notification permissions.

The APK is signed. The newest APK is always on the Releases page of this repository.

## Developer

MilSky is made by Cabelotus.

## Support the developer

MilSky is free. If it is useful to you, you can buy me a coffee: https://buymeacoffee.com/cabelotus
