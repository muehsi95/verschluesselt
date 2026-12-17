# Verschlüsselt – ergotherapeutisches Rätseltraining

## Android verwenden
Die App ist eine installierbare Web-App (PWA), keine native APK.

1. Öffne **https://muehsi95.github.io/verschluesselt/** in Google Chrome auf Android.
2. Warte, bis die Seite vollständig geladen ist.
3. Öffne das Chrome-Menü (⋮) und wähle **„App installieren“** oder **„Zum Startbildschirm hinzufügen“**.
4. Starte „Verschlüsselt“ anschließend über das neue App-Symbol. Nach dem ersten Laden ist die Grundversion auch offline verfügbar.

## Download / Sicherungspunkt
Der GitHub-Sicherungspunkt kann als ZIP heruntergeladen werden:
https://github.com/muehsi95/verschluesselt/archive/refs/heads/savepoint/android-pwa-2026-12-17.zip

Das ZIP enthält den Quellcode. Zum direkten Spielen auf Android bitte die oben genannte GitHub-Pages-Adresse verwenden und die PWA installieren.

## Funktionen
- Diagnose- und Therapieschwerpunkt als optionaler Trainingskontext
- Rätselrunden mit Hinweisen, Lösungen und Rückmeldung
- Rätselbibliothek und Import eigener Rätsel per JSON
- Spielverlauf, Einstellungen und Druckansicht
- Lokale Speicherung auf dem jeweiligen Gerät
- Offline-Grundfunktion über einen Service Worker

## Aktualisierungen
Der Service Worker verwendet versionierte Caches. Bei einer neuen Veröffentlichung wird die neue Version beim nächsten Seitenaufruf geladen; alte App-Caches werden ersetzt. Gegebenenfalls die App einmal schließen und erneut öffnen.

## Datenschutz und fachlicher Hinweis
Einstellungen, eigene Rätsel und Spielverlauf werden lokal im Browser gespeichert. Bitte keine Patientennamen oder sonstigen identifizierenden Gesundheitsdaten eintragen. Browserdaten können durch das Löschen von Website-Daten verloren gehen; eigene Rätsel daher regelmäßig exportieren.

Dies ist ein Prototyp und muss vor einem klinischen Einsatz fachlich, technisch und datenschutzrechtlich geprüft werden.
