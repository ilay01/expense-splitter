## Why

Das Repo enthält bisher nur das Projektgerüst (Vite-Template). Damit die Software Factory einzelne Issues umsetzen kann, braucht es eine fachliche Grundlage: die erste nutzbare Version des Expense Splitters. Mit ihr kann eine Gruppe gemeinsame Ausgaben erfassen und sehen, wer im Plus und wer im Minus steht.

## What Changes

- Mehrere Gruppen anlegen, umbenennen und löschen. Der Name ist Pflicht und hat höchstens 50 Zeichen.
- Mitglieder einer Gruppe hinzufügen und umbenennen. Entfernen geht nur, solange das Mitglied an keiner Ausgabe beteiligt ist (weder als Zahler noch als Beteiligter).
- Ausgaben erfassen, bearbeiten und löschen, mit Beschreibung, Betrag in EUR, Datum, Zahler und Beteiligten. Standardmäßig sind alle Mitglieder beteiligt.
- Jede Ausgabe wird gleichmäßig in ganzen Cent auf die Beteiligten aufgeteilt. Restcent werden deterministisch verteilt. Die Summe der Anteile ist immer genau der Betrag.
- Saldo je Mitglied (bezahlt minus Anteil). Die Summe aller Salden einer Gruppe ist immer 0.
- Alle Daten werden im `localStorage` des Browsers gespeichert und bleiben nach dem Neuladen erhalten.
- Die Oberfläche ist deutsch, Beträge stehen im deutschen Format (`1.234,56 €`).
- Die Inhalte des Vite-Templates (Logos, Zähler-Button) werden durch die App ersetzt.

**Nicht im Umfang:** ungleiche Aufteilung, Ausgleichsvorschlag (wer zahlt wem), Export, mehrere Währungen, Konten und Login, Backend, Teilen zwischen Geräten.

## Capabilities

### New Capabilities

- `gruppen`: Gruppen anlegen, umbenennen, löschen und auflisten, inklusive Validierung des Namens.
- `mitglieder`: Mitglieder einer Gruppe hinzufügen, umbenennen und entfernen, inklusive Schutz vor dem Entfernen beteiligter Mitglieder.
- `ausgaben`: Ausgaben erfassen, bearbeiten, löschen und auflisten, inklusive Betragseingabe und Validierung.
- `aufteilung-und-salden`: Gleichmäßige Aufteilung einer Ausgabe in ganze Cent und Berechnung der Salden je Mitglied.
- `speicherung`: Lokale Speicherung aller Daten im Browser und Wiederherstellung nach dem Neuladen.
- `darstellung`: Deutsche Oberfläche und deutsches Format für Geldbeträge und Datumsangaben.

### Modified Capabilities

_Keine. Es gibt noch keine bestehenden Specs._

## Impact

- **Code:** neue reine Geschäftslogik unter `src/domain/` (Geld, Aufteilung, Salden, Validierung, Zustandsänderungen), Speicherung unter `src/storage/` und UI-Komponenten unter `src/components/`. `src/App.tsx` und das Template-CSS werden ersetzt, Template-Assets entfernt.
- **Abhängigkeiten:** keine neuen. Betrags- und Datumsformatierung als eigene kleine Funktionen (siehe design.md), IDs über `crypto.randomUUID()`, Zustand über React (`useReducer`).
- **Tests:** Vitest-Unit-Tests für die gesamte Geschäftslogik und die Speicherschicht.
- **Daten:** ein versionierter Schlüssel im `localStorage`. Es gibt keine bestehenden Daten, die migriert werden müssten.
