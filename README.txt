# Verschlüsselt – persönlicher App-Prototyp

## Enthalten
- Offlinefähige PWA-Grundversion
- Diagnose- und Therapieschwerpunkt-Eingabe
- Standardmäßig 15 Rätsel pro Einheit
- Eingebaute Rätselbibliothek
- Tipps, Lösungen, Rückmeldung und Abschlussübersicht
- Lokale Speicherung von eigenen Rätseln, Einstellungen und Spielverlauf
- Import eigener Rätsel als JSON
- Prompt zum Erstellen neuer Rätsel mit ChatGPT
- Druckansicht für PDF-Ausgabe

## Kostenlos veröffentlichen
1. GitHub-Konto anlegen.
2. Neues öffentliches Repository erstellen, z. B. `verschluesselt`.
3. `index.html`, `manifest.webmanifest` und `sw.js` hochladen.
4. Repository → Settings → Pages.
5. Bei Build and deployment `Deploy from a branch` wählen.
6. Branch `main`, Ordner `/ (root)` auswählen und speichern.
7. Die angezeigte GitHub-Pages-Adresse auf Android in Chrome öffnen.
8. Chrome-Menü → Installieren / Zum Startbildschirm hinzufügen.

## Wichtig
- Die App benötigt keine KI-API und hat deshalb keine KI-Credits oder laufenden KI-Gebühren.
- Neue KI-Rätsel werden außerhalb der App mit ChatGPT erstellt und anschließend als JSON importiert.
- Daten bleiben im Browser-Speicher des Geräts. Browserdaten löschen kann sie entfernen. Exportiere eigene Rätsel regelmäßig.
- Für echte Offline-Nutzung muss die App einmal online geladen und der Service Worker installiert worden sein.
- Die Diagnose wird im lokalen Spielverlauf mitgespeichert. Keine identifizierenden Patientendaten eingeben.
- Dies ist ein erster Prototyp. Vor klinischem Einsatz bitte fachlich, technisch und datenschutzrechtlich prüfen.
