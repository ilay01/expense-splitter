# Expense Splitter – Software Factory

## Projekt

Web-App, mit der eine Gruppe gemeinsame Ausgaben erfasst und sieht, wer wem wie viel schuldet.
Die App wird von einer Software Factory gebaut: Menschen schreiben Spec und Plan,
Claude setzt einzelne GitHub-Issues als Pull Requests um.

Status: Schritt 1 (Fundament). Die fachliche Spec entsteht in Schritt 2 unter `specs/`.
Bis dahin keine Features bauen, die nicht in einem Issue stehen.

## Stack

- Node.js 26 (siehe `.nvmrc`), npm
- TypeScript, React, Vite
- Vitest für Unit-Tests (`src/**/*.test.ts(x)`)

## Befehle

- `npm ci` – Abhängigkeiten exakt nach Lockfile installieren
- `npm run dev` – Dev-Server starten
- `npm run lint` – oxlint (Linter)
- `npm test` – Vitest einmal ausführen (kein Watch-Modus)
- `npm run build` – Typecheck und Produktions-Build

Vor jedem Commit müssen `npm run lint`, `npm test` und `npm run build` grün sein.

## Factory-Regeln für Claude

1. Nie direkt auf `main` pushen. Immer ein eigener Branch und ein Pull Request.
2. Ein Issue = ein Pull Request. Klein halten (Richtwert: unter 300 geänderte Zeilen).
3. PR-Beschreibung enthält `Closes #<nummer>`, was geändert wurde und wie es getestet wurde.
4. Jede Logik-Änderung braucht Tests. Bestehende Tests nie löschen oder abschwächen, um CI grün zu bekommen.
5. Nur umsetzen, was im Issue oder in der Spec steht. Ist etwas unklar: im Issue nachfragen statt raten.
6. Keine neuen Abhängigkeiten ohne Begründung in der PR-Beschreibung.
7. Keine Secrets, Tokens oder `.env`-Dateien committen.
8. Dateien unter `.github/` nur ändern, wenn das Issue es ausdrücklich verlangt.

## Code-Konventionen

- Code, Kommentare und Commit-Messages auf Englisch.
- Commit-Messages nach Conventional Commits: `feat:`, `fix:`, `test:`, `docs:`, `chore:`, `refactor:`.
- Geldbeträge immer als ganze Zahl in Cent speichern und rechnen, nie als Float.
- Strikte TypeScript-Typen, kein `any`.
- Kleine, reine Funktionen für Geschäftslogik (gut testbar), UI-Komponenten getrennt davon.
