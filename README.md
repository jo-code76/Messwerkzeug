# Kanalnetz-Messwerkzeug

Browser-App (PWA) zum Messen von Lüftungskanälen auf PDF-Plänen: Kanallängen je Größe (K100/K150/K200), Zuluft/Abluft, KSDs und Styropor-Bedarf – pro Blatt und über alle Blätter.

PDFs werden nur lokal im Browser geöffnet und nirgends hochgeladen.

## Hosten mit GitHub Pages

1. Neues Repository anlegen (z. B. `Messwerkzeug`, Sichtbarkeit **Public**).
2. Den **Inhalt** dieses Ordners hochladen (`index.html` muss direkt im Hauptverzeichnis liegen).
3. Im Repository: **Settings → Pages → Build and deployment → Source: „Deploy from a branch“**, Branch `main`, Ordner `/ (root)`, speichern.
4. Nach etwa einer Minute ist die App erreichbar unter `https://<benutzername>.github.io/Messwerkzeug/`.

## Als App installieren

- **Chrome / Edge (Mac & Windows):** Install-Symbol rechts in der Adressleiste oder Menü → „Installieren“.
- **Safari (Mac):** Ablage → „Zum Dock hinzufügen“.
- **iPad / iPhone (Safari):** Teilen → „Zum Home-Bildschirm“.

Nach dem ersten Aufruf funktioniert die App auch ohne Internetverbindung.

## Bedienung

- PDF per Drag & Drop oder „PDF laden“ öffnen
- Rechtsklick auf den Plan → Gruppe wählen → Punkte setzen; Doppelklick oder Enter schließt den Pfad ab, Esc beendet
- Rechtsklick → „KSD setzen“ zum Platzieren von Kanalschalldämpfern
- Mausrad zoomt, Leertaste + Ziehen oder mittlere Maustaste verschiebt
- Strg/Cmd+Z rückgängig, Strg/Cmd+Umschalt+Z oder Strg+Y wiederholen
- Entf/Rücktaste löscht den letzten Punkt bzw. die Auswahl

## Update veröffentlichen

`index.html` ersetzen und in `sw.js` die Zeile `const VERSION = 'messwerkzeug-v1';` hochzählen (v2, v3 …).

## Enthaltene Fremdsoftware

- [PDF.js](https://mozilla.github.io/pdf.js/) 4.10.38 – Apache License 2.0 (`vendor/pdfjs/LICENSE`)
- Schrift [Archivo](https://fonts.google.com/specimen/Archivo) – SIL Open Font License 1.1 (`vendor/fonts/LICENSE-OFL.txt`)
