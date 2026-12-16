## Purpose

Legt fest, dass die Oberfläche auf Deutsch ist und Geldbeträge sowie Datumsangaben in deutscher Schreibweise erscheinen, unabhängig von den Spracheinstellungen des Browsers.

## ADDED Requirements

### Requirement: Deutsche Oberfläche
Das System SHALL alle sichtbaren Texte der Oberfläche auf Deutsch anzeigen, einschließlich Beschriftungen, Schaltflächen, Hinweisen, Fehlermeldungen und Rückfragen. Das Dokument MUST als deutschsprachig ausgezeichnet sein (`lang="de"`), und der Seitentitel MUST „Expense Splitter“ lauten.

#### Scenario: Texte auf Deutsch
- **WHEN** der Nutzer die App in einem Browser mit englischer Spracheinstellung öffnet
- **THEN** sind alle Texte der Oberfläche trotzdem deutsch

### Requirement: Deutsches Betragsformat
Das System SHALL jeden angezeigten Geldbetrag im deutschen Format darstellen: Punkt als Tausendertrennzeichen, Komma als Dezimaltrennzeichen, immer genau zwei Nachkommastellen, gefolgt von einem Leerzeichen und „€“. Das Format MUST unabhängig von der Spracheinstellung des Browsers sein.

#### Scenario: Betrag mit Tausendertrennzeichen
- **WHEN** ein Betrag von 123456 Cent angezeigt wird
- **THEN** erscheint „1.234,56 €“

#### Scenario: Kleine Beträge
- **WHEN** Beträge von 5 Cent bzw. 0 Cent angezeigt werden
- **THEN** erscheinen „0,05 €“ bzw. „0,00 €“

#### Scenario: Ganze Euro
- **WHEN** ein Betrag von 1200 Cent angezeigt wird
- **THEN** erscheint „12,00 €“

#### Scenario: Große Beträge
- **WHEN** ein Betrag von 100000000 Cent angezeigt wird
- **THEN** erscheint „1.000.000,00 €“

### Requirement: Deutsches Datumsformat
Das System SHALL Datumsangaben in Listen im Format TT.MM.JJJJ anzeigen. Das Datum einer Ausgabe ist ein reines Kalenderdatum ohne Uhrzeit und MUST unabhängig von der Zeitzone des Geräts immer als derselbe Tag angezeigt werden.

#### Scenario: Datum in der Liste
- **WHEN** eine Ausgabe das Datum 5. März 2026 hat
- **THEN** zeigt die Liste „05.03.2026“
