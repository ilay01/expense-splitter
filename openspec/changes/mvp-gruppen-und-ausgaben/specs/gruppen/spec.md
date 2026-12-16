## Purpose

Eine Gruppe bündelt Mitglieder und gemeinsame Ausgaben, etwa für eine WG, eine Reise oder einen Verein. Nutzer können mehrere Gruppen unabhängig voneinander verwalten.

## ADDED Requirements

### Requirement: Gruppe anlegen
Das System SHALL das Anlegen einer Gruppe mit einem Namen erlauben. Der Name wird vor der Prüfung an Anfang und Ende von Leerzeichen befreit. Er MUST nach dem Trimmen mindestens 1 und höchstens 50 Zeichen lang sein. Eine neue Gruppe hat keine Mitglieder und keine Ausgaben.

#### Scenario: Gültiger Name
- **WHEN** der Nutzer eine Gruppe mit dem Namen „WG Küche“ anlegt
- **THEN** erscheint die Gruppe „WG Küche“ in der Gruppenliste, ohne Mitglieder und ohne Ausgaben

#### Scenario: Leerer Name
- **WHEN** der Nutzer eine Gruppe mit leerem Namen oder nur mit Leerzeichen anlegen will
- **THEN** wird keine Gruppe angelegt und die Meldung „Bitte einen Namen eingeben.“ angezeigt

#### Scenario: Name zu lang
- **WHEN** der Nutzer eine Gruppe mit einem Namen aus 51 Zeichen anlegen will
- **THEN** wird keine Gruppe angelegt und die Meldung „Der Name darf höchstens 50 Zeichen lang sein.“ angezeigt

#### Scenario: Name mit genau 50 Zeichen
- **WHEN** der Nutzer eine Gruppe mit einem Namen aus genau 50 Zeichen anlegt
- **THEN** wird die Gruppe angelegt

#### Scenario: Leerzeichen am Rand
- **WHEN** der Nutzer eine Gruppe mit dem Namen „  Urlaub  “ anlegt
- **THEN** heißt die Gruppe „Urlaub“

### Requirement: Mehrere Gruppen
Das System SHALL beliebig viele Gruppen nebeneinander verwalten. Mitglieder, Ausgaben und Salden einer Gruppe MUST unabhängig von anderen Gruppen sein. Gruppennamen müssen nicht eindeutig sein.

#### Scenario: Zwei Gruppen getrennt
- **WHEN** der Nutzer in Gruppe A eine Ausgabe erfasst
- **THEN** bleiben Ausgaben und Salden von Gruppe B unverändert

### Requirement: Gruppen auflisten
Das System SHALL alle Gruppen in einer Übersicht anzeigen, in der Reihenfolge, in der sie angelegt wurden. Ohne Gruppen MUST ein Hinweis erscheinen, dass noch keine Gruppe existiert.

#### Scenario: Keine Gruppen
- **WHEN** der Nutzer die App zum ersten Mal öffnet
- **THEN** sieht er den Hinweis „Noch keine Gruppen.“ und kann eine Gruppe anlegen

### Requirement: Gruppe umbenennen
Das System SHALL das Umbenennen einer Gruppe erlauben. Für den neuen Namen gelten dieselben Regeln wie beim Anlegen.

#### Scenario: Gültiger neuer Name
- **WHEN** der Nutzer die Gruppe „Urlaub“ in „Urlaub 2027“ umbenennt
- **THEN** heißt die Gruppe „Urlaub 2027“, Mitglieder und Ausgaben bleiben unverändert

#### Scenario: Ungültiger neuer Name
- **WHEN** der Nutzer eine Gruppe in einen leeren Namen umbenennen will
- **THEN** behält die Gruppe ihren bisherigen Namen und eine Fehlermeldung wird angezeigt

### Requirement: Gruppe löschen
Das System SHALL das Löschen einer Gruppe erlauben, auch wenn sie Mitglieder und Ausgaben hat. Vor dem Löschen MUST der Nutzer bestätigen. Mit der Gruppe werden alle ihre Mitglieder und Ausgaben gelöscht.

#### Scenario: Löschen bestätigt
- **WHEN** der Nutzer eine Gruppe löschen will und die Rückfrage bestätigt
- **THEN** verschwindet die Gruppe samt Mitgliedern und Ausgaben

#### Scenario: Löschen abgebrochen
- **WHEN** der Nutzer eine Gruppe löschen will und die Rückfrage abbricht
- **THEN** bleibt die Gruppe unverändert erhalten
