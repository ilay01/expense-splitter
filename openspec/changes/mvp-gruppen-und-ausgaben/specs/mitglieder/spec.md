## Purpose

Mitglieder sind die Personen einer Gruppe, die Ausgaben bezahlen und an Ausgaben beteiligt sein können. Diese Capability regelt, wie Mitglieder hinzugefügt, umbenannt und entfernt werden.

## ADDED Requirements

### Requirement: Mitglied hinzufügen
Das System SHALL das Hinzufügen eines Mitglieds zu einer Gruppe mit einem Namen erlauben. Der Name wird getrimmt und MUST danach mindestens 1 und höchstens 50 Zeichen lang sein. Innerhalb einer Gruppe MUST der Name eindeutig sein, ohne Unterscheidung von Groß- und Kleinschreibung. Mitglieder werden in der Reihenfolge angezeigt, in der sie hinzugefügt wurden.

#### Scenario: Gültiges Mitglied
- **WHEN** der Nutzer der Gruppe das Mitglied „Anna“ hinzufügt
- **THEN** erscheint „Anna“ in der Mitgliederliste der Gruppe mit dem Saldo 0,00 €

#### Scenario: Leerer Name
- **WHEN** der Nutzer ein Mitglied mit leerem Namen hinzufügen will
- **THEN** wird kein Mitglied hinzugefügt und die Meldung „Bitte einen Namen eingeben.“ angezeigt

#### Scenario: Name zu lang
- **WHEN** der Nutzer ein Mitglied mit einem Namen aus 51 Zeichen hinzufügen will
- **THEN** wird kein Mitglied hinzugefügt und die Meldung „Der Name darf höchstens 50 Zeichen lang sein.“ angezeigt

#### Scenario: Doppelter Name
- **WHEN** die Gruppe bereits „Anna“ enthält und der Nutzer „anna“ hinzufügen will
- **THEN** wird kein Mitglied hinzugefügt und die Meldung „Dieser Name ist in der Gruppe schon vergeben.“ angezeigt

#### Scenario: Gleicher Name in anderer Gruppe
- **WHEN** Gruppe A ein Mitglied „Anna“ hat und der Nutzer in Gruppe B „Anna“ hinzufügt
- **THEN** wird das Mitglied in Gruppe B hinzugefügt

#### Scenario: Neues Mitglied und bestehende Ausgaben
- **WHEN** der Nutzer ein Mitglied zu einer Gruppe hinzufügt, die schon Ausgaben hat
- **THEN** ist das neue Mitglied an keiner bestehenden Ausgabe beteiligt und alle bisherigen Anteile bleiben unverändert

### Requirement: Mitglied umbenennen
Das System SHALL das Umbenennen eines Mitglieds erlauben. Für den neuen Namen gelten dieselben Regeln wie beim Hinzufügen, wobei der eigene bisherige Name nicht als Duplikat zählt. Das Umbenennen MUST keine Ausgaben, Anteile oder Salden verändern.

#### Scenario: Umbenennen eines beteiligten Mitglieds
- **WHEN** der Nutzer „Anna“, die eine Ausgabe bezahlt hat, in „Anna M.“ umbenennt
- **THEN** zeigt die Ausgabe „Anna M.“ als Zahlerin und alle Salden bleiben gleich

#### Scenario: Nur Groß-/Kleinschreibung ändern
- **WHEN** der Nutzer „anna“ in „Anna“ umbenennt
- **THEN** heißt das Mitglied „Anna“

#### Scenario: Umbenennen auf vergebenen Namen
- **WHEN** die Gruppe „Anna“ und „Ben“ enthält und der Nutzer „Ben“ in „Anna“ umbenennen will
- **THEN** behält das Mitglied den Namen „Ben“ und die Meldung „Dieser Name ist in der Gruppe schon vergeben.“ wird angezeigt

### Requirement: Mitglied entfernen
Das System SHALL das Entfernen eines Mitglieds nur erlauben, solange es an keiner Ausgabe der Gruppe beteiligt ist, also weder Zahler noch Beteiligter einer Ausgabe ist. Ist es beteiligt, MUST das Entfernen verweigert und der Grund angezeigt werden.

#### Scenario: Unbeteiligtes Mitglied entfernen
- **WHEN** der Nutzer ein Mitglied entfernt, das an keiner Ausgabe beteiligt ist
- **THEN** verschwindet das Mitglied aus der Gruppe

#### Scenario: Mitglied ist Zahler
- **WHEN** der Nutzer ein Mitglied entfernen will, das eine Ausgabe bezahlt hat
- **THEN** bleibt das Mitglied erhalten und die Meldung „Anna ist an Ausgaben beteiligt und kann nicht entfernt werden.“ wird angezeigt (mit dem Namen des Mitglieds)

#### Scenario: Mitglied ist Beteiligter
- **WHEN** der Nutzer ein Mitglied entfernen will, das an einer Ausgabe beteiligt ist, die es nicht bezahlt hat
- **THEN** bleibt das Mitglied erhalten und die Meldung wird angezeigt

#### Scenario: Nach Löschen der Ausgaben
- **WHEN** alle Ausgaben, an denen ein Mitglied beteiligt war, gelöscht oder so bearbeitet wurden, dass es nicht mehr beteiligt ist
- **THEN** kann das Mitglied entfernt werden
