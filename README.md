# RW – Digitale Essenswunscherfassung

Interne Webanwendung für die **Ruhesitz Wetterstein gGmbH** zur Erfassung, Verwaltung und Küchenübersicht der täglichen Essenswünsche von Bewohnerinnen und Bewohnern.

## Funktionsumfang
- **Für Pflegekräfte**: Strukturierte und intuitive Erfassung der Essenswünsche, mit detaillierten Auswahl- und Zusatzoptionen sowie separaten Hinweisfeldern.
- **Für die Küche**: Automatische Berechnung der gesamten Essenswünsche für das gewählte Datum nach Menü und Mahlzeit. Übersichtliche Liste mit Bewohnername, Essenswunsch und Zimmer mit direkter Druckfunktion.
- **Für die Verwaltung**: Einfaches Eintragen und Löschen von Bewohnern inklusive Sicherheitsabfrage. Relationales Datenmodell mit einfacher Backup-Möglichkeit.

## Einblicke in die Anwendung
<!-- Screenshot 1 (PC): Startseite (/) mit allen 4 Kacheln inkl. "Support & Feedback" und Versionsanzeige v1.5.0 -->
<img width="1920" height="1020" alt="grafik" src="https://github.com/user-attachments/assets/f7e27519-4761-45f5-b315-9e96299347fd" />
<!-- Screenshot 2 (Tablet oder PC): Bewohnerübersicht / Essenswünsche (/entry) inkl. neuem Fortschrittsbalken oben -->
<img width="1920" height="1020" alt="grafik" src="https://github.com/user-attachments/assets/05d8e7f7-3b14-445c-90b6-c57b42530a5e" />
<!-- Screenshot 3 (Tablet): Bestellseite (/order/...) mit den Auswahl- & Zusatzoptionen für Mittag- und Abendessen -->
<img width="1200" height="1941" alt="grafik" src="https://github.com/user-attachments/assets/d3f68894-e43e-4aa6-adc0-459a7613a82a" />
<!-- Screenshot 4 (PC): Küchenübersicht (/kitchen) mit Tagesauswertung und Liste nach Station/Zimmer -->
<img width="1920" height="1020" alt="grafik" src="https://github.com/user-attachments/assets/57738629-43ea-4305-b8d6-0d106274d314" />
<!-- Screenshot 5 (PC): Bewohnerverwaltung (/administration) mit geöffnetem Lösch-Bestätigungs-Popup -->
<img width="1920" height="1020" alt="grafik" src="https://github.com/user-attachments/assets/edc5d5f9-69dd-4b42-8377-5d3e0c630ef4" />

## Technologie
| Eigenschaft | Details |
|---|---|
| **Framework** | Flask |
| **Datenbank** | SQLite3 |
| **Host/Port** | 127.0.0.1:5000 |

## Installation
### Voraussetzungen
- **Python 3.8+** installiert
- Terminal/Kommandozeile

### Schritt-für-Schritt Anleitung
#### 1. Abhängigkeiten installieren
```bash
pip install -r requirements.txt
```
#### 2. Bestehende .db Datei kopieren
Kopieren Sie die vorhandene `.db`-Datei aus dem bisherigen Anwendungsordner in das neue Projektverzeichnis in den Unterordner `database`, damit alle gespeicherten Bewohner- und Bestelldaten erhalten bleiben. (Bei einer kompletten Neuinstallation entfällt dieser Schritt natürlich, die Datenbank wird automatisch angelegt.)
#### 3. Anwendung starten
```bash
python app.py
```

Die Anwendung ist anschließend im Browser erreichbar unter:
```text
http://127.0.0.1:5000
```

## Datenbankarchitektur
<img width="762" height="392" alt="rw-essensbestellung-db-schema" src="https://github.com/user-attachments/assets/ed4b7f77-d569-4772-8312-2f00d4b90f64" />

## Changelog

### Version 1.5.0 - *Januar 2027*
- **Design-Update:** Überarbeitung des Designs und Verbesserung der Nutzerfreundlichkeit (u. a. optimierte Ausrichtung der Auswahl- und Zusatzoptionen auf der Bestellseite sowie einheitliche Darstellung von Buttons und Links).
- **Fortschrittsanzeige bei der Essenswunscherfassung:** Im Kopfbereich der Bewohnerübersicht zeigt ein Fortschrittsbalken inklusive Prozentwert an, wie viele Essenswünsche für die gewählte Woche und Station bereits erfasst wurden.
- **Direkter Support & Feedback:** Die bisherige Handbuch-Kachel auf der Startseite wurde durch eine Kachel **Support & Feedback** mit direktem E-Mail-Link (`mailto:`) ersetzt, über die technische Probleme, Fragen oder Verbesserungswünsche unkompliziert gemeldet werden können.
- **Sicherheitsabfrage beim Löschen von Bewohnern:** In der Bewohnerverwaltung (`/administration`) erscheint vor dem Entfernen eines Bewohners nun ein Bestätigungs-Popup mit dem Hinweis, dass alle zugehörigen Essensbestellungen ebenfalls unwiderruflich gelöscht werden.

### Version 1.4.0 - *Dezember 2026*
- **Trennung von Mittag- und Abendessen:** Separate Hinweisfelder und Zusatzoptionen (z. B. „halbe Portion“) für Mittag- und Abendessen. Bewohner ohne ausgewählte Mahlzeit erscheinen an diesem Tag nicht mehr in der jeweiligen Küchenübersicht.
- **Versionsanzeige:** Die aktuelle Version (`v1.4.0`) wird direkt auf der Startseite angezeigt.
- **Datenbank- und Code-Architektur:** Auslagerung der SQL-Queries in `database/sql/queries/` sowie Einführung des `database/`-Pakets für Verbindungsverwaltung und Schema-Initialisierung.
- **Repository:** `.gitignore` hinzugefügt (lokale Datenbanken und Cache ausgeschlossen) sowie das alte `migration.py`-Skript entfernt.

---
**Version**: 1.5.0<br>
**Letzte Aktualisierung**: 31. Dezember 2026<br>
**Entwicklung und Wartung**: Cosmo Caruso
