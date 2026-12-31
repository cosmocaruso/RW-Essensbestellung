# RW – Digitale Essenswunscherfassung

Interne Webanwendung für die **Ruhesitz Wetterstein gGmbH** zur Erfassung, Verwaltung und Küchenübersicht der täglichen Essenswünsche von Bewohnerinnen und Bewohnern.

## Funktionsumfang
- **Für Pflegekräfte**: Strukturierte und intuitive Erfassung der Essenswünsche, mit detaillierten Auswahl- und Zusatzoptionen sowie separaten Hinweisfeldern.
- **Für die Küche**: Automatische Berechnung der gesamten Essenswünsche für das gewählte Datum nach Menü und Mahlzeit. Übersichtliche Liste mit Bewohnername, Essenswunsch und Zimmer mit direkter Druckfunktion.
- **Für die Verwaltung**: Einfaches Eintragen und Löschen von Bewohnern. Relationales Datenmodell, inklusive einfacher Backup-Möglichkeit.

## Einblicke in die Anwendung
<img width="3040" height="1756" alt="grafik" src="https://github.com/user-attachments/assets/9e126523-9a8a-4db9-8268-fb31594a38ba" />
<img width="3040" height="1756" alt="grafik" src="https://github.com/user-attachments/assets/40083af0-035a-48ea-8079-dae96cdfa094" />
<img width="3040" height="1756" alt="grafik" src="https://github.com/user-attachments/assets/f8756885-6979-45a7-b740-ccb3b79b9ec4" />
<img width="3040" height="1756" alt="grafik" src="https://github.com/user-attachments/assets/b590cbed-9c9d-4a79-ba8f-7142d22322af" />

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
