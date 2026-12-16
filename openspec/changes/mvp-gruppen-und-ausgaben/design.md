## Context

Das Repo enthält nur das Vite/React/TypeScript-Template (`src/App.tsx` mit Zähler, `src/smoke.test.ts`). Es gibt keine Abhängigkeiten außer React. Die Factory-Regeln (siehe `CLAUDE.md`) bestimmen den Rahmen: Geld in ganzen Cent, reine Funktionen für die Logik, UI getrennt davon, kein `any`, keine neuen Abhängigkeiten ohne Begründung, PRs unter etwa 300 geänderten Zeilen. Motivation und Umfang stehen in `proposal.md`, das Verhalten in `specs/`.

## Goals / Non-Goals

**Goals:**
- Die gesamte Geschäftslogik (Geld, Aufteilung, Salden, Validierung, Zustandsänderungen) liegt in reinen, ohne DOM testbaren Funktionen.
- Die Arbeit lässt sich in kleine Issues schneiden, die einzeln mergebar sind und jeweils grünes CI haben.
- Das Speicherformat ist so angelegt, dass spätere Changes (z. B. Ausgleichsvorschlag, ungleiche Aufteilung) es per Versionssprung erweitern können.

**Non-Goals:**
- Komponententests im DOM. Dafür bräuchte es neue Abhängigkeiten (`jsdom`, `@testing-library/react`). Die UI bleibt dünn und wird manuell geprüft. Ein späterer Change kann das nachholen.
- Router, Zustandsbibliothek, Formularbibliothek, UI-Bibliothek.
- Barrierefreiheit über semantisches HTML, Labels an allen Eingaben und Textbedeutung der Salden hinaus.

## Decisions

### 1. Ordnerstruktur und Schichten

```
src/domain/      reine Logik, kein React, kein localStorage
  money.ts         parseEuroInput, formatEuro, formatSignedEuro
  split.ts         splitEqually
  balances.ts      computeBalances
  validation.ts    validateGroupName, validateMemberName, validateExpenseDraft
  types.ts         AppState, Group, Member, Expense, Cents, ...
  state.ts         Reducer: AppState × Action → Ergebnis
  date.ts          today(), formatIsoDate
src/storage/     Serialisierung + localStorage-Zugriff
src/components/  React-Komponenten (nur Darstellung und Eingaben)
```

Die UI ruft nur Domain-Funktionen und den Reducer auf. Sie rechnet selbst nichts. *Alternative:* Logik in Komponenten oder Hooks. Verworfen, weil sie dann ohne DOM-Tests nicht testbar wäre.

### 2. Datenmodell

```ts
type Cents = number;          // immer Ganzzahl, Laufzeitprüfung über Number.isSafeInteger
type IsoDate = string;        // "YYYY-MM-DD"

interface Member  { id: string; name: string }
interface Expense {
  id: string; description: string; amountCents: Cents; date: IsoDate;
  payerId: string; participantIds: string[];   // ohne Duplikate, Mitglieder der Gruppe
  createdAt: number;                           // fortlaufender Zähler, nur für die Sortierung bei gleichem Datum
}
interface Group   { id: string; name: string; members: Member[]; expenses: Expense[] }
interface AppState { groups: Group[]; nextSeq: number }
```

- Ausgaben liegen in ihrer Gruppe (eingebettet statt normalisiert). Das macht das Löschen einer Gruppe trivial und das Speicherformat lesbar. Gruppen sind klein, deshalb ist das schnell genug.
- Die Reihenfolge der Mitglieder ist die Reihenfolge im Array `members` (Beitrittsreihenfolge). Sie bestimmt die Verteilung der Restcent.
- Anteile werden **nicht gespeichert**, sondern immer aus Betrag und Beteiligten berechnet. So können gespeicherte Anteile und Betrag nie auseinanderlaufen.
- IDs über `crypto.randomUUID()` (in allen aktuellen Browsern und Node vorhanden). Der Reducer bekommt die IDs über die Action übergeben und bleibt dadurch deterministisch testbar.
- `createdAt` ist eine fortlaufende Zahl (`AppState.nextSeq`), kein Zeitstempel. So bleibt die Sortierung deterministisch und testbar.

### 3. Aufteilung: `splitEqually(amountCents, participantIds, memberOrder)`

`base = Math.floor(amount / n)`, `rest = amount % n`. Die Beteiligten werden nach ihrem Index in `memberOrder` sortiert, die ersten `rest` erhalten `base + 1`. Das Ergebnis ist eine `Map<memberId, Cents>`. Weil nach der Mitgliederreihenfolge sortiert wird, spielt die Auswahlreihenfolge keine Rolle (siehe Spec). *Alternative:* Restcent an den Zahler. Verworfen, weil der Zahler nicht beteiligt sein muss und die Regel „erste Beteiligte“ in der Spec ausdrücklich verlangt ist.

Tests: Beispielfälle aus der Spec und ein tabellengetriebener Invariantentest (viele Beträge × 1–7 Beteiligte: Summe == Betrag, max − min ≤ 1). Kein Property-Testing-Paket (keine neue Abhängigkeit).

### 4. Salden: `computeBalances(group): Map<memberId, Cents>`

Startet mit 0 für jedes Mitglied, addiert pro Ausgabe `amountCents` beim Zahler und zieht jeden Anteil aus `splitEqually` ab. Die Nullsumme folgt direkt aus „Summe der Anteile == Betrag“ und wird zusätzlich getestet.

### 5. Betragseingabe: `parseEuroInput(text): Result<Cents, ParseError>`

Rein string-basiert, ohne `parseFloat`. Regex auf den getrimmten Text, optional ohne ` €` am Ende:
`^(\d{1,3}(\.\d{3})+|\d+)(,\d{1,2})?$`. Euro- und Centteil werden getrennt als Ganzzahl gelesen (`"5"` → 50 Cent), dann gilt `euros * 100 + cents`. Anschließend prüft die Funktion `> 0` und `<= 100_000_000`. *Alternative:* `Number(text.replace(',', '.'))`. Verworfen, weil das Gleitkommafehler bringt (0,29) und „12.50“ mehrdeutig wäre.

Rückgabe als diskriminierte Union `{ ok: true, value } | { ok: false, error }`. Dieses Ergebnis-Muster nutzen alle Validierungsfunktionen.

### 6. Betragsanzeige: `formatEuro(cents)` ohne `Intl`

Eigene Formatierung statt `Intl.NumberFormat('de-DE', …)`. `Intl` setzt ein schmales geschütztes Leerzeichen vor „€“, und das Ergebnis hängt von den ICU-Daten der Laufzeitumgebung ab (Node und Browser können abweichen). Die Tests wären dann fragil. Die eigene Funktion ist rund 10 Zeilen lang, rechnet nur mit Ganzzahlen und gibt `1.234,56 €` mit einem geschützten Leerzeichen (U+00A0) aus, damit „€“ nicht umbricht. `formatSignedEuro` setzt „+“ bzw. „−“ (U+2212) davor, bei 0 nichts.

### 7. Datum

Gespeichert wird `YYYY-MM-DD`. Das passt direkt zum `<input type="date">`. Die Anzeige `TT.MM.JJJJ` entsteht durch String-Umstellung, ohne `new Date(iso)`, das als UTC gelesen wird und je nach Zeitzone einen Tag verschieben kann. `today()` baut das Datum aus den lokalen Komponenten von `new Date()` und bekommt die Uhr für Tests als Parameter. Die Sortierung nach Datum geht als Stringvergleich, weil ISO-Daten lexikographisch sortierbar sind.

### 8. Zustand: Reducer mit Ergebnis statt Exceptions

`reduce(state, action): { state } | { state, error }`. Actions: `groupCreated`, `groupRenamed`, `groupDeleted`, `memberAdded`, `memberRenamed`, `memberRemoved`, `expenseSaved` (Anlegen und Bearbeiten über optionale ID), `expenseDeleted`. Der Reducer validiert selbst, mit denselben Funktionen aus `validation.ts`. So können auch fehlerhafte UI-Aufrufe keinen ungültigen Zustand erzeugen. Fehler sind Codes (z. B. `"name-empty"`, `"member-in-use"`). Die deutschen Meldungen liegen in einer Tabelle (`src/domain/messages.ts`), damit die Spec-Texte an einer Stelle gepflegt werden.

In React: `useReducer` über einen dünnen Wrapper, der den Fehler der letzten Aktion als UI-Zustand bereitstellt. *Alternative:* Zustandsbibliothek (Zustand, Redux). Verworfen: neue Abhängigkeit ohne Nutzen bei dieser Größe.

Das Formular arbeitet mit einem `ExpenseDraft` aus Rohstrings (Betrag als Text). Erst `validateExpenseDraft` macht daraus eine `Expense` oder liefert eine Fehlerliste pro Feld.

### 9. Speicherung

- Schlüssel `expense-splitter:v1`, Wert `{"version":1,"state":{...}}`. Sicherungsschlüssel für unlesbare Daten: `expense-splitter:backup`.
- `deserialize(raw: string | null): { state, problem?: "corrupt" }` ist rein und prüft den Aufbau vollständig mit eigenen Type Guards. Geprüft werden die Typen, ganzzahlige positive Beträge, gültige Datumsstrings, existierende Zahler- und Beteiligten-IDs und Namenslängen. Eine Validierungsbibliothek wie zod verwenden wir nicht (keine neue Abhängigkeit). `serialize(state)` ist das Gegenstück.
- `createStorage(backend: Pick<Storage, "getItem" | "setItem">)` kapselt den Zugriff. In Tests wird ein In-Memory-Objekt übergeben, kein jsdom nötig. Jeder Zugriff steht in `try/catch` (privater Modus, volles Kontingent).
- Gespeichert wird in einem `useEffect` nach jeder Zustandsänderung. Das passt für die erwartete Datenmenge (Kilobytes), Debouncing ist nicht nötig.

### 10. Navigation und UI

Ohne Router. `App` hält `selectedGroupId: string | null` und zeigt entweder die Gruppenübersicht oder die Gruppenansicht (Mitglieder mit Salden, Ausgabenliste, Ausgabenformular). Wird die gewählte Gruppe gelöscht, geht es zurück zur Übersicht. Rückfragen beim Löschen über `window.confirm`, das reicht für das MVP. Template-Assets (`hero.png`, Logos) und das Template-CSS werden entfernt. Die dunkelgrüne Hintergrundfarbe aus #5 bleibt erhalten.

## Risks / Trade-offs

- [Keine UI-Tests] → Die Logik liegt vollständig in getesteten reinen Funktionen. Jede UI-Aufgabe enthält in der PR-Beschreibung manuelle Prüfschritte entlang der Spec-Szenarien.
- [localStorage ist pro Browser und Gerät und kann vom Nutzer gelöscht werden] → Laut Proposal so gewollt (kein Backend, kein Teilen). Ein Export folgt in einem späteren Change.
- [Mehrere offene Tabs überschreiben sich gegenseitig] → Für das MVP akzeptiert. Der letzte Schreibvorgang gewinnt. Später lässt sich das über das `storage`-Event lösen.
- [Eingebettete Ausgaben machen gruppenübergreifende Abfragen umständlich] → Sind nicht im Umfang. Bei Bedarf kann ein Versionssprung das Format normalisieren.
- [Eigene Betragsformatierung statt `Intl`] → Klein und vollständig getestet. Das Verhalten ist in der Spec genau festgelegt.

## Migration Plan

Es gibt keine bestehenden Nutzerdaten. Die Formatversion 1 ist der Ausgangspunkt. Rollback heißt, den PR zu reverten. Ein Rest unter `expense-splitter:v1` stört dabei nicht.
