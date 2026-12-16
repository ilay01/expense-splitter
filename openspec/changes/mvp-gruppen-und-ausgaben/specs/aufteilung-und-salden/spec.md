## Purpose

Legt fest, wie eine Ausgabe gleichmäßig und centgenau auf die Beteiligten aufgeteilt wird und wie daraus der Saldo jedes Mitglieds entsteht. So ist jederzeit sichtbar, wer im Plus und wer im Minus steht.

## ADDED Requirements

### Requirement: Gleichmäßige Aufteilung in ganzen Cent
Das System SHALL jede Ausgabe gleichmäßig auf ihre Beteiligten aufteilen. Jeder Anteil MUST ein ganzzahliger Centbetrag sein, und die Summe aller Anteile MUST genau dem Betrag der Ausgabe entsprechen.

#### Scenario: Ohne Rest teilbar
- **WHEN** eine Ausgabe von 30,00 € auf Anna, Ben und Cem aufgeteilt wird
- **THEN** ist jeder Anteil 10,00 €

#### Scenario: Ein Beteiligter
- **WHEN** eine Ausgabe von 12,34 € nur Ben betrifft
- **THEN** ist Bens Anteil 12,34 €

#### Scenario: Summe stimmt immer
- **WHEN** ein beliebiger gültiger Betrag auf eine beliebige Anzahl Beteiligter aufgeteilt wird
- **THEN** ist die Summe der Anteile genau der Betrag

### Requirement: Deterministische Verteilung der Restcent
Ist der Betrag nicht ohne Rest teilbar, SHALL jeder Beteiligte den abgerundeten Anteil erhalten. Die übrigen Restcent MUST einzeln je 1 Cent an die ersten Beteiligten gehen, in der Reihenfolge, in der sie Mitglied der Gruppe wurden. Zwei Anteile derselben Ausgabe unterscheiden sich damit um höchstens 1 Cent, unabhängig von der Auswahlreihenfolge.

#### Scenario: Ein Restcent
- **WHEN** eine Ausgabe von 10,00 € auf Anna, Ben und Cem (in dieser Beitrittsreihenfolge) aufgeteilt wird
- **THEN** sind die Anteile Anna 3,34 €, Ben 3,33 €, Cem 3,33 €

#### Scenario: Zwei Restcent
- **WHEN** eine Ausgabe von 0,05 € auf Anna, Ben und Cem aufgeteilt wird
- **THEN** sind die Anteile Anna 0,02 €, Ben 0,02 €, Cem 0,01 €

#### Scenario: Weniger Cent als Beteiligte
- **WHEN** eine Ausgabe von 0,01 € auf Anna, Ben und Cem aufgeteilt wird
- **THEN** sind die Anteile Anna 0,01 €, Ben 0,00 €, Cem 0,00 €

#### Scenario: Reihenfolge der Auswahl egal
- **WHEN** der Nutzer bei einer Ausgabe von 10,00 € zuerst Cem, dann Anna, dann Ben als Beteiligte auswählt
- **THEN** sind die Anteile trotzdem Anna 3,34 €, Ben 3,33 €, Cem 3,33 €

### Requirement: Saldo je Mitglied
Das System SHALL für jedes Mitglied einer Gruppe einen Saldo berechnen und anzeigen: die Summe der Beträge aller Ausgaben, die das Mitglied bezahlt hat, minus die Summe seiner Anteile an allen Ausgaben der Gruppe. Ein positiver Saldo bedeutet, dass das Mitglied Geld zurückbekommt, ein negativer, dass es Geld schuldet. Die Summe aller Salden einer Gruppe MUST immer genau 0 sein. Salden MUST nach jeder Änderung an Ausgaben oder Mitgliedern sofort aktuell sein.

#### Scenario: Eine Ausgabe
- **WHEN** Anna 30,00 € für Anna, Ben und Cem bezahlt
- **THEN** sind die Salden Anna +20,00 €, Ben −10,00 €, Cem −10,00 €

#### Scenario: Mit Restcent
- **WHEN** Ben 10,00 € für Anna, Ben und Cem bezahlt
- **THEN** sind die Salden Anna −3,34 €, Ben +6,67 €, Cem −3,33 € und ihre Summe ist 0

#### Scenario: Mehrere Ausgaben
- **WHEN** Anna 30,00 € für alle drei bezahlt und Ben 12,00 € für Ben und Cem bezahlt
- **THEN** sind die Salden Anna +20,00 €, Ben −4,00 €, Cem −16,00 €

#### Scenario: Mitglied ohne Ausgaben
- **WHEN** ein Mitglied weder bezahlt hat noch beteiligt ist
- **THEN** ist sein Saldo 0,00 €

#### Scenario: Summe der Salden
- **WHEN** eine Gruppe beliebige gültige Ausgaben hat
- **THEN** ist die Summe aller Salden der Gruppe genau 0

### Requirement: Darstellung des Saldos
Das System SHALL positive Salden mit vorangestelltem „+“ und negative mit „−“ anzeigen, einen Saldo von 0 ohne Vorzeichen. Neben dem Betrag MUST in Worten stehen, was der Saldo bedeutet: „bekommt zurück“ bei positivem, „schuldet“ bei negativem und „ausgeglichen“ bei Saldo 0. Die Bedeutung darf nicht allein über Farbe vermittelt werden.

#### Scenario: Positiver Saldo
- **WHEN** Annas Saldo 20,00 € beträgt
- **THEN** wird „+20,00 €“ mit dem Text „bekommt zurück“ angezeigt

#### Scenario: Ausgeglichener Saldo
- **WHEN** Cems Saldo 0 ist
- **THEN** wird „0,00 €“ mit dem Text „ausgeglichen“ angezeigt
