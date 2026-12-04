# Nova Office

Eine eigenständige, browserbasierte Office-Arbeitsfläche.

## Starten
Öffne `index.html` in einem aktuellen Browser oder veröffentliche das Repository mit GitHub Pages.

## Enthalten
- **Nova Writer:** Dokumente erstellen, formatieren, lokal speichern und als HTML exportieren.
- **Nova Sheets:** Tabellen bearbeiten, einfache Formeln (SUM, AVERAGE, MIN, MAX) nutzen und als CSV exportieren.
- **Nova Slides:** Folien erstellen, bearbeiten und über den Druckdialog als PDF sichern.
- **PDF & Drucken:** Druckansichten für die Browserfunktion „Als PDF speichern“.
- **Dateien:** Dokumente öffnen, importieren, exportieren und löschen.
- **Backup:** lokale Daten als JSON sichern.

## Datenschutz und Grenzen
Dokumente werden in `localStorage` des verwendeten Browsers gespeichert. Es gibt derzeit keine Benutzerkonten, keinen Cloud-Speicher und keine Echtzeit-Zusammenarbeit. Browserdaten können durch das Löschen des Website-Speichers verloren gehen; nutze deshalb regelmäßig die Backup-Funktion.

## GitHub Pages
Unter **Settings → Pages** als Quelle den Branch `main` und den Ordner `/ (root)` auswählen. Danach stellt GitHub Pages die App bereit.
