# Expense Splitter

A web app for groups to record shared expenses and see who owes whom how much.

The app is built by a software factory: humans write the spec and plan, and Claude implements individual GitHub issues as pull requests. See [CLAUDE.md](CLAUDE.md) for the project rules.

## Stack

- TypeScript, React, Vite
- Vitest for unit tests
- oxlint for linting

## Getting started

Install dependencies exactly as pinned in the lockfile:

```sh
bun ci
```

## Commands

| Command         | Description                          |
| --------------- | ------------------------------------ |
| `bun run dev`   | Start the dev server                 |
| `bun run lint`  | Lint the code with oxlint            |
| `bun run test`  | Run the Vitest tests once            |
| `bun run build` | Typecheck and create a production build |
