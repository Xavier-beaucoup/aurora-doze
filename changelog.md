# Changelog

## 1.3.1
- The update link is built in (clearing the field in Settings goes back to it).

## 1.3.0
- OTA updates: set your update.json link in Settings, check for updates and install from inside the WebUI (gmsc ota url / check / install).
- Safety: https only, SHA-256 required and verified, module id checked, confirmation before install.
- release.sh builds the zip, computes the checksum and writes update.json (also enables the update button in Magisk / KernelSU / APatch).

## 1.2.1
- Language picker sheet (English, Arabic, Turkish, Russian, Hindi, Bengali); all labels now translated in every language.
- Lighter UI: static gradient background, blur only on the header, nav bar and sheets.
- Credits now open in their own window, from the header logo or a card in Settings.
- Easter egg uses a new photo.

## 1.2.0
- Renamed to Aurora Doze (new module id: aurora-doze). Uninstall any older copy first; settings are not migrated.
- Glass WebUI with spring animations, system-following theme, Credits page.
- Languages: English, Arabic, Turkish, Russian, Hindi, Bengali (core labels; the rest falls back to English).
