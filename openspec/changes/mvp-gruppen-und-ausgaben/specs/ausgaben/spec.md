## Purpose

Eine Ausgabe ist ein Betrag, den ein Mitglied für die Gruppe bezahlt hat und der auf beteiligte Mitglieder aufgeteilt wird. Diese Capability regelt Erfassen, Bearbeiten, Löschen und Auflisten von Ausgaben.

## ADDED Requirements

### Requirement: Ausgabe erfassen
Das System SHALL das Erfassen einer Ausgabe in einer Gruppe mit diesen Feldern erlauben: Beschreibung, Betrag in EUR, Datum, Zahler und Beteiligte. Eine Ausgabe MUST nur erfasst werden können, wenn die Gruppe mindestens ein Mitglied hat. Das Formular MUST mit diesen Vorgaben starten: Datum ist der heutige Tag, Zahler ist das erste Mitglied der Gruppe, alle Mitglieder sind als Beteiligte ausgewählt.

#### Scenario: Gültige Ausgabe
- **WHEN** der Nutzer in einer Gruppe mit Anna, Ben und Cem die Ausgabe „Pizza“, 30,00 €, heute, bezahlt von Anna, beteiligt alle, speichert
- **THEN** erscheint die Ausgabe in der Ausgabenliste der Gruppe und die Salden werden aktualisiert

#### Scenario: Vorgaben im Formular
- **WHEN** der Nutzer das Formular für eine neue Ausgabe öffnet
- **THEN** ist das heutige Datum eingetragen, das erste Mitglied als Zahler gewählt und alle Mitglieder sind als Beteiligte markiert

#### Scenario: Gruppe ohne Mitglieder
- **WHEN** eine Gruppe keine Mitglieder hat
- **THEN** kann keine Ausgabe erfasst werden und der Hinweis „Füge zuerst Mitglieder hinzu.“ wird angezeigt

#### Scenario: Zahler ist nicht beteiligt
- **WHEN** der Nutzer eine Ausgabe speichert, die Anna bezahlt hat, an der aber nur Ben und Cem beteiligt sind
- **THEN** wird die Ausgabe gespeichert und Annas Anteil an dieser Ausgabe ist 0

### Requirement: Validierung einer Ausgabe
Das System MUST eine Ausgabe nur speichern, wenn alle Felder gültig sind. Andernfalls MUST es nichts speichern und für jedes ungültige Feld eine Meldung anzeigen. Es gelten diese Regeln:
- Beschreibung: nach dem Trimmen 1 bis 100 Zeichen.
- Betrag: siehe Anforderung „Betragseingabe“.
- Datum: ein gültiges Kalenderdatum (Tag, Monat, Jahr).
- Zahler: genau ein Mitglied der Gruppe.
- Beteiligte: mindestens ein Mitglied der Gruppe.

#### Scenario: Leere Beschreibung
- **WHEN** der Nutzer eine Ausgabe ohne Beschreibung speichern will
- **THEN** wird nichts gespeichert und die Meldung „Bitte eine Beschreibung eingeben.“ angezeigt

#### Scenario: Beschreibung zu lang
- **WHEN** der Nutzer eine Beschreibung aus 101 Zeichen eingibt
- **THEN** wird nichts gespeichert und die Meldung „Die Beschreibung darf höchstens 100 Zeichen lang sein.“ angezeigt

#### Scenario: Keine Beteiligten
- **WHEN** der Nutzer alle Beteiligten abwählt und speichern will
- **THEN** wird nichts gespeichert und die Meldung „Bitte mindestens eine beteiligte Person auswählen.“ angezeigt

#### Scenario: Kein Datum
- **WHEN** der Nutzer das Datum leert und speichern will
- **THEN** wird nichts gespeichert und die Meldung „Bitte ein Datum angeben.“ angezeigt

### Requirement: Betragseingabe
Das System SHALL Beträge in Euro im deutschen Format entgegennehmen und exakt, ohne Gleitkomma-Rundungsfehler, als ganze Zahl in Cent speichern. Erlaubt sind Ziffern, optional ein Komma mit höchstens zwei Nachkommastellen, optional Punkte als Tausendertrennzeichen in Dreiergruppen und optional ein angehängtes „€“. Jede andere Eingabe MUST mit der Meldung „Bitte einen gültigen Betrag eingeben, z. B. 12,50.“ abgelehnt werden.

#### Scenario: Betrag mit Komma
- **WHEN** der Nutzer „12,50“ eingibt
- **THEN** wird der Betrag als 1250 Cent gespeichert

#### Scenario: Ganzzahliger Betrag
- **WHEN** der Nutzer „12“ eingibt
- **THEN** wird der Betrag als 1200 Cent gespeichert

#### Scenario: Eine Nachkommastelle
- **WHEN** der Nutzer „0,5“ eingibt
- **THEN** wird der Betrag als 50 Cent gespeichert

#### Scenario: Tausenderpunkte
- **WHEN** der Nutzer „1.234,56“ eingibt
- **THEN** wird der Betrag als 123456 Cent gespeichert

#### Scenario: Klassischer Gleitkommafall
- **WHEN** der Nutzer „0,29“ eingibt
- **THEN** wird der Betrag als genau 29 Cent gespeichert

#### Scenario: Zu viele Nachkommastellen
- **WHEN** der Nutzer „1,234“ eingibt
- **THEN** wird der Betrag abgelehnt

#### Scenario: Punkt als Dezimaltrennzeichen
- **WHEN** der Nutzer „12.50“ eingibt
- **THEN** wird der Betrag abgelehnt, weil der Punkt nur als Tausendertrennzeichen gilt

### Requirement: Wertebereich des Betrags
Der Betrag MUST größer als 0,00 € sein. Er MUST höchstens 1.000.000,00 € betragen. Darüber wird er mit der Meldung „Der Betrag darf höchstens 1.000.000,00 € sein.“ abgelehnt.

#### Scenario: Null, negativ oder Text
- **WHEN** der Nutzer „0“, „0,00“, „-5“ oder „abc“ eingibt
- **THEN** wird der Betrag abgelehnt

#### Scenario: Obergrenze
- **WHEN** der Nutzer „1.000.000,00“ eingibt
- **THEN** wird der Betrag als 100000000 Cent gespeichert

#### Scenario: Über der Obergrenze
- **WHEN** der Nutzer „1.000.000,01“ eingibt
- **THEN** wird der Betrag mit der Meldung zur Obergrenze abgelehnt

### Requirement: Ausgabe bearbeiten
Das System SHALL das Bearbeiten aller Felder einer bestehenden Ausgabe erlauben. Das Formular MUST mit den gespeicherten Werten vorbelegt sein, der Betrag im deutschen Format ohne Währungszeichen (z. B. „1234,56“). Es gelten dieselben Validierungsregeln wie beim Erfassen. Nach dem Speichern MUST die Aufteilung neu berechnet werden. Abbrechen lässt die Ausgabe unverändert.

#### Scenario: Betrag ändern
- **WHEN** der Nutzer den Betrag einer Ausgabe von 30,00 € auf 45,00 € ändert und speichert
- **THEN** zeigt die Liste 45,00 € und die Salden entsprechen dem neuen Betrag

#### Scenario: Beteiligte ändern
- **WHEN** der Nutzer bei einer Ausgabe einen Beteiligten abwählt und speichert
- **THEN** wird der Betrag nur noch auf die übrigen Beteiligten aufgeteilt

#### Scenario: Bearbeiten abbrechen
- **WHEN** der Nutzer das Bearbeiten abbricht
- **THEN** bleibt die Ausgabe unverändert

### Requirement: Ausgabe löschen
Das System SHALL das Löschen einer Ausgabe nach einer Bestätigung durch den Nutzer erlauben. Danach MUST die Ausgabe in keinem Saldo mehr berücksichtigt werden.

#### Scenario: Löschen bestätigt
- **WHEN** der Nutzer eine Ausgabe löscht und die Rückfrage bestätigt
- **THEN** verschwindet die Ausgabe aus der Liste und die Salden werden ohne sie berechnet

#### Scenario: Löschen abgebrochen
- **WHEN** der Nutzer die Rückfrage abbricht
- **THEN** bleibt die Ausgabe erhalten

### Requirement: Ausgaben auflisten
Das System SHALL die Ausgaben einer Gruppe als Liste anzeigen, mit Datum, Beschreibung, Betrag, Zahler und Beteiligten. Die Liste MUST nach Datum absteigend sortiert sein (neueste zuerst). Bei gleichem Datum steht die zuletzt erfasste Ausgabe oben. Ohne Ausgaben MUST der Hinweis „Noch keine Ausgaben.“ erscheinen.

#### Scenario: Sortierung
- **WHEN** eine Gruppe Ausgaben vom 01.03.2026 und vom 05.03.2026 hat
- **THEN** steht die Ausgabe vom 05.03.2026 oben

#### Scenario: Gleiches Datum
- **WHEN** zwei Ausgaben dasselbe Datum haben
- **THEN** steht die später erfasste oben
