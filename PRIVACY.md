# Privacy — DesktopWorlds

**Short version:** DesktopWorlds has no accounts, no analytics, no advertising
and no server of its own. Nothing is sent to the developer. To build a town the
app asks public map services directly for data about the place you choose.

## What is sent, and to whom

- **The address you type.** While you type, the text is sent to Photon
  (komoot) for suggestions. When you build a place, the address (or the point
  you picked) is sent to Nominatim (OpenStreetMap Foundation) to find it.
- **The chosen place.** The coordinates and the area around them are sent to
  the services that provide the map and the scenery: OpenStreetMap (Overpass),
  Overture Maps, elevation, land-cover and building-height data (ESA,
  European Commission JRC, Mapzen/AWS open data), satellite and aerial imagery
  (EOX, Esri, national and regional mapping agencies), surveyed 3D building
  models (national and regional mapping agencies, where they publish them),
  street-level photo services, and the weather (Open-Meteo). The full list of data sources is
  shown in the app's settings.
- **Once a day,** the app reads a small public file from GitHub
  (`services.json` in this repository) that says where these services are, so
  they can be moved without a new version. The copy downloaded from this page
  (not the Microsoft Store copy) also asks GitHub whether a newer version has
  been released; this can be switched off in the settings.

Like every request on the internet, each of these reaches the service with
your IP address. What the services do with it is governed by their own privacy
policies. No other information — no name, no account, no device identifier,
no list of your files — is sent anywhere.

## What stays on your PC

The settings (including the last address), cached map data and the names of
the folders and programs on your desktop, which the app shows in the sky, are
kept only on your PC, in the app's own data folder. Uninstalling the Store
app removes them; for the copy downloaded from this page, delete the folder
`%APPDATA%\DesktopWorlds`.

## Contact

Questions about this policy: open an issue at
<https://github.com/xaver-dev/DesktopWorlds/issues>.

---

# Datenschutz — DesktopWorlds

**Kurz:** DesktopWorlds hat keine Konten, keine Statistik, keine Werbung und
keinen eigenen Server. An den Entwickler wird nichts gesendet. Um eine Stadt zu
bauen, fragt die App öffentliche Kartendienste direkt nach Daten zum gewählten
Ort.

## Was wohin gesendet wird

- **Die eingegebene Adresse.** Während der Eingabe geht der Text für
  Vorschläge an Photon (komoot). Beim Bauen geht die Adresse (oder der gewählte
  Punkt) an Nominatim (OpenStreetMap Foundation), um den Ort zu finden.
- **Der gewählte Ort.** Die Koordinaten und die Umgebung gehen an die Dienste,
  die Karte und Landschaft liefern: OpenStreetMap (Overpass), Overture Maps,
  Höhen-, Landbedeckungs- und Gebäudehöhendaten (ESA, EU-Kommission JRC,
  Mapzen/AWS Open Data), Satelliten- und Luftbilder (EOX, Esri, Landes- und
  Vermessungsämter), vermessene 3D-Gebäudemodelle (Vermessungsämter, wo sie
  welche veröffentlichen), Straßenfoto-Dienste und das Wetter (Open-Meteo). Die
  vollständige Liste der Datenquellen steht in den Einstellungen der App.
- **Einmal am Tag** liest die App eine kleine öffentliche Datei von GitHub
  (`services.json` in diesem Repository), in der steht, wo diese Dienste
  erreichbar sind — damit sie ohne neue Version umziehen können. Die Version
  von dieser Seite (nicht die aus dem Microsoft Store) fragt außerdem bei
  GitHub, ob es eine neue Version gibt; das lässt sich in den Einstellungen
  abschalten.

Wie jede Anfrage im Internet erreicht jede davon den Dienst mit deiner
IP-Adresse. Was die Dienste damit tun, regeln deren eigene
Datenschutzerklärungen. Sonst wird nichts gesendet — kein Name, kein Konto,
keine Gerätekennung, keine Liste deiner Dateien.

## Was auf deinem PC bleibt

Die Einstellungen (samt letzter Adresse), zwischengespeicherte Kartendaten und
die Namen der Ordner und Programme auf deinem Desktop, die die App am Himmel
zeigt, bleiben nur auf deinem PC im Datenordner der App. Beim Deinstallieren
der Store-App verschwinden sie; bei der Version von dieser Seite den Ordner
`%APPDATA%\DesktopWorlds` löschen.

## Kontakt

Fragen zu dieser Erklärung: als Issue unter
<https://github.com/xaver-dev/DesktopWorlds/issues>.
