# Aufgaben

Jede `##`-Gruppe ist **ein GitHub-Issue = ein Pull Request**. Jeder PR ist für sich mergebar: `npm run lint`, `npm test` und `npm run build` sind grün. Neuer Code darf vorübergehend ungenutzt bleiben, bis die UI-Aufgaben ihn einbinden. Reihenfolge: Logik → Speicherung → Oberfläche. Die Abhängigkeiten stehen bei jeder Gruppe.

## 1. Geld: Betrag parsen und formatieren (keine Abhängigkeit)

- [ ] 1.1 `src/domain/types.ts`: Typen `Cents`, `IsoDate`, `Result<T, E>` (siehe design.md §2, §5)
- [ ] 1.2 `src/domain/money.ts`: `formatEuro(cents)` → `1.234,56 €` mit U+00A0, und `formatSignedEuro(cents)` mit „+“ bzw. „−“ (design.md §6)
- [ ] 1.3 `src/domain/money.ts`: `parseEuroInput(text)` → `Result<Cents, "invalid" | "too-large">`, rein string-basiert (design.md §5)
- [ ] 1.4 `src/domain/money.test.ts`: alle Szenarien aus `ausgaben` → „Betragseingabe“ und `darstellung` → „Deutsches Betragsformat“, plus Roundtrip `parseEuroInput(formatEuro(x)) == x` für eine Liste von Beträgen

## 2. Gleichmäßige Aufteilung (hängt ab von 1)

- [ ] 2.1 `src/domain/split.ts`: `splitEqually(amountCents, participantIds, memberOrder)` mit Restcent-Verteilung nach Mitgliederreihenfolge (design.md §3)
- [ ] 2.2 `src/domain/split.test.ts`: alle Szenarien aus `aufteilung-und-salden` → „Gleichmäßige Aufteilung“, einschließlich der Unabhängigkeit von der Auswahlreihenfolge
- [ ] 2.3 Tabellengetriebener Invariantentest: für viele Beträge (1, 2, 5, 99, 100, 1000, 9999, 100000000) und 1–7 Beteiligte gilt Summe == Betrag und max − min ≤ 1

## 3. Datenmodell und Salden (hängt ab von 2)

- [ ] 3.1 `src/domain/types.ts`: `Member`, `Expense`, `Group`, `AppState` ergänzen (design.md §2)
- [ ] 3.2 `src/domain/balances.ts`: `computeBalances(group)` → Saldo je Mitglied (design.md §4)
- [ ] 3.3 `src/domain/balances.test.ts`: Szenarien aus `aufteilung-und-salden` → „Saldo je Mitglied“, und Nullsumme über mehrere gemischte Gruppen
- [ ] 3.4 `src/domain/date.ts` + Test: `today(clock)` und `formatIsoDate("2026-03-05")` → `05.03.2026` (design.md §7)

## 4. Validierung und Meldungen (hängt ab von 1, 3)

- [ ] 4.1 `src/domain/validation.ts`: `validateGroupName`, `validateMemberName(name, members, ownId?)` mit Trim, Länge 1–50 und Eindeutigkeit ohne Groß-/Kleinschreibung
- [ ] 4.2 `src/domain/validation.ts`: `validateExpenseDraft(draft, group)` → `Expense`-Felder oder Fehler pro Feld (Beschreibung 1–100, Betrag, Datum, Zahler, mindestens ein Beteiligter; Duplikate bei Beteiligten entfernen)
- [ ] 4.3 `src/domain/messages.ts`: Fehlercodes → deutsche Meldungen, wörtlich aus den Specs
- [ ] 4.4 `src/domain/validation.test.ts`: alle Validierungsszenarien aus `gruppen`, `mitglieder` und `ausgaben`, einschließlich der Grenzfälle 50/51 und 100/101 Zeichen

## 5. Zustandsänderungen: Gruppen und Mitglieder (hängt ab von 4)

- [ ] 5.1 `src/domain/state.ts`: `initialState`, Action-Typen, `reduce` für `groupCreated`, `groupRenamed`, `groupDeleted` (Ergebnis mit optionalem Fehlercode, design.md §8)
- [ ] 5.2 `reduce` für `memberAdded`, `memberRenamed`, `memberRemoved`. `memberRemoved` verweigert mit `member-in-use`, wenn das Mitglied Zahler oder Beteiligter einer Ausgabe ist
- [ ] 5.3 `src/domain/state.test.ts`: Szenarien aus `gruppen` und `mitglieder`, einschließlich Unabhängigkeit mehrerer Gruppen und „Löschen der Gruppe entfernt Mitglieder und Ausgaben“

## 6. Zustandsänderungen: Ausgaben (hängt ab von 5)

- [ ] 6.1 `reduce` für `expenseSaved` (Anlegen mit neuer ID und `createdAt = nextSeq`, Bearbeiten per ID mit unverändertem `createdAt`) und `expenseDeleted`
- [ ] 6.2 `src/domain/expenses.ts`: `sortExpenses(expenses)` (Datum absteigend, bei Gleichstand `createdAt` absteigend) und `newExpenseDraft(group, today)` mit den Vorgaben aus der Spec
- [ ] 6.3 Tests: Anlegen, Bearbeiten (Betrag, Beteiligte), Löschen, Ablehnung ungültiger Drafts, Ausgabe in einer Gruppe ohne Mitglieder, Sortierung, Vorgaben, „neues Mitglied ist an alten Ausgaben nicht beteiligt“, Entfernen nach Löschen der letzten Ausgabe

## 7. Speicherung (hängt ab von 3; parallel zu 4–6 möglich)

- [ ] 7.1 `src/storage/serialization.ts`: `serialize(state)` und `deserialize(raw)` mit Version 1 und vollständigen Type Guards (design.md §9)
- [ ] 7.2 `src/storage/storage.ts`: `createStorage(backend)` mit `load()` → `{ state, problem? }` und `save(state)` → `ok | "write-failed"`. Unlesbare Rohdaten unter `expense-splitter:backup` sichern, alle Zugriffe in `try/catch`
- [ ] 7.3 Tests mit In-Memory-Backend: Roundtrip, leerer Speicher, kaputtes JSON, unbekannte Version, ungültige Inhalte (negativer Betrag, Nicht-Ganzzahl, unbekannter Zahler), Sicherung des Originalwerts, werfendes `setItem` und werfendes `getItem`

## 8. UI-Grundgerüst und Gruppenübersicht (hängt ab von 5, 7)

- [ ] 8.1 Template entfernen: Logos, `hero.png`, Zähler und Template-CSS. Die dunkelgrüne Hintergrundfarbe bleibt. `index.html`: `lang="de"`, Titel „Expense Splitter“. `smoke.test.ts` bleibt bestehen
- [ ] 8.2 `src/state/useAppState.ts`: `useReducer` + Laden beim Start + Speichern per `useEffect`. Stellt den letzten Fehlercode und Speicherhinweise bereit
- [ ] 8.3 `src/components/GroupList.tsx`: Gruppen auflisten, „Noch keine Gruppen.“, Gruppe anlegen, umbenennen und löschen (mit `window.confirm`), Fehlermeldungen anzeigen, Gruppe auswählen
- [ ] 8.4 `App.tsx`: Wechsel zwischen Übersicht und Gruppenansicht über `selectedGroupId` (vorerst Platzhalter), Banner für Speicherhinweise
- [ ] 8.5 Manuelle Prüfung der `gruppen`-Szenarien und von Neuladen/Persistenz, in der PR-Beschreibung dokumentiert

## 9. Gruppenansicht: Mitglieder und Salden (hängt ab von 8)

- [ ] 9.1 `src/components/GroupView.tsx`: Kopf mit Gruppenname und „Zurück“, ersetzt den Platzhalter aus 8.4
- [ ] 9.2 `src/components/MemberList.tsx`: Mitglieder mit Saldo (`formatSignedEuro` + „bekommt zurück“ / „schuldet“ / „ausgeglichen“), hinzufügen, umbenennen, entfernen mit Fehlermeldung bei `member-in-use`
- [ ] 9.3 Manuelle Prüfung der `mitglieder`-Szenarien und der Saldo-Darstellung

## 10. Ausgaben: Formular und Liste (hängt ab von 6, 9)

- [ ] 10.1 `src/components/ExpenseForm.tsx`: Felder Beschreibung, Betrag (Text), Datum (`type="date"`), Zahler (Select), Beteiligte (Checkboxen). Vorgaben aus `newExpenseDraft`, Fehlermeldungen pro Feld, Modi Anlegen und Bearbeiten, Abbrechen
- [ ] 10.2 `src/components/ExpenseList.tsx`: sortierte Liste mit Datum (TT.MM.JJJJ), Beschreibung, Betrag, Zahler und Beteiligten, „Noch keine Ausgaben.“, Bearbeiten, Löschen mit Rückfrage
- [ ] 10.3 Hinweis „Füge zuerst Mitglieder hinzu.“, solange die Gruppe keine Mitglieder hat
- [ ] 10.4 Manuelle Prüfung der `ausgaben`-Szenarien und des End-to-End-Beispiels 10,00 € auf 3 Personen (Salden −3,34 / +6,67 / −3,33) inklusive Neuladen

## 11. Abschluss (hängt ab von 10)

- [ ] 11.1 README: Funktionsumfang des MVP und Hinweis auf lokale Speicherung
- [ ] 11.2 Alle Spec-Szenarien einmal komplett durchgehen. `openspec validate mvp-gruppen-und-ausgaben --strict` ist grün
