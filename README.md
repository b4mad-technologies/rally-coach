# Rally Coach

[Download Rally Coach and take the guided tour](https://rally-coach.b4mad.technology/).
[Release downloads and SHA256SUMS](https://github.com/b4mad-technologies/rally-coach/releases/latest).

This repository hosts release binaries, the website and community issues. It does
not contain the application source. Coaching benefit requires validation with drivers.

## Requirements and installation

You need your own Richard Burns Rally / RallySimFans installation and supported
recordings. Windows x64 is the initial game target; macOS arm64 and Linux x86_64
bundles are also available. No game, installed game images or satellite imagery
are included. Rally Coach is independent and is not affiliated with or endorsed
by RallySimFans (RSF).

Verify downloads with the release's SHA256SUMS. The macOS DMG is Developer ID
signed and notarized. Open the DMG and drag Rally Coach to Applications.
Windows and Linux builds lack a verified publisher signature. For a trusted
download, Windows SmartScreen may require **More info → Run anyway**. Your
organization may prevent this. Linux AppImages need executable
permission and FUSE, or `--appimage-extract` followed by `squashfs-root/AppRun`.
The .deb requires compatible system WebKitGTK libraries.

## Installation auf Deutsch

Du brauchst eine eigene Installation von Richard Burns Rally / RallySimFans
und unterstützte Aufzeichnungen. Das Spiel läuft unter Windows. Die Versionen
für macOS und Linux können lokal verfügbare Dateien anzeigen.

Prüfe deinen Download anhand der Datei **SHA256SUMS** aus der Veröffentlichung.
Die macOS-DMG ist mit einer Developer ID signiert und notarisiert. Öffne die
DMG-Datei und ziehe Rally Coach in den Ordner Programme.
Die Windows- und Linux-Builds haben keine verifizierte Herausgebersignatur.
Falls Windows SmartScreen bei einem vertrauenswürdigen Download warnt, wähle
**Weitere Informationen → Trotzdem ausführen**, sofern verfügbar. Richtlinien
deiner Organisation können das verhindern. Unter Linux muss die AppImage-Datei
ausführbar sein. Ohne FUSE nutze `--appimage-extract` und starte `squashfs-root/AppRun`.
Das .deb-Paket benötigt kompatible WebKitGTK-Bibliotheken.

## Privacy and offline operation

Telemetry import, analysis, coaching, preparation and stored history are computed
and kept locally. No login, cloud analysis, analytics, remote crash reporting,
online activation or automatic updates are used. The offline core and its required
assets ship with the app, including first launch. Updates are downloaded manually.

Maps are the only online data source: the app uses its bounded local map cache,
then the configured tile host for missing map data. Cached maps remain usable
offline. Missing map data narrows dependent advice or gives an explicit absence
reason without blocking unrelated features. Telemetry, pacenotes, coaching results
and stored history are not uploaded to the map host. The app observes selected
telemetry/game paths read-only.

## Feedback

[Report a bug or share feedback](https://github.com/b4mad-technologies/rally-coach/issues/new/choose).
Include the app version, operating system and reproduction steps. Omit personal
paths, usernames, private recordings and game assets from public reports.
