# AGENTS.md

## Project

`regesta-bun-demo` — minimal demo of consuming a package from [Regesta](https://regesta.dev/) via Bun.

## Stack

- **Runtime:** Bun 1.4+
- **Language:** TypeScript 6
- **Registry:** Regesta (`https://npm.regesta.dev/`) via `bunfig.toml` scoped registry
- **Linter:** oxlint
- **Formatter:** oxfmt
- **Cache/build tool:** fallow

## Commands

| Command | Description |
|---------|-------------|
| `bun start` | Run the demo |
| `bun run lint` | Lint with oxlint |
| `bun run format` | Format with oxfmt |
| `bun run format:check` | Check formatting |
| `bun run typecheck` | Type-check with tsc |
| `bun run ci` | Run full CI pipeline (typecheck → lint → format:check) |

## Conventions

- TypeScript with ESM (`"type": "module"`)
- No semicolons
- 2-space indentation
- Prefer `const` over `let`
