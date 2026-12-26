# Bahnrouten-Export

Web-App: Start- und Zielbahnhof wählen, reale Zugverbindung aussuchen und den gefahrenen Streckenverlauf als **GPX**, **KML** oder **GeoJSON** exportieren (z. B. für den Import in [uMap](https://umap.openstreetmap.fr)).

- Fahrplan / reale Verbindungen: [Transitous](https://transitous.org) (MOTIS-API, offene Fahrplandaten)
- Gleisgenaue Linie: [BRouter](https://brouter.de) mit dem Profil `rail`, geroutet über alle Zwischenhalte
- Karte: Leaflet, OpenStreetMap, OpenRailwayMap

Routen lassen sich in einem **Warenkorb** sammeln (bleibt im Browser gespeichert) und gemeinsam als **ZIP** herunterladen – je Route eine Datei plus optional eine Sammeldatei mit allen Routen.

Vorhandene GPX-Dateien lassen sich im Bereich **GPX-Datei bereinigen** von Bahnhofs-/Wegpunkten befreien (alle, nur Start/Ziel oder nur Zwischenhalte) – lokal im Browser, mehrere Dateien als ZIP.

Die App ist eine einzige statische Datei (`index.html`) und läuft über GitHub Pages.

## Lizenz

Copyright © 2026 strYchni0x

Dieses Programm ist freie Software: Sie können es unter den Bedingungen der
[GNU General Public License](LICENSE), Version 3 oder (nach Ihrer Wahl) jeder späteren
Version, weitergeben und/oder ändern. Es wird ohne jede Gewährleistung bereitgestellt.

Karten- und Gleisdaten © OpenStreetMap-Mitwirkende, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
