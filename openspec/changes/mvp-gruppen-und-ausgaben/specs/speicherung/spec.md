## Purpose

Sorgt dafür, dass Gruppen, Mitglieder und Ausgaben lokal im Browser erhalten bleiben, auch nach dem Neuladen oder Schließen der Seite, ohne Konto und ohne Server.

## ADDED Requirements

### Requirement: Daten bleiben nach dem Neuladen erhalten
Das System SHALL alle Gruppen, Mitglieder und Ausgaben im `localStorage` des Browsers speichern. Jede erfolgreiche Änderung MUST sofort gespeichert werden. Beim Start MUST die App den gespeicherten Stand vollständig wiederherstellen, einschließlich aller Reihenfolgen. Es werden keine Daten an einen Server übertragen.

#### Scenario: Neuladen nach Änderungen
- **WHEN** der Nutzer eine Gruppe mit Mitgliedern und Ausgaben anlegt und die Seite neu lädt
- **THEN** sind Gruppe, Mitglieder, Ausgaben und Salden unverändert vorhanden

#### Scenario: Löschen bleibt gelöscht
- **WHEN** der Nutzer eine Ausgabe löscht und die Seite neu lädt
- **THEN** ist die Ausgabe weiterhin gelöscht

#### Scenario: Erster Start
- **WHEN** im `localStorage` noch keine Daten liegen
- **THEN** startet die App ohne Gruppen

### Requirement: Versioniertes Speicherformat
Das System MUST die Daten zusammen mit einer Formatversion speichern, damit spätere Versionen der App alte Daten erkennen und umwandeln können.

#### Scenario: Version wird gespeichert
- **WHEN** die App Daten speichert
- **THEN** enthält der gespeicherte Stand die Formatversion 1

### Requirement: Umgang mit unlesbaren Daten
Das System MUST beim Start robust mit gespeicherten Daten umgehen, die kein gültiges JSON sind, eine unbekannte Formatversion haben oder nicht dem erwarteten Aufbau entsprechen. In diesem Fall MUST die App ohne Gruppen starten, statt abzustürzen, einen Hinweis anzeigen („Gespeicherte Daten konnten nicht gelesen werden.“) und den unlesbaren Originalwert unter einem separaten Schlüssel sichern, bevor neue Daten gespeichert werden.

#### Scenario: Kaputtes JSON
- **WHEN** der gespeicherte Wert kein gültiges JSON ist
- **THEN** startet die App ohne Gruppen, zeigt den Hinweis und der Originalwert bleibt unter dem Sicherungsschlüssel erhalten

#### Scenario: Unbekannte Version
- **WHEN** der gespeicherte Stand eine andere Formatversion als 1 hat
- **THEN** startet die App ohne Gruppen und zeigt den Hinweis

#### Scenario: Ungültige Inhalte
- **WHEN** der gespeicherte Stand z. B. einen negativen Betrag, einen Betrag mit Nachkommastellen in Cent oder eine Ausgabe mit unbekanntem Zahler enthält
- **THEN** wird der Stand als unlesbar behandelt

### Requirement: Speicher nicht verfügbar
Das System MUST weiter funktionieren, wenn der `localStorage` nicht verfügbar ist oder das Schreiben fehlschlägt (z. B. Speicher voll oder privater Modus). Änderungen bleiben dann bis zum Neuladen erhalten, und die App MUST den Hinweis „Daten konnten nicht gespeichert werden.“ anzeigen.

#### Scenario: Schreiben schlägt fehl
- **WHEN** das Speichern im `localStorage` einen Fehler auslöst
- **THEN** bleibt die Änderung in der laufenden Sitzung sichtbar und der Hinweis wird angezeigt
