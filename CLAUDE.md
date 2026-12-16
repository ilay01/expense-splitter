# Expense Splitter – Software Factory

## Projekt

Web-App, mit der eine Gruppe gemeinsame Ausgaben erfasst und sieht, wer wem wie viel schuldet.
Die App wird von einer Software Factory gebaut: Menschen schreiben Spec und Plan,
Claude setzt einzelne GitHub-Issues als Pull Requests um.

Status: Schritt 2 (Spec und Plan). Anforderungen werden mit OpenSpec unter `openspec/` beschrieben.
Keine Features bauen, die nicht in einem Issue und einem freigegebenen OpenSpec-Change stehen.

## Stack

- Bun 1.4.5 als Paketmanager und Skript-Runner (siehe `.bun-version`), Lockfile `bun.lock`
- Node.js 26 als Laufzeit für Vite, TypeScript und Vitest (siehe `.nvmrc`)
- TypeScript, React, Vite
- Vitest für Unit-Tests (`src/**/*.test.ts(x)`)

## Befehle

- `bun ci` – Abhängigkeiten exakt nach `bun.lock` installieren
- `bun run dev` – Dev-Server starten
- `bun run lint` – oxlint (Linter)
- `bun run test` – Vitest einmal ausführen (kein Watch-Modus)
- `bun run build` – Typecheck und Produktions-Build
- `bun run spec:validate` – alle OpenSpec-Specs und -Changes streng prüfen

Vor jedem Commit müssen `bun run lint`, `bun run test`, `bun run build` und `bun run spec:validate` grün sein.

Wichtig: Immer `bun run test`, nie `bun test` – `bun test` startet Buns eigenen Test-Runner statt Vitest.
Nie npm, yarn oder pnpm verwenden und kein `package-lock.json` anlegen.

## Factory-Regeln für Claude

1. Nie direkt auf `main` pushen. Immer ein eigener Branch und ein Pull Request.
2. Ein Issue = ein Pull Request. Klein halten (Richtwert: unter 300 geänderte Zeilen).
3. PR-Beschreibung enthält `Closes #<nummer>`, was geändert wurde und wie es getestet wurde.
4. Jede Logik-Änderung braucht Tests. Bestehende Tests nie löschen oder abschwächen, um CI grün zu bekommen.
5. Nur umsetzen, was im Issue oder in der Spec steht. Ist etwas unklar: im Issue nachfragen statt raten.
6. Keine neuen Abhängigkeiten ohne Begründung in der PR-Beschreibung.
7. Keine Secrets, Tokens oder `.env`-Dateien committen.
8. Dateien unter `.github/` nur ändern, wenn das Issue es ausdrücklich verlangt.

## Spezifikation (OpenSpec)

- `openspec/specs/` beschreibt, was das System heute kann (gültiger Stand).
- `openspec/changes/<name>/` beschreibt geplante Änderungen: `proposal.md`, `specs/`, `design.md`, `tasks.md`.
- Ein Change gilt erst als freigegeben, wenn sein Pull Request gemergt ist. Vorher keinen Code dafür schreiben.
- Code darf der Spec nicht widersprechen. Passt die Spec nicht, zuerst die Spec per Pull Request ändern.
- Specs auf Deutsch, aber OpenSpec-Schlüsselwörter auf Englisch (`### Requirement:`, `#### Scenario:`, **WHEN**/**THEN**) und jede Anforderung mit „MUSS (MUST)“ – Details in `openspec/config.yaml`.
- Nach jeder Änderung an Dateien unter `openspec/`: `bun run spec:validate`.

## Code-Konventionen

- Code, Kommentare und Commit-Messages auf Englisch.
- Commit-Messages nach Conventional Commits: `feat:`, `fix:`, `test:`, `docs:`, `chore:`, `refactor:`.
- Geldbeträge immer als ganze Zahl in Cent speichern und rechnen, nie als Float.
- Strikte TypeScript-Typen, kein `any`.
- Kleine, reine Funktionen für Geschäftslogik (gut testbar), UI-Komponenten getrennt davon.
